# 架构总览

> zeroOS 的工程全貌：512 字节引导层加 C 内核的九层结构、源码文件分组、十四行启动日志各自由谁打印，以及为什么保留汇编、长期要走向哪里。

## 一、项目定位

zeroOS（零度系统）是一个**从零写的 32 位 x86 裸机操作系统**：512 字节引导扇区 + 用 C 写的内核。仓库 README 把项目整体阶段标为 **V0.0.1**（实验性、社区驱动），而引导层与内核已经推进到 **v0.15.1** —— 也就是说版本号里的 V0.0.1 描述的是项目整体成熟度，不是内核功能水平。

当前内核 v0.15.1（高半内核 + `shutdown`）已经具备：

- 串口调试输出、中断描述符表（interrupt descriptor table, IDT）异常处理、可编程中断控制器（programmable interrupt controller, PIC）重映射、可编程间隔定时器（programmable interval timer, PIT）时钟中断；
- PS/2 键盘输入、屏幕文字输出、内核命令行；
- 内存管理（物理页分配、分页、内核堆）、浮点 / SSE2 与数学函数；
- ATA 硬盘驱动，以及感知层（计数器、采样、事件日志）；
- 工具层（4 级权限、确认框、审计）与串口桥接协议。

每个版本的源码、测试结果和原始串口日志都留档在 `versions/` 下；当前版本的源码在 `versions/v0.15.1/`。长期方向写在 `docs/agent-design.md`：**把项目自己训练的模型和 Agent 整个放进 zeroOS 本机运行**，而不是依赖远程 API。

## 二、总体分层

仓库 README 的文件清单可以按职责归成九层。下表按“从硬件到协议”的顺序排列，每一层都只依赖下面的层：

| 层 | 职责 | 代表文件 | 引入版本 |
|---|---|---|---|
| 引导层 | 16 位实模式 → 读内核 → E820 → A20 → 保护模式 → 跳到 C | `boot.asm`、`entry.asm`、`link.ld` | V0.0.1 / v0.15 重写 |
| 中断与异常 | IDT、异常与 IRQ 入口、PIC 重映射、PIT 分频 | `idt.c`、`isr.asm`、`pic.c`、`pit.c` | v0.3 / v0.5 / v0.6 |
| 输入输出 | 串口、键盘、VGA 文字、屏幕 + 串口控制台、命令行 | `serial.c`、`keyboard.c`、`vga.c`、`console.c`、`shell.c` | v0.2 ~ v0.8 |
| 内存 | 物理页位图、两级分页、内核堆、按需分页区、栈检测 | `pmm.c`、`paging.c`、`heap.c`、`demand.c`、`stack.c` | v0.9 / v0.12 / v0.13.2 |
| 设备 | 块设备接口、ATA PIO 驱动、测试盘生成 | `blockdev.c`、`ata.c`、`disktest.c` | v0.11 |
| 浮点与数学 | CPUID、FPU / SSE2、`kmath`、精度自检、性能实测 | `cpu.c`、`kmath.c`、`floattest.c`、`bench.c` | v0.10 |
| 感知 | 计数器、每 100 毫秒采样、事件日志 | `telemetry.c`、`telcmd.c` | v0.12 |
| 工具 | 工具登记、4 级权限、内核确认框、审计日志 | `tools.c`、`confirm.c`、`builtin_tools.c`、`toolcmd.c` | v0.13 |
| 桥接协议 | 串口接收、最小 JSON、hello / call / result / event / verdict | `kjson.c`、`bridge.c`、`bridge_test.py` | v0.14 |

下面这张示意只表示**依赖方向**（上层经下层接口工作），不表示进程或任务边界——当前内核还是单线程，没有调度器：

```text
宿主机（Mac）：Agent 循环 + 直觉模型      ← 不在本仓库、不进内核（docs/agent-design.md）
        │  COM1 串口 JSON Lines（协议 v1，v0.14）
        ▼
桥接协议 → 工具层（权限 / 确认框 / 审计）
        ▲
感知层（计数器 / 100ms 采样 / 事件日志）
        ▲
设备（块设备 / ATA PIO）  浮点（FPU / SSE2 / 数学）
        ▲
内存（物理页位图 / 分页 / 堆 / 按需分页）
        ▲
输入输出（键盘 / 屏幕 / 串口 / shell）
        ▲
中断与异常（IDT / PIC / PIT）
        ▲
引导层（512 字节引导扇区 + entry.asm）；内核链接在虚拟地址 0xC0100000
```

## 三、源码文件分组表

下表把 README 的当前版本文件清单按子系统重排。`引入版本` 一列取自 README 的“版本记录”和版本档案；个别更早的引入版本仓库没有写明，按最近的版本档案记录标注。

| 子系统 | 文件 | 职责 | 引入版本 |
|---|---|---|---|
| 引导 | `boot.asm` | 16 位汇编：BIOS 入口 → LBA 读盘 → 要 E820 → 开 A20 → 保护模式 → 把内核复制到 1MB | V0.0.1（项目起点） |
| 引导 | `entry.asm` | 32 位入口：关中断、清 `.bss`、临时页表、跳到高地址、换 GDT 与栈、调 `kmain()` | v0.5.1 已收录（更早未记录） |
| 引导 | `link.ld` | 链接脚本：v0.9 链接到 1MB，v0.15 起内核链接到 0xC0100000、加载地址仍是物理 1MB | v0.5.1 已收录（更早未记录） |
| 引导 | `elf_to_bin.py` | ELF → 纯二进制，替代会卡住的 `zig objcopy` | v0.6 |
| 引导 | `Makefile` | 拼出 `build/os-image.bin`、指令检查、补零 | 项目起点 |
| 引导 | `test-boot.sh` | 自动化引导测试（macOS / Linux 双平台） | v0.5（上游自带，v0.5.1 跨平台化） |
| 引导 | `boot_info.h` | 引导扇区留给内核的信息（E820 地图位置） | v0.9 |
| 中断 | `kernel.c` | 中断 / 异常分发 + 内核入口 `kmain()` | v0.1 |
| 中断 | `idt.c` / `idt.h` | IDT 共 256 项，注册 0~47 号门 | v0.3 |
| 中断 | `isr.asm` | 0~31 号异常 + 0~15 号 IRQ 入口桩，以及 `idt_flush`（`lidt`） | v0.3 |
| 中断 | `pic.c` / `pic.h` | 8259 PIC 重映射：0~15 → 32~47，避开 CPU 异常号 | v0.5 |
| 中断 | `pit.c` / `pit.h` | 8253/8254 PIT 通道 0 设成 100 Hz，IRQ0 让 tick 加一 | v0.6 |
| 中断 | `io.h` | 端口读写公共函数（`inb` / `outb`，v0.15.1 加 `outw`） | v0.5 |
| 输入输出 | `serial.c` / `serial.h` | COM1 串口输出；v0.14 起加 IRQ4 接收 | v0.2（v0.8 拆出） |
| 输入输出 | `keyboard.c` / `keyboard.h` | PS/2 键盘：IRQ1 读扫描码 → 字符 → 环形缓冲区 | v0.7 |
| 输入输出 | `vga.c` / `vga.h` | 屏幕文字输出：80×25、16 色、硬件光标、自动滚屏 | v0.8 |
| 输入输出 | `console.c` / `console.h` | 同一份文字同时写屏幕和串口 | v0.8 |
| 输入输出 | `shell.c` / `shell.h` | 内核命令行：读一行 → 查命令表执行 | v0.8 |
| 内存 | `pmm.c` / `pmm.h` | 物理页分配：按 E820 地图用位图管理每页 4KB | v0.9 |
| 内存 | `paging.c` / `paging.h` | 分页：高半内核、768MB 物理直接映射窗口、低 3GB 不映射 | v0.9（v0.15 改高半） |
| 内存 | `heap.c` / `heap.h` | 内核堆 `kmalloc` / `kfree`：0xF0000000 起，按需映射 | v0.9（v0.10.1 起归还末尾页） |
| 内存 | `memtest.c` / `memtest.h` | 内存自检，v0.15 起 26 项 | v0.9 |
| 内存 | `stack.c` / `stack.h` | 内核栈水位和溢出检测 | v0.13.2 |
| 内存 | `demand.c` / `demand.h` | 按需分页区：第一次访问才补页，缺页不再停机 | v0.12 |
| 设备 | `blockdev.c` / `blockdev.h` | 块设备接口：所有硬盘驱动的统一入口 | v0.11 |
| 设备 | `ata.c` / `ata.h` | ATA（IDE）PIO 驱动，支持 LBA48，只读 | v0.11 |
| 设备 | `disktest.c` / `disktest.h` | `disks` / `diskread` / `diskcheck` / `diskbench` 命令 | v0.11 |
| 设备 | `gen_testdisk.py` | 生成测试硬盘（每个扇区内容可按扇区号校验） | v0.11 |
| 浮点 | `cpu.c` / `cpu.h` | CPUID；支持的话开启 FPU + SSE2 | v0.10 |
| 浮点 | `kmath.c` / `kmath.h` | 数学函数（`sqrtf`、`expf`、`logf`、`sinf` 等），用 SSE2 编译 | v0.10 |
| 浮点 | `kstring.c` / `kstring.h` | `memset` / `memcpy` 等基本函数 | v0.10 |
| 浮点 | `floattest.c` | `mathtest` 命令：12 项浮点自检 | v0.10 |
| 浮点 | `bench.c` | `bench` 命令：实测矩阵运算速度 | v0.10 |
| 浮点 | `simd_test.asm` | 验证中断不破坏 XMM 寄存器 | v0.10 |
| 浮点 | `mathref.h` | 数学函数参考值（由 `gen_mathref.py` 生成） | v0.10 |
| 感知 | `telemetry.c` / `telemetry.h` | 各子系统计数器、每 100 毫秒采样、事件日志 | v0.12 |
| 感知 | `telcmd.c` / `telcmd.h` | `metrics` / `events` / `telstream` 命令 | v0.12 |
| 工具 | `tools.c` / `tools.h` | 工具登记、权限判定、开发者模式、审计日志 | v0.13 |
| 工具 | `confirm.c` / `confirm.h` | 内核绘制的确认框：只认物理键盘、弹框前清键盘缓冲区 | v0.13 |
| 工具 | `builtin_tools.c` | 内置工具：查询、诊断（`heap_check` / `pmm_check`）、故障注入 | v0.13 |
| 工具 | `toolcmd.c` / `toolcmd.h` | `tools` / `tool` / `devmode` / `audit` 命令 | v0.13 |
| 桥接 | `kjson.c` / `kjson.h` | 协议用的最小 JSON 子集 | v0.14 |
| 桥接 | `bridge.c` / `bridge.h` | 串口桥接协议：宿主机 hello / call / verdict，内核 welcome / result / event | v0.14 |
| 桥接 | `bridge_test.py` | 扮演宿主机走一遍协议（`test-boot.sh` 第二阶段自动跑） | v0.14 |
| 计时 | `time.c` / `time.h` | 开机时间：TSC 校准，没有 TSC 时数时钟中断 | v0.10.1 |

## 四、启动时序：十四行日志分别由谁打印

`make run` 时终端里的十四行启动日志，是内核初始化顺序的直接证据。日志只走串口，屏幕留给用户：

| 日志行（v0.15.1） | 对应子系统与落点 |
|---|---|
| `entered protected mode, kmain() started` | 引导层：`boot.asm` → `entry.asm` → `kernel.c::kmain()` |
| `IDT installed, CPU exceptions now caught` | 中断与异常：`idt.c::idt_install()` + `isr.asm` 的 `lidt` |
| `PIT at 100 Hz, IRQ0 enabled` | 时钟：`pic.c::pic_remap()` → `pit.c::pit_init(100)` → 放开 IRQ0 |
| `PS/2 keyboard on IRQ1 enabled` | 输入：`keyboard.c::keyboard_init()` → 放开 IRQ1 |
| `FPU + SSE2 enabled` | 浮点：`cpu.c::cpu_init()`（CPU 不支持时打印关闭提示） |
| `clock source: TSC` | 计时：`time.c::time_init()`（没有 TSC 时打印 timer interrupts） |
| `physical memory manager ready` | 内存：`pmm.c::pmm_init()` 解析 E820、建位图 |
| `paging: higher-half kernel at 0xC0100000, low 3GB unmapped` | 内存：`paging.c::paging_init()` 建直接映射窗口并换 CR3 |
| `kernel heap ready at 0xF0000000` | 内存：`heap.c::heap_init()` |
| `telemetry sampling every 100 ms` | 感知：`telemetry.c::tel_init()`（在开中断之前） |
| `ATA disks found: 1` | 设备：`ata.c::ata_init()`（在 `sti` 之后，等待超时靠时钟） |
| `shell ready on screen and COM1` | 输出：`vga.c` 清屏 + `console.c` 双写 + `shell.c` |
| `agent bridge listening on COM1 (protocol v1)` | 桥接：`bridge.c::bridge_init()` + 放开 IRQ4 |
| `tool layer ready, developer mode off` | 工具：`tools.c::tools_init()` |

README 还给了一个按“缺哪一行”定位问题的速查方法：一行都没出现说明没进 `kmain`（问题在 boot / GDT / 保护模式切换）；只有第一行说明卡在 `idt_install()` 附近；停在 `physical memory manager ready` 或 `paging:` 之前说明 E820 或页表初始化出了问题；日志齐全但打字没反应说明键盘 IRQ1 有问题；终端有输出而屏幕没有说明 `vga.c` 的显存写入有问题。

## 五、设计原则

- **极简、透明**：README 的项目说明把这两点写在最前面；内核只做当前需要的事，每个版本的源码与测试记录都完整留档。
- **没有开机动画和 logo**：直接开机，屏幕只有一句欢迎语和一个提示符；启动日志只走串口，不往屏幕上堆调试信息。
- **高半内核**：内核链接在虚拟地址 0xC0100000（物理仍是 1MB），0 ~ 3GB 的虚拟地址留给用户态（v0.15）。
- **异常就安全停机**：现在还没有“杀掉出错任务”的能力，所以遇到未处理的 CPU 异常时打印现场并 `hlt`，而不是带着错误状态继续跑。
- **构建期静态检查**：核心代码（含所有中断处理程序）用 `-mno-sse -mno-sse2 -mno-80387` 编译，链接后用 `objdump` 扫描——核心代码里出现浮点 / MMX / SSE / AVX 指令或 `cmov` 就构建失败。
- **汇编只做必须的事**：把 CPU 从 16 位带到 32 位、接管中断；内存管理、进程、文件系统这些功能全部写在 C 里。

## 六、为什么不能 100% 用 C 写

x86 开机时 CPU 处于 16 位**实模式**（real mode）。基本输入输出系统（basic input/output system, BIOS）只做一件事：把磁盘第一个 512 字节的扇区加载到内存地址 `0x7C00`，然后直接跳过去执行。此时：

- 没有栈约定（`sp` 得自己设，否则 `call` / `push` 没有落脚点）；
- 没有 C 运行时初始化（`.bss` 没人清零、全局变量没有初值）；
- 没有段寄存器设置（`ds` / `es` / `ss` 全是上电默认值）；
- 还没有全局描述符表（global descriptor table, GDT）和中断描述符表，保护模式的一切都还不存在。

这个阶段 C 编译器帮不上忙，所以行业里所有引导层（GRUB、Linux 的 `boot.S`、Windows 的 `bootmgr`）都是先用一小段汇编做“开机自检 + 切换到保护模式”，再跳进高级语言代码。zeroOS 的 `boot.asm` + `entry.asm` 就是这一小段；README 的说法是“汇编部分加起来不到 300 行”。

## 七、长期方向：模型和 Agent 在 zeroOS 本机运行

`docs/agent-design.md`（设计草案，路线图随版本更新）定下的方向是：

- **模型放在 zeroOS 里本机推理**，不依赖远程 API；模型由项目自己训练、自己设计结构，规模 **1B ~ 3B 参数**。
- **分三层**：最下面一层是 zeroOS 的工具接口 + 权限检查 + 确认框 + 审计日志，**长期留在内核**；上面是 Agent 循环与推理引擎。
- **2026-10-18 的决定：Agent 不进内核**。第一阶段（B）作为宿主机（Mac）上的程序，通过串口 JSON Lines 协议和 zeroOS 对话；第二阶段（A）等 zeroOS 有了用户态 / 系统调用 / 任务切换后，搬进 ring 3。这样做是因为模型输出天生不可信（提示词注入），在用户态出错只是这个程序崩溃，不会整机崩溃。
- **内核里保留的三样东西已经就位**：感知层（v0.12）、工具层（v0.13）、串口协议（v0.14）；B 和 A 之间工具接口不变，只换传输层。

路线图上，高半内核（v0.15）是为用户态腾地方；v0.16 计划做 ring 3 + `int 0x80` 系统调用，v0.17 做任务切换，之后才把 Agent 搬进 zeroOS；64 位（长模式）排在更后面，用来支持 3B 以上的模型和更多内存。

## 参考来源

- 仓库 README：https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/README.md
- 版本档案总表与测试环境：https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/README.md
- 当前版本测试记录：https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.15.1/TEST-RESULTS.md
- 当前版本源码：https://github.com/Holmes-2011/The-Develop-of-zeroOS/tree/main/versions/v0.15.1
- Agent 设计与路线图：https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/docs/agent-design.md
- 桥接协议：https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/docs/agent-bridge-protocol.md
- v0.15.1 Release：https://github.com/Holmes-2011/The-Develop-of-zeroOS/releases/tag/v0.15.1

---

**相关页面**：[启动流程](Boot-Flow) · [中断与异常](Interrupts-and-Exceptions) · [内存管理](Memory-Management)
