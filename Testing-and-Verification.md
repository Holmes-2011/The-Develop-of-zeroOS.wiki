# 测试与验证

> 测试环境、三条判据、对照实验文化、各版本测试规模与 v0.16 结果矩阵，以及怎样在本机复现一次。

zeroOS 的测试原则写得很直白：**不是靠审查相信代码是对的，是靠反复跑验证它是对的**（`test-boot.sh` 文件头）。这个项目把「可复现」看得很重：每个版本目录里都留一份 `TEST-RESULTS.md` 和原始串口日志，测试脚本自己也会先做对照实验。本页汇总测试环境、判据、规模与结果，并说明哪些结论还没有测试证据。

## 1. 测试环境

所有版本共用一套环境（[`versions/README.md`](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/README.md) 的「测试环境」表）：

| 项目 | 值 |
|---|---|
| 宿主机 | macOS 26.6.2，Apple Silicon（arm64） |
| 模拟器 | QEMU 10.0.2（封装自 UTM.app 内置的框架） |
| 默认机型 | `-M pc`（i440FX + PIIX，1996） |
| 兼容机型 | `-M q35`（Q35 + ICH9，2009，AHCI） |
| 内存 | 32 MB |
| 编译 | clang 21.0.0（`--target=i386-unknown-none`）+ NASM 3.02 + Zig 0.16.0 的 LLD |

持续集成（continuous integration, CI）在 `ubuntu-latest` 上用 `apt-get install nasm clang lld qemu-system-x86` 装工具链（`build-test.yml`），版本随镜像变化，仓库没有固定——所以**本地与 CI 的 QEMU / clang 版本可能不同**，这一点仓库未记录、也未实测。

## 2. 三条判据

| 判据 | 说明 |
|---|---|
| **启动成功** | 串口依次打出该版本的全部预期行，且**只启动一次**（没有重启循环） |
| **停止状态** | CPU 停在 `HLT=1`，`EIP` 落在内核的 hlt 循环里（不是 BIOS） |
| **失败识别** | 成功的启动约 0.13 秒命中；失败的会跑满超时。两者耗时差 40 倍，不会混淆 |

第二条尤其关键：只看串口有输出不够，三重故障（triple fault）重启循环也会打印启动日志，所以要读 CPU 状态，确认 `EIP` 停在内核而不是 BIOS。

## 3. 对照实验文化

`versions/README.md` 有一条硬规矩：

> 所有「失败」结论都经过对照实验验证——用**已知会失败**的样本（补零前的 21KB 镜像 + `q35`）喂给同一个测量脚本，确认它报 0/10，才能相信它对正常样本报 100% 是真的。

这不是形式主义，而是这个项目最早踩过的坑。v0.0.1 的引导层缺陷（进保护模式前缺 `cli`）就是靠 **2×2 对照实验**确定因果的：内核完全相同，只换「引导层」和「入口垫片」两处 `cli`，启动 1.5 秒后每 100 ms 读一次 `EIP`，共 25 次。

| 组合 | 引导层 | 入口垫片 | 采样到的 EIP 种类 | 落在内核区的比例 | 判定 |
|---|---|---|---|---|---|
| A | 原版（无 `cli`） | 原版（无 `cli`） | 10 种 | 33% | 在重启 |
| B | 原版（无 `cli`） | 已修（有 `cli`） | 1 种 | 100% | 稳定 |
| C | 已修（有 `cli`） | 原版（无 `cli`） | 1 种 | 100% | 稳定 |
| D | 已修（有 `cli`） | 已修（有 `cli`） | 1 种 | 100% | 稳定 |

结论有两条：原始状态确实会崩（A）；两处 `cli` 任选其一就够（B、C），工程里保留两处是**刻意的双保险**。记录里还留了一个方法论教训：第一次对照只换了引导层、没换入口垫片，测的其实是已经修好的组合，两组都 10/10 通过，看起来像「缺陷复现不出来」——**只隔离一个变量不够，要隔离到能区分出差异为止**。

## 4. 各版本测试规模总表

来自 [`versions/README.md`](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/README.md) 的版本总表（删去「源码齐全」列，保留测试规模）：

| 目录 | 关键新增 | 启动测试规模 |
|---|---|---|
| `v0.0.1-bootloader/` | 项目起点：只有引导层 | 2×2 对照实验（原版三重故障重启） |
| `v0.1-hello/` | 文本模式打印 Hello | 10/10（修两个缺陷之后） |
| `v0.2-serial/` | COM1 串口调试输出 | 通过 |
| `v0.3-idt/` | IDT 异常处理 | 50/50（修后；含 8 种机型扫描） |
| `v0.4-nosource/` | 补齐校验 + 去掉多余 `sti` | 未测（未收到源码） |
| `v0.5-pic/` | PIC 重映射 + IRQ 入口 | 通过（查出 4 处错误码分类错误） |
| `v0.5.1/` | 本地修正版 | 32/32 向量 + 回归全过 + 60 秒浸泡 |
| `v0.6-pit/` | PIT 定时器 100 Hz | pc 10/10、q35 10/10，10.5 秒 10 次 tick |
| `v0.6.1/` | 内存上限、`.bss` 清零、伪中断等 | pc 10/10、q35 10/10 + 2 组对照实验 |
| `v0.7-keyboard/` | PS/2 键盘 + 行输入回显 | pc/q35 各 10/10（sendkey）+ 压力测试 + 2 组对照 |
| `v0.8-shell/` | 屏幕输出 + 内核命令行 | pc/q35 各 10/10（22 项含显存核对）+ 16/64/128 MB + 2 组对照 |
| `v0.9-memory/` | 1MB 内核 + 物理页 + 分页 + 堆 | pc/q35 各 10/10（31 项）+ 4MB~4GB 共 7 种配置 + 6 组对照 |
| `v0.10-float/` | FPU / SSE2 + 数学函数 | pc/q35 各 10/10（43 项）+ 486 / Pentium / Pentium III + 3 组对照 |
| `v0.10.1/` | 时钟改用 TSC + 堆归还内存 | pc/q35 各 10/10（45 项）+ 3 种 CPU + 时钟新旧对比 |
| `v0.11-disk/` | 块设备接口 + ATA PIO 驱动 | pc 10/10（57 项）、q35 10/10（52 项）+ 64MB 全盘校验 + 143GB 处 LBA48 + 3 组对照 |
| `v0.12-telemetry/` | 感知层 + 按需分页 | pc 10/10（73 项）、q35 10/10（68 项）+ 486 / Pentium III / 4MB / 128MB / 4GB + 3 组对照 |
| `v0.13-tools/` | 工具层：权限 + 确认框 + 审计 | pc 10/10（100 项）、q35 10/10（95 项）+ 486 / Pentium III / 4MB / 4GB + 4 组对照 |
| `v0.13.1/` | 工具层复审修正 4 处 | pc/q35 各 10/10 + 模拟用户 10 轮（80 次确认框） |
| `v0.13.2/` | 全量复审 + 8 组压力测试 | pc 10/10（104 项）、q35 10/10 + 2MB~4GB + 8 组对照 + 模拟用户 10 轮 |
| `v0.14-bridge/` | 串口桥接协议内核侧 | 协议 35/35；pc 140 / q35 135 项；486 / 2MB / 4GB；5 组对照 |
| `v0.15-highhalf/` | 高半内核：0~3GB 留给用户态 | pc 140 / q35 135 项；486 / 2MB / 1GB / q35 4GB；模拟用户 10 轮；`memtest` 26/26 |
| `v0.15.1/` | 新增 `shutdown`：ACPI 关机 | pc / q35 全绿（含 shutdown 阶段）；ACPI 真实断电（上一版快照） |
| `v0.16-usermode/` | 用户态：ring 3 + `int 0x80` 系统调用 | pc 151 / q35 146 / 486 146 / 2MB 147；用户态 7 项断言；模拟用户 10 轮（**当前版本**） |

（`experiments/` 不属于版本线，是图形模式画圆环的独立实验。）

## 5. v0.16 的结果矩阵

v0.16 的测试方法是：`make` 后跑 `./test-boot.sh`（键盘 / 命令行阶段 → 桥接协议 35 步 → 关机阶段 → 用户态阶段，共四个阶段；后三个阶段各单独起一台 QEMU）。矩阵**一次只跑一台 QEMU**，避免 100 毫秒采样和键盘时序被 CPU 争用干扰（v0.15 记录过这个坑）。

| 测试项 | 结果 |
|---|---|
| `-M pc` 32MB 全套 | **151/151**（143 项 + 7 项用户态 + 1 项 help） |
| `-M q35` 32MB 全套 | **146/146** |
| 486（无 SSE2） | **146/146**，`memtest` 26/26 |
| 2MB 内存 | **147/147** |
| 模拟用户 10 轮（`soak.sh`） | 0 异常、0 失败；`memtest` 10/10；空闲页回到初值 |

v0.16 的 `TEST-RESULTS.md` 没有单列 1GB 与 q35 + 4GB 两组结果（v0.15.1 曾测过 1GB / q35 4GB）；CI 矩阵仍会跑 q35 + 4GB 配置，但这一版没有把该组结果写进档案，引用时按「未记录」处理。

### 用户态阶段的 7 项断言

第四个阶段单独起一台 QEMU，敲 `run`、`run fault`、`memtest`，用串口日志逐条断言：

| # | 断言 | 判据 |
|---|---|---|
| 1 | 程序打印 hello | `hello from ring 3` |
| 2 | `uptime` 系统调用返回毫秒数 | `uptime: N ms` |
| 3 | 内核地址被拒绝 | `guard: kernel address rejected` |
| 4 | `tool` 系统调用返回 0 | `tool get_uptime -> 0:` |
| 5 | 程序正常退出 | `[user] exit code 0` |
| 6 | 缺页程序被杀、回到 shell | `about to touch kernel memory` 且 `program killed: Page Fault` |
| 7 | 用户页全部回收 | 跑完 `memtest: 26/26 passed` |

### 关机阶段怎么判（v0.15.1 起）

```
---- 关机（shutdown，-M pc）----
[通过] help 列出了 shutdown
[通过] shutdown：串口打出 powering off
[通过] shutdown：QEMU 在 quit 之前自己退出（ACPI 断电生效）
```

判定标准是 **QEMU 进程在脚本发 `quit` 之前自己退出**，不是日志里有没有某一行——退化成停机时也会打印同样的前两行。断电是异步的，`powering off...` 的输出可能被截断，所以不能只看日志。

## 6. 累计发现并修复的缺陷

[`versions/README.md`](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/README.md) 记录了三处，都是实测发现的：

| # | 缺陷 | 发现方式 | 出现在 | 影响 |
|---|---|---|---|---|
| 1 | `sti` 之后进保护模式前没有 `cli`，时钟中断导致三重故障重启 | 2×2 对照实验实测复现 | v0.0.1 起的引导层 | 会崩：原版实测 `EIP` 在 10 个地址间乱跳，只有 33% 时间在内核里 |
| 2 | 镜像只有 21KB，AHCI 控制器拒绝启动 | 换机型扫描（q35 必失败） | 构建脚本 | q35 / 现代硬件上完全启动不了 |
| 3 | 17/21/29/30 号异常被当成「无错误码」 | 对照 x86_64 crate 的 IDT 定义 | v0.3 起的 `isr.asm` | 当前无害（异常处理不返回），将来加异常恢复会弹错返回地址 |

## 7. 哪些东西没有测试证据

项目自己做了「诚实标注」，引用时不要当成已验证功能：

| 项目 | 状态 |
|---|---|
| 17 号 `#AC` 的对齐检查 | QEMU 未实现该功能，4 种 CPU 型号都触发不出，无法实测；修正是依规范做的 |
| 串口 `0x3F8` 的电气时序 | 功能正常，但波特率误差、FIFO 溢出只有真机 + 示波器能验 |
| 真机 ACPI 关机 | 结论来自 QEMU 的 `pc` / `q35`；真机 FADT 里 S5 的 `SLP_TYP` 可能不是 5 |
| 真机 AHCI 启动 | 结论来自 QEMU `q35`，没有在真实 AHCI 硬件上跑过 |
| 真机用户态 / ring 3 | v0.16 的结论来自 QEMU（`pc` / `q35` / 486 / 2MB）；真机 TSS 与段权限行为未实测 |

## 8. 怎么复现

### 8.1 版本档案构建脚本

```bash
./versions/build-and-test.sh v0.3-idt
./versions/build-and-test.sh v0.5-pic
```

脚本的用途写在文件头：版本档案里的「测试结果」不该只是文字描述，应该有可复现的原始输出；它用版本目录里的源码 + 共享的 `boot.asm` / `entry.asm` / `link.ld` 重新构建，启动 QEMU，把串口输出存成该目录下的 `serial-output.txt`。设计上有两条讲究：源码可以在版本目录里，也可以在它的 `upstream/` 子目录里；**只编译该版本实际拥有的文件**，避免 v0.2 悄悄混进当前版本的 `isr.asm` / `idt.c` 编出「四不像」的镜像。

适用范围已在文档里注明：脚本第 88 行只编 `kernel.c` / `idt.c` / `pic.c` 三个模块，第 105 行的内核上限也只留 40 个扇区（20 KB），所以**只适用于早期小版本**；README 与 [`versions/README.md`](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/README.md) 的「版本档案怎么复现」都写明 v0.13 之后模块数到 30+、内核预留 128 KB，该脚本跑不了，要改用版本目录里的 `./test-boot.sh`。本页没有实际运行该脚本，属未实测。

### 8.2 `serial-output.txt` 的由来

按 README 的说法，`serial-output.txt` 是用该版本**自己的源码**重新构建并启动后抓取的原始串口输出；v0.16 的 [`TEST-RESULTS.md`](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.16-usermode/TEST-RESULTS.md) 进一步说明：`serial-output.txt` 是键盘阶段，`bridge-test.log` 是协议阶段。

> 口径说明：[`versions/v0.16-usermode/serial-output.txt`](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.16-usermode/serial-output.txt) 第一行就是启动日志，没有 `build-and-test.sh` 会写入的 5 行生成头（脚本第 122–130 行）；而且它写着 `ATA disks found: 2`，说明当时挂了测试盘——这是 `test-boot.sh` 的启动方式，不是 `build-and-test.sh`（只挂启动盘）。仓库没有记录这份日志实际用哪条命令生成，**未实测**。

### 8.3 `soak.sh`：模拟用户 10 轮

```bash
cd versions/v0.16-usermode
make
./soak.sh          # 默认 pc；也可 ./soak.sh q35
```

脚本定位是「过筛子」：不是功能测试，而是找崩溃 / 泄漏 / 账目不平。每轮约 18 秒、共约 3 分钟，每轮跑：查询类工具、自检、确认框（乱按、按 n、按 y）、开发者模式开关、故障注入、`memtest`、`get_memory`。结束后打印统计：异常数、FAIL 数、`memtest` 通过次数、一致性检查、确认框次数、审计条数、空闲页（应回到初值）。v0.16 的结果是 10 轮 **0 异常 0 失败**；`soak.sh` 结束时会打印 `memtest` 通过次数与空闲页，按「应回到初值」的判据查看输出。

### 8.4 复现 v0.16 全套

```bash
cd versions/v0.16-usermode
make
./test-boot.sh
MACHINE=q35 ./test-boot.sh
MEM=128 ./test-boot.sh
MACHINE=q35 MEM=4096 ./test-boot.sh
CPU=486 ./test-boot.sh
MEM=2 ./test-boot.sh          # 结果矩阵里的 2MB 配置
./soak.sh pc
```

`MACHINE` / `MEM` / `CPU` 都是 `test-boot.sh` 支持的环境变量；`MEM=2` 对应结果矩阵里的 2MB 一行，脚本本身没有单独的预设。桥接、关机、用户态三个阶段默认开启；`BRIDGE=no` / `SHUTDOWN=no` / `USERMODE=no` 可以分别跳过。

## 9. CI 矩阵与本地矩阵的关系

CI（[`build-test.yml`](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/.github/workflows/build-test.yml)）的 `VERSION_DIR` 是 `versions/v0.16-usermode`，跑的是 `test-boot.sh` 的 5 组配置：`pc`、`q35`、`MEM=128`、`MACHINE=q35 MEM=4096`、`CPU=486`。它是本地矩阵的**子集**：

| 项目 | CI | 本地测试记录 |
|---|---|---|
| pc / q35 32MB | 有 | 有 |
| 128MB | 有 | 有（v0.8 起） |
| q35 + 4GB | 有 | v0.16 未写进 `TEST-RESULTS.md`（v0.15.1 测过） |
| 486（无 SSE2） | 有 | 有 |
| 2MB | 无 | 有（v0.16 为 147/147） |
| `soak.sh` 模拟用户 10 轮 | 无 | 有 |
| 用户态阶段（`run` / `run fault`） | 有（`test-boot.sh` 第四阶段默认开） | 有 |
| 重复启动 N 次 | 无 | 有（如 pc 10 次、q35 6 次） |

CI 的作用是「每次推送都在干净环境里从零编译并真正启动一次」，让贡献者不需要作者本机工具链也能知道改动有没有弄坏内核；深度矩阵仍以本地记录为准。CI 上传的工件是 `boot-test.log`（`if: always()`），失败时也能拿到串口日志。

## 10. 仍然存在的不一致与未实测项

1. `serial-output.txt` 缺少 `build-and-test.sh` 会写入的生成头，且挂了测试盘，实际生成命令仓库未记录（见 8.2）；
2. [`versions/README.md`](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/README.md) 开头「当前版本在工程根目录」与后文不一致的问题已在 2026-11-15 修正（现在写「当前版本是 `v0.16-usermode/`」），不再列为遗留项；
3. CI 上的 QEMU / clang 版本未固定、未记录，本地与 CI 的环境差异没有测试数据；
4. v0.16 的 `TEST-RESULTS.md` 没有单列 1GB / q35 + 4GB 的结果，CI 仍会跑 q35 + 4GB 配置（见第 5 节）。

以上都不影响已有测试结果的可信度，但会影响「照着文档复现」的体验。

---

**相关页面**：[用户态与系统调用](User-Mode-and-Syscalls) · [快速开始](Quick-Start) · [工具链与持续集成](Toolchain-and-CI)
