# 用户态与系统调用

> v0.16 把程序从内核里分了出去：ring 3 段 + TSS、IDT 里唯一 DPL=3 的 `int 0x80` 门、六个系统调用、用户页与用户指针校验——程序崩了只杀它自己，不再整机停机。

## 一、v0.15.1 → v0.16 到底变了什么

| | v0.15.1 及以前 | v0.16 |
|---|---|---|
| 程序在哪 | 内核里（同一个 ring 0） | ring 3 的独立地址段 |
| 程序怎么进内核 | 直接调用内核 C 函数 | 只能走 `int 0x80` 系统调用 |
| 程序能看到的地址 | 全部（恒等 / 高半映射都归内核） | 只有自己的代码页（4MB 起）和栈页（8MB 顶）；内核页没有 USER 位 |
| 程序把内核写坏了 | 整机崩 | 触发缺页，只杀程序 |
| 出错之后 | `system halted` | 回到 `zeroOS>` 提示符 |

一句话：**v0.15 高半内核把 0 ~ 3GB 腾了出来，v0.16 第一次真的把程序放进去跑。**

## 二、为什么需要用户态

这不是为了"看起来像正经操作系统"，而是 [Agent 设计与路线图](Agent-Roadmap) 里的硬前提：

- **模型输出天生不可信**。它读到的文件、网页、工具输出里可能藏着指令（提示词注入）。在内核里，"权限检查"只是它自愿遵守的约定；到了 ring 3，内核页没有 USER 位、唯一的进内核入口是系统调用门，约束由硬件执行。
- **推理代码量大、出错概率高**。在用户态跑出错只是这个程序崩掉；在内核里出错是整机崩。
- v0.16 是"阶段 A"的第一步：等有了任务切换，Agent 和推理引擎就从宿主机搬到这里来，**协议消息不变，只把串口换成系统调用**（见 [Agent 桥接协议](Agent-Bridge-Protocol)）。

## 三、GDT 与 TSS

v0.1 ~ v0.15 的 GDT 一直写死在 `entry.asm` 里，只有两个段（ring 0 代码 / 数据）。v0.16 新增 `gdt.c`：

| 选择子 | 段 | 说明 |
|---|---|---|
| `0x08` | ring 0 代码 | 保持旧编号，IDT 和 `isr.asm` 里的 `0x08` 不用动 |
| `0x10` | ring 0 数据 | 同上 |
| `0x18` / `0x1B` | ring 3 代码 | DPL=3；`0x1B` = `0x18 \| RPL 3` |
| `0x20` / `0x23` | ring 3 数据 | DPL=3；`0x23` = `0x20 \| RPL 3` |
| `0x28` | TSS | 32 位任务状态段，只为了 `esp0` |

**TSS 在这里只办一件事**：ring 3 通过中断 / 系统调用进 ring 0 时，CPU 从 TSS 的 `esp0` 取内核栈。

关键细节：这块栈**不能借主循环的栈**——主循环的栈帧还在下面活着，在它顶上压 `iret` 现场会把它覆盖掉。所以 `usermode.c` 里专门留了一块 8KB 的 `syscall_stack`，进用户态前用 `tss_set_esp0()` 把栈顶写进 TSS。

段切换的裸汇编在 `usermode_asm.asm`：`user_enter`（构造 `iret` 帧跳进 ring 3）、`user_resume`（系统调用 / 异常处理完后恢复内核现场）、`gdt_flush`（`lgdt`）。

## 四、`int 0x80`：唯一的进内核入口

```c
/* idt.c：0xEE = 存在 | DPL3 | 32 位中断门 */
idt_set_gate(0x80, (unsigned int) isr_syscall, 0x08, 0xEE);
```

- IDT 里 0~47 号是异常和硬件中断（DPL=0），**只有 0x80 这一项 DPL=3**，ring 3 才能主动进来。
- `isr.asm` 里 `isr_syscall` 压中断号 `0x80` 后走统一的 `isr_common_stub`，C 侧 `isr_handler` 先分 `int 0x80`，再处理别的异常。
- 约定：系统调用号放 `eax`，参数放 `ebx` / `ecx` / `edx` / `esi`，返回值回 `eax`。

| 号 | 名字 | 参数 | 返回 |
|---|---|---|---|
| 1 | `exit` | `ebx` = 退出码 | 不返回，进程结束 |
| 2 | `write` | `ebx` = buf，`ecx` = len | 实际写出的字节数；指针非法返回 -1 |
| 3 | `getkey` | — | 字符；没有按键返回 -1 |
| 4 | `uptime` | — | 开机毫秒数 |
| 5 | `tool` | `ebx` = name，`ecx` = args，`edx` = out，`esi` = cap | 工具结果码（0 = ok）；审计里 `caller = "user"` |
| 6 | `sleep` | `ebx` = 毫秒 | 0 |

三个实现细节值得记：

- **`sleep` 要自己开中断**。系统调用从（中断）门进来时 CPU 已经清了 `IF`，不重新开中断的话 `hlt` 永远醒不来。所以循环里是 `sti; hlt; cli` 三条连在一起，醒来立刻把 `IF` 关回去，保持处理程序里的约定。
- **`tool` 的输出有上限**。`cap` 被截到 255，`tools_invoke()` 内部输出缓冲 `TOOL_OUT_MAX` 是 512 字节；返回的是工具的 `outcome` 枚举值，不是字符串。
- **`write` 一次最多 4096 字节**，且必须整段通过指针校验。

## 五、用户指针校验

系统调用里的指针来自 ring 3，内核**不能信任**。`user_ok(p, n)` 做两层检查：

1. **范围**：`p` 必须落在 `[USER_CODE_BASE, USER_STACK_TOP)` 里，`p + n` 不能越界（还查了加法回绕）。
2. **映射**：从 `p` 对齐到页首开始，逐页 `paging_user_mapped()`——页必须存在、且带 USER 位。

校验不过一律返回 `-1`，内核不会替用户态去碰非法地址。`copy_user_str()` 还按字节校验后再拷贝，保证字符串不会在越界处被读。

这就是演示程序里 `guard: kernel address rejected` 的来源：用户程序试图 `write(0xC0000000, 4)`，那是内核高半区，没有 USER 位，直接被拒绝。

## 六、用户地址空间

| 区域 | 地址 | 用途 |
|---|---|---|
| 用户代码 | `0x00400000` 起（4MB） | 程序镜像，最大 256KB |
| 用户栈 | `0x007FF000 ~ 0x00800000`（8MB 顶，一页） | 程序的栈 |

- 分配路径：`pmm_alloc_page()` 拿物理页 → `paging_map(va, pa, PAGE_PRESENT \| PAGE_WRITABLE \| PAGE_USER)`。
- 程序退出或被杀死后，`unmap_pages()` 解除映射并把物理页还给 `pmm`——`memtest` 的 26/26 就是在 `run` 之后跑的，用来证明页面都收回来了。
- 内核页（高半区 0xC0000000 起、堆 0xF0000000、按需分页区 0xF8000000）**没有 USER 位**，从 ring 3 访问一律缺页。详见 [内存管理](Memory-Management)。

## 七、ring 3 出错：只杀程序

`isr_handler` 的判定顺序（v0.16）：

1. 是 `int 0x80` 吗？是 → `usermode_syscall()` 分发。
2. 是 CPU 异常（0~31）**且** `CS.RPL == 3` 吗？是 → `usermode_fault()`：记下异常号和 `EIP`，把程序标记为结束，`user_resume()` 回到内核。
3. 其余（内核自己出的异常、硬件中断）走原来的路径：硬件中断（32~47）从 ring 3 来**不算故障**，正常返回；内核异常仍然 `system halted`。

于是屏幕上会出现：

```text
zeroOS> run fault
[user] fault: entering ring 3
about to touch kernel memory
[user] program killed: Page Fault at EIP 0x00400011
zeroOS>
```

对比 v0.15.1：同样的缺页会导致 `system halted`。

## 八、内嵌的两个用户程序

内核里嵌了两个手写的 ring 3 程序（`userprog.asm` / `userfault.asm`，由 `userbin.asm` 用 `incbin` 编进内核只读区），用 `run` 启动：

| 命令 | 程序 | 做什么 |
|---|---|---|
| `run` | `userprog.asm` | 打印 `hello from ring 3`、调 `uptime`、试写内核地址（被拒绝）、调 `tool get_uptime`、`exit(0)` |
| `run fault` | `userfault.asm` | 故意读内核地址，触发缺页，验证"只杀程序、回 shell" |

`run` 的完整输出（v0.16 测试记录）：

```text
zeroOS> run
[user] hello: entering ring 3
hello from ring 3
uptime: 2010 ms
guard: kernel address rejected
tool get_uptime -> 0: uptime_ms=2071 clock=tsc timer_irqs=203
[user] exit code 0
```

## 九、三条调用路径，同一个工具层

用户态没有绕开权限系统，只是多了一个入口：

| 调用方 | 入口 | 审计 `caller` |
|---|---|---|
| 命令行 | `tool` 命令 | `"shell"` |
| 宿主机 Agent | COM1 串口协议（v0.14） | `"agent"` |
| ring 3 程序 | `int 0x80`，syscall 5（v0.16） | `"user"` |

三条路径最后都进 `tools_invoke()`：权限判定、内核绘制的确认框（只认物理键盘）、审计日志完全一致。这就是设计文档里说的"B 和 A 之间工具接口不变，只换传输层"——现在传输层已经有了两种。见 [工具层与权限](Tools-and-Permissions) 与 [Agent 桥接协议](Agent-Bridge-Protocol)。

## 十、测试

v0.16 新增 7 项用户态断言（`test-boot.sh` 第四阶段）：

| # | 断言 |
|---|---|
| 1 | 程序打印 `hello from ring 3` |
| 2 | `uptime` 系统调用返回毫秒数（`uptime: N ms`） |
| 3 | 内核地址被拒绝（`guard: kernel address rejected`） |
| 4 | `tool` 系统调用返回 0（`tool get_uptime -> 0:`） |
| 5 | 程序正常退出（`[user] exit code 0`） |
| 6 | 缺页程序被杀、回到 shell（`program killed: Page Fault` 且不吃掉提示符） |
| 7 | 跑完程序后 `memtest` 26/26（用户页全部回收） |

全量矩阵：`-M pc` **151/151**、`-M q35` **146/146**、486（无 SSE2）**146/146**、2MB 内存 **147/147**；模拟用户 10 轮 0 异常。完整记录见 [`versions/v0.16-usermode/TEST-RESULTS.md`](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.16-usermode/TEST-RESULTS.md)。

## 十一、已知限制

| 限制 | 说明 |
|---|---|
| 同时只能跑一个程序 | 没有调度器，`run` 是同步执行；v0.17 才做任务切换 |
| 程序不能自己申请内存 | 只有一块代码区 + 一页栈；没有 `mmap` 类调用 |
| 没有 `fork` / `wait` / 参数传递 | 程序是裸二进制，`run` 不带参数 |
| 栈固定一页 | 4KB，够演示；以后按程序分配 |
| 没有地址随机化 / 程序间隔离 | 所有程序都用同一个 4MB / 8MB 窗口（因为一次只跑一个） |
| 真机未验证 | 结论全部来自 QEMU（`pc` / `q35` / 486）；真机的 TSS / 段权限行为未实测 |
| 确认框仍只认物理键盘 | 对 ring 3 同样成立，这是防提示词注入的关键设计 |

---

**相关页面**：[内存管理](Memory-Management) · [中断与异常](Interrupts-and-Exceptions) · [工具层与权限](Tools-and-Permissions) · [Agent 桥接协议](Agent-Bridge-Protocol) · [Agent 设计与路线图](Agent-Roadmap)
