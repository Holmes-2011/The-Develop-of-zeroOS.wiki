# 中断与异常

> zeroOS 如何从“异常就静默重启”走到“异常可捕获、硬件中断可分发、用户态异常只杀程序”：IDT 的 256 项、isr.asm 的入口桩、v0.16 的 `int 0x80` 系统调用门与 ring 3 故障处理、PIC 重映射与 PIT 时钟，以及那个把 17/21/29/30 号异常错误码搞错的修正。

## 一、两套表：实模式的中断向量表 vs 保护模式的 IDT

同一块内存，在实模式和保护模式下会被 CPU 用完全不同的格式解释：

| | 实模式中断向量表（interrupt vector table, IVT） | 保护模式中断描述符表（interrupt descriptor table, IDT） |
|---|---|---|
| 位置 | 固定基址 `0` | 由 `IDTR` 寄存器指向，可在任意位置 |
| 每项大小 | 4 字节（16 位偏移 + 16 位段） | 8 字节（偏移低 16 位、段选择子、属性、偏移高 16 位） |
| 项数 | 256 项，`0x400` 字节 | 最多 256 项，256 × 8 = 2KB |
| 谁来建 | BIOS 在实模式启动阶段填好 | 操作系统自己填（zeroOS 在 `idt.c::idt_install()`） |

`versions/v0.0.1-bootloader/` 的缺陷正是撞在这上面：进保护模式前 `lgdt` 只设了段表、没有 `lidt`，`IDTR` 里还是实模式的 IVT（基址 0、长度 `0x3FF`）。保护模式按“描述符”格式解析它，取到的门要么“不存在”，要么段选择子非法；上电后第一个时钟中断（IRQ0，约每 55 毫秒一次）一到就 #GP，没有合法门接住，升级成双重故障（#DF）后仍然没有——**三重故障，整机重启**。`versions/README.md` 的缺陷总表把它列为第 1 条：实测 `EIP` 在 10 个地址间乱跳，只有 33% 时间在内核里。

`boot.asm` 现在的做法是：进保护模式之前 `cli` 关中断，等 C 里的 `idt_install()` 建好自己的 IDT，再按需要重新开中断。`cli` 只屏蔽可屏蔽中断，CPU 异常不受它影响——所以“IDT 建好之前不能出异常”仍然是设计约束。

## 二、IDT：256 项，注册 0~47 再加 0x80

`idt.c` 的 `idt_install()` 先把 256 项全部清零，再注册 0~47 号门，v0.16 又加了 0x80 号系统调用门：

```c
static struct idt_entry idt[IDT_ENTRIES];   /* IDT_ENTRIES = 256 */
...
idtp.limit = sizeof(struct idt_entry) * IDT_ENTRIES - 1;
idtp.base  = (unsigned int) &idt;

for (i = 0; i < IDT_ENTRIES; i++) {
    idt_set_gate((unsigned char) i, 0, 0, 0);   /* 先全部清零 */
}

/* 0x08 = GDT 里的代码段选择子；0x8E = 存在 + ring0 + 32位中断门 */
idt_set_gate(0, (unsigned int) isr0, 0x08, 0x8E);
...                                            /* 0~31：CPU 异常 */
idt_set_gate(32, (unsigned int) irq0, 0x08, 0x8E);
...                                            /* 32~47：重映射后的硬件中断 */

/* v0.16：0x80 系统调用门。0xEE = 存在 | DPL3 | 32 位中断门——唯一允许 ring 3 进来的门 */
idt_set_gate(0x80, (unsigned int) isr_syscall, 0x08, 0xEE);

idt_flush((unsigned int) &idtp);               /* isr.asm 里的一条 lidt */
```

这里有两个有意的选择：

- **只注册 0~47，再加一个 0x80**：0~31 是 CPU 保留给异常的号，32 号起是（重映射后的）硬件中断号；v0.16 需要一条用户态能主动进内核的通道，所以额外注册 0x80。其余未注册的号留在表里、指向 0，触发了不会跑到随机地址，但也不会被正常处理。
- **门类型分两种**：0~47 号用 `0x8E`（存在位 + ring 0 + 32 位中断门），跟以前一样；只有 0x80 用 `0xEE`（存在位 + **DPL 3** + 32 位中断门）。`int n` 受 DPL 检查，ring 3 只能进 DPL=3 的门，所以 0x80 是用户态**唯一**的主动入口。

`idt_ptr` 是 `lidt` 要的 6 字节结构（2 字节 limit + 4 字节 base），`idt_flush()` 在 `isr.asm` 里实现。

## 三、`isr.asm`：把现场“统一格式化”

CPU 触发异常时会自己往栈上压一些东西，有的异常还会多压一个错误码；这个时机 C 函数接管不了，所以必须先用汇编把栈整理成统一布局，再交给 C。`isr.asm` 用两个宏做到这一点：

```asm
%macro ISR_NOERRCODE 1      ; 不压错误码的异常：手动压一个 0 占位
isr%1:
    cli
    push dword 0
    push dword %1
    jmp isr_common_stub
%endmacro

%macro ISR_ERRCODE 1        ; CPU 会自己压错误码的异常：不用再压
isr%1:
    cli
    push dword %1
    jmp isr_common_stub
%endmacro
```

0~31 号异常每个都有一个入口桩，0~15 号 IRQ 也有入口（宏 `IRQ`，压入的中断号是 **32~47**，不是 0~15）。所有入口最后都跳到同一个 `isr_common_stub`：

```asm
isr_common_stub:
    pusha                    ; 保存全部通用寄存器
    cld                      ; C 要求进入函数时 DF=0
    mov ax, ds
    push eax                 ; 保存数据段选择子
    mov ax, 0x10             ; 切到内核数据段
    mov ds, ax
    mov es, ax
    mov fs, ax
    mov gs, ax

    push esp                 ; 把现场结构体的地址当参数传给 C
    call isr_handler
    add esp, 4

    pop eax                  ; 换回原来的数据段选择子
    mov ds, ax
    mov es, ax
    mov fs, ax
    mov gs, ax

    popa
    add esp, 8               ; 跳过之前压的错误码和中断号
    iret                     ; 恢复 EFLAGS（含中断标志），不需要也不应该在这里 sti
```

v0.16 的 `int 0x80` 入口 `isr_syscall` 也复用同一套现场：压一个占位的错误码、压中断号 `0x80`，然后跳进 `isr_common_stub`。从 ring 3 进来时 CPU 已经按 TSS 的 `esp0` 换过内核栈，SS / ESP 也在返回帧里，所以 C 那边看到的 `struct registers` 布局完全不变：

```asm
global isr_syscall
isr_syscall:
    push dword 0             ; 占位的错误码，保持和异常入口相同的栈布局
    push dword 0x80
    jmp isr_common_stub
```

`kernel.c` 里的 `isr_handler(struct registers *regs)` 用 `regs->int_no` 和 `regs->cs` 决定走哪条路，v0.16 的顺序是：`int_no == 0x80` → 系统调用分发；`int_no < 32` 且 `CS.RPL == 3` → 用户态故障（只杀程序）；`int_no < 32` → 内核自己异常，打印现场后安全停机；`>= 32` → 硬件中断（真实 IRQ 号 = `int_no - 32`），处理完必须发 EOI。后两条和以前一样，前两条是 v0.16 新增的。

## 四、v0.16：`int 0x80` 系统调用

用户态没有别的主动进内核通道：GDT 里 ring 3 段只能跑用户代码，端口 I/O 被 TSS 的 I/O 位图挡住，唯一合法的主动入口是 0x80 号门。约定是 **EAX 放调用号，EBX / ECX / EDX / ESI 放参数，返回值回 EAX**：

| 号 | 名字 | 参数 | 返回 |
|---|---|---|---|
| 1 | `exit` | `ebx` = 退出码 | 不返回，程序结束 |
| 2 | `write` | `ebx` = 用户缓冲区，`ecx` = 长度 | 写出的字节数；指针非法返回 -1 |
| 3 | `getkey` | — | 一个字符；没按键返回 -1 |
| 4 | `uptime` | — | 开机毫秒数 |
| 5 | `tool` | `ebx` = 名字，`ecx` = 参数，`edx` = 输出缓冲，`esi` = 容量 | 工具结果码（0 = ok）；审计里 `caller = "user"` |
| 6 | `sleep` | `ebx` = 毫秒 | 0 |

分发在 `usermode_syscall()`（`usermode.c`）里，本质是一个 `switch (regs->eax)`。`write` / `tool` 拿到的用户指针必须先过 `user_ok()`：先查范围（在用户代码 / 栈区间内、加法不溢出），再逐页查 `paging_user_mapped()`；不合法就返回 -1，绝不让内核替用户态去碰非法地址。`sleep` 里要临时 `sti; hlt; cli`——从 DPL=3 的中断门进来时 IF 已被 CPU 清掉，不开中断的话 `hlt` 永远醒不来。细节见 [用户态与系统调用](User-Mode-and-Syscalls)。

## 五、v0.16：ring 3 的异常只杀程序

v0.15 及以前，内核态 CPU 异常（除了按需分页区自己补页的缺页）都走到“打印现场 + `system halted.`”。v0.16 有了用户态，规则要分特权级看——`isr_handler` 在 `int 0x80` 之后先判一次，条件只有两个：**异常号 < 32**（是 CPU 异常，不是 32~47 的硬件中断）、**CS 的 RPL = 3**（确实从用户态来）：

```c
if (regs->int_no < 32 && (regs->cs & 3) == 3) {
    if (usermode_active()) { usermode_fault(regs); return; }
}
```

`usermode_fault()` 记下异常号和 EIP，清掉 `active`，再调 `user_resume()`：`user_enter` 进 ring 3 前把内核现场（`ebp` / `ebx` / `esi` / `edi`）存在 `kernel_resume_esp`，`user_resume` 恢复它并 `ret` 回 `usermode_run()`。用户页随后解除、物理页还回分配器，屏幕打出 `[user] program killed: Page Fault at EIP 0x00400011`，回到 `zeroOS>`。

硬件中断（32~47）从 ring 3 来**不算故障**：不满足“异常号 < 32”，照常走 IRQ 分发——所以程序跑着的时候时钟、键盘、串口都正常，`run` 才能打印 `uptime`、能 `sleep` 而不被杀。限制是还没有调度器：一次只能跑一个程序，程序死循环时 shell 只能等（v0.17 做抢占）。

| 场景 | v0.15 及以前 | v0.16 |
|---|---|---|
| 内核态 CPU 异常（除零、#GP、不在按需区的缺页） | 打印现场 + 停机 | 不变：仍停机 |
| ring 3 CPU 异常（缺页、非法指令……） | 不存在 ring 3 | 只杀程序，打印异常名与 EIP，回 shell |
| ring 3 读内核地址 `0xC0000000` | — | 内核页无 USER 位 → #PF（protection violation）→ 程序被杀 |
| 硬件中断在 ring 3 执行期间到来 | — | 照常分发，不算故障 |

## 六、错误码踩坑：17/21/29/30

哪些异常会让 CPU 多压一个错误码，是有明确清单的。`isr.asm` 的注释和 v0.5.1 的修正一起记录了这个问题：

```text
压错误码的向量（必须用 ISR_ERRCODE）：8, 10, 11, 12, 13, 14, 17, 21, 29, 30
不压的（用 ISR_NOERRCODE）：其余全部
```

上游 v0.5 把 17（#AC 对齐检查）、21（#CP 控制保护）、29（#VC VMM 通信）、30（#SX 安全异常）都当成“无错误码”，于是 CPU 已经压了错误码、入口桩又手工压了一个 0，栈上多出 4 字节，`struct registers` 整体错位，C 里读到的 `eip` / `cs` / `err_code` 全不是真实值。以前异常处理不返回，所以暂时无害；v0.16 起要“杀掉出错程序”，`iret` 会从错误的位置弹出返回地址，这处错位就不能留。

v0.5.1 把四条宏改成 `ISR_ERRCODE`，并复测了没被误改的 18 / 20 / 28（仍压 2 个 dword）。证据等级要分清：**依规范**——依据 Intel SDM Vol.3A 6.3.1 / AMD APM Vol.2 8.4.2 的异常表，17 号 #AC 的对齐检查 QEMU 未实现，4 种 CPU 型号都触发不出来，**本机无法实测**；**已实测**——反汇编逐个核对压栈指令，32 个异常向量全扫 32/32，真实 #GP 的错误码路径 `err=0x44 eip=0x1DD1 cs=0x08` 与修复前逐位一致。

## 七、PIC 重映射：0~15 → 32~47

BIOS 默认把 8259 PIC 的 IRQ0~7 映到中断号 8~15，正好和 CPU 异常撞车（比如 IRQ0 定时器会撞上 8 号“双重故障”）。`pic_remap(0x20, 0x28)` 把主片挪到 32 号、从片挪到 40 号：

```c
outb(PIC1_COMMAND, ICW1_INIT | ICW1_ICW4);   /* 0x11：开始初始化 */
outb(PIC2_COMMAND, ICW1_INIT | ICW1_ICW4);
outb(PIC1_DATA, (unsigned char) offset1);    /* 主片中断号从 32 开始 */
outb(PIC2_DATA, (unsigned char) offset2);    /* 从片中断号从 40 开始 */
outb(PIC1_DATA, 4);                          /* 从片挂在主片的 IRQ2 线上 */
outb(PIC2_DATA, 2);                          /* 从片的级联编号是 2 */
outb(PIC1_DATA, ICW4_8086);
outb(PIC2_DATA, ICW4_8086);
outb(PIC1_DATA, mask1);                      /* 恢复原来的屏蔽字 */
outb(PIC2_DATA, mask2);
```

重映射只改“中断号”，不改变“哪些中断是开的”——函数先把两片 PIC 的屏蔽字读出来、结束后原样写回。启动时 `kmain()` 的顺序是 `pic_remap()` → `pic_mask_all()` → 需要哪条线再 `pic_unmask_irq()`：IRQ0 在 `pit_init(100)` 之后放开，IRQ1 在 `keyboard_init()` 之后，IRQ4 在 `bridge_init()` 之后（v0.14）。

处理完一个中断必须发 EOI，否则 PIC 认为这条线一直没处理完、之后再也收不到新中断。从片来的中断（IRQ ≥ 8）要给从片和主片各发一次。`pic_unmask_irq()` 放开从片上的线时，会顺带放开主片级联用的 IRQ2。

## 八、伪中断：IRQ7 / IRQ15

中断线在 CPU 应答前就撤销时，PIC 只好报一个最低优先级的号——主片是 IRQ7、从片是 IRQ15。伪中断**不能照常发 EOI**，否则会把别的正在服务的中断“确认”掉。`pic_is_spurious()` 读 PIC 的 ISR（In-Service Register，正在服务中的中断）判断：IRQ7 看主片 ISR 的 bit 7，没置位就是伪中断、直接返回；IRQ15 看从片 ISR 的 bit 7，这时主片确实转发过一次 IRQ2，所以**只给主片发 EOI**。这一步是 v0.6.1 加的。QEMU 不会产生伪中断，所以只能确认正常 IRQ0 路径不受影响（tick 频率不变），伪中断分支按 8259A 手册与 OSDev 通行做法实现——**未实测**。

## 九、PIT：100 Hz 与 tick 计数

`pit.c` 把 8253/8254 的通道 0 设成 100 Hz：基准频率 `1193182 Hz`，分频值 `1193182 / 100 = 11931`，命令字 `0x36`（通道 0、先低字节后高字节、方式 3、二进制），然后往端口 `0x40` 写两次：

```c
divisor = PIT_BASE_HZ / frequency;   /* 1193182 / 100 = 11931 */
outb(PIT_COMMAND, 0x36);
outb(PIT_CHANNEL0, (unsigned char)(divisor & 0xff));
outb(PIT_CHANNEL0, (unsigned char)(divisor >> 8));
```

每个 IRQ0 让 `ticks` 加一（`pit_tick()`），所以一个 tick 是 `10` 毫秒。`isr_handler` 在 `irq == 0` 时先 `pit_tick()`，再 `tel_timer_tick()`——后者按**时间**（而不是按中断次数）判断是否到了 `TEL_PERIOD_MS = 100` 毫秒，到了就给所有感知计数器拍一次快照。实测证据：v0.6 的测试是 10.5 秒出现 10 行 tick；v0.16 的串口输出里是 `uptime: 0.67 s (clock: tsc; 62 timer interrupts)`。

注意 `uptime` 从 v0.10.1 起用 TSC 计时，不再数时钟中断（满负荷时数中断会丢，实测最多慢 19%）；PIT tick 仍然是调度和采样意义上的时间基准，`time.c` 在没有 TSC 的机器上会退回 `pit_ticks() * 10`。

## 十、中断入口 `cld`

v0.6.1 在 `isr_common_stub` 里加了 `cld`：被打断的代码可能刚好把方向标志（DF）设成 1，而 C 的调用约定要求进入函数时 DF=0（字符串指令往高地址走）。不清掉的话，中断处理程序里的 `memcpy` / `memset` 类操作会往反方向写。`iret` 会把原来的 EFLAGS 恢复回去，所以不需要在返回前再 `std`。另外，v0.13.2 的全量复审把“中断返回前多余的 `sti`”去掉了（复审记录第 ⑨ 条）——`iret` 本来就会恢复中断标志，多写一条反而可能在错误的时机打开中断。现在 `isr_common_stub` 的结尾只有 `popa`、`add esp, 8` 和 `iret`。

## 十一、怎么实测 IDT 真的生效

最直接的办法：在 `kernel.c` 的 `kmain()` 里把 `int $0x0` 那行注释取消，重新编译运行。正常情况下终端会多打印一行（README 记录的样例）：

```text
zeroOS kernel: CPU exception -> Division By Zero at EIP 0x0000131A
system halted.
```

然后安全停机，而不是像没有 IDT 时那样静默三重故障重启。`kernel.c` 源码里保留着这行注释和说明，位置在 `kmain()` 末尾、`shell_run()` 之前。这个测试留下了两条实测记录：**v0.6.1** 异常路径打印 `Division By Zero` 后安全停机，之后不再有 tick——说明异常确实被接住、没有把机器打重启；**v0.5.1** 真实 #GP 走了一遍错误码路径，`err=0x44 eip=0x1DD1 cs=0x08`，32 个异常向量全扫 32/32。

v0.16 之后多了一条更日常的实测：`run fault` 在 ring 3 里读 `0xC0000000`，内核打印 `[user] program killed: Page Fault at EIP 0x00400011` 后回到 shell，整机继续跑；随后 `memtest` 仍是 26/26（用户页都收回来了）。

## 十二、异常信息显示：v0.8 起屏幕红字

异常处理函数把同一份信息写屏幕和串口：屏幕给人看，串口给测试和调试看。`isr_handler` 先 `console_set_color(VGA_LIGHT_RED)`，打印异常名和 `EIP`；如果是 14 号缺页（#PF），还会从 `CR2` 取出访问地址，按错误码说明是读还是写、是权限违规还是页没映射，地址小于 `0x1000` 时补一句 `-- null pointer?`。最后打印 `system halted.` 并 `hlt` 死循环。v0.8 之前异常信息只在串口；v0.8 加了屏幕文字输出之后，屏幕上也会用红字显示同样的内容。这也是为什么 `make shot` 能直接读显存核对异常画面。

## 十三、IRQ4：串口接收（v0.14）

串口原本只发送（轮询），v0.14 为了桥接协议加了接收中断：波特率从 38400 提到 **115200**（8N1），由协议文档规定；`serial_enable_rx()` 写 IER 的 bit 0，只开“收到数据”中断；`serial_irq()` 在中断里把 FIFO 里所有已到的字节搬进 1024 字节环形缓冲区（单写单读，不用锁），满了就丢掉新字节并计数，不覆盖没读的；`isr_handler` 里 `irq == 4` 时调 `serial_irq()`，`bridge_init()` 之后才 `pic_unmask_irq(4)`。这样宿主机 Agent 通过 COM1 发来的 hello / call / verdict 就能进内核，由主循环在空闲时按行处理。协议细节见 `docs/agent-bridge-protocol.md`。

## 十四、中断不破坏 XMM

设计前提：**所有中断处理程序都用 `-mno-sse` 编译，不碰 XMM 寄存器**，所以 SSE 计算被中断打断后，回来时 XMM 原封不动，中断入口不需要保存 / 恢复 XMM。这不是空口约定：

- `Makefile` 把核心代码（含全部中断处理程序）用 `-mno-mmx -mno-sse -mno-sse2 -mno-avx -mno-80387` 编译，链接后再用 `objdump` 扫描，核心代码里出现浮点 / MMX / SSE 指令就构建失败；
- `simd_test.asm` 做实测：往 `xmm0 ~ xmm7` 装入已知值，然后 `sti; hlt` 等 30 次时钟中断，再把 8 个寄存器存出来，由 C 代码逐个比对；
- `mathtest` 的 12 项里有一项 `xmm0-7 survive 30 timer interrupts`，实测通过（QEMU，32MB）。

CPU 不支持 SSE2 时（比如 486），`cpu.c` 不会开启浮点，启动日志会打印关闭提示，浮点相关的自检相应关闭——v0.15 的记录里 486 配置的结论是“浮点按预期关闭”。

## 参考来源

- 仓库 README（原理、缺陷记录、版本记录）：https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/README.md
- IDT 实现：https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.16-usermode/idt.c
- 中断入口：https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.16-usermode/isr.asm
- PIC 重映射与伪中断：https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.16-usermode/pic.c
- PIT：https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.16-usermode/pit.c
- 中断分发与 ring 3 故障判断：https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.16-usermode/kernel.c
- 系统调用分发：https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.16-usermode/usermode.c
- v0.0.1 三重故障 2×2 对照：https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.0.1-bootloader/TEST-RESULTS.md
- v0.5.1 错误码分类修正：https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.5.1/TEST-RESULTS.md
- v0.6.1 底层修正：https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.6.1/TEST-RESULTS.md
- v0.14 桥接协议测试记录：https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.14-bridge/TEST-RESULTS.md
- v0.16 测试记录：https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.16-usermode/TEST-RESULTS.md

---

**相关页面**：[架构总览](Architecture) · [启动流程](Boot-Flow) · [内存管理](Memory-Management) · [用户态与系统调用](User-Mode-and-Syscalls)
