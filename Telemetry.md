# 感知层

> v0.12 给 zeroOS 装上"感觉器官"：18 个计数器、时钟中断里每 100 毫秒一次采样、事件日志，以及一个缺页可观测的按需分页区——Agent 第一次能看见系统内部发生了什么。

## 设计目标：让 Agent 看得见系统

普通电脑上的 AI 助手只是一个普通程序，被沙箱和权限挡在外面，看不到内核里发生了什么。zeroOS 的内核是自己写的，可以从一开始就把"让 Agent 看清系统"设计进去（见 [Agent 路线图](Agent-Roadmap)）。设计文档把它分三层：

| 层 | 内容 | 在哪 |
|---|---|---|
| ① 感知 + 工具 | 各子系统报状态（计数器、采样、事件）；Agent 能调的诊断工具、权限、审计 | 内核，本仓库 |
| ② 系统直觉 | 项目自己的小模型，持续读采样流判断异常（内存泄漏、中断风暴……） | 宿主机（以后用户态），不在本仓库 |
| ③ 推理和对话 | 理解用户、规划排查步骤、解释原因 | 以后再定 |

v0.12 做的是第 ① 层；第 ② 层的输入就是这一页的采样流。源码注释里 `telemetry.h` 和 `demand.h` 还留着 `v0.11` 的旧编号，但版本档案和 README 都把这一版记作 `v0.12-telemetry`。

## 三样东西

| 组成 | 内容 | 存在哪 |
|---|---|---|
| 计数器 | 各子系统发生了什么、发生了多少次 | `telemetry.c` 的 18 个 32 位计数 |
| 采样 | 时钟中断里每 100 毫秒拍一张快照 | 256 条环形缓冲区，约 25 秒 |
| 事件日志 | 少见但重要的事，带时间 | 64 条环形缓冲，同类事件 1 秒内合并 |

## 18 个计数器

中断号用 IRQ（interrupt request）表示：IRQ0 是时钟、IRQ1 是键盘。18 个字段如下：

| 类别 | 字段 | 含义 |
|---|---|---|
| 中断 | `irq_timer` | 累计：时钟中断（IRQ0）次数 |
| 中断 | `irq_keyboard` | 累计：键盘中断（IRQ1）次数 |
| 中断 | `irq_other` | 累计：其他 IRQ 次数 |
| 中断 | `irq_spurious` | 累计：伪中断（IRQ7 / IRQ15）次数 |
| 键盘 | `kbd_chars` | 累计：键盘产生的字符数 |
| 键盘 | `kbd_drops` | 累计：键盘缓冲区满、被丢掉的字符数 |
| 堆 | `heap_allocs` / `heap_frees` | 累计：`kmalloc` / `kfree` 成功次数 |
| 堆 | `heap_fails` / `heap_bad_frees` | 累计：申请失败 / 重复释放、非法指针次数 |
| 堆 | `heap_used` | 当前：堆里已分配出去的字节数（增量维护，不用遍历堆） |
| 堆 | `heap_mapped` | 当前：堆一共映射了多少字节 |
| 物理页 | `pages_free` | 当前：空闲物理页数 |
| 物理页 | `page_allocs` / `page_frees` | 累计：物理页分配 / 释放次数 |
| 物理页 | `page_bad_frees` | 累计：物理页重复释放 / 非法释放次数 |
| 缺页 | `demand_faults` | 累计：按需分页区里处理掉的缺页次数 |
| CPU | `idle_us` | 累计：CPU 空闲（`hlt` 里）的微秒数；没有 TSC（time-stamp counter）时恒为 0 |

所有计数只增不减，32 位回绕没关系——使用方只看两次采样之间的差。中断和主循环都会加计数，所以用原子加（x86 上是一条带 `lock` 的指令），避免"主循环读旧值、中断插进来加 1、主循环写回"把那次加 1 弄丢。

两个"当前值"来自实时查询：`heap_mapped` 由 `heap_mapped_bytes()` 提供，`pages_free` 由 `pmm_free_pages()` 提供，`idle_us` 由 TSC 累计值换算。

## 采样：时钟中断里每 100 毫秒一次

`tel_timer_tick()` 在 IRQ0 处理里调用，到 100 毫秒就给所有计数器拍一次快照：

- **在中断里做**，所以主循环被长命令（`memtest`、`bench`）占住时也不会漏采；
- **按时间而不是按中断次数**采样：以后注入"中断风暴"时时钟中断会变快，按次数采样间隔就不准了；
- 环形缓冲区 256 条，约 25 秒；落后太多（比如关中断太久）就跳过错过的周期，不补采。

采样结构是 `seq` + `t_ms` + 18 个值：

```c
struct tel_sample {
    unsigned int seq;            /* 第几次采样（从 0 开始，连续） */
    unsigned int t_ms;           /* 采样时刻，开机以来的毫秒数 */
    unsigned int v[TEL_NFIELDS]; /* 18 个计数器 */
};
```

采样之后的处理放在主循环。`shell.c` 的 `wait_char()` 每次醒来先调 `tel_poll()`，由它把新采样取出来处理。长命令运行期间采样照常进行，只是处理延后——缓冲区满了才丢最旧的，并记一条 `samples lost` 事件。v0.13.2 起只在"这一行还没敲任何字"时处理，避免遥测输出把回显到一半的命令切断。

## 事件日志与 tel_event_name

事件是"少见但重要"的事，记录时间、类型、1 秒内的合并次数和一个参数 `a`：

| 事件（`tel_event_name`） | 触发 | 参数 `a` |
|---|---|---|
| `boot` | 开机完成 | — |
| `keyboard buffer overflow` | 键盘缓冲区满 | — |
| `spurious irq` | 伪中断 | IRQ 号 |
| `heap allocation failed` | `kmalloc` 失败 | 申请的字节数 |
| `heap bad free` | 堆重复释放 / 非法指针 | 地址 |
| `page bad free` | 物理页重复释放 / 非法释放 | 地址 |
| `demand fault` | 按需分页区缺页 | 地址 |
| `demand fault, out of memory` | 按需缺页但没有空闲物理页 | 地址 |
| `samples lost` | 主循环太久没处理，旧采样被覆盖 | 丢了几次 |
| `tool call denied` | 工具调用被拒绝（v0.13） | 权限等级 |
| `developer mode` | 开发者模式切换（v0.13） | 1 开 / 0 关 |
| `intuition` | 宿主机提交直觉判断（v0.14） | confidence |
| `protocol error` | 串口协议错误（v0.14） | 错误代码序号 |

同一种事件 1 秒内接连发生会合并成一条并计数（`count`），不会刷屏。事件日志环形保存 64 条；`tel_event_total()` 是开机以来的总数（含被覆盖的），`clear_events` 工具会清空它并返回清掉几条。

v0.15.1 档案里的 `events` 输出：

```text
events: 5 since boot (showing last 5)
       0.071 s  boot
       1.750 s  page bad free (0x0012D000)
       1.814 s  heap allocation failed (32387072)
       1.828 s  heap bad free (0xF0000010)
       1.844 s  demand fault x2 (0xF800501C)
```

## 采样流（telstream）

`telstream on` 之后，每处理一条采样就往串口写一行 CSV（comma-separated values），**只走串口**，屏幕上没有。打开时先发一行表头：

```text
TH,seq,t_ms,irq_timer,irq_keyboard,irq_other,irq_spurious,kbd_chars,kbd_drops,heap_allocs,heap_frees,heap_fails,heap_bad_frees,heap_used,heap_mapped,pages_free,page_allocs,page_frees,page_bad_frees,demand_faults,idle_us
```

表头 21 列 = `seq` + `t_ms` + 18 个计数器。数据行以 `T,` 开头：

```text
T,187,18866,1852,382,0,0,191,0,71,71,1,1,0,69632,7843,10338,10311,1,2,9608139
```

列的含义以 `TH,` 表头为准，**按名字取列，不要按位置**——以后加字段也不会对错列。v0.12 的测试核对过：约 14 次采样，间隔 99 ~ 102 毫秒，每次约 10 次时钟中断，所有累计计数器只增不减，系统闲着时 CPU 空闲比例 1.00。

## 三个命令

### metrics

看累计值、最近 1 秒的速率和 CPU 忙碌比例。速率是"最新采样"和"约 1 秒前那次采样"（往回数 10 条）之间的差除以真实间隔；CPU 忙碌 = 100 - 空闲时间占比，没有 TSC 时显示 `n/a (no TSC)`。

```text
metrics (last 0.9 s; 175 samples since boot, every 100 ms):
  irq      timer 1725 (95/s), keyboard 340 (14/s), other 0, spurious 0
  keyboard chars 170, dropped 0
  heap     used 0 B, mapped 68 KB
  heap     allocs 71 (0/s), frees 71 (1/s), failed 1, bad frees 1
  pages    free 7843, allocs 10338 (0/s), frees 10311 (241/s), bad frees 1
  demand   faults 2 (0/s), mapped 0 pages
  cpu      busy 66%
```

### events

按时间从旧到新列出最近 64 条事件，时间和 `count` 都显示出来。

### telstream on|off

打开 / 关闭采样流。打开时从当前最新的采样开始输出，不补发以前的；v0.13.2 起每条记录都保证从串口行首开始，不会和正在回显的半行命令粘在一起。

## 按需分页区

v0.12 还有一件和观测直接相关的事：按需分页区（v0.12 时在 `0xC0000000`，v0.15 挪到堆之后的 `0xF8000000 ~ 0xFC000000`）这 64MB 虚拟地址一开始什么都没映射。第一次访问其中某一页时 CPU 报缺页（`#PF`），内核不再停机，而是：

1. 检查错误码：第 0 位为 1 表示"页在、但权限不对"，那不是缺页，交给正常异常处理；
2. 分配一页物理内存，清零（给出去的页必须是干净的）；
3. 建立映射（可写），返回 1；
4. CPU 重新执行那条指令——程序完全感觉不到。

缺页从此成了可以观测、可以计数的信号（`demand_faults`），而不是"一出现就停机"。其他地址的缺页照旧停机（空指针之类是真正的错误）。没有空闲物理页时记 `demand fault, out of memory` 事件，然后按真正的缺页停机。

`demand_release()` 会解除整个区域的映射、把物理页还回去；但建出来的页表不回收（源码里没有页表回收路径，v0.12 的记录写"最多 16 张，64KB"）。v0.15 把这块区域从 `0xC0000000` 挪到堆之后的 `0xF8000000`，机制不变。

`memtest` 专门检查它：碰两页 → 两次缺页被处理、不停机；释放后物理页还回去；主循环忙时采样照常进行。

## 和桥接协议的关系

v0.14 的桥接协议直接复用感知层，没有另起一套格式：

| 感知层 | 桥接协议里的位置 |
|---|---|
| 采样流 `TH,` / `T,` | 第 6 节，格式不变；宿主机用 `set_telstream` 工具打开（可撤销等级，默认模式直接执行） |
| 事件日志新增一条 | 第 5 节，推一行 `@{"type":"event",...}`；`name` 就是 `tel_event_name()`，`count` 是 1 秒内合并次数 |
| 事件推送 + 采样处理 | 都在 `tel_poll()` 同一处，在主循环执行；长命令期间延后，不丢 |
| 直觉判断 | 第 7 节，宿主机提交 `verdict`，内核记一条 `intuition` 事件（`a` = confidence） |

详见 [桥接协议](Agent-Bridge-Protocol)。

## 系统直觉模型的输入

系统直觉模型跑在宿主机上，持续读 `T,` 行判断系统是否异常。它把判断用 `verdict` 提交回来，内核记事件、在屏幕上显示提示，并提供只读工具 `get_intuition` 返回最后一次判断和时间。**判断只是信息**：内核不会因为一条 `verdict` 自动做任何事，要做什么仍由 Agent 走工具调用、照样过权限。

工具层里和感知层直接相关的工具：`get_metrics`、`get_events`、`get_intuition`（只读）、`set_telstream`（可撤销）、`clear_events`（破坏性，要确认框）。`inject_fault`（系统级）能制造堆泄漏、非法释放、按需缺页、CPU 满载，给系统直觉模型当训练和验证素材。

## 实测结果（v0.12 档案）

| 测试项 | 结果 |
|---|---|
| `pc` 重复 | 10/10，每次 73/73 项检查 |
| `q35` 重复 | 10/10，每次 68/68（没有老式 IDE 端口，少 5 项硬盘检查） |
| 486（没有 TSC、没有 SSE2） | 68/68：忙碌比例显示 `n/a`，空闲时间恒为 0 |
| Pentium III | 68/68 |
| 内存 4MB / 128MB（pc） | 69/69、73/73 |
| 内存 4GB（q35） | 68/68 |
| `telstream` 实测 | 约 14 次采样，间隔 99 ~ 102 毫秒，每次约 10 次时钟中断；闲着时 CPU 空闲比例 1.00 |

对照实验（故意改坏，测试必须失败）：

| 实验 | 结果 |
|---|---|
| 去掉按需分页处理 | `memtest` 第一次碰按需区就 `Page Fault ... system halted`，之后的检查全部失败 |
| 去掉 CPU 空闲计时 | "闲着的时候 CPU 空闲比例 > 50%" 失败，读到 0.00 |
| `kfree` 时不更新堆计数器 | `memtest` 的"堆计数器和遍历结果一致"失败 |

## 已知限制

| 项目 | 说明 |
|---|---|
| 主循环处理延迟 | 长命令运行期间采样照常进行，但要等命令结束才处理；缓冲区 256 条（约 25 秒），超过会丢最旧的并记事件 |
| 没有 TSC 的 CPU | 486 上 CPU 空闲时间无法计量，恒为 0；CPU 忙碌比例显示 `n/a` |
| 按需分页区的页表 | 第一次用时建的页表不回收（v0.12 记录最多 16 张、64KB） |
| 采样间隔 | 宿主机很忙时 QEMU 会停顿，间隔可能被拉长（有一次记录到 281 毫秒）；内核记的是真实时刻，不是内核问题 |
| 计数器回绕 | 32 位；`t_ms` 约 49.7 天回绕，各计数器按频率不同更久；使用方只看相邻采样的差值 |

## 来源

- [README.md](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/README.md)：v0.12 版本记录、`metrics` / `events` / `telstream` 说明
- [v0.12-telemetry/TEST-RESULTS.md](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.12-telemetry/TEST-RESULTS.md)：计数器、采样、事件、按需分页的测试与对照实验
- [docs/agent-design.md](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/docs/agent-design.md)：三层设计、感知层对 Agent 的意义
- [docs/agent-bridge-protocol.md](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/docs/agent-bridge-protocol.md)：第 5、6 节的事件推送与采样流
- [versions/v0.15.1/telemetry.h](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.15.1/telemetry.h)、[telemetry.c](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.15.1/telemetry.c)、[telcmd.c](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.15.1/telcmd.c)、[demand.c](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.15.1/demand.c)
- [versions/v0.15.1/serial-output.txt](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.15.1/serial-output.txt)：`metrics` / `events` / `telstream` 原始输出

---

**相关页面**：[工具与权限](Tools-and-Permissions) · [桥接协议](Agent-Bridge-Protocol) · [内存管理](Memory-Management) · [Agent 路线图](Agent-Roadmap)
