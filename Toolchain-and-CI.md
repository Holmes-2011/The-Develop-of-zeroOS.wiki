# 工具链与持续集成

> 为什么在 macOS 上能编出 i386 的 ELF 内核、Linux 上只需装四个包，以及三条 GitHub Actions 工作流各自负责什么。

zeroOS 的构建链不是教科书式的 `gcc -m32 + ld -m elf_i386`：宿主机是 macOS，默认编译器是 clang，而 Apple 的链接器做不出 ELF。仓库用一组等价替代（NASM、clang 交叉目标、Zig 的 LLD、Python 版 objcopy、UTM 内置 QEMU）把整条链补全，再用 GitHub Actions 做持续集成（continuous integration, CI）在干净的 Linux 上复跑一遍。本页解释这套安排，以及发新版时固定要改的那一行——当前版本是 v0.16，`VERSION_DIR` 指向 `versions/v0.16-usermode`。

## 1. 问题的起点：不是 gcc，也不是 GNU ld

README 把 macOS 上的两个障碍写得很清楚：

1. **macOS 自带的是 clang，而不是 GNU gcc**；
2. **Apple 的 `ld` 只能生成 Mach-O**，做不出 i386 的 ELF 内核。

更隐蔽的坑在 v0.5.1 的记录里：`clang -m32` 在 Apple Silicon 上会**静默编成 ARM 目标**（产物是 `Mach-O object arm_v4t`），比直接报错更难排查（[`versions/v0.5.1/TEST-RESULTS.md`](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.5.1/TEST-RESULTS.md) 第 ④ 项）。所以不能照抄 Linux 的 `gcc -m32`，必须显式指定裸机目标三元组（bare-metal target triple）。

项目的结论是：**在 Mac 上原地编译，不需要 Kali 虚拟机、不需要 Homebrew、不需要 sudo**（README「在哪里编译」）。下列工具链放在 `~/Documents/Harness WorkSpace/c-dev-apps/toolchain/` 下，由 Makefile 自动探测。

## 2. 替代表

README 给了一张「原来的做法（Linux）→ 这台 Mac 上的替代」对照表，含义如下：

| 原来的做法（Linux） | 这台 Mac 上的替代 | 备注 |
|---|---|---|
| `nasm` | 工作区里的 NASM 3.02 | 汇编引导扇区与所有 `.asm` 模块 |
| `gcc -m32 -ffreestanding` | 系统自带 clang + `--target=i386-unknown-none` | 目标三元组写死，避免被编成 ARM |
| `ld -m elf_i386` | Zig 内置的 **LLD**（`zig ld.lld`） | Zig 0.16.0 |
| `objcopy -O binary` | `elf_to_bin.py`（几十行 Python） | 仓库记录：`zig objcopy` 曾经卡住 |
| `qemu-system-i386` | UTM 内置的 QEMU（封装成 `toolchain/qemu-i386`） | Makefile 里对应 `qemu-run.sh` / `qemu-debug.sh` / `qemu-shot.sh` |

版本号来自 [`versions/README.md`](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/README.md) 的测试环境表：clang 21.0.0、NASM 3.02、Zig 0.16.0 的 LLD。QEMU 是 10.0.2（封装自 UTM.app 内置框架）。

`elf_to_bin.py` 只是替换 `objcopy -O binary` 这一步，不是完整工具链：Makefile 里它带 `--mem-limit 0x400000`，把内核（含 `.bss`）限制在 4 MB 以内。这是项目给自己定的规矩——内核后面紧跟着物理内存位图和可分配内存，内核不该长到那么大（Makefile 第 211–215 行注释）。

## 3. Makefile 的探测与回退

Makefile 顶部先判断工作区工具链在不在。因为路径 `~/Documents/Harness WorkSpace` 带空格，`make` 的 `wildcard` 处理不了，所以用 `shell` 调用 `[ -x ... ]` 来判断（第 28–29 行）：

```make
CDEV       := $(HOME)/Documents/Harness\ WorkSpace/c-dev-apps
HAVE_CDEV  := $(shell [ -x "$(HOME)/Documents/Harness WorkSpace/c-dev-apps/toolchain/zig/zig" ] && echo yes)
```

- **探测到工具链**：`NASM`、`LLD`、`QEMU_RUN`、`QEMU_DEBUG`、`QEMU_SHOT` 全部指向 `c-dev-apps` 里的封装。
- **探测不到**：自动回退到系统里的 `nasm` / `ld.lld`（v0.6.1 起），`KCC` 固定为 `clang`。
- 所有变量都可以在命令行覆盖，例如 `make NASM=/opt/homebrew/bin/nasm LLD=ld.lld`。

回退能力是「Linux 和 GitHub Actions 上也能直接 `make`」的前提（Makefile 第 13–14 行）。

编译选项分两组，这是零度系统一个关键设计：

| 组 | 选项要点 | 目的 |
|---|---|---|
| `CFLAGS_CORE` | `-march=i486`、`-mno-sse -mno-sse2 -mno-avx`、`-mno-80387` | 核心代码与所有中断处理程序不碰浮点 / XMM；`-march=i486` 避免生成 486 上非法的 `cmov`（v0.10 用 QEMU `-cpu 486` 实测发现） |
| `CFLAGS_SIMD` | `-march=pentium4`、`-msse -msse2`、`-mstackrealign` | 数学与推理代码在检测到 SSE2 后才运行 |

链接完成后还会用 `objdump` 扫一遍：核心目标文件里出现任何 `%xmm` / `%mm` / `%st` 指令就报错，出现 `cmov` 也报错，整个内核里出现 `%ymm` 同样报错（Makefile 第 201–205 行）。没有 `objdump` 时这一步会跳过并打印提示。

产物流水线（Makefile 各 target，v0.16）：

```text
boot.asm ──nasm──▶ build/boot.bin（校验正好 512 字节）
*.c / *.asm / *.bin ──clang / nasm──▶ build/*.o（核心与 SIMD 分开；两个 ring 3 用户程序用 incbin 嵌进内核）
*.o ──zig ld.lld -T link.ld──▶ build/kernel.elf（虚拟地址 0xC0100000）
kernel.elf ──elf_to_bin.py──▶ kernel.bin（v0.16 真实代码 71,340 字节，补齐到 KERNEL_SECTORS=256 个扇区 = 128 KB）
boot.bin + kernel.bin ──补零到 524288──▶ build/os-image.bin（131,584 字节 → 512 KB）
```

补零到 512 KB 不是为了好看：这是为了兼容 AHCI/SATA 控制器，详见 [兼容性与故障排查](Compatibility-and-Troubleshooting)。

## 4. Linux 上的依赖

README 给出的 Linux 依赖只有一行：

```bash
sudo apt-get install nasm clang lld qemu-system-x86
```

这正是 CI 里用的安装命令（[`build-test.yml`](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/.github/workflows/build-test.yml) 第 24–25 行）。装好后直接 `make` 即可；`make run` 在没有 `c-dev-apps` 时回退为：

```bash
qemu-system-i386 -drive format=raw,file="build/os-image.bin" -serial stdio
```

> 依赖提示：`elf_to_bin.py` 要靠 `python3` 运行（Makefile 第 215 行），但 README 的安装命令没有列出 `python3`；按仓库记录推断 Ubuntu 默认自带，但仓库未明确写。另外 `test-boot.sh` 在 Linux 上优先用 PATH 里的 `qemu-system-i386`，找不到才用 macOS 的 UTM 启动器（脚本第 50–62 行）。

## 5. 三条工作流

`.github/workflows/` 下有三个文件，职责互不重叠：

| 文件 | 触发条件 | 作用 |
|---|---|---|
| [`build-test.yml`](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/.github/workflows/build-test.yml) | push 到 `main`、PR、手动触发 | 在干净的 Linux 上从零编译当前版本，并用 QEMU 真正启动 5 组配置 |
| [`release.yml`](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/.github/workflows/release.yml) | push `v*` 形式的标签、手动触发 | 按 `release-notes/<标签名>.md` 创建或更新 GitHub Release |
| [`backfill-releases.yml`](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/.github/workflows/backfill-releases.yml) | `main` 上该工作流文件自身被改动、手动触发 | 扫描全部标签，幂等补齐缺失的 Release |

### `build-test.yml`：编译 + 启动测试

设计目的是：**贡献者不需要有作者本机的 c-dev-apps 工具链，也能知道自己的改动有没有把内核弄坏**（文件头注释）。流程是 `actions/checkout@v4` → `apt-get install nasm clang lld qemu-system-x86` → 在 `VERSION_DIR` 里 `make` → 连跑 5 次 `./test-boot.sh`：

| 步骤 | 配置 | 测的点 |
|---|---|---|
| 1 | `./test-boot.sh` | 默认 `-M pc`、32 MB 全套（含桥接、shutdown、用户态阶段） |
| 2 | `MACHINE=q35 ./test-boot.sh` | AHCI 机型、没有老式 IDE 端口 |
| 3 | `MEM=128 ./test-boot.sh` | 128 MB 内存，核对 `mem` 命令 |
| 4 | `MACHINE=q35 MEM=4096 ./test-boot.sh` | 4 GB 内存 + q35，4 GB 以上的内存要被正确跳过 |
| 5 | `CPU=486 ./test-boot.sh` | 没有 SSE2，要能正常启动并关闭浮点 |

最后一步（`if: always()`）把 `VERSION_DIR` 下的 `boot-test.log` 上传为 `boot-test-log` 工件，测试失败也能拿到串口日志。

**发新版时要改的只有一行**：`env.VERSION_DIR`（第 13 行，当前是 `versions/v0.16-usermode`，注释原文是「当前版本；发新版时改这一行」）。

### `release.yml`：由标签创建 Release

触发条件是推送 `v*` 标签，或网页上手动触发；需要 `contents: write` 权限。步骤是：

1. 从 `GITHUB_REF` 里取标签名；手动触发没有标签时直接 `::error::` 失败；
2. 找 `release-notes/<标签名>.md`，找不到就报错并提示「每个版本需要在 `release-notes/` 下放一个 `<标签名>.md`」；
3. 标题取该文件第一行并去掉开头的 `# `；
4. `gh release view` 已存在就 `gh release edit` 更新说明，否则 `gh release create --verify-tag` 新建；
5. 最后把 Release 的 URL 写进 `GITHUB_STEP_SUMMARY`。

**为什么发布走 workflow 而不是本地调 API**，文件头注释说得很直白：创建 Release 要调 GitHub API，而本地只有 SSH 密钥（只能推 git）；用 workflow 的话 GitHub 自己会注入 `GITHUB_TOKEN`，不需要任何人在本地存凭据。

### `backfill-releases.yml`：补齐历史 Release

这条是幂等（idempotent）的补救措施：早于 v0.6 的版本当时还没有自动 Release，所以补一次。它 checkout 时带 `fetch-depth: 0` 和 `fetch-tags: true`，然后 `git tag -l 'v*' | sort -V` 逐个检查：

- 已有 Release → 打印「已有」并跳过；
- 没有 `release-notes/<tag>.md` → `::warning::` 并跳过；
- 其余用 `gh release create --title ... --notes-file ... --verify-tag` 创建。

因为「已经有的跳过」，重复跑不会重复建，也不会覆盖已有说明。触发条件限定为**该工作流文件本身在 `main` 上被改动**或手动触发，避免每次推送都扫一遍标签。

## 6. 发新版的固定动作

把散在各文件里的约定串起来，一个新版本要动这些地方（v0.16 全部已同步）：

1. 在 `versions/` 下建新版本目录，放入该版源码与 `TEST-RESULTS.md`；`serial-output.txt` / `bridge-test.log` 一并归档（`versions/README.md` 的「目录约定」与「版本档案怎么复现」）。
2. 在 `release-notes/` 下放 `<标签名>.md`，第一行写成 `# vX.Y.Z — 一句话说明`；这行会被当作 Release 标题。
3. 改 `.github/workflows/build-test.yml` 的 `VERSION_DIR` 一行（v0.16 是 `versions/v0.16-usermode`）。
4. 改 README：顶部的「当前版本」、编译命令里的 `cd zeroOS/versions/...`、目录结构树里的「← 当前版本」标记，以及「版本记录」一节新增一条。
5. 改 `versions/README.md`：版本总表加一行（把上一版改成「上一版快照」）、「当前版本」与目录约定同步。
6. 推 `vX.Y.Z` 标签，`release.yml` 自动创建 Release；如果历史标签漏了 Release，手动触发 `backfill-releases.yml` 补齐。

## 7. 在本地复现 CI 的五组配置

CI 跑的就是 `test-boot.sh`，本地同样可以复现（先 `make`）：

```bash
cd versions/v0.16-usermode
make
./test-boot.sh                      # pc / 32MB
MACHINE=q35 ./test-boot.sh          # q35 / 32MB
MEM=128 ./test-boot.sh              # pc / 128MB
MACHINE=q35 MEM=4096 ./test-boot.sh # q35 / 4GB
CPU=486 ./test-boot.sh              # 486 / 无 SSE2
```

CI 矩阵是本地矩阵的子集：本地记录里还跑过 2 MB（v0.16 为 147/147）、1 GB（v0.15.1）与 `soak.sh` 模拟用户 10 轮等，CI 没有这些（见 [测试与验证](Testing-and-Verification) 的规模总表）。

## 8. 已知限制与未记录项

| 项目 | 状态 |
|---|---|
| CI 的 QEMU / clang 版本 | workflow 直接 `apt-get install` 最新版，没有固定版本号；仓库只记录了作者本机是 QEMU 10.0.2，CI 上的实际版本**未记录、未实测** |
| `zig objcopy` 为什么卡住 | 仓库只写「曾经卡住」，没记录卡在哪个环节、什么版本 |
| `gh` CLI 的版本依赖 | `release.yml` / `backfill-releases.yml` 都用 `gh`，版本由 `ubuntu-latest` 镜像提供，仓库未记录 |
| Actions 实际运行结果 | 本页写作环境无法运行 GitHub Actions；以上行为全部来自三个 YAML 文件的文本，**未实测** |
| 本地无 `c-dev-apps` 的构建 | Makefile 有回退分支，但仓库的测试记录都是在作者 macOS 环境或 CI 上产生的，纯 Linux 本地构建**未在仓库中单独记录** |

---

**相关页面**：[快速开始](Quick-Start) · [测试与验证](Testing-and-Verification) · [版本历史](Version-History)
