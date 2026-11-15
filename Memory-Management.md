# 内存管理

> 从 BIOS 给的 E820 地图到 4KB 物理页位图、两级分页、v0.16 的用户地址空间（代码 4MB 起、栈 8MB 顶）、0xF0000000 的内核堆和 0xF8000000 的按需分页区：zeroOS 怎么把 32 位地址空间安排明白，以及 26 项 `memtest` 各查什么。

## 一、E820 → 物理页位图

内存管理的起点是引导层向 BIOS 要来的 **E820 内存地图**：引导扇区每调一次 `int 0x15 / EAX=0xE820` 拿到一条“从哪到哪、什么类型”的记录，最多 64 条，每条 24 字节。结果放在固定地址，`boot_info.h` 里写着约定：

```c
#define E820_COUNT_ADDR 0x5000   /* 一个 16 位整数：BIOS 报了几条 */
#define E820_MAP_ADDR   0x5004   /* 每条 24 字节，最多 E820_MAX 条 */
#define E820_MAX        64

#define E820_USABLE 1             /* 只有类型 1 是可以随便用的内存 */
```

记录里的地址和长度都是 64 位的，拆成 `base_lo/base_hi`、`len_lo/len_hi` 两半；`type` 为 1 表示可用（2 保留、3 ACPI 可回收、4 ACPI NVS、5 坏内存）。v0.15 起内核访问这两个物理地址要经 `P2V()` 换算成虚拟地址。

`pmm.c` 用**一张位图**管理物理页：每一页（4KB）对应 1 个比特，1 = 已占用 / 不可用，0 = 空闲。初始化分四步：

1. 扫描 E820，用最高的可用地址决定位图多大（`total_frames = max_addr / 4096`）；E820 里超过 768MB 的部分先裁掉（v0.15 起物理内存直接映射窗口只有 768MB 宽，`PHYS_LIMIT = 0x30000000`）。
2. 位图紧跟在内核末尾（`__kernel_end`，4KB 对齐），先把所有位标成“占用”。
3. 把 E820 标为可用的页放开（向内取整：不完整的页不要）。
4. 再收回不能给别人用的：E820 里标成保留的（记录可能重叠，规范要求以“保留”为准）、1MB 以下全部、内核本身 + 位图。

分配用 `search_hint` 记住上次找到的位置，不用每次从头扫；碰到整 32 页都满的字直接跳过。返回的是**物理地址**，`0` 用来表示失败——因为页 0 永远在 1MB 以下的保留区里，不会被分配出去。释放时会检查对齐、范围、是否低于 `bitmap_end`（内核占用区），并检测重复释放。

两个实现细节值得记一笔：

- **64 位数不用除法**：`start >> 12` 就是除以 4096。裸机内核没有 `__udivdi3`，64 位除法会被编译器变成对它的调用，所以一律用移位。
- **一致性检查**：`pmm_check()` 重新数一遍位图里的空闲页，和 `free_pages` 计数器比，不一致返回 -1。工具层的 `pmm_check` 诊断工具用的就是它。

## 二、地址空间布局（v0.15 起，v0.16 用上低 3GB）

v0.15 之前内核是恒等映射（虚拟 = 物理），0 ~ 3GB 全被内核占了，用户态没地方放。高半内核把布局改成下面这样；v0.16 起低 3GB 里真的放进了一个用户程序：

```text
0x00000000 ~ 0xBFFFFFFF  用户态（v0.16）：代码从 4MB 起，栈顶在 8MB；第 0 页永远不映射
0xC0000000 ~ 0xEFFFFFFF  物理内存直接映射：虚拟 = 物理 + 0xC0000000，最多 768MB
                         内核本身在 0xC0100000（物理 1MB）
0xF0000000 ~ 0xF7FFFFFF  内核堆（heap.h，最多 128MB）
0xF8000000 ~ 0xFBFFFFFF  按需分页区（demand.h，64MB）
0xFC000000 ~ 0xFFFFFFFF  留着（memtest 用 0xFC000000 测映射）
```

两个宏把“物理地址”和“能直接访问的指针”分开：

```c
#define KERNEL_VBASE 0xC0000000U
#define P2V(p) ((void *) ((unsigned int) (p) + KERNEL_VBASE))   /* 物理 → 可访问的虚拟 */
#define V2P(v) ((unsigned int) (v) - KERNEL_VBASE)              /* 只对直接映射区有效 */
```

所有原本直接拿物理地址当指针用的地方——页表、按需分页清零、物理页自检、显存、E820 地图、位图——v0.15 起都改成经 `P2V()` 访问。

## 三、用户地址空间（v0.16）

用户态的两个边界写在 `usermode.h` 里，和内核的 768MB 窗口完全分开：

```c
#define USER_CODE_BASE 0x00400000U   /* 4MB：用户代码从这里开始 */
#define USER_STACK_TOP 0x00800000U   /* 8MB：用户栈顶，栈从 8MB 往下长 */
```

一次只能跑一个程序（还没有调度器）。`usermode_run()` 拿到一段内嵌的裸二进制后：

1. 代码页数 = `(len + 4095) / 4096`，栈固定一页 4KB，位置是 `USER_STACK_TOP - 4096`；
2. 每页 `pmm_alloc_page()` 拿物理页，再用 `paging_map(va, pa, PAGE_PRESENT | PAGE_WRITABLE | PAGE_USER)` 映射到 4MB 起的虚拟地址；任何一页失败就回收已经映射的那部分；
3. 把 `userbin.asm` 嵌进内核只读区的程序字节复制到 4MB 起，`tss_set_esp0()` 设好系统调用栈，`user_enter()` 进 ring 3；
4. 程序退出或被异常杀掉后，`unmap_pages()` 遍历代码段和栈段：`paging_translate()` 查出物理页 → `paging_unmap()`（页表空了连页表一起回收，v0.13.2 的行为）→ `pmm_free_page()`。两段走同一条回收路径，所以 `run` 跑完再 `memtest` 仍是 26/26。

权限靠页表位，不靠约定：`PAGE_USER` 标在页目录项和页表项上，`get_table()` 对 `virt < KERNEL_VBASE` 的页目录项带 USER 位，具体哪一页给 ring 3 由页表项决定。内核页（0xC0000000 起）两项都没有 USER 位，所以用户程序读 `0xC0000000` 会触发 #PF（protection violation），被内核杀掉——这正是 `run fault` 演示的那一幕。`paging_user_mapped()` 就是给系统调用做这个判断用的。

**用户指针校验**：系统调用里的地址来自不可信的用户程序，`user_ok(p, n)` 分两步查。先查范围：`p` 必须在 `[USER_CODE_BASE, USER_STACK_TOP)` 内，`p + n` 不能溢出、也不能超过 `USER_STACK_TOP`；再逐页查：从 `p & ~0xFFF` 到 `p + n`，每一页都要 `paging_user_mapped()` 为真。不合法就返回 0，系统调用回 -1——内核绝不替用户态去解引用一个它没有权限的地址。`write(0xC0000000, 4)` 因此被拒绝，而不是让内核自己去读内核内存。

**系统调用栈**：从 ring 3 进内核时，CPU 按 TSS 的 `ss0:esp0` 换栈。`usermode.c` 里有一块 8KB 的静态 `syscall_stack`，每次进用户态前把栈顶写进 TSS。不能借主循环的栈，因为 `shell_run()` → `usermode_run()` → `user_enter()` 的栈帧还在下面活着。这块栈和 `entry.asm` 里 16KB 的内核栈是两回事，`stack.c` 的水位检测只看后者。

## 四、分页

x86 32 位分页是**两级页表**，每页 4KB：页目录 1024 项，每项管 4MB（指向一张页表）；页表 1024 项，每项管 4KB。虚拟地址的高 10 位查页目录、中间 10 位查页表、低 12 位是页内偏移。

`paging_init()` 做的事很直接：分配一页页目录，然后把物理 `[0, pmm_max_addr())` 逐页映射到虚拟 `[0xC0000000, 0xC0000000 + end)`，最后把新页目录的物理地址写进 `CR3`，换掉 `entry.asm` 建的临时页表：

```c
for (phys = 0; phys < end; phys += PAGE_SIZE) {
    if (paging_map(KERNEL_VBASE + phys, phys, PAGE_WRITABLE) != 0) {
        panic("paging: out of memory while mapping physical memory at ", phys);
    }
}
__asm__ __volatile__("mov %0, %%cr3" : : "r"(page_directory_phys) : "memory");
```

几个关键行为：

- **低 3GB 只在用户页处映射**：虚拟 0 ~ 3GB 留给用户态，第 0 页永远不映射——空指针一解引用就缺页，能当场定位；v0.16 起 4MB（代码）和 8MB（栈顶）各有一小段映射给用户程序，页表项带 `PAGE_USER`，其余仍空着。内核页反过来不带 USER 位，用户态碰它就缺页。
- **页表本身放在物理内存里**，通过 `P2V()` 访问；建表时 `get_table()` 从物理页分配器拿页、清零，页目录项按“虚拟地址是否低于 `KERNEL_VBASE`”决定带不带 USER 位。
- **改映射必须 `invlpg`**：CPU 会缓存查过的页表结果（TLB），改了页表不让它忘掉这一页，后面的访问还是走旧映射。
- **空页表要回收**（v0.13.2 修）：`paging_unmap()` 解除一个映射后检查页表是否全空，全空就连页表一起还给物理页分配器——以前空页表一直占着一页，堆收缩和按需分页释放之后账面总会少几页。
- **建不动就停**：初始化中途物理页用完时当场报错停机，说清楚卡在哪个地址，不留“没映射的洞”到后面莫名其妙的地方缺页。

## 五、内核堆：`kmalloc` / `kfree`

堆在虚拟地址 **0xF0000000** 起，最多长到 `0xF8000000`（128MB）。它在虚拟地址上连续，背后的物理页可以东一块西一块——不够用时从物理页分配器要新页、用分页映射到堆尾。

每个块前面有 16 字节块头：魔数、数据区大小、按地址顺序的前后指针。魔数用来抓两类常见错误：释放同一块两次、释放一个不是 `kmalloc` 给的地址（或块头被写坏）：

```c
#define MAGIC_USED 0x5A0A110C   /* "zeroOS alloc" */
#define MAGIC_FREE 0x5A0AF4EE   /* "zeroOS free"  */
#define MIN_SPLIT  16           /* 切完剩下的部分至少要能放 16 字节，否则不切 */

struct block {
    unsigned int  magic;
    unsigned int  size;        /* 数据区大小（不含块头） */
    struct block *prev;
    struct block *next;
};
```

分配策略是**首次适配**：从头找第一块够大的空闲块，切出需要的部分（剩余部分够放块头 + 16 字节才切）；没有够大的就把堆往后长。释放时和前后相邻的空闲块合并，避免堆被切碎；`kfree()` 先确认指针在堆里再读块头——堆外的地址可能根本没映射，读一下就是缺页。

两个和“内存归还”有关的行为：

- **扩张失败要回滚**（v0.13.2 修）：`kmalloc` 一块大内存、中途要不到物理页时，把这次已经映射的页全部解除并还回去。以前中途失败直接返回，映射好的页既不在任何块里、也不会被 `shrink` 还回去；内存紧张时一次失败的大申请能把全部物理页吞掉，随后系统因要不到页而停机。
- **末尾多余的页要还**（v0.10.1）：`kfree` 之后如果堆末尾空出一大块，把多出 `HEAP_KEEP`（64KB）的部分解除映射、还给物理页分配器。v0.10 以前堆只长不缩，跑一次 `bench`（申请约 6MB）之后这 6MB 就一直被堆占着。中间的空洞不还——物理页和虚拟地址的对应关系只在末尾连续，才方便整段回收。

堆的一致性检查 `heap_check()` 从头走一遍所有块，核对魔数、前后指针、块与块首尾相接、不越出已映射范围；返回 0 正常，负数表示哪一类问题（-1 块头在堆外、-2 魔数坏、-3 前指针不对、-4 数据区越界、-5 与下一块不相接、-6 最后一块没到堆尾、-7 链表成环）。

## 六、按需分页区：0xF8000000

虚拟地址 **0xF8000000 ~ 0xFC000000**（64MB）一开始什么都没映射。第一次访问其中某一页时 CPU 报缺页（#PF），内核不再停机，而是：

1. 确认缺页地址落在按需分页区内，且错误码第 0 位是 0（置 1 表示“页在、但权限不对”——那是真正的错误，不处理）；
2. 分配一页物理内存，经 `P2V()` 清零（给出去的页必须是干净的，不能带别人的旧数据）；
3. 把这一页映射到缺页地址所在的页；
4. 返回处理函数，CPU 会重新执行那条指令——程序完全感觉不到。

没内存时，内核记一条事件（`EV_DEMAND_OOM`）然后按真正的缺页停机。`demand_release()` 可以把整个区域的映射解除、物理页全部还回去。这是两件事的第一步：以后真正的按需分页（进程用多少才给多少），以及把缺页变成**可观测、可计数的信号**（感知层的 `demand_faults`）。其他地址的缺页照旧停机。

## 七、`memtest`：26 项

`memtest` 命令依次跑物理页、分页、内核堆、栈、感知层 + 按需分页五组检查。项数从 v0.15 起就是 26 项，v0.16 没有增减（用户态检查放在 `test-boot.sh` 的 7 项断言里，不在 `memtest` 内）。v0.16 的串口输出仍是 `memtest: 26/26 passed`，明细如下（串口原文）：

| 组 | 检查项 |
|---|---|
| 物理页（5） | 64 页对齐、互不重复、在内核之上 |
| | 空闲页计数正好少 64 |
| | 256KB 写入后原样读回 |
| | 64 页全部归还 |
| | 重复释放被检测到、计数不变 |
| 分页（6） | 第 0 页未映射（空指针会缺页） |
| | 显存可经物理窗口访问 |
| | 低地址不再被恒等映射 |
| | 把 0xFC000000 映射到一页新物理页 |
| | 从新映射写、从物理窗口读，确认是同一块内存 |
| | 解除映射后查表失败 |
| 内核堆（9） | `kmalloc(0)` 返回空 |
| | 40 个 1~500 字节块，8 字节对齐 |
| | 没有两块重叠 |
| | 释放一半再分配，内容完好 |
| | 全部释放后还能合并回去 |
| | 申请 100KB（堆按需长页） |
| | 释放后空闲页回到物理页分配器 |
| | 超大申请失败后空闲页和堆大小原样 |
| | 重复释放被检测到、堆不变 |
| 栈（2） | 栈底哨兵完好（没有溢出） |
| | 水位合理（用过一些，但不到 16KB 里的 14KB） |
| 感知层 + 按需分页（4） | 堆计数器与整堆遍历结果一致 |
| | 碰两个未映射页 → 2 次缺页、补页、不停机 |
| | `demand_release()` 解除映射并还页 |
| | 主循环忙时采样仍每 100 毫秒继续 |

## 八、内存配置矩阵

测试脚本用 `MEM=...` 换内存大小，各配置查的重点不同：

| 内存 | 查什么 | 实测记录 |
|---|---|---|
| 2MB | 最低配置：位图、页表、堆初始页是否还够；内存紧张时的大申请失败路径 | v0.13.2 100/100；v0.14 136/136；v0.15 136/136；v0.15.1 139/139；v0.16 147/147。v0.13.2 正是在 2MB 配置下实测出“堆扩张失败吞页”的缺陷 |
| 4MB | 小内存下 `bench` 要 6MB 缓冲区，应报“内存不足”并正常返回，而不是崩溃 | v0.9 的 31/31 矩阵里包含 4MB；`test-boot.sh` 在 `MEM<16` 时会检查 `bench: not enough memory` |
| 32MB | 默认测试配置，全套命令 + 桥接协议 + 关机阶段 + 用户态阶段 | v0.15.1：`-M pc` 143/143、`-M q35` 138/138；v0.16：`-M pc` 151/151、`-M q35` 146/146（前者的增量含 7 项用户态断言） |
| 128MB | 中等内存：E820 对账、页表数量、堆伸缩 | v0.9 的 4MB / 16MB / 128MB / 1GB / 4GB 矩阵；q35 128MB 也测 |
| 1GB | 超过 768MB 直接映射窗口：应正确截断到 768MB | v0.15 实测可用页 196313（约 767MB），`mem` 显示截断后的可用页；v0.15.1 1GB 143/143 |
| 4GB | 32 位用不到 4GB 以上；E820 里 4GB 以上的内存和 PCI 空洞要正确跳过 | v0.9：4GB 以上被正确跳过，3GB 以下识别 786111 页、769 张页表；q35 + 4GB 时 4GB 以下只放 2GB，内核正确识别 523974 页。v0.15 起改为“窗口 768MB 以内”对账；v0.15.1 q35 + 4GB 138/138 |

为什么 4GB 配置要看“跳过”：32 位地址空间只有 4GB，物理地址可以大于 4GB，但内核用 `unsigned int` 表示页号、只映射 768MB 窗口，所以 E820 里超过窗口和 4GB 的部分必须裁掉，不能当成可用页算进位图。

## 九、TSC 计时与堆归还末尾页（v0.10.1）

v0.10.1 是两个“账要算准”的修正：

- **开机时间改用 TSC**：`time.c` 用 PIT 通道 2 量出 50 毫秒里时间戳计数器（time stamp counter, TSC）走了多少，校准出 `tsc_per_ms`，之后 `rdtsc` 算开机时间；校准不可信（低于 1MHz、或 PIT 通道 2 不工作）时退回数时钟中断。原因是满负荷时数中断会丢，README 记录实测最多慢 19%。v0.13.2 的 T7 压力测试（3 分钟空闲 + 负载）进一步对比：TSC 全程 +0.008%，数中断在 `memtest` 时 -4%。
- **堆释放时归还末尾多余的页**：即上文 `shrink()` 的行为，避免 `bench` 之后 6MB 一直挂在堆上。

这两个修正都不改变命令行行为，只影响数字准不准。

## 十、栈哨兵与水位（v0.13.2）

内核栈在 `entry.asm` 里定义，16KB，位于 `.bss` 段。v0.13.2 之前栈溢出无法察觉——会悄悄写坏挨着栈的变量。现在的做法：

- 开机时把整个栈填成固定图案 `0x5AC0FFEE`（`entry.asm` 里 `rep stosd`），栈底第一个字同时是哨兵；
- `stack.c` 的 `stack_high_water()` 从栈底往上扫，图案从哪里开始被覆盖，就知道栈最多用过多少；`stack_overflowed()` 检查栈底哨兵是否还是原值；
- `mem` 命令显示 16KB 栈的水位和是否溢出；工具层的 `stack_check` 工具输出 `high_water` 和 `free_min`；`inject_fault stack_use` 可以故意吃栈来验证检测有效；
- `memtest` 里有两项检查：哨兵完好、水位合理。v0.16 串口输出记录：`stack: 16 KB at 0xC0114000, high-water 316 bytes`。从 ring 3 进来的系统调用用的是 `usermode.c` 里另外那块 8KB 栈，不占这 16KB。

v0.13.2 的对照实验里故意改写栈底哨兵，`stack_check` 正确报 `OVERFLOW`，`memtest` 对应两项失败——说明这套检测本身是有效的。

## 参考来源

- 仓库 README（内存相关说明、命令表、版本记录）：https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/README.md
- 物理页分配：https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.16-usermode/pmm.c
- 分页与用户页查询：https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.16-usermode/paging.c
- 用户页映射与指针校验：https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.16-usermode/usermode.c
- 内核堆：https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.16-usermode/heap.c
- 按需分页：https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.16-usermode/demand.c
- 内存自检：https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.16-usermode/memtest.c
- 栈检测：https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.16-usermode/stack.c
- 串口原始输出（含 26 项明细）：https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.16-usermode/serial-output.txt
- v0.9 内存管理测试记录：https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.9-memory/TEST-RESULTS.md
- v0.13.2 全量复审与压力测试：https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.13.2/TEST-RESULTS.md
- v0.15 高半内核测试记录：https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.15-highhalf/TEST-RESULTS.md
- v0.15.1 测试记录：https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.15.1/TEST-RESULTS.md
- v0.16 测试记录：https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.16-usermode/TEST-RESULTS.md

---

**相关页面**：[架构总览](Architecture) · [启动流程](Boot-Flow) · [中断与异常](Interrupts-and-Exceptions) · [用户态与系统调用](User-Mode-and-Syscalls)
