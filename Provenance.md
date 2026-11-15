# 代码来源与署名

> zeroOS 从零写起，但不是凭空出现：引导层和早期内核的上游源码来自 AI 对话，此后每一版的新增和修正都在仓库里逐条记明来源。这一页把这些账目集中列出，并说明怎么自己核对。

## 许可

zeroOS 以 **Apache-2.0** 发布（见仓库根目录 [`LICENSE`](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/LICENSE)）。使用、修改、再分发请遵守该许可证条款；再分发时请保留仓库里的版权与许可声明，具体以 `LICENSE` 全文为准。

如需在论文或文章中引用本项目，请注明版本号并附上对应版本的测试记录链接，例如：

```text
zeroOS v0.16（https://github.com/Holmes-2011/The-Develop-of-zeroOS）
测试记录：https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.16-usermode/TEST-RESULTS.md
```

## 上游源码与本地改动

| 部分 | 来源 |
|---|---|
| **v0.1 ~ v0.5 的上游源码** | 由 **Claude Chat** 编写。原始压缩包完整保存在 [`versions/v0.3-idt/upstream-source.zip`](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.3-idt/upstream-source.zip)（7 个文件）和 [`versions/v0.5-pic/upstream-source.zip`](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.5-pic/upstream-source.zip)（9 个文件），**未做改动** |
| **v0.5.1 的修正** | 本地修正 5 项：17/21/29/30 号异常的错误码分类、引导层补 `cli`、镜像补零兼容 AHCI、macOS 原生构建、测试脚本跨平台 |
| **v0.6 的 PIT 定时器** | 本地新增：`pit.c` / `pit.h`（通道 0，100 Hz）、IRQ0 计数；`elf_to_bin.py` 替代会卡住的 `zig objcopy` |
| **v0.6.1 的底层修正** | 本地修正：内存上限检查、`.bss` 清零、中断入口 `cld`、伪中断处理、可移植构建 + GitHub Actions |
| **v0.7 的键盘驱动** | 本地新增：`keyboard.c` / `keyboard.h`（IRQ1、扫描码第 1 套、Shift / Caps Lock）、行输入回显、`sendkey` 自动按键测试 |
| **v0.8 的屏幕和命令行** | 本地新增：`vga.c`（80×25、滚屏、光标）、`console.c`（屏幕 + 串口）、`shell.c`、显存快照测试 |
| **v0.9 的内存管理** | 本地新增：引导扇区改 LBA 读盘 + E820 + 内核搬到 1MB；`pmm.c`、`paging.c`、`heap.c`、`memtest` |
| **v0.10 的浮点** | 本地新增：`cpu.c`（CPUID、开启 FPU/SSE2）、`kmath.c`、`kstring.c`、`mathtest` / `bench`；核心代码与浮点代码分开编译 |
| **v0.10.1 的修正** | 本地修正：`time.c` 改用 TSC 计时；堆释放时归还末尾多余的页 |
| **v0.11 的硬盘驱动** | 本地新增：`blockdev.c`（块设备接口）、`ata.c`（ATA PIO、LBA48）、`disks` / `diskread` / `diskcheck` / `diskbench`、`gen_testdisk.py` |
| **v0.13 的工具层** | 本地新增：`tools.c`（登记、4 级权限、审计）、`confirm.c`（内核绘制的确认框）、`builtin_tools.c`（v0.13 首发 11 个工具，v0.16 仍为 13 个）、`toolcmd.c` |
| **v0.12 的感知层** | 本地新增：`telemetry.c`（计数器、100 毫秒采样、事件日志）、`demand.c`（按需分页区）、`telcmd.c` |
| **v0.14 的桥接协议** | 本地新增：`serial.c` 接收、`kjson.c`、`bridge.c`（hello / call / result / event / verdict）、`get_intuition`、`bridge_test.py` |
| **v0.15 的高半内核** | 本地新增：`link.ld` 链接到 `0xC0100000`、`entry.asm` 临时页表 + 跳到高地址、`P2V` / 768MB 直接映射窗口；堆挪到 `0xF0000000`、按需分页区挪到 `0xF8000000` |
| **v0.15.1 的关机** | 本地新增：`shutdown` 写 ACPI PM1a_CNT；`io.h` 新增 `outw` |
| **v0.16 的用户态** | 本地新增：`gdt.c` / `gdt.h`（ring 3 段 + TSS）、`usermode.c` / `usermode.h`（用户页、`int 0x80`、故障恢复、`run` 的实现）、`usermode_asm.asm`（`user_enter` / `user_resume` / `gdt_flush`）、`userprog.asm` / `userfault.asm`（两个内嵌的 ring 3 程序）、`userbin.asm`（用 `incbin` 把程序嵌进内核）；`run` / `run fault` 命令加在 `shell.c` |
| **版本档案 / 测试脚本 / 测试记录** | 本地整理 |

**为什么把上游压缩包原样留着**：这样"哪些代码是上游写的、哪些是本地改的"随时可以核对，而不是只靠一句说明。版本档案里的每一版快照、上游原包、测试结果和串口日志都放在同一个目录下。

## v0.16 新增文件逐个对账

v0.16 是第一次把"程序"和"内核"分开，新增的文件都围绕 ring 3 和系统调用；逐个说明它们从哪来、做什么：

| 文件 | 是什么 | 说明 |
|---|---|---|
| `gdt.c` / `gdt.h` | GDT 从 `entry.asm` 里的两条描述符扩到 6 项：ring 0 代码 / 数据、ring 3 代码 / 数据、TSS；外加 32 位 TSS 结构和 `tss_set_esp0()` | 新增；`gdt_flush()` 的裸汇编放在 `usermode_asm.asm` |
| `usermode.c` / `usermode.h` | 用户页映射与回收、`int 0x80` 分发、用户指针校验 `user_ok()`、ring 3 故障恢复、`usermode_run()` | 新增；6 个系统调用的实现都在这里 |
| `usermode_asm.asm` | `user_enter()`（搭 `iret` 帧切到 ring 3）、`user_resume()`（恢复内核现场）、`gdt_flush()`（`lgdt` + 重装段寄存器） | 新增；内联汇编只做 CPU 状态切换 |
| `userprog.asm` | 演示程序：`write("hello from ring 3")`、`uptime`、故意用内核地址调 `write`（被拒绝）、`tool get_uptime`、`exit(0)` | 新增；`nasm -f bin` 编成裸二进制 |
| `userfault.asm` | 故意读 `0xC0000000`，触发 ring 3 缺页 | 新增；用来验证"只杀程序、回 shell" |
| `userbin.asm` | 用 `incbin` 把 `build/userprog.bin` / `build/userfault.bin` 嵌进内核只读区 | 新增 |
| `Makefile` 的 3b 段 | 先编用户程序，再编 `userbin.o`，最后和内核链接 | 新增构建步骤，见 `versions/v0.16-usermode/Makefile` |

同时改到的既有文件（不是新增，但属于 v0.16 的来源账）：`idt.c` 注册 0x80 号门（DPL=3）、`isr.asm` 增加 `isr_syscall` 入口、`kernel.c` 的 `isr_handler()` 先分系统调用再判断 ring 3 异常、`paging.c` / `paging.h` 增加 `PAGE_USER` 和 `paging_user_mapped()`、`shell.c` 增加 `run` 命令。改动清单与测试证据见 [`versions/v0.16-usermode/TEST-RESULTS.md`](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.16-usermode/TEST-RESULTS.md)。

## 本地改动怎么核对

这一页的说法都应该能自己验，不用只信文字：

| 想核对什么 | 怎么做 |
|---|---|
| 哪几行是上游写的 | 解压 `versions/v0.3-idt/upstream-source.zip` 或 `versions/v0.5-pic/upstream-source.zip`，和同版本目录里的文件逐个对比 |
| 某一版改了什么、测了什么 | 读该版本目录的 `TEST-RESULTS.md`「改动」表和 [`release-notes/<tag>.md`](https://github.com/Holmes-2011/The-Develop-of-zeroOS/tree/main/release-notes) |
| 某个文件是哪一版引入的 | 从版本总表（[`versions/README.md`](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/README.md)）按时间顺序对照相邻两个版本目录 |
| 工具层在 v0.16 有没有被改 | 把 v0.15.1 和 v0.16 的 `tools.c` / `tools.h` / `confirm.c` / `builtin_tools.c` / `toolcmd.c` 逐字节对比：五个文件完全相同，新增的只是 `usermode.c` 里的一个调用点 |
| v0.16 的用户态是不是真的 | 读 `TEST-RESULTS.md` 的 7 项用户态断言，或按 `test-boot.sh` 第四阶段复跑（见 [贡献指南](Contributing)） |

## 版本目录里的证据文件

每个版本目录不只是源码，还有"这一版当时是怎么测的"的证据。约定见 [`versions/README.md`](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/README.md) 的「版本档案怎么复现」：

| 文件 | 怎么来的 |
|---|---|
| `TEST-RESULTS.md` | 该版本的测试记录：改了什么、测了什么、结果、查出的缺陷、证据文件 |
| `serial-output.txt` | 用**该版本自己的源码**重新构建并启动后抓取的串口输出 |
| `boot-test.log` / `bridge-test.log` | `./test-boot.sh` 跑完留下的串口日志与协议日志 |
| `upstream-source.zip` | 上游原始压缩包，原样保留（`v0.3-idt` 7 个文件、`v0.5-pic` 9 个文件） |

复现方式随版本而变：**早期版本**（内核不超过 40 扇区、只有 `kernel` / `idt` / `pic` 等少数模块）可以用 `versions/build-and-test.sh <版本目录名>` 重建并抓串口日志；**v0.13 之后**模块数到 30+、内核预留 128 KB，该脚本跑不了，请用版本目录里的 `./test-boot.sh`。v0.16 的复现命令：

```bash
cd versions/v0.16-usermode
make
./test-boot.sh
```

## 两个需要特别说明的版本

| 版本目录 | 说明 |
|---|---|
| [`versions/v0.0.1-bootloader/`](https://github.com/Holmes-2011/The-Develop-of-zeroOS/tree/main/versions/v0.0.1-bootloader) | **GitHub 仓库推送前的原始状态**。它验证了一件事：`sti` 之后进保护模式前缺 `cli` 这个缺陷**不是推测出来的，是能实测复现的**——2×2 对照实验见该目录的 `TEST-RESULTS.md` |
| [`versions/v0.4-nosource/`](https://github.com/Holmes-2011/The-Develop-of-zeroOS/tree/main/versions/v0.4-nosource) | v0.4 **没有收到源码**，如实标注，只有说明没有文件 |

另外，`versions/v0.1-hello/` 这份"打印 Hello"的草稿在上游 README 里没有标注版本号；它与上游描述的 v0.1（清屏 + 停机、无任何输出）内容不同，按时间顺序放在版本线最前面，这一点在 [`versions/README.md`](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/README.md) 里有明确说明。

## 开发环境声明

- 项目在 **macOS（Apple Silicon）** 上开发和测试，**没有使用任何 Kali / Linux 虚拟机**。
- 上游 README 曾建议"去 Kali 里编译"，实测没有必要：每一步在 macOS 上都有对应替代，见 [工具链与持续集成](Toolchain-and-CI)。
- 运行与测试使用 QEMU（封装自 UTM 内置框架），测试记录里的机型、内存、CPU 型号等参数都随测试结果一起存档。

版本档案里写明的测试环境（`versions/README.md`「测试环境（所有版本共用）」）：

| 项目 | 值 |
|---|---|
| 宿主机 | macOS 26.6.2，Apple Silicon（arm64） |
| 模拟器 | QEMU 10.0.2（封装自 UTM.app 内置的框架） |
| 机型 | 默认 `-M pc`（i440FX + PIIX，1996），兼容 `-M q35`（Q35 + ICH9，2009，AHCI） |
| 内存 | 32 MB（版本总表里另有 2MB / 4MB / 1GB / 4GB 等配置） |
| 编译 | clang 21.0.0（`--target=i386-unknown-none`）+ NASM 3.02 + Zig 0.16.0 的 LLD |

## 诚实标注的约定

这个项目在文档里刻意区分三种结论，引用时请一并保留：

| 标注 | 含义 | 例子 |
|---|---|---|
| **已实测** | 有可复现的测试记录/日志支撑 | v0.16 `-M pc` 151/151、`-M q35` 146/146、486 146/146、2MB 147/147；`run` / `run fault` 的输出见 TEST-RESULTS |
| **依规范** | 按 CPU/ACPI 规范实现，但环境无法触发验证 | 17 号 #AC 对齐检查在 QEMU 未实现，4 种 CPU 型号都触发不出 |
| **未实测** | 代码已实现，但没有对应环境验证 | v0.16 的 ring 3 / TSS / 段权限行为只在 QEMU 上验证，**真机未测**；ACPI 关机只在 QEMU 上验证过，真机未测；串口 0x3F8 的电气时序需真机 + 示波器 |

"未实测"不是免责声明，而是待办清单：v0.16 的 TEST-RESULTS 在「已知限制」里就明确写了"真机没验证"。

## 第三方依赖

- 内核本身**不依赖任何运行时或 libc**：`memset` / `memcpy` 等基础函数在 `kstring.c` 里自己实现，数学函数在 `kmath.c` 里自己实现。
- 构建期依赖 NASM / clang / LLD（来自 Zig 工具链）/ Python（`elf_to_bin.py`、`gen_testdisk.py`、`gen_mathref.py`）；测试期依赖 QEMU。这些都是外部工具，不进入产物，各自按自己的许可证发布。
- 上游源码由 Claude Chat 生成、由本项目接收并原样留档；这不改变 Apache-2.0 的约束——使用时仍以仓库 `LICENSE` 为准。

---

**相关页面**：[版本历史](Version-History) · [贡献指南](Contributing) · [测试与验证](Testing-and-Verification) · [用户态与系统调用](User-Mode-and-Syscalls)
