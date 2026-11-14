# 贡献指南

> 想给 zeroOS 提 PR 或报缺陷，先看这一页：仓库的目录约定、新增一个版本的流程、CI 会替你验什么、以及这个项目对"可验证"的硬要求。

## 仓库约定

| 约定 | 说明 |
|---|---|
| 根目录只有 `README.md` 和 `LICENSE` | 所有源码都在 `versions/` 下，根目录不堆代码 |
| 一版一个目录 | 每个版本（含小版本、修正版）在 `versions/` 下有独立目录，目录里是**当时那一版的完整快照** |
| 每版必须有 `TEST-RESULTS.md` | 记录：这一版是什么、测了什么、结果如何、查出了什么缺陷、证据文件在哪 |
| 每版必须有原始日志 | `serial-output.txt` 是用**该版本自己的源码**重新构建并启动后抓取的串口输出。早期版本可用 `versions/build-and-test.sh <版本目录名>` 复现；该脚本只编 `kernel` / `idt` / `pic` 三个 C 模块、内核上限 40 扇区，**无法复现 v0.15.x**（30+ 模块、128 KB 内核），当前版本请用 `versions/v0.15.1/test-boot.sh`，仓库未记录现有 `serial-output.txt` 的确切生成命令 |
| 当前版本单独一份 | 版本目录是冻结快照；正在开发的那一版同样放在 `versions/` 下，发布后不再改动 |
| 文档四处同步 | 加一个版本要同时更新：根 `README.md` 的版本记录、`versions/README.md` 的版本总表、`release-notes/<tag>.md`、该版本目录的 `TEST-RESULTS.md` |

## 新增一个版本要做什么

| # | 步骤 | 产出 |
|---|---|---|
| 1 | 在 `versions/` 下建目录（如 `v0.16-usermode/`），从上一版复制源码作为起点 | 完整源码快照 |
| 2 | 实现改动，确保 `make` 能构建出 `build/os-image.bin` | 可启动镜像 |
| 3 | 跑 `./test-boot.sh`（默认 `-M pc`），必要时加 `MACHINE=q35` / `MEM=128` / `CPU=486` | 测试日志 |
| 4 | 用 `versions/build-and-test.sh <目录名>` 重新构建一次，抓原始串口输出（该脚本只适用于早期版本；当前版本用 `test-boot.sh`） | `serial-output.txt` |
| 5 | 写 `TEST-RESULTS.md`：改了什么、测了什么、结果、查出的缺陷、证据文件 | 测试记录 |
| 6 | 写 `release-notes/<tag>.md`（第一行是标题，`# ` 开头） | Release 说明 |
| 7 | 更新 `README.md` 版本记录与 `versions/README.md` 版本总表 | 文档 |
| 8 | 打标签 `vX.Y.Z` 并推送；`release.yml` 会自动建 Release | 发行 |

> 第 8 步之后不需要在本地调用 GitHub API：创建 Release 由 workflow 用仓库自带的 `GITHUB_TOKEN` 完成，本地只需要 SSH 密钥能推 git 即可。

## 提交前自查

| 检查项 | 命令 / 做法 |
|---|---|
| 能编译 | 进版本目录 `make` |
| 默认机型能启动 | `./test-boot.sh`（`-M pc`） |
| AHCI 机型能启动 | `MACHINE=q35 ./test-boot.sh` |
| 内存命令正确 | `MEM=128 ./test-boot.sh` |
| 4GB 以上内存被跳过 | `MACHINE=q35 MEM=4096 ./test-boot.sh` |
| 无 SSE2 的 CPU 能启动 | `CPU=486 ./test-boot.sh` |
| 自检项 | 进系统跑 `memtest`（v0.15.1 是 26 项） |
| 长时间稳定性 | `./soak.sh` 模拟用户多轮操作 |
| 改动涉及工具层 | 跑 `bridge_test.py`（协议 35 步）与确认框用例 |

CI 会替你重复其中大部分（见下），但**本地先跑一遍**能省一轮等待。

## CI 会验什么

`.github/workflows/build-test.yml` 在每次推送 `main` 和每个 PR 上，从零搭建 Linux 环境，跑：

1. 安装 `nasm clang lld qemu-system-x86`
2. `make`（当前版本目录由 `VERSION_DIR` 一行指定，发新版要改这一行）
3. `./test-boot.sh`（`-M pc`、32 MB）
4. `MACHINE=q35 ./test-boot.sh`
5. `MEM=128 ./test-boot.sh`
6. `MACHINE=q35 MEM=4096 ./test-boot.sh`
7. `CPU=486 ./test-boot.sh`
8. 上传 `boot-test.log` 作为 artifact

另外两个 workflow 只管发行：`release.yml` 由 `v*` 标签触发并读取 `release-notes/<tag>.md`；`backfill-releases.yml` 幂等地补齐历史标签缺失的 Release。详见 [工具链与持续集成](Toolchain-and-CI)。

## 报缺陷：请带上对照实验

这个项目对"失败结论"的要求和成功结论一样高：

- 说"某个配置启动失败"，**请附上同一个脚本对已知正常样本的结果**。项目里的做法是：把已知会失败的样本（补零前的 21 KB 镜像 + `q35`）喂给同一个测量脚本，确认它会报 0/10，才有资格相信它对正常样本报 100% 是真的。
- 说"某个参数有影响"，**请附种子/重复次数和噪声范围**。早期缺陷（如 17/21/29/30 号异常错误码分类）就是靠逐个向量核对才定位的。
- 环境无法验证的结论，**请明确标注「依规范」或「未实测」**，不要包装成实测结果。

## 代码风格与边界

| 约定 | 说明 |
|---|---|
| 内核不依赖 libc | `kstring.c` 提供 `memset` / `memcpy` 等；不引入任何运行时 |
| 汇编保持极小 | 汇编合计不到 300 行，只做"把 CPU 从 16 位带到 32 位 + 接管中断"；其余用 C |
| 端口访问统一走 `io.h` | `inb` / `outb`（v0.15.1 新增 `outw`），不要在业务代码里散写内联汇编 |
| 浮点代码与核心代码分开编译 | 核心代码按 486 生成指令，浮点 / SSE2 代码单独编译，保证无 SSE2 的 CPU 也能启动 |
| 不追求开机观感 | 没有开机动画、logo；启动日志只走串口，屏幕只给提示符 |
| 新子系统要有自检命令 | 参考 `memtest` / `mathtest` / `diagnostic` 的做法，把验证做成可以在系统里跑的命令 |

## 讨论与 PR

- 功能想法、架构问题先开 [Issue](https://github.com/Holmes-2011/The-Develop-of-zeroOS/issues) 说明动机与约束，尤其涉及 Agent 路线的部分（见 [Agent 设计与路线图](Agent-Roadmap)）。
- PR 请说明：改了什么、为什么、怎么测的、哪些结论是实测哪些是推断。
- 涉及内核地址空间（v0.15 之后）、工具权限、确认框的改动请格外谨慎，这些是安全边界，见 [工具层与权限](Tools-and-Permissions)。

## 许可

贡献的代码默认以 **Apache-2.0** 许可提交（与仓库一致）。提交前请确认你拥有所提交内容的权利，且没有把第三方专有代码带进来；上游源码的来源与归属见 [代码来源与署名](Provenance)。

---

**相关页面**：[代码来源与署名](Provenance) · [测试与验证](Testing-and-Verification) · [版本历史](Version-History) · [工具链与持续集成](Toolchain-and-CI)
