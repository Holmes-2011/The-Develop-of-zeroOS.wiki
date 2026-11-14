# 屏幕与命令行

> 键盘中断把按键变成字符，VGA 文字模式把字符画到屏幕上，`console` 再把同一份文字同步写一份到 COM1 串口——这一页说明 zeroOS v0.15.1 的输入、显示和 shell 是怎么串起来的。

## 一条链路，两层输出

| 阶段 | 组件 | 引入版本 | 说明 |
|---|---|---|---|
| 按键 | PS/2（personal system/2）键盘 + IRQ1（interrupt request 1） | v0.7 | 读扫描码第 1 套，翻译成 ASCII 字符 |
| 排队 | `keyboard.c` 的 128 字节环形缓冲区 | v0.7 | 中断只负责"放"，主循环负责"取" |
| 行编辑 | `shell.c` 的 `shell_run()` | v0.8 | 回显、退格、回车执行 |
| 分发 | `shell.c` 的命令表 | v0.8 | 命令名精确匹配，剩余部分是参数 |
| 输出 | `console.c` → `vga.c` + `serial.c` | v0.8 | 屏幕和 COM1 收到同一份文字 |
| 显示 | VGA（video graphics array，视频图形阵列）文字模式 80×25 | v0.8 | 显存在 `0xB8000`，16 色 |

启动日志只走串口，屏幕只留欢迎语和提示符——"开机不往屏幕上堆调试信息"是从 v0.8 起定下的。

## 键盘输入链路（v0.7）

### IRQ1 与扫描码

键盘控制器通过 I/O 端口 `0x60` 送数据、`0x64` 报状态。`keyboard_init()` 先把开机过程中积攒的旧字节读掉（最多 64 个），否则第一次中断会读到旧数据。

中断里只做三件事：读扫描码、翻译成字符、放进缓冲区。松开键的扫描码是按下时的值 `| 0x80`；`0xE0` 是方向键、右 Ctrl 等"扩展键"的前缀字节，现在只跟踪右 Ctrl / 右 Alt，其余扩展键先忽略。

```c
unsigned char sc = inb(0x60);      /* KBD_DATA */
int released = sc & 0x80;
unsigned char code = sc & 0x7F;
```

### 修饰键与编辑键

| 键 | 行为 | 备注 |
|---|---|---|
| 左 / 右 Shift | 分开记录，`shift_down = lshift \|\| rshift` | 松开一个不影响另一个 |
| Caps Lock | 翻转字母大小写（`c ^= 0x20`） | Shift + Caps Lock 得到小写 |
| 退格 | 产生 `\b`，由 shell 负责"擦掉" | 驱动只发字符，不管屏幕 |
| 回车 | 产生 `\n`，触发命令执行 | |
| Ctrl / Alt | 按下时不产生字符 | v0.13.2 修掉"Ctrl+C 会打出一个 c" |

扫描码表 `keymap_normal` / `keymap_shift` 各 58 项，只覆盖美式布局；超出表的键和抬起的键直接忽略。

### 环形缓冲区

| 项目 | 值 |
|---|---|
| 容量 | 128 字节 |
| 写入方 | IRQ1 中断（只改 `head`） |
| 读出方 | 主循环（只改 `tail`） |
| 满了怎么办 | 丢掉新字符，不覆盖还没读的；同时记键盘丢字符计数和事件 |
| 清空 | 确认框弹框前用 `keyboard_flush()`，返回丢了几个键 |

单核、一写一读，所以不需要加锁。主循环休眠用的是 `cli` 检查缓冲区、`sti; hlt` 睡下的写法——如果检查完、睡下之前恰好来了按键，CPU 会带着"已经有字符"的状态睡过去，要等下一次中断才醒。

### v0.7 的实测

`test-boot.sh` 用 QEMU monitor 的 `sendkey` 依次敲 `shift-h e l l o comma spc z e r x backspace o shift-o shift-s shift-1 spc caps_lock o k caps_lock ret`，期望内核打出 `zeroOS input: Hello, zeroOS! OK (ticks=N)`。记录结果：`pc` 10/10、`q35` 10/10；连敲 100 个 `a` 时第一行截断为 79 个字符，第二行正常。对照实验里不放开 IRQ1、或让 Shift 失效，测试都会正确失败。

> v0.7 的行缓冲上限是 79 字符；v0.8 加了提示符之后改成 71，见下文。

## VGA 文字模式（v0.8）

### 显存布局

BIOS 开机时已经把显卡设成 80×25 文字模式，显存在物理地址 `0xB8000`。每个字符占 2 字节：低字节是字符本身，高字节是颜色（高 4 位背景色、低 4 位前景色），所以一屏正好 4000 字节。

v0.15 起内核搬到高半区，显存改经物理内存直接映射窗口访问（`KERNEL_VBASE + 0xB8000`），不再直接写物理地址。v0.15 的 `memtest` 专门有一项检查"显存经窗口可达"。

`vga.h` 枚举了 16 个颜色（`VGA_BLACK` … `VGA_WHITE`）。默认黑底浅灰字，和 BIOS 一致；提示符用浅绿，未知命令和异常用浅红，确认框用黄字蓝底（v0.13）。

### 光标、换行与滚屏

- 硬件光标由显卡自己画，内核通过 CRT（cathode ray tube，阴极射线管）控制器的 `0x3D4` / `0x3D5` 端口写 `0x0E` / `0x0F` 号寄存器（位置高 / 低字节）。
- 支持的转义：`\n` 换行、`\r` 回到行首（v0.13 为确认框倒计时加）、`\b` 光标退一格、`\t` 跳到 8 的倍数；只打印可打印字符（`0x20` ~ `0x7E`）。
- 写到第 80 列自动换行；写到第 25 行就滚屏：24 行显存整体上移一行，最后一行填空格，行号固定在 24。

### 屏幕测试怎么做的

v0.8 的测试用 QEMU monitor 的 `pmemsave 0xb8000 4000` 把显存存下来，还原成 25 行文字逐行核对，共 22 项检查。对照组：不上滚时 21/22（报"最后一行是提示符"失败）；不写显存时 18/22，4 项屏幕检查失败但串口检查全过——说明屏幕检查是独立的，不是在重复检查串口。

## console：屏幕 + 串口双写

v0.8 把输出收敛到 `console.c`：`console_putc()` 先调 `vga_putc()`，再调 `serial_write_char()`。屏幕给人看，串口给自动测试和调试看。颜色只影响屏幕，串口没有颜色；串口从 v0.14 起固定为 115200 8N1（此前是 38400）。

`make run` 的终端里能看到和屏幕一模一样的一份文字，只是启动日志更早出现：

```text
zeroOS kernel v0.15.1: entered protected mode, kmain() started
zeroOS kernel v0.15.1: IDT installed, CPU exceptions now caught
zeroOS kernel v0.15.1: PIT at 100 Hz, IRQ0 enabled
zeroOS kernel v0.15.1: PS/2 keyboard on IRQ1 enabled
zeroOS kernel v0.15.1: FPU + SSE2 enabled
zeroOS kernel v0.15.1: clock source: TSC
zeroOS kernel v0.15.1: physical memory manager ready
zeroOS kernel v0.15.1: paging: higher-half kernel at 0xC0100000, low 3GB unmapped
zeroOS kernel v0.15.1: kernel heap ready at 0xF0000000
zeroOS kernel v0.15.1: telemetry sampling every 100 ms
zeroOS kernel v0.15.1: ATA disks found: 1
zeroOS kernel v0.15.1: shell ready on screen and COM1
zeroOS kernel v0.15.1: agent bridge listening on COM1 (protocol v1)
zeroOS kernel v0.15.1: tool layer ready, developer mode off
```

这十四行是判断启动卡在哪一步的主要依据：没有第二行说明卡在 `idt_install()` 附近，停在 `physical memory manager ready` 之前则是 E820（BIOS 内存地图）/ 页表的问题。挂上测试硬盘时 `ATA disks found:` 那一行会变成 2（v0.15.1 档案里的串口日志就是这种配置），`make run` 默认只挂启动盘，所以是 1。

屏幕上只有下面几行（`zeroOS v0.15` 这一行在 v0.15.1 的 `kernel.c` 里就是这么写的；`version` 命令和启动日志里的版本串才是 `v0.15.1`）：

```text
zeroOS v0.15
Type 'help' for a list of commands.

zeroOS> _
```

## shell：行输入与命令表

### 读一行

提示符 `zeroOS> ` 占 8 列，用浅绿色；输入用浅灰。`shell.c` 里 `LINE_MAX` = 71，因为 8 + 71 + 光标 1 列 = 80——v0.8 最初设成 76 时，8 + 76 超过 80 列，长命令会折到下一行，复查时改成 71，实测一行正好 79 列。

行编辑的规则很朴素：可打印字符进缓冲并回显；退格写 `"\b \b"`（退一格、空格盖掉、再退一格）；回车把行尾补 `\0` 交给 `execute()`，然后打印新提示符；其他字节（方向键等）不处理，所以没有历史命令、没有光标移动。

等待按键时，每次醒来先处理感知层采样和串口协议行，然后 `cli` 检查键盘缓冲区，没字符就记一次空闲、`sti; hlt` 睡下。v0.13.2 起只在"这一行还没敲任何字"的时候处理采样——否则遥测行会把回显到一半的命令在屏幕上切成两段。

### 命令表机制

命令表是一个静态数组 `{name, help, run}`。`execute()` 跳掉行首空格，取出第一个词作为命令名（`word_equals()` 要求**完全相等**，不做前缀匹配），剩余部分去掉前导空格后作为参数交给命令函数。空行什么都不做；没匹配到就用浅红打 `unknown command: xxx (type 'help')`。`help` 按命令名补齐到 10 列，所以加一条命令只要在表里加一行。

v0.8 的命令表就是 6 条命令（`help` / `clear` / `echo` / `uptime` / `mem` / `version`），`docs/agent-design.md` 把它称作"工具登记表的第一版"。

### 完整命令表（v0.15.1，共 23 条）

| 分组 | 命令 | 作用 | 引入版本 |
|---|---|---|---|
| 基础 | `help` | 列出所有命令 | v0.8 |
| 基础 | `clear` | 清屏（只清屏幕） | v0.8 |
| 基础 | `echo ...` | 原样打印后面的文字 | v0.8 |
| 基础 | `uptime` | 开机多久（TSC，time-stamp counter 计时）和时钟中断次数 | v0.8 |
| 基础 | `version` | 内核版本串 | v0.8 |
| 内存 | `mem` | BIOS 内存地图、空闲页、分页、栈、堆 | v0.8 |
| 内存 | `memtest` | 内存自检，v0.15 起 26 项 | v0.9 |
| 浮点 | `cpu` | 处理器型号、特性、浮点是否开启、时钟源 | v0.10 |
| 浮点 | `mathtest` | 浮点自检 12 项 | v0.10 |
| 浮点 | `bench` | 矩阵运算速度与 1B / 3B 模型估算 | v0.10 |
| 磁盘 | `disks` | 列出硬盘 | v0.11 |
| 磁盘 | `diskread <盘> <扇区>` | 显示一个扇区开头的内容 | v0.11 |
| 磁盘 | `diskcheck <盘> <起始> <数量>` | 校验测试硬盘上的图案 | v0.11 |
| 磁盘 | `diskbench <盘> <MB>` | 测读盘速度，估算读 1 / 1.5 / 3 GB 的时间 | v0.11 |
| 感知 | `metrics` | 计数器累计值、最近 1 秒速率、CPU 忙碌比例 | v0.12 |
| 感知 | `events` | 最近的重要事件 | v0.12 |
| 感知 | `telstream on\|off` | 每 100 毫秒往串口输出一行采样 | v0.12 |
| 工具 | `tools` | 列出所有工具和权限等级 | v0.13 |
| 工具 | `tool <名字> [参数]` | 通过工具层调用：直接执行 / 确认 / 拒绝，并写审计 | v0.13 |
| 工具 | `devmode on\|off` | 开发者模式（打开要过确认框） | v0.13 |
| 工具 | `audit` | 工具调用的审计日志 | v0.13 |
| 工具 | `sleep <毫秒>` | 等一会儿，期间敲的键排队 | v0.13 |
| 桥接 | （无命令行命令） | 内核启动后自动在 COM1 监听协议；宿主机用 JSON Lines（一行一个 JSON）调用工具 | v0.14 |
| 关机 | `shutdown` | 写 ACPI（advanced configuration and power interface）PM1a_CNT 让宿主机断电，失败退化成停机 | v0.15.1 |

### 典型输出

`version`（一行）：

```text
zeroOS kernel v0.15.1 (x86, 32-bit protected mode, higher-half, SSE2, ATA PIO, telemetry, tools, agent bridge, shutdown)
```

`mem`（v0.15.1 档案里的原始串口输出，节选）：

```text
BIOS memory map (E820):
  0x00000000 - 0x0009FC00  usable
  0x0009FC00 - 0x000A0000  reserved
  0x000F0000 - 0x00100000  reserved
  0x00100000 - 0x01FE0000  usable
  0x01FE0000 - 0x02000000  reserved
  0xFFFC0000 - 0xFFFFFFFF  reserved
pages:  7859 free / 7870 usable (31436 KB free)
kernel: phys 0x00100000 - 0x001200C0 (virt 0xC0100000), page bitmap up to 0x00122000
paging: on, physical window 0xC0000000 covers up to 0x01FE0000, 9 page tables
stack:  16 KB at 0xC0113000, high-water 324 bytes
heap:   0xF0000000, 4 KB mapped, 0 bytes in use, 1 blocks
```

`help` 的格式（名字补齐到 10 列；下面为节选，完整列表见上表）：

```text
  help      list commands
  clear     clear the screen
  echo      print the rest of the line
  ...
  version   kernel version
```

## 异常信息用红字

CPU 异常（0 ~ 31 号中断）在 `isr_handler()` 里集中处理：先切浅红，打印异常名和 `EIP`，然后 `system halted.` 并进入 `hlt` 循环——现在还没有"杀掉出问题的任务再回到 shell"的能力，异常就安全停机。缺页（14 号）会额外从 `CR2` 读出访问地址，说明是读还是写、是"页没映射"还是权限错，地址低于 `0x1000` 时提示 `null pointer?`。

v0.8 的验证方法是临时取消注释 `kernel.c` 里的 `int $0x0`，屏幕上第 2 行出现浅红：

```text
zeroOS kernel: CPU exception -> Division By Zero at EIP 0x0000131A
system halted.
```

串口同时收到同样内容。未知命令也用浅红，但不会停机。

## 清屏与滚屏行为

| 操作 | 屏幕 | 串口 |
|---|---|---|
| `clear` | 用当前颜色填满 4000 字节，光标回左上角 | 什么也收不到（清屏不是字符） |
| 输出超过 25 行 | 整体上滚一行，保留最近 24 行 | 不受影响，日志继续累积 |
| 输入超过 71 列 | 不折行，超出的字符直接丢弃 | — |
| 输出超过 80 列 | 自动折到下一行，必要时滚屏 | 按原样换行 |

v0.8 测过 `clear` 之后的第一行是提示符、其余 24 行全空；也测过 90 个字符的 `echo`：屏幕上这一行正好 79 列不折行，输入截断在 71 个字符。

## 和工具层的关系

shell 的 `tool` 命令和 Agent 的串口调用走**同一个入口**：`tools_invoke(name, args, caller, out)`。区别只在 `caller` 字段——命令行记为 `"shell"`，串口协议记为 `"agent"`，审计日志靠它区分。权限判定、确认框、审计记录三段逻辑完全相同：

- 人在命令行敲 `tool get_memory`，和 Agent 发来的 `{"type":"call","name":"get_memory"}`，按同一张权限表处理；
- 需要确认时由内核绘制确认框，只认物理键盘的 `y` / `n`，Agent 画不出"已同意"；
- 所有调用写进同一条审计日志。

详见 [工具与权限](Tools-and-Permissions) 和 [桥接协议](Agent-Bridge-Protocol)。

## 已知限制与未实测

| 项目 | 状态 |
|---|---|
| 键盘布局 / 真机键盘 | 只做美式布局；只测过 QEMU 的 i8042 + PS/2，真机 USB 键盘依赖 BIOS 的 USB Legacy 模拟，原生 USB 驱动未做 |
| 纯 UEFI（unified extensible firmware interface）启动 | 没有 VGA 文字模式，需要另做帧缓冲；目前走 BIOS / CSM |
| 行编辑 | 没有历史、没有左右移动光标、没有 Tab 补全、没有回滚缓冲 |
| 颜色 | 只有 16 色文字属性；串口没有颜色 |

## 来源

- [README.md](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/README.md)：命令表、十四行启动日志、版本记录
- [v0.7-keyboard/TEST-RESULTS.md](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.7-keyboard/TEST-RESULTS.md)：按键测试、压力测试、对照实验
- [v0.8-shell/TEST-RESULTS.md](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.8-shell/TEST-RESULTS.md)：显存快照 22 项检查、`clear` 与滚屏
- [versions/v0.15.1/keyboard.c](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.15.1/keyboard.c)、[vga.c](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.15.1/vga.c)、[console.c](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.15.1/console.c)、[shell.c](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.15.1/shell.c)、[kernel.c](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.15.1/kernel.c)
- [versions/v0.15.1/serial-output.txt](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.15.1/serial-output.txt)：原始串口输出

---

**相关页面**：[架构总览](Architecture) · [中断与异常](Interrupts-and-Exceptions) · [工具与权限](Tools-and-Permissions) · [感知层](Telemetry)
