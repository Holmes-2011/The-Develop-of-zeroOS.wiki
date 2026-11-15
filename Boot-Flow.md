# 启动流程

> 从 BIOS 把 512 字节加载到 0x7C00，到 C 函数 `kmain()` 接手：引导层的五个阶段、那个会让机器无限重启的缺陷、v0.9 搬到 1MB、v0.15 高半内核，以及 v0.16 把 GDT 扩到 6 项（ring 3 + TSS）；还有 `KERNEL_SECTORS` 和镜像补零的关系。

## 一、起点：BIOS 只给 512 字节

zeroOS 的起点和所有传统 x86 系统一样：上电后 CPU 处于 **16 位实模式**（real mode），基本输入输出系统（basic input/output system, BIOS）只做一件事——把磁盘第一个 512 字节的扇区加载到物理地址 `0x7C00`，然后跳过去执行。这 512 字节必须以下面两字节结尾，否则 BIOS 不认：

```asm
times 510-($-$$) db 0
dw 0xaa55                      ; 引导扇区签名，缺了这个 BIOS 不认
```

`boot.asm` 开头先收拾实模式的基本环境：把 `ds` / `es` / `ss` 归零（这样段地址加偏移正好是物理地址），把栈设在 `0x7C00` 往下长，然后开中断记下 BIOS 传来的启动盘号：

```asm
BITS 16
ORG 0x7c00
start:
    cli                       ; 初始化阶段先关中断，避免半路被打断
    xor ax, ax
    mov ds, ax
    mov es, ax
    mov ss, ax
    mov sp, 0x7c00            ; 栈从引导扇区往下长
    sti

    mov [boot_drive], dl      ; BIOS 进入时会把启动盘号放在 dl 里
```

## 二、为什么引导层必须是汇编

x86 刚上电时：

- **CPU 在 16 位实模式**，而 C 编译器生成的是 32 位保护模式代码，跳进去直接就是非法指令；
- **没有栈约定**——`sp` 没设好之前，`call` / `push` / 局部变量都没有落脚点；
- **没有 C 运行时初始化**——`.bss` 没人清零，全局变量没有初值；
- **没有段寄存器设置**——`ds` / `es` / `ss` 是上电默认值，谁也没替你配；
- **还没有全局描述符表（global descriptor table, GDT）和中断描述符表**，保护模式需要的一切都还不存在。

所以这个阶段 C 帮不上忙。README 的说法是：行业里所有引导层（GRUB、Linux 的 `boot.S`、Windows 的 `bootmgr`）都先用一小段汇编做“开机自检 + 切换到保护模式”，然后再跳进真正的高级语言代码。zeroOS 把汇编限制在两件事上：**把 CPU 从 16 位带到 32 位**、**接管中断**。

## 三、`boot.asm` 的五个阶段

`boot.asm` 是一个 512 字节的 MBR 引导扇区，职责按顺序分成五段：

| 阶段 | 做什么 | 关键常量 / 指令 | 失败时 |
|---|---|---|---|
| 1. 读内核 | 用 LBA 扩展读把内核从磁盘读进低端内存 | `AH=0x42`、DAP、`CHUNK=64` 扇区、`LOAD_SEG=0x1000`（物理 `0x10000`） | 复位磁盘重试 3 次，仍失败打印 `Boot: disk read error` 并 `hlt` |
| 2. 要 E820 地图 | 每次 `int 0x15` 取一条“从哪到哪、什么类型”的记录 | `EAX=0xE820`、`EDX=0x534D4150`（'SMAP'）、`ECX=24`、最多 `E820_MAX=64` 条 | 不支持的 BIOS 直接结束循环；结果条数写 `0x5000`，记录从 `0x5004` 开始 |
| 3. 打开 A20 | 先用 BIOS + 快速 A20（端口 `0x92`），不行再试键盘控制器方式 | `int 0x15 / AX=0x2401`、`out 0x92`、8042 命令 `0xD1` / `0xDF` | `check_a20` 验证失败打印 `Boot: A20 line is off` 并 `hlt` |
| 4. 进保护模式 | 装 GDT、关中断、置 `CR0.PE`、远跳转刷新流水线 | `lgdt [gdt_descriptor]`、`cli`、`mov cr0, eax`、`jmp CODE_SEG:init_pm` | 无法进入则卡死（没有可打印的路径） |
| 5. 复制内核到 1MB | 32 位代码把 `0x10000` 的内核搬到 `0x100000`，然后跳进去 | `rep movsd`、`KERNEL_SECTORS * 512 / 4` | 内存在 A20 关闭时会绕回写坏低端，所以第 3 步必须先过 |

第 2 步要来的 E820（扩展 BIOS 内存地图）放在 `0x5000`，地址约定和 `boot_info.h` 里的 `E820_COUNT_ADDR` / `E820_MAP_ADDR` 一致；C 内核的物理内存管理就靠它知道哪些内存能用。第 1 步按 64 扇区一块读，是因为 BIOS 单次读盘最多 127 个扇区，而且缓冲区不能跨 64KB 边界：

```asm
CHUNK        equ 64             ; 每次读 64 个扇区（32KB）
LOAD_SEG     equ 0x1000         ; 读盘缓冲区：段 0x1000 = 物理地址 0x10000
KERNEL_PHYS  equ 0x100000       ; 内核最终的位置：1MB（必须和 link.ld 一致）
```

## 四、那个缺陷：进保护模式前缺 `cli`

项目最原始的状态（`versions/v0.0.1-bootloader/`，也就是仓库推送前的样子）在 `lgdt` 之后、`mov cr0` 之前**没有关中断**。此刻中断描述符表寄存器里还是实模式的中断向量表（基址 0、长度 `0x3FF`），而保护模式会按“描述符”的格式去解析它——全是垃圾。上电后第一个时钟中断（IRQ0，大约每 55 毫秒一次）一到，CPU 取不到合法中断门，就是**三重故障 → 整机重启**，无限循环。

修法是在 `lgdt` 之后、`mov cr0` 之前补一条 `cli`（`boot.asm` 里地址 `0x25` 正好在 `mov cr0, eax` 之前）：

```text
0x20  lgdt word [0x7caf]
0x25  cli                  ← 新增
0x26  mov eax,cr0
0x2D  mov cr0,eax
0x30  jmp word 0x8:word 0x7cb5
```

注意 `cli` 只屏蔽可屏蔽中断，CPU 异常（除零、缺页……）不受中断标志影响——所以在 C 里的 `idt_install()` 建好 IDT 之前，异常仍然会导致三重故障，这是设计如此。

### 2×2 对照实验

这个缺陷有两个位置都能堵住：**引导层**（进保护模式前）和**入口垫片**（内核第一条指令）。为了搞清楚各自的作用，`versions/v0.0.1-bootloader/TEST-RESULTS.md` 记录了 2×2 对照——内核完全相同，只换这两处。检测方法是启动 1.5 秒后每 100 毫秒读一次 CPU 的 `EIP`，共 25 次：`EIP` 始终停在同一个内核地址说明稳定，在各个 BIOS 地址间乱跳说明在重启循环。

| 组合 | 引导层 | 入口垫片 | 采样到的 EIP 种类 | EIP 落在内核区的比例 | 判定 |
|---|---|---|---|---|---|
| A | 原版（无 `cli`） | 原版（无 `cli`） | **10 种** | **33%** | 在重启 |
| B | 原版（无 `cli`） | 已修（有 `cli`） | 1 种 | 100% | 稳定 |
| C | 已修（有 `cli`） | 原版（无 `cli`） | 1 种 | 100% | 稳定 |
| D | 已修（有 `cli`） | 已修（有 `cli`） | 1 种 | 100% | 稳定 |

结论有两条：原始状态（A）确实会崩，`EIP` 在 10 个地址间跳、只有 33% 时间在内核里；两处 `cli` 任选其一就够了，所以工程里两处都保留是**刻意的双保险**，不是重复代码。测试记录的“教训”一节还提到：第一次只换了引导层、没换入口垫片，测的其实是已经修好的组合 B，两组都 10/10 通过，看起来像“缺陷复现不出来”——只隔离一个变量不够，要隔离到能区分差异为止。

## 五、v0.9：内核从 `0x1000` 搬到 1MB

v0.9 之前，内核被夹在 `0x1000` 和引导扇区 `0x7C00` 之间，最多约 27KB。v0.9 把内核搬到 **1MB（`0x100000`）**，同时改了三件事：

- **LBA 扩展读盘**：改用 `int 0x13 / AH=0x42` 按块读，不再受“柱面 / 磁头 / 扇区”几何限制。以前一次读 40 个扇区在软盘几何（每道 18 扇区）的 BIOS 上会失败。
- **多一步复制**：实模式只能访问 1MB 以内，BIOS 读盘也只能读到 1MB 以内。所以先把内核读到 `0x10000`，进保护模式之后再 `rep movsd` 到 `0x100000`。
- **要 E820**：同一版加了内存地图，物理内存管理靠它知道哪些内存可用；`KERNEL_SECTORS` 从 40 提到 128。

内核自己的 GDT 和 16KB 栈也在这时由 `entry.asm` 建立，不再依赖引导扇区那块内存。（v0.16 起 `gdt.c` 会在 `paging_init()` 之后把这张 3 项段表重建成 6 项，见第七节。）

## 六、v0.15：高半内核怎么进

v0.15 的高半内核有个别扭之处：**链接地址和加载地址不是一个**。内核链接到虚拟地址 `0xC0100000`（3GB + 1MB），但物理上仍加载到 1MB。`link.ld` 用 `AT(...)` 让每个段的加载地址 = 虚拟地址 − `0xC0000000`：

```text
ENTRY(_start)
KERNEL_VBASE = 0xC0000000;

SECTIONS
{
    . = KERNEL_VBASE + 0x100000;

    .text : AT(ADDR(.text) - KERNEL_VBASE) {
        KEEP(*(.text.entry))    /* 必须最靠前，保证物理 0x100000 就是 _start */
        *(.text*)
    }
    ...
}
```

`elf_to_bin.py` 按加载地址（`p_paddr`）排布纯二进制，所以 `boot.asm` 把内核复制到 1MB 时，落在物理地址上的就是正确的内容。进入高地址的活由 `entry.asm` 完成，顺序是：

1. `cli`；
2. 清 `.bss`——此时分页还没开，引用符号都要减去 `KERNEL_VBASE` 得到物理地址；
3. 建一张临时页表：1024 项 × 4KB = 物理 0 ~ 4MB，页目录第 0 项（虚拟 `0 ~ 4MB`，恒等映射）和第 768 项（虚拟 `0xC0000000 ~ +4MB`）都指向同一张页表；
4. 把页目录物理地址写 `cr3`，置 `CR0.PG` 打开分页；
5. 用**绝对跳转**跳到高地址（相对跳转会停在物理地址那一侧），再装内核自己的 GDT、重载段寄存器；
6. 把 16KB 内核栈填成固定图案、设好 `esp`，最后 `call kmain`。

第 3 步的临时页表只是过桥：`paging_init()` 之后会建完整的页表并换掉 `CR3`，那张恒等映射（0 ~ 4MB）随之消失。

## 七、v0.16：GDT 扩到 6 项（ring 3 + TSS）

v0.15 之前段表一直够用：`boot.asm` 自带 3 项（空描述符 + ring 0 代码 / 数据），`entry.asm` 里还有一份 3 项的副本；内核只用 ring 0，两个段选择子 `0x08`（代码）/ `0x10`（数据）就够了。v0.16 要跑 ring 3 程序，段表得再加三项，于是搬进 C 文件 `gdt.c`，由 `gdt_init()` 在 `paging_init()` 之后重建：

| # | 选择子 | 内容 | access / gran | 说明 |
|---|---|---|---|---|
| 0 | `0x00` | 空描述符 | `0x00` | CPU 要求第 0 项必须全零 |
| 1 | `0x08` | ring 0 代码 | `0x9A` / `0xCF` | 4GB 平坦，和以前完全一样 |
| 2 | `0x10` | ring 0 数据 | `0x92` / `0xCF` | 4GB 平坦，和以前完全一样 |
| 3 | `0x18` | ring 3 代码 | `0xFA` / `0xCF` | `FA` = 存在 + DPL 3 + 代码 + 可读；用户态用 `0x1B`（带 RPL 3） |
| 4 | `0x20` | ring 3 数据 | `0xF2` / `0xCF` | DPL 3；用户态用 `0x23` |
| 5 | `0x28` | 32 位 TSS | `0x89` / 界限 103 | 存在 + DPL 0 + 类型 9（可用 32 位 TSS） |

`0x08` / `0x10` 保持不变是有意的：IDT 里的门、`isr_common_stub` 里的 `mov ax, 0x10` 全都不用动。

第 5 项是**任务状态段**（task state segment, TSS），32 位下它最重要的用途是**栈切换**：ring 3 的代码通过 `int 0x80` 或异常进入 ring 0 时，CPU 从 TSS 的 `ss0:esp0` 取内核栈，而不是继续用用户栈。`gdt_init()` 里：

```c
memset(&tss, 0, sizeof(tss));
tss.ss0  = SEG_KDATA;      /* 0x10：切回 ring 0 用内核数据段 */
tss.iomap = sizeof(tss);   /* 偏移 104 > 界限 103：没有 I/O 位图，ring 3 不能读写端口 */
```

`esp0` 在每次进用户态之前由 `tss_set_esp0()` 写进去，指向 `usermode.c` 里一块独立的 **8KB 系统调用栈**的栈顶。不能借主循环的栈：进用户态时 `shell_run()` → `usermode_run()` → `user_enter()` 的栈帧还在下面活着，在它顶上压 iret 现场会把它们覆盖掉。

最后 `gdt_flush()`（在 `usermode_asm.asm` 里）执行 `lgdt` 并重装段寄存器，`gdt.c` 再用 `ltr` 把 TSS 装进任务寄存器（`ltr %%ax`，选择子 `0x28`）。启动日志的第 9 行 `user mode: ring 3 segments + TSS ready` 就是这一步的产物——它在 paging 之后、kernel heap 之前，是十五行日志里 v0.16 才有的那一行。

## 八、`KERNEL_SECTORS` 与镜像补零

`KERNEL_SECTORS` 是“引导层要读多少个扇区的内核”这个数，只维护一处：`Makefile` 里定义，用 `nasm -DKERNEL_SECTORS=...` 传给 `boot.asm`（`boot.asm` 里另有一个单独汇编时的默认值）。当前值是 **256 扇区 = 131,072 字节 = 128KB**（v0.13：内核到了 57KB，64KB 不够了）。v0.16 的内核真实代码 **71,340 字节**（Makefile 构建时打印“内核 N 字节 + 补齐 = 131072 字节”），128KB 还绰绰有余。`boot.asm` 对它有上限检查：

```asm
%if KERNEL_SECTORS > 1150
%error "KERNEL_SECTORS 太大：0x10000 起的读盘缓冲区不能碰到 0x9FC00（EBDA，BIOS 的数据区）"
%endif
```

补零发生在两层：

- `Makefile` 把 `kernel.bin` 补零到 `KERNEL_SECTORS × 512` 字节（当前 128KB），末尾不够的用 `dd` 补零；
- 再把 512 字节引导扇区 + `kernel.bin` 拼成 `build/os-image.bin`，并补到 `IMAGE_MIN_BYTES = 524288`（512KB）。

补零到 512KB 不是为了引导层（它只读前 256 个扇区），而是为了兼容 AHCI/SATA 控制器：现代 QEMU 的 `-M q35` 和现代真机都走 AHCI，SeaBIOS 要按容量推算磁盘几何，盘太小会推算失败，于是认为“这不是一块可启动的盘”，连引导扇区都不载入——表现是静默黑屏，一个报错都没有。仓库实测阈值是 **≤ 256KB 失败、≥ 512KB 成功**，补零后 `pc` 成功 15/15、`q35` 成功 15/15。README 的兼容性一节已按实测修正为：镜像实际内容 **131,584 字节**（512 字节引导扇区 + 131,072 字节内核），再补零到 **524,288 字节**。

另一点容易看混：README 的兼容性一节已经写明，`boot.asm` 从 v0.9 起读盘就是 **LBA 扩展读（`AH=0x42`）**，不再依赖柱面 / 磁头 / 扇区几何；同时说明补零解决的是“BIOS 肯不肯把这块盘当成可启动的盘”，LBA 解决的是“容量与几何寻址”，两件事互不替代——单改读盘方式修不了 q35 的启动问题，因为 AHCI 拒绝启动时引导扇区压根没被执行，里面写什么都没关系。

## 九、汇编的取舍

README 的说法是“汇编部分加起来不到 300 行”。按 v0.16 源码统计（去掉注释与空行）：`boot.asm` 201 行、`entry.asm` 76 行，两者合计 277 行；再加上中断入口 `isr.asm`（104 行）和 XMM 测试 `simd_test.asm`（28 行），以及 v0.16 用户态部分 `usermode_asm.asm`（45 行）、`userprog.asm`（118 行）、`userfault.asm`（11 行）、`userbin.asm`（8 行），合计约 591 行（README 写作“约 590 行”）。“不到 300 行”准确对应的是**引导层**（`boot.asm` + `entry.asm`），其余都是后来按需加的。

结论一致：汇编只做 C 做不了的三件事——把 CPU 从 16 位带到 32 位、接管中断入口、ring 3 的进出（`usermode_asm.asm` 的 `user_enter` / `user_resume` / `gdt_flush`）。`userprog.asm` / `userfault.asm` 虽然是汇编，但那是被内核当数据嵌进去、在 ring 3 里跑的用户程序，不属于内核。内存管理、用户态分发、文件系统这些功能都在 `kernel.c` 一侧用纯 C 写；这也是为什么内核汇编的代码量能一直压在几百行以内。

## 参考来源

- 仓库 README（原理、兼容性、缺陷记录、版本记录）：https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/README.md
- 当前引导扇区：https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.16-usermode/boot.asm
- 32 位入口：https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.16-usermode/entry.asm
- 链接脚本：https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.16-usermode/link.ld
- 构建脚本：https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.16-usermode/Makefile
- GDT / TSS（v0.16）：https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.16-usermode/gdt.c
- ring 3 进出（v0.16）：https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.16-usermode/usermode_asm.asm
- 2×2 对照实验：https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.0.1-bootloader/TEST-RESULTS.md
- v0.9 内存管理测试记录：https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.9-memory/TEST-RESULTS.md
- v0.15 高半内核测试记录：https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.15-highhalf/TEST-RESULTS.md
- v0.16 测试记录：https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.16-usermode/TEST-RESULTS.md

---

**相关页面**：[架构总览](Architecture) · [中断与异常](Interrupts-and-Exceptions) · [内存管理](Memory-Management) · [用户态与系统调用](User-Mode-and-Syscalls)
