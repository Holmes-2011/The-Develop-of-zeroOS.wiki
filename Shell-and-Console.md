# 屏幕与命令行

> 键盘中断把按键变成字符，VGA 文字模式把字符画到屏幕上，`console` 再把同一份文字同步写一份到 COM1 串口——这一页说明 zeroOS v0.16 的输入、显示和 shell 怎么串起来，以及新加的 `run` / `run fault` 在屏幕上长什么样。

## 一条链路，两层输出

| 阶段 | 组件 | 引入版本 | 说明 |
|---|---|---|---|
| 按键 / 排队 | PS/2（personal system/2）键盘 + IRQ1（interrupt request 1）→ `keyboard.c` 的 128 字节环形缓冲区 | v0.7 | 读扫描码第 1 套，翻译成 ASCII 字符；中断只负责"放"，主循环负责"取" |
| 行编辑 | `shell.c` 的 `shell_run()` | v0.8 | 回显、退格、回车执行 |
| 分发 | `shell.c` 的命令表 | v0.8 | 命令名精确匹配，剩余部分是参数 |
| 输出 / 显示 | `console.c` → `vga.c` + `serial.c`，VGA（video graphics array，视频图形阵列）文字模式 80×25 | v0.8 | 屏幕和 COM1 收到同一份文字；显存在 `0xB8000`，16 色 |

启动日志只走串口，屏幕只留欢迎语和提示符——"开机不往屏幕上堆调试信息"是从 v0.8 起定下的。v0.16 起 ring 3 程序的 `write` 系统调用也走同一个 `console_putc()`，用户程序和 shell 的输出在屏幕、串口上是同一种文本，没有第二套输出通道。详见 [用户态与系统调用](User-Mode-and-Syscalls)。

## 键盘输入链路（v0.7）

键盘控制器通过 I/O 端口 `0x60` 送数据、`0x64` 报状态。`keyboard_init()` 先把开机过程中积攒的旧字节读掉（最多 64 个），否则第一次中断会读到旧数据。中断里只做三件事：读扫描码、翻译成字符、放进缓冲区。松开键的扫描码是按下时的值 `| 0x80`；`0xE0` 是方向键、右 Ctrl 等"扩展键"的前缀字节，现在只跟踪右 Ctrl / 右 Alt，其余扩展键先忽略。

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
| 退格 / 回车 | 退格产生 `\b`、由 shell 负责"擦掉"；回车产生 `\n`、触发命令执行 | 驱动只发字符，不管屏幕 |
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

单核、一写一读，所以不需要加锁。主循环休眠用 `cli` 检查缓冲区、`sti; hlt` 睡下的写法——检查完、睡下之前恰好来按键的话，CPU 会带着"已经有字符"的状态睡过去，要等下一次中断才醒。

**v0.7 的实测**：`test-boot.sh` 用 QEMU monitor 的 `sendkey` 依次敲 `shift-h e l l o comma spc z e r x backspace o shift-o shift-s shift-1 spc caps_lock o k caps_lock ret`，期望内核打出 `zeroOS input: Hello, zeroOS! OK (ticks=N)`。记录结果：`pc` 10/10、`q35` 10/10；连敲 100 个 `a` 时第一行截断为 79 个字符，第二行正常。对照实验里不放开 IRQ1、或让 Shift 失效，测试都会正确失败。行缓冲上限在 v0.7 是 79 字符，v0.8 加了提示符之后改成 71。

## VGA 文字模式（v0.8）

### 显存布局

BIOS 开机时已经把显卡设成 80×25 文字模式，显存在物理地址 `0xB8000`。每个字符占 2 字节：低字节是字符本身，高字节是颜色（高 4 位背景色、低 4 位前景色），所以一屏正好 4000 字节。

v0.15 起内核搬到高半区，显存改经物理内存直接映射窗口访问（`KERNEL_VBASE + 0xB8000`），不再直接写物理地址。v0.15 的 `memtest` 专门有一项检查"显存经窗口可达"。`vga.h` 枚举了 16 个颜色（`VGA_BLACK` … `VGA_WHITE`）。默认黑底浅灰字，和 BIOS 一致；提示符用浅绿，未知命令和异常用浅红，确认框用黄字蓝底（v0.13）。

### 光标、换行与滚屏

- 硬件光标由显卡自己画，内核通过 CRT（cathode ray tube，阴极射线管）控制器的 `0x3D4` / `0x3D5` 端口写 `0x0E` / `0x0F` 号寄存器（位置高 / 低字节）。
- 支持的转义：`\n` 换行、`\r` 回到行首（v0.13 为确认框倒计时加）、`\b` 光标退一格、`\t` 跳到 8 的倍数；只打印可打印字符（`0x20` ~ `0x7E`）。写到第 80 列自动换行；写到第 25 行就滚屏：24 行显存整体上移一行，最后一行填空格，行号固定在 24。

**屏幕快照测试**：v0.8 的测试用 QEMU monitor 的 `pmemsave 0xb8000 4000` 把显存存下来，还原成 25 行文字逐行核对，共 22 项检查。对照组：不上滚时 21/22（报"最后一行是提示符"失败）；不写显存时 18/22，4 项屏幕检查失败但串口检查全过——说明屏幕检查是独立的，不是在重复检查串口。

## console：屏幕 + 串口双写

v0.8 把输出收敛到 `console.c`：`console_putc()` 先调 `vga_putc()`，再调 `serial_write_char()`。屏幕给人看，串口给自动测试和调试看。颜色只影响屏幕，串口没有颜色；串口从 v0.14 起固定为 115200 8N1（此前是 38400）。

`make run` 的终端里能看到和屏幕一模一样的一份文字，只是启动日志更早出现：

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

这十五行是判断启动卡在哪一步的主要依据：没有第二行说明卡在 `idt_install()` 附近；停在 `physical memory manager ready` 之前是 E820（BIOS 内存地图）/ 页表的问题；`paging:` 之后没有 `user mode:` 则是卡在 `gdt_init()`（ring 3 段 + TSS 装载）。挂上测试硬盘时 `ATA disks found:` 会变成 2（v0.16 档案里的串口日志就是这种配置），`make run` 默认只挂启动盘，所以是 1。

屏幕上只有下面几行（`zeroOS v0.16` 这句就是 `kernel.c` 里 `console_write("zeroOS v0.16\n")` 的字面串）：

```text
zeroOS v0.16
Type 'help' for a list of commands.

zeroOS> _
```

## shell：行输入与命令表

### 读一行

提示符 `zeroOS> ` 占 8 列，用浅绿色；输入用浅灰。`shell.c` 里 `LINE_MAX` = 71，因为 8 + 71 + 光标 1 列 = 80——v0.8 最初设成 76 时，8 + 76 超过 80 列，长命令会折到下一行，复查时改成 71，实测一行正好 79 列。

行编辑的规则很朴素：可打印字符进缓冲并回显；退格写 `"\b \b"`（退一格、空格盖掉、再退一格）；回车把行尾补 `\0` 交给 `execute()`，然后打印新提示符；其他字节（方向键等）不处理，所以没有历史命令、没有光标移动。

等待按键时，每次醒来先处理感知层采样和串口协议行，然后 `cli` 检查键盘缓冲区，没字符就记一次空闲、`sti; hlt` 睡下。v0.13.2 起只在"这一行还没敲任何字"的时候处理采样——否则遥测行会把回显到一半的命令在屏幕上切成两段。

### 命令表机制

命令表是一个静态数组 `{name, help, run}`。`execute()` 跳掉行首空格，取出第一个词作为命令名（`word_equals()` 要求**完全相等**，不做前缀匹配），剩余部分去掉前导空格后作为参数交给命令函数。空行什么都不做；没匹配到就用浅红打 `unknown command: xxx (type 'help')`。`help` 按命令名补齐到 10 列，所以加一条命令只要在表里加一行；v0.8 的 6 条命令（`help` / `clear` / `echo` / `uptime` / `mem` / `version`）被 `docs/agent-design.md` 称作"工具登记表的第一版"。

### 完整命令表（v0.16，共 24 条）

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
| 用户态 | `run` / `run fault` | 跑内核里嵌的 ring 3 程序（`fault` 是故意触发缺页的那个） | v0.16 |
| 桥接（非命令） | （无命令行命令） | 内核启动后自动在 COM1 监听协议；宿主机用 JSON Lines（一行一个 JSON）调用工具 | v0.14 |
| 关机 | `shutdown` | 写 ACPI（advanced configuration and power interface）PM1a_CNT 让宿主机断电，失败退化成停机 | v0.15.1 |

### 典型输出

`version`（一行）：

```text
zeroOS kernel v0.16 (x86, 32-bit protected mode, higher-half, SSE2, ATA PIO, telemetry, tools, agent bridge, user mode, shutdown)
```

> 这一行原来在 `shell.c` 的 `cmd_version()` 里硬编码着 `v0.15.1`，和欢迎语 / 启动日志 / 桥接 `welcome` 的 `kernel` 字段（都来自 `kernel_version_string()`）对不上；2026-11-15 已改成调用 `kernel_version_string()`，版本串从此只有一处来源。

`mem`（v0.16 档案里的原始串口输出）：

```text
BIOS memory map (E820):
  0x00000000 - 0x0009FC00  usable
  0x0009FC00 - 0x000A0000  reserved
  0x000F0000 - 0x00100000  reserved
  0x00100000 - 0x01FE0000  usable
  0x01FE0000 - 0x02000000  reserved
  0xFFFC0000 - 0xFFFFFFFF  reserved
pages:  7856 free / 7867 usable (31424 KB free)
kernel: phys 0x00100000 - 0x00123190 (virt 0xC0100000), page bitmap up to 0x00125000
paging: on, physical window 0xC0000000 covers up to 0x01FE0000, 9 page tables
stack:  16 KB at 0xC0114000, high-water 316 bytes
heap:   0xF0000000, 4 KB mapped, 0 bytes in use, 1 blocks
```

`help` 的格式（名字补齐到 10 列；输出顺序是 `shell.c` 里 `commands[]` 的顺序，和上面的分组表不完全一致）：

```text
  help      list commands
  echo      print the rest of the line
  ...
  run       run [fault]: launch a ring 3 program
  shutdown  power off the machine (ACPI S5; falls back to halt)
  version   kernel version
```

### 用户态命令：`run` 与 `run fault`（v0.16）

`run` 启动内核里嵌的演示程序（`userprog.asm`）。程序在 ring 3 跑，只能通过 `int 0x80` 和内核打交道；v0.16 测试记录里的完整输出：

```text
zeroOS> run
[user] hello: entering ring 3
hello from ring 3
uptime: 2010 ms
guard: kernel address rejected
tool get_uptime -> 0: uptime_ms=2071 clock=tsc timer_irqs=203
[user] exit code 0
```

`[user] hello: entering ring 3` 是内核切进 ring 3 之前打的，其余行都是用户程序自己通过 `write` 打的。`guard: kernel address rejected` 来自程序故意用内核地址 `0xC0000000` 调 `write`，内核指针校验拒绝并返回 -1；`tool get_uptime -> 0` 是 syscall 5 的返回码 0（`ok`）加上工具输出；最后内核打 `[user] exit code 0` 并回提示符。

`run fault` 跑故意读内核地址的 `userfault.asm`，验证"只杀程序、回 shell"：

```text
zeroOS> run fault
[user] fault: entering ring 3
about to touch kernel memory
[user] program killed: Page Fault at EIP 0x00400011
zeroOS>
```

缺页走 `isr_handler()` 的 ring 3 分支：记下异常号和 `EIP`，红字打 `[user] program killed: ...`，释放用户页，回到 shell——**不停机**。作为对比，这种异常如果发生在内核里（v0.15.1 的程序都在 ring 0），结果是 `system halted`。运行期间 shell 不读键盘（`run` 是同步的），演示程序不调 `getkey`，敲的键只排队、回到提示符后才处理；一次只能跑一个程序（没有调度器，v0.17 才做任务切换）。详见 [用户态与系统调用](User-Mode-and-Syscalls)。

## 异常信息用红字

CPU 异常（0 ~ 31 号中断）在 `isr_handler()` 里集中处理。v0.16 的判定顺序是：先认 `int 0x80`（系统调用）；再判断"异常号 < 32 且 `CS.RPL == 3`"→ 交给 `usermode_fault()` 杀掉用户程序、回 shell；剩下的才是内核自己的异常，切浅红打印异常名和 `EIP`，然后 `system halted.` 并进入 `hlt` 循环。缺页（14 号）会额外从 `CR2` 读出访问地址，说明是读还是写、是"页没映射"还是权限错，地址低于 `0x1000` 时提示 `null pointer?`。

v0.8 的验证方法是临时取消注释 `kernel.c` 里的 `int $0x0`（v0.16 的 `kernel.c` 里还留着这段注释），屏幕上第 2 行出现浅红：`zeroOS kernel: CPU exception -> Division By Zero at EIP 0x0000131A`，下一行 `system halted.`，串口同时收到同样内容。未知命令也用浅红，但不会停机。

## 清屏与滚屏行为

| 操作 | 屏幕 | 串口 |
|---|---|---|
| `clear` | 用当前颜色填满 4000 字节，光标回左上角 | 什么也收不到（清屏不是字符） |
| 输出超过 25 行 | 整体上滚一行，保留最近 24 行 | 不受影响，日志继续累积 |
| 输入超过 71 列 / 输出超过 80 列 | 输入不折行、超出直接丢弃；输出自动折到下一行，必要时滚屏 | 按原样换行 |

v0.8 测过 `clear` 之后的第一行是提示符、其余 24 行全空；也测过 90 个字符的 `echo`：屏幕上这一行正好 79 列不折行，输入截断在 71 个字符。

## 和工具层的关系

从 v0.16 起能调工具的地方有三处，但只有**一个入口** `tools_invoke(name, args, caller, out)`：

| 调用方 | 入口 | 审计 `caller` |
|---|---|---|
| 命令行 | `tool <名字> [参数]` | `"shell"` |
| 宿主机 Agent | COM1 串口协议（v0.14） | `"agent"` |
| ring 3 程序 | `int 0x80`，syscall 5（v0.16） | `"user"` |

权限判定、确认框、审计记录三段逻辑完全相同：命令行、Agent 协议、ring 3 的 syscall 5 按同一张权限表处理；需要确认时由内核绘制确认框，只认物理键盘的 `y` / `n`；所有调用写进同一条审计日志。详见 [工具与权限](Tools-and-Permissions)、[桥接协议](Agent-Bridge-Protocol)、[用户态与系统调用](User-Mode-and-Syscalls)。

## 已知限制与未实测

| 项目 | 状态 |
|---|---|
| 键盘布局 / 真机键盘 | 只做美式布局；只测过 QEMU 的 i8042 + PS/2，真机 USB 键盘依赖 BIOS 的 USB Legacy 模拟，原生 USB 驱动未做 |
| 纯 UEFI（unified extensible firmware interface）启动 | 没有 VGA 文字模式，需要另做帧缓冲；目前走 BIOS / CSM |
| 行编辑 | 没有历史、没有左右移动光标、没有 Tab 补全、没有回滚缓冲 |
| 颜色 | 只有 16 色文字属性；串口没有颜色 |
| 用户程序的输入与参数 | 演示程序不调 `getkey`，运行期间敲的键排队；`run` 不带参数，`fault` 只认第一个字母 `f`（`cmd_run()` 的判断方式） |

## 来源

- [README.md](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/README.md)：v0.16 命令表、十五行启动日志、版本记录
- [v0.7-keyboard/TEST-RESULTS.md](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.7-keyboard/TEST-RESULTS.md)、[v0.8-shell/TEST-RESULTS.md](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.8-shell/TEST-RESULTS.md)：按键测试、显存快照 22 项检查、`clear` 与滚屏
- [v0.16-usermode/TEST-RESULTS.md](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.16-usermode/TEST-RESULTS.md)：`run` / `run fault` 输出、7 项用户态断言、测试矩阵
- [versions/v0.16-usermode/keyboard.c](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.16-usermode/keyboard.c)、[vga.c](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.16-usermode/vga.c)、[console.c](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.16-usermode/console.c)、[shell.c](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.16-usermode/shell.c)、[kernel.c](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.16-usermode/kernel.c)、[usermode.c](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.16-usermode/usermode.c)、[serial-output.txt](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.16-usermode/serial-output.txt)（原始串口输出）

---

**相关页面**：[架构总览](Architecture) · [中断与异常](Interrupts-and-Exceptions) · [用户态与系统调用](User-Mode-and-Syscalls) · [工具与权限](Tools-and-Permissions) · [感知层](Telemetry)
