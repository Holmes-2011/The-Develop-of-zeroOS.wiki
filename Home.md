# zeroOS（零度系统）

> 一个从零写的 32 位 x86 裸机操作系统：**512 字节引导扇区 + 用 C 写的内核**，当前内核版本 **v0.16**——程序已经跑在 **ring 3** 上，只通过 `int 0x80` 系统调用进内核。

![status](https://img.shields.io/badge/status-experimental-orange)
![kernel](https://img.shields.io/badge/kernel-v0.16-blue)
![license](https://img.shields.io/badge/license-Apache--2.0-green)

zeroOS 是一个处于实验阶段的开源操作系统项目（整体 **V0.0.1**）。它从引导扇区开始，一步一步把现代内核该有的东西做出来并逐版测试；目标不是"再做一个能跑的玩具内核"，而是把两件事设计进去：**极简、透明的内核**，以及**能看清系统内部状态的 Agent**——最终让项目自己训练的小模型在 zeroOS 本机运行，而不是把 AI 放在另一个沙箱里。

本 Wiki 是仓库文档的系统化整理：每个子系统一页，讲清"它是什么、怎么实现的、测过什么、还缺什么"。所有数字都来自仓库里的测试记录；仓库没测过的，这里会明确标注「未实测」。

---

## 现在的状态

| 项目 | 值 |
|---|---|
| 项目阶段 | **V0.0.1**（实验性，社区驱动） |
| 内核版本 | **v0.16**（用户态：ring 3 + 系统调用） |
| 目标平台 | 32 位 x86（i386），BIOS 引导 → 16 位实模式 → 保护模式 → 用户态 |
| 引导层 | 自写 512 字节引导扇区（LBA 读盘、E820、A20、GDT） |
| 代码构成 | 引导层汇编 277 行（非注释）+ C 内核；v0.16 全部汇编约 590 行（含内嵌的 ring 3 程序） |
| 编译环境 | macOS Apple Silicon（clang + NASM + Zig 的 LLD），Linux 上装四个包即可 |
| 运行环境 | QEMU（默认 `-M pc`，兼容 `-M q35` / AHCI） |
| 许可 | Apache-2.0 |
| 最新测试 | `-M pc` **151/151**、`-M q35` **146/146**、486 **146/146**、2MB **147/147**（v0.16） |
| 版本档案 | 23 个版本目录；已发布 21 个标签 / 21 个 Release（v0.16 的 Release 待打标签后自动生成），历史版本全部可重建复现 |

## 一分钟跑起来

```bash
git clone https://github.com/Holmes-2011/The-Develop-of-zeroOS.git
cd The-Develop-of-zeroOS/versions/v0.16-usermode

make        # 生成 build/os-image.bin（内核补齐到 128 KB，整盘再补零到 512 KB）
make run    # 用 QEMU 启动
```

正常启动后，QEMU 窗口里只有一句欢迎语和提示符，不做开机动画；终端里则同步打印**十五行**启动日志（v0.16 比上一版多了一行 `user mode: ring 3 segments + TSS ready`）。

想立刻看到用户态：

```text
zeroOS> run
[user] hello: entering ring 3
hello from ring 3
uptime: 2010 ms
guard: kernel address rejected
tool get_uptime -> 0: uptime_ms=2071 clock=tsc timer_irqs=203
[user] exit code 0
```

完整流程、命令表和常见坑见 **[快速开始](Quick-Start)**。

## Wiki 地图

### 上手

| 页面 | 内容 |
|---|---|
| [快速开始](Quick-Start) | 编译、运行、十五行启动日志逐行判定、24 条命令速查 |
| [工具链与持续集成](Toolchain-and-CI) | macOS 上为什么能编、各工具替代关系、三个 GitHub Actions |

### 系统内部

| 页面 | 内容 |
|---|---|
| [架构总览](Architecture) | 源码分组、子系统关系、启动时序、设计原则 |
| [启动流程](Boot-Flow) | 从 BIOS 到 `kmain()`：boot.asm 的每个阶段、高半内核入口、GDT 与 TSS |
| [中断与异常](Interrupts-and-Exceptions) | IDT、错误码、PIC 重映射、PIT、`int 0x80` 系统调用门 |
| [内存管理](Memory-Management) | 物理页、分页与高半映射、内核堆、按需分页、用户页 |
| [用户态与系统调用](User-Mode-and-Syscalls) | ring 3、GDT/TSS、六个系统调用、用户指针校验、崩溃只杀程序 |
| [屏幕与命令行](Shell-and-Console) | 键盘链路、VGA 文字模式、24 条命令与 `run` |
| [浮点与性能](Float-and-Performance) | FPU/SSE2、数学函数、`bench` 实测与它带来的现实约束 |
| [磁盘驱动](Disk-Driver) | 块设备接口、ATA PIO、`diskcheck` / `diskbench` |
| [感知层](Telemetry) | 计数器、100 毫秒采样、事件日志、采样流格式 |

### Agent 与安全

| 页面 | 内容 |
|---|---|
| [工具层与权限](Tools-and-Permissions) | 工具登记、4 级权限、内核绘制的确认框、审计日志（shell / agent / user 三条入口） |
| [Agent 桥接协议](Agent-Bridge-Protocol) | 串口 JSON Lines 协议 v1：握手、调用、确认、事件、直觉判断 |
| [Agent 设计与路线图](Agent-Roadmap) | 为什么 Agent 不在内核里、三层架构、v0.16 之后怎么走 |

### 工程

| 页面 | 内容 |
|---|---|
| [测试与验证](Testing-and-Verification) | 测试环境、判据、对照实验方法、各版本测试规模 |
| [兼容性与故障排查](Compatibility-and-Troubleshooting) | 512 KB 补零与 AHCI、静默黑屏、`make shot`、诊断表、`run fault` |
| [版本历史](Version-History) | v0.0.1 → v0.16 的完整脉络与 Release 约定 |
| [代码来源与署名](Provenance) | 哪些代码来自上游、哪些是本地新增、诚实标注 |
| [贡献指南](Contributing) | 目录约定、新增版本的流程、提交前自查 |

## 内核能力一览

每个子系统都是在版本线上单独一步做出来、单独测过的：

| 子系统 | 引入版本 | 要点 |
|---|---|---|
| 串口调试输出（COM1） | v0.2 | 所有启动日志和测试判据都靠它 |
| IDT 异常处理 | v0.3 | 捕获 0~31 号 CPU 异常，异常不再变成三重故障重启 |
| PIC 重映射 | v0.5 | 硬件中断 0~15 挪到 32~47，避开异常号 |
| PIT 定时器 | v0.6 | 通道 0 设 100 Hz，驱动 tick 与遥测采样 |
| PS/2 键盘 | v0.7 | IRQ1、扫描码第 1 套、Shift / Caps Lock、行输入 |
| 屏幕 + 内核命令行 | v0.8 | 80×25 文字模式、滚屏、光标、`help` 一族命令 |
| 内存管理 | v0.9 | E820 → 物理页 → 分页（第 0 页不映射）→ `kmalloc` / `kfree` |
| 浮点 / SSE2 + 数学函数 | v0.10 | CPUID 检测、`sqrtf` / `expf` / `logf` / `sinf`、`bench` |
| 块设备 + ATA 驱动 | v0.11 | PIO、只读、LBA48，QEMU 里约 7–8 MB/s |
| 感知层 | v0.12 | 18 个计数器、100 毫秒采样、事件日志、按需分页 |
| 工具层与权限 | v0.13 | 4 级权限、确认框、审计、开发者模式；工具从 11 个增至 13 个 |
| 桥接协议 | v0.14 | 串口 JSON Lines：宿主机 Agent 第一次能操作 zeroOS |
| 高半内核 | v0.15 | 内核搬到 `0xC0100000`，0~3GB 腾给用户态 |
| ACPI 关机 | v0.15.1 | `shutdown` 让宿主机真断电，ACPI 不可用时退化成停机 |
| 用户态 | v0.16 | ring 3 + TSS、`int 0x80` 六个系统调用、用户页回收、崩溃只杀程序 |

## 接下来

v0.16 之后，低 3GB 里已经有真正的用户程序了，接下来把它变成能同时跑多个程序、并能承载 Agent 的基础：

| 阶段 | 版本（暂定） | 内容 |
|---|---|---|
| 下一步 | v0.17 | 任务切换：调度器、抢占、浮点上下文（`FXSAVE`），命令行和用户程序同时跑 |
| 之后 | v0.18（暂定） | 存储 / 文件系统：审计日志落盘、文件类工具 |
| 之后 | 之后 | Agent 搬进 zeroOS：协议从串口换成系统调用，模型推理在用户态运行 |
| 之后 | 之后 | 64 位（长模式）：更大地址空间、支持 3B 以上模型 |

设计取舍与前置依赖见 **[Agent 设计与路线图](Agent-Roadmap)**。

## 仓库与链接

- 源码与文档：[Holmes-2011/The-Develop-of-zeroOS](https://github.com/Holmes-2011/The-Develop-of-zeroOS)
- 版本与发行：[Releases](https://github.com/Holmes-2011/The-Develop-of-zeroOS/releases) · [Tags](https://github.com/Holmes-2011/The-Develop-of-zeroOS/tags)
- 问题反馈：[Issues](https://github.com/Holmes-2011/The-Develop-of-zeroOS/issues)
- 版本档案：[`versions/`](https://github.com/Holmes-2011/The-Develop-of-zeroOS/tree/main/versions)（每版源码 + 测试结果 + 原始串口日志）
- 设计文档：[`docs/agent-design.md`](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/docs/agent-design.md) · [`docs/agent-bridge-protocol.md`](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/docs/agent-bridge-protocol.md)

> 本项目在 macOS（Apple Silicon）上开发和测试，没有使用任何 Linux 虚拟机。上游 README 曾建议"去 Kali 里编译"，实测没有必要——每一步在 macOS 上都有对应替代，详见 [工具链与持续集成](Toolchain-and-CI)。

---

**相关页面**：[快速开始](Quick-Start) · [架构总览](Architecture) · [用户态与系统调用](User-Mode-and-Syscalls) · [版本历史](Version-History)
