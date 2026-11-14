# 代码来源与署名

> zeroOS 从零写起，但不是凭空出现：引导层和早期内核的上游源码来自 AI 对话，此后每一版的新增和修正都在仓库里逐条记明来源。这一页把这些账目集中列出。

## 许可

zeroOS 以 **Apache-2.0** 发布（见仓库根目录 [`LICENSE`](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/LICENSE)）。使用、修改、再分发请遵守该许可证条款；如需在论文或文章中引用本项目，请注明版本号并附上对应版本的测试记录链接。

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
| **v0.13 的工具层** | 本地新增：`tools.c`（登记、4 级权限、审计）、`confirm.c`（内核绘制的确认框）、`builtin_tools.c`（v0.13 首发 11 个工具，v0.15.1 为 13 个）、`toolcmd.c` |
| **v0.12 的感知层** | 本地新增：`telemetry.c`（计数器、100 毫秒采样、事件日志）、`demand.c`（按需分页区）、`telcmd.c` |
| **v0.14 的桥接协议** | 本地新增：`serial.c` 接收、`kjson.c`、`bridge.c`（hello / call / result / event / verdict）、`get_intuition`、`bridge_test.py` |
| **v0.15 的高半内核** | 本地新增：`link.ld` 链接到 `0xC0100000`、`entry.asm` 临时页表 + 跳到高地址、`P2V` / 768MB 直接映射窗口；堆挪到 `0xF0000000`、按需分页区挪到 `0xF8000000` |
| **v0.15.1 的关机** | 本地新增：`shutdown` 写 ACPI PM1a_CNT；`io.h` 新增 `outw` |
| **版本档案 / 测试脚本 / 测试记录** | 本地整理 |

**为什么把上游压缩包原样留着**：这样"哪些代码是上游写的、哪些是本地改的"随时可以核对，而不是只靠一句说明。版本档案里的每一版快照、上游原包、测试结果和串口日志都放在同一个目录下。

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

## 诚实标注的约定

这个项目在文档里刻意区分三种结论，引用时请一并保留：

| 标注 | 含义 | 例子 |
|---|---|---|
| **已实测** | 有可复现的测试记录/日志支撑 | 「补零后 `pc` 15/15、`q35` 15/15」 |
| **依规范** | 按 CPU/ACPI 规范实现，但环境无法触发验证 | 17 号 #AC 对齐检查在 QEMU 未实现，4 种 CPU 型号都触发不出 |
| **未实测** | 代码已实现，但没有对应环境验证 | ACPI 关机只在 QEMU 上验证过，真机未测；串口 0x3F8 的电气时序需真机 + 示波器 |

## 第三方依赖

- 内核本身**不依赖任何运行时或 libc**：`memset` / `memcpy` 等基础函数在 `kstring.c` 里自己实现，数学函数在 `kmath.c` 里自己实现。
- 构建期依赖 NASM / clang / LLD；测试期依赖 QEMU。三者都是外部工具，不进入产物。

---

**相关页面**：[版本历史](Version-History) · [贡献指南](Contributing) · [测试与验证](Testing-and-Verification)
