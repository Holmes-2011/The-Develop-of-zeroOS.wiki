# 快速开始

> 从克隆仓库到看见 `zeroOS>` 提示符：环境准备、编译启动、首屏判定，以及全部命令的速查表。

zeroOS（零度系统）是一个从零写的 32 位 x86 裸机（bare metal）操作系统项目：512 字节引导扇区（boot sector） + 用 C 写的内核。当前版本 v0.16（用户态：ring 3 + `int 0x80` 系统调用），程序第一次和内核分开跑。本页面向第一次把它跑起来的人；环境、命令与输出都取自仓库文件，未在真机上验证的部分会明确标注。

## 1. 环境准备

### macOS（作者的实际开发环境）

仓库自述的开发/测试环境是 **macOS 26.6.2、Apple Silicon（arm64）**（[`versions/README.md`](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/README.md) 的「测试环境」表）。工具链已经配好放在：

```text
~/Documents/Harness WorkSpace/c-dev-apps/toolchain/
```

按 README 的说法：**就在这台 Mac 上编译，不需要 Kali 虚拟机、不需要 Homebrew、不需要 sudo**。原因是 macOS 自带 clang 而不是 GNU gcc，Apple 的 `ld` 只能生成 Mach-O，做不出 i386 的 ELF 内核；仓库用「clang 交叉编译 + Zig 的 LLD + 几十行 Python 替换 objcopy + UTM 内置 QEMU」把每一步都接上了（见 [工具链与持续集成](Toolchain-and-CI)）。

| 工具 | 版本 / 来源 |
|---|---|
| NASM | 3.02（工作区自带） |
| clang | 21.0.0，目标 `--target=i386-unknown-none` |
| 链接器 | Zig 0.16.0 内置的 LLD（`zig ld.lld`） |
| objcopy 替代 | `elf_to_bin.py`（仓库内 Python 脚本） |
| QEMU | 10.0.2（封装自 UTM.app 内置框架，入口 `toolchain/qemu-i386`） |

### Linux

不需要那套 `c-dev-apps`。从 v0.6.1 起，Makefile 找不到它时会自动改用系统里的 `nasm` / `clang` / `ld.lld` / `qemu-system-i386`（README「在哪里编译」）。装好下面这几个包即可：

```bash
sudo apt-get install nasm clang lld qemu-system-x86
```

> 依赖提示：`elf_to_bin.py` 由 `python3` 运行（Makefile 第 215 行），但 README 的 Linux 依赖清单里没有列 `python3`。若系统没有 Python 3，构建会在「ELF → 纯二进制」这一步失败；仓库未记录这一点，按 Ubuntu 默认自带推断（未实测）。

### 克隆仓库

仓库地址：https://github.com/Holmes-2011/The-Develop-of-zeroOS 。README 只写了进入版本的命令（原文是 `cd zeroOS/versions/v0.16-usermode`），没有给出 `git clone` 命令；下面是按仓库地址补全的等价写法（克隆目录名以实际为准，未实测）：

```bash
git clone https://github.com/Holmes-2011/The-Develop-of-zeroOS.git
cd The-Develop-of-zeroOS/versions/v0.16-usermode
```

当前版本的源码就在 `versions/v0.16-usermode/` 里（`boot.asm`、`kernel.c`、`gdt.c`、`usermode.c`、`userprog.asm` 等 70 多个 C / 汇编源文件，完整清单见 README 的「当前版本的源码」一节）。

## 2. 编译与启动

```bash
cd versions/v0.16-usermode
make        # 生成 build/os-image.bin
make run    # 用 QEMU 启动它
```

`make` 依次做这些事：汇编 512 字节引导扇区（并校验正好 512 字节）→ 汇编入口垫片、中断入口桩和 ring 3 进出代码 → 分两组编译 C 文件（核心代码按 486 / 关闭浮点，数学代码允许 SSE2）→ 链接到虚拟地址 `0xC0100000` → 用 `elf_to_bin.py` 转纯二进制 → 补齐到 `KERNEL_SECTORS`（Makefile 里是 256 个扇区 = 128 KB；v0.16 内核真实代码 71,340 字节）→ 拼成 131,584 字节的镜像并补零到 **512 KB**（原因见 [兼容性与故障排查](Compatibility-and-Troubleshooting)）。

`make run` 会同时开 QEMU 的 VNC 窗口和 COM1 串口输出：窗口里是屏幕内容，终端里是串口内容。README 明确提醒：**命令要在 QEMU 的窗口里敲，不是终端里**。macOS 上 `make run` 的画面依赖「屏幕共享」连 QEMU 的 VNC 端口；连不上就用下一节的 `make shot`。

## 3. 首屏与十五行启动日志

正常启动后，QEMU 窗口里只有一句欢迎语和一个提示符，没有开机动画和 logo：

```text
zeroOS v0.16
Type 'help' for a list of commands.

zeroOS> _
```

屏幕上的所有内容也会同步写到串口，所以 `make run` 的终端里能看到一模一样的一份。终端里还会先打出**十五行**启动日志（README 原文，v0.16；`make run` 只挂启动盘时为 `ATA disks found: 1`）：

```text
zeroOS kernel v0.16: entered protected mode, kmain() started
zeroOS kernel v0.16: IDT installed, CPU exceptions now caught
zeroOS kernel v0.16: PIT at 100 Hz, IRQ0 enabled
zeroOS kernel v0.16: PS/2 keyboard on IRQ1 enabled
zeroOS kernel v0.16: FPU + SSE2 enabled
zeroOS kernel v0.16: clock source: TSC
zeroOS kernel v0.16: physical memory manager ready
zeroOS kernel v0.16: paging: higher-half kernel at 0xC0100000, low 3GB unmapped
zeroOS kernel v0.16: user mode: ring 3 segments + TSS ready
zeroOS kernel v0.16: kernel heap ready at 0xF0000000
zeroOS kernel v0.16: telemetry sampling every 100 ms
zeroOS kernel v0.16: ATA disks found: 1
zeroOS kernel v0.16: shell ready on screen and COM1
zeroOS kernel v0.16: agent bridge listening on COM1 (protocol v1)
zeroOS kernel v0.16: tool layer ready, developer mode off
```

与 v0.15.1 相比多出的第 9 行是 `user mode: ring 3 segments + TSS ready`（在 paging 之后、kernel heap 之前）：这一版 GDT 扩到 6 项并加了 TSS，ring 3 程序就是从这一行之后开始可用的（实现见 [用户态与系统调用](User-Mode-and-Syscalls)）。

> 已修正（v0.16）：`kernel.c` 的屏幕欢迎语与版本串一致，都是 `zeroOS v0.16`；`serial-output.txt` 第 16 行也是 `zeroOS v0.16`。v0.15.1 归档里出现的 `zeroOS v0.15` 是那个版本的历史遗留，v0.16 不存在这个问题。

## 4. 启动日志判定表

判定表改自 README 的「判断方法」，串口停在哪一行，问题大概率就在那一行之后：

| 现象 | 判断 |
|---|---|
| 一行都没出现 | 没进到 `kmain`，问题在 boot 这边（GDT / 保护模式切换） |
| 只出现第一行、没有第二行 | 卡在 `idt_install()` 附近 |
| 停在 `physical memory manager ready` 或 `paging: higher-half` 之前 | 内存初始化的问题（E820 地图、页表），用 `make shot` 看屏幕上的异常信息 |
| 启动日志（十五行）都出现了、打字没反应 | 确认焦点在 QEMU 窗口里；仍不行就是键盘中断（IRQ1）的问题 |
| 启动日志（十五行）都出现了、终端里有命令输出、但屏幕上没有 | 问题在 `vga.c`（显存写入） |

README 的判定表已经同步成「启动日志（十五行）都出现了」；更完整的排查顺序见 [兼容性与故障排查](Compatibility-and-Troubleshooting)。

## 5. 完整命令表

在 QEMU 窗口的提示符后输入。下表按用途分组，内容来自 README 的命令表，v0.16 一共 **24 条**命令；`help` 会列出当前版本实际注册的全部条目。

### 基础

| 命令 | 作用 |
|---|---|
| `help` | 列出所有命令 |
| `clear` | 清屏 |
| `echo ...` | 原样打印后面的文字（支持 Shift、符号、退格） |
| `uptime` | 开机多久了（TSC 计时），并列出时钟中断次数 |
| `sleep <毫秒>` | 等一会儿（期间敲的键会排队） |
| `version` | 内核版本（v0.16） |

### 内存

| 命令 | 作用 |
|---|---|
| `mem` | BIOS 内存地图、空闲页数、分页和堆的状态 |
| `memtest` | 自检：物理页、分页、堆、按需分页、采样、低地址不映射共 26 项 |

### 浮点

| 命令 | 作用 |
|---|---|
| `cpu` | 处理器型号和特性，浮点是否开启 |
| `mathtest` | 浮点自检：数学函数精度、特殊值、中断不破坏 XMM 寄存器，共 12 项 |
| `bench` | 实测矩阵运算速度，估算 1B / 3B 模型每个词要多久 |

### 磁盘

| 命令 | 作用 |
|---|---|
| `disks` | 列出硬盘（目前只支持 ATA/IDE） |
| `diskread <盘> <扇区>` | 显示一个扇区开头的内容 |
| `diskcheck <盘> <起始> <数量>` | 校验测试硬盘上的图案 |
| `diskbench <盘> <MB>` | 测读盘速度，估算读 1 / 1.5 / 3 GB 要多久 |

### 感知

| 命令 | 作用 |
|---|---|
| `metrics` | 各计数器的累计值、最近 1 秒的速率、CPU 忙碌比例 |
| `events` | 最近的重要事件（溢出、非法释放、按需缺页……） |
| `telstream on\|off` | 每 100 毫秒往串口输出一行采样（采集数据用） |

### 工具

| 命令 | 作用 |
|---|---|
| `tools` | 列出所有工具和权限等级 |
| `tool <名字> [参数]` | 通过工具层调用一个工具：按等级直接执行 / 弹确认框 / 拒绝，并写审计 |
| `devmode on\|off` | 开发者模式（解锁系统级工具；打开要过确认框） |
| `audit` | 工具调用的审计日志 |

### 用户态（v0.16 新增）

| 命令 | 作用 |
|---|---|
| `run` | 启动内嵌的 ring 3 演示程序：打印 hello、调用 `uptime` / `tool` 系统调用、试写内核地址被拒绝、正常退出 |
| `run fault` | 启动故意读内核地址的 ring 3 程序：触发缺页，内核只杀掉它并回到 shell（不是整机停机） |

系统调用表、用户地址空间和「只杀程序」的判定顺序见 [用户态与系统调用](User-Mode-and-Syscalls)。

### 桥接

内核没有单独的「bridge」shell 命令：桥接协议跑在 COM1 上，由宿主机程序驱动。宿主侧可用的是 `bridge_test.py`，以及只读工具 `get_intuition`。

| 入口 | 作用 |
|---|---|
| `python3 bridge_test.py <串口端口> <monitor端口>` | 扮演宿主机走一遍 hello / call / result / event / verdict 协议（`test-boot.sh` 第二阶段自动跑，共 35 步） |
| `tool get_intuition` | 只读工具，返回最近一次宿主机直觉判断的 class / confidence |
| 协议本身 | COM1，115200 8N1，一行一条 JSON；内核发出的消息以 `@` 开头，详见 `docs/agent-bridge-protocol.md` |

### 关机

| 命令 | 作用 |
|---|---|
| `shutdown` | 写 ACPI PM1a_CNT 让宿主机断电；真机关不掉时退化成停机并打印说明 |

## 6. 挂一块测试硬盘

`make run` 只挂启动盘。想试 `disks` / `diskcheck` 这些命令，先用仓库自带的脚本生成测试盘：

```bash
python3 gen_testdisk.py build/testdisk.img 64
```

然后在 QEMU 命令里加上 `-drive format=raw,file=build/testdisk.img,index=1`，进系统后：

```text
zeroOS> disks
zeroOS> diskcheck ata1 0 131072
```

`./test-boot.sh` 会自动生成并挂上测试盘（脚本里生成的是 8 MB 图案盘，另外带 LBA28 / LBA48 交界和约 143 GB 处的几个稀疏扇区）。

## 7. 屏幕看不到：`make shot`

如果屏幕共享连不上 VNC（或者根本不想开窗口），用：

```bash
make shot
```

它绕开所有 VNC 客户端：直接让 QEMU 把显存渲染成图片、转成 PNG 存到 `build/screen.png`，再用「预览」打开；同时终端里会打印 CPU 状态、`0xB8000` 的屏幕文字和 COM1 串口输出。排查启动早期的问题时，这比盯着黑窗口有用。

## 8. 一条命令跑完自动测试

```bash
./test-boot.sh
```

它会启动 QEMU、用 monitor 的 `sendkey` 自动敲命令，分**四个阶段**：键盘 / 命令行阶段 → 桥接协议 35 步 → `shutdown` 关机阶段 → 用户态（`run` / `run fault`）阶段。后三个阶段各单独起一台 QEMU。常用环境变量（都来自 `test-boot.sh` 文件头）：

| 变量 | 作用 |
|---|---|
| `MACHINE=q35` | 换机型（默认 `pc`） |
| `MEM=128` | 换内存大小（默认 32 MB） |
| `CPU=486` | 换 CPU 型号（486 / pentium / pentium3 没有 SSE2，应正常启动并关闭浮点） |
| `BRIDGE=no` | 跳过桥接协议阶段 |
| `SHUTDOWN=no` | 跳过关机阶段 |
| `USERMODE=no` | 跳过用户态阶段（v0.16 新增） |

v0.16 的实测结果是 `-M pc` **151/151**、`-M q35` **146/146**、486 **146/146**、2MB 内存 **147/147**，模拟用户 10 轮 0 异常（详见 [`versions/v0.16-usermode/TEST-RESULTS.md`](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.16-usermode/TEST-RESULTS.md) 与 [测试与验证](Testing-and-Verification)）。脚本要求先 `make` 出 `build/os-image.bin`。

## 9. 验证中断描述符表（interrupt descriptor table, IDT）真的生效

把 `kernel.c` 的 `kmain()` 里那行 `int $0x0` 的注释取消，重新编译运行，终端会多打印：

```text
zeroOS kernel: CPU exception -> Division By Zero at EIP 0x0000131A
system halted.
```

v0.8 起屏幕上也会用红字显示同样的内容，然后安全停机；没有 IDT 时这种异常会变成三重故障（triple fault），QEMU 窗口会静默重启。注意 `EIP` 的具体数值取决于当时的镜像，不必逐位对上。

v0.16 起要区分两种异常：上面是 **ring 0 内核自己**的异常，仍然 `system halted`；ring 3 用户程序里的缺页 / 非法指令只会杀掉那个程序、回到 `zeroOS>` 提示符（用 `run fault` 就能看到，见 [兼容性与故障排查](Compatibility-and-Troubleshooting)）。

---

**相关页面**：[用户态与系统调用](User-Mode-and-Syscalls) · [工具链与持续集成](Toolchain-and-CI) · [测试与验证](Testing-and-Verification)
