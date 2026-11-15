# 工具层与权限

> Agent 对 zeroOS 能做的每一件事，都必须先登记成「工具」，再走同一个入口 `tools_invoke()`；能不能做，由内核里的一张权限表说了算。v0.16 起 ring 3 程序也走这条通道，只是审计里记的 `caller` 变成 `"user"`。

## 为什么需要工具层（v0.13）

zeroOS 从 v0.12 有了感知层（计数器、采样、事件日志），系统第一次能"看见自己"；v0.13 补的是行动能力——但只给一条受控的通道：

- 每个工具在登记表里有一条记录，带说明、参数和权限等级。
- 所有调用都经过 `tools_invoke()`：它按等级和当前模式决定**直接执行 / 弹确认框 / 拒绝**，然后写审计日志。
- 命令行的 `tool` 命令和以后 Agent 发来的调用走**同一条路**：同一个入口、同一套判定、同一本账。v0.14 起宿主机 Agent 通过串口发来的调用，`caller` 就是 `"agent"`；v0.16 起 ring 3 程序通过 `int 0x80` 的系统调用 5 进来，`caller` 是 `"user"`。

[v0.13 的 Release 说明](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/release-notes/v0.13.md) 把这一版定位为："Agent 能对 zeroOS 做的每一件事，都必须先在这里登记成'工具'，并且只能通过这一层来做。"

设计文档里的分层（[docs/agent-design.md](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/docs/agent-design.md) 第二节第 1 小节）画得很清楚：

```text
模型：权重 + 推理引擎（矩阵运算、注意力……）      ← 可替换
Agent 循环：解析模型输出、调用工具、把结果交回模型
工具接口 + 权限检查 + 确认框 + 审计日志             ← zeroOS 自己的、长期稳定的部分
```

**只有最下面一层在内核里**。模型和 Agent 循环 2026-10-18 决定移出内核（先宿主机串口、以后用户态），但不管它们在哪运行，都只能通过 `tools_invoke()` 做事。

## 工具登记结构

设计草案里每个工具的结构是 `struct agent_tool`（[docs/agent-design.md](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/docs/agent-design.md) 第三节）：

```c
struct agent_tool {
    const char *name;          /* "get_uptime" */
    const char *description;   /* 给模型看的说明 */
    const char *params_schema; /* 参数的 JSON Schema */
    int         level;         /* 只读 / 可撤销 / 破坏性 / 系统级 */
    int       (*handler)(const char *args_json, char *out, int out_size);
};
```

实际实现（`versions/v0.13-tools/tools.h`、当前 `versions/v0.16-usermode/tools.h`）把 `params_schema` 落成了人读的 `params` 文本，`handler` 叫 `run`：

```c
struct tool {
    const char     *name;         /* 比如 "get_uptime" */
    const char     *description;  /* 给模型和人看的一句话说明 */
    const char     *params;       /* 参数说明，没有参数就是 "" */
    enum tool_level level;
    /* 执行：把结果写进 out（最多 cap 字节，含结尾 0）。返回 0 成功，-1 失败，-2 参数不对 */
    int (*run)(const char *args, char *out, unsigned int cap);
};
```

这个差别是有意的：桥接协议文档明确写着，`params` 是"人读的参数说明（和 `struct tool.params` 相同），不是 JSON Schema——内核里没有 JSON Schema 解析器，模型按这段说明拼参数字符串"。

登记接口就是 `tools_register()` / `tools_count()` / `tools_get()` / `tools_find()`，登记表最多 `MAX_TOOLS` = 32 项。

## 4 级权限

整个权限模型就是 `tools.c` 里的 `decide()` 一张表：

| 等级 | 含义 | 默认模式（default） | 开发者模式（developer mode） |
|---|---|---|---|
| **只读**（readonly） | 查状态，不改任何东西 | 直接执行 | 直接执行 |
| **可撤销**（reversible） | 改了能改回来（如开关遥测流） | 直接执行 | 直接执行 |
| **破坏性**（destructive） | 改了回不来（清事件日志） | **每次都要用户确认** | 每次都要用户确认 |
| **系统级**（system） | 动系统本身（故障注入） | **不允许** | 每次都要用户确认 |

拒绝时返回 `denied_by_policy`，并记一条 `tool call denied` 事件；用户按 n 或超时返回 `denied_by_user` / `timeout`。

## 两条硬规则

1. **Agent 永远不能比用户本人权限更大。** 用户自己做不了的事，Agent 也做不了。
2. **确认界面由内核绘制**，Agent 只能"申请确认"，不能自己画一个"已同意"。

第二条是防「提示词注入」（prompt injection）的关键：网页、文件里藏的恶意文字可以骗模型去调用工具，但骗不过一个只听物理键盘的确认框。v0.16 的 ring 3 程序受同一条约束：它只能"申请"确认，确认框由内核画、答案只在内核手里——详见下文「ring 3 调用工具的路径」。

## 确认框（confirmation box）

确认框实现在 `confirm.c` / `confirm.h`，由内核直接画在屏幕上：

- **弹框前先清空键盘缓冲区**（`keyboard_flush()`）：之前敲进去还没处理的按键一律作废，并在框里注明"discarded N queued keystroke(s)"。这是防"提前敲好 y"的第一道防线。
- **只认物理键盘的 `y` / `n`**：`y` / `Y` 放行，`n` / `N` 拒绝，其他键一律忽略；20 秒（`CONFIRM_TIMEOUT_MS` = 20000）没人回答按拒绝处理。
- `confirm_ask()` 返回 `1` = 允许、`0` = 拒绝、`-1` = 超时；框里显示倒计时，秒数变化时才重画同一行。
- 框用黄字蓝底绘制（v0.13 测试记录：显存属性 `0x1E`），和正文区分。
- 框通过 console 输出，所以屏幕和串口都看得到；但**串口没有输入**，答案只能来自键盘。
- 确认框会打断用户正在敲的半行命令：行缓冲不丢，但屏幕上会被框隔开。v0.13 的这一版接受这一点。

## 开发者模式（devmode on|off）

- `devmode on` 本身要过确认框（"shell wants to turn developer mode ON [system]"）——等于打开系统级工具的大门，所以先问一次。
- `devmode off` 立即生效，不需要确认。
- 打开/关闭都会写审计（工具名记为 `devmode`，等级 `system`），并记 `developer mode` 事件。
- `tools` 命令第一行显示当前模式；默认模式的提示是 "system-level tools denied; 'devmode on' to unlock"。
- **串口开不了开发者模式**：`devmode` 不是工具，宿主机发 `call devmode` 只会得到 `unknown_tool`；开发者模式的物理门槛（设计里的"重启 + 物理按键"）还没做。

## 审计日志（audit log）

每次调用——成功、失败、被拒绝、超时——都写一条。记录结构见 `tools.h`：

| 字段 | 含义 |
|---|---|
| `t_ms` | 开机以来的毫秒数（`audit` 显示成秒） |
| `tool` | 登记表里的工具名；未知工具记 `"?"` |
| `caller` | 谁在调：`"shell"`（命令行）、`"agent"`（串口）或 `"user"`（ring 3，v0.16） |
| `level` | 这次调用的权限等级 |
| `outcome` | `ok` / `failed` / `denied_by_policy` / `denied_by_user` / `timeout` / `unknown_tool` / `bad_args` |
| `devmode` | 调用时是否在开发者模式 |
| `args` | 参数开头的一段（`AUDIT_ARGS` = 24 字节） |

日志环形保存最近 `AUDIT_RING` = 64 条，`audit_total()` 记录开机以来一共多少条（含被覆盖的）。`audit` 命令按时间顺序打印，格式大致是"时间 调用方 模式 工具 等级 结果 参数"。

## 内置工具

v0.13 首发登记 11 个工具（[v0.13 测试记录](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.13-tools/TEST-RESULTS.md)：查询 6 个、诊断 2 个、可撤销 1 个、破坏性 1 个、系统级 1 个）：

| 工具 | 等级 | 参数 | 作用 |
|---|---|---|---|
| `get_uptime` | readonly | — | 开机时长和时钟源 |
| `get_memory` | readonly | — | 空闲页、堆使用、按需分页页数 |
| `get_cpu` | readonly | — | 处理器厂商、型号、浮点与时钟 |
| `get_metrics` | readonly | — | 最近一秒的速率、CPU 忙碌比例 |
| `get_events` | readonly | — | 最近的重要事件 |
| `list_disks` | readonly | — | 块设备和容量 |
| `heap_check` | readonly | — | 遍历内核堆、校验每个块 |
| `pmm_check` | readonly | — | 按位图重数空闲页、和计数器对账 |
| `set_telstream` | reversible | `on\|off` | 开关 COM1 上的遥测采样流 |
| `clear_events` | destructive | — | 清空事件日志 |
| `inject_fault` | system | 见下 | 故意制造故障 |

**诊断工具**：`heap_check` 走一遍堆链表，发现异常报 `CORRUPT code=… at=…`；`pmm_check` 把位图里的空闲页重新数一遍，和计数器对不上就报 `MISMATCH bitmap_free=… counter_free=…`。两者在对照实验里都能立刻抓到故意改坏的内核（堆块大小多记 16 字节、物理页计数器多加 1）。

**故障注入** `inject_fault` 只对系统直觉模型当训练素材用，且仅开发者模式可用；调用本身还要过一次确认框：

- v0.13：`heap_leak` / `bad_free` / `demand_touch` / `spin <ms>`
- v0.13.2 起增加 `stack_use <kb>`（最多 12KB，留 4KB 余量不真的溢出）

后续版本：v0.13.2 新增 `stack_check`（栈大小、水位、哨兵），v0.14 新增 `get_intuition`（宿主机直觉模型最后一次判断），所以 v0.15.1 的登记表是 13 个工具。**v0.16 仍是 13 个**——这一版加的是调用路径（ring 3 的系统调用 5），不是新工具。

## 复审修正

v0.13 发布后做了两轮"过筛子"：

**v0.13.1**（逐行复审 + 模拟用户 10 轮，修 4 处，另 1 处复测后撤回）：

1. `inject_fault spin` 不带数字时会读到字符串结尾之后的内存 → 先检查 `args[4]` 是空格。
2. 故障注入 `demand_touch` 之后 `memtest` 变成 20/22（自检假设按需分页区是干净的）→ 自检改为相对值。
3. `demand_touch` 可能和别的使用者碰同一页 → 从区域 32MB 处开始并用自己的计数器。
4. 确认框说明文字对最长的工具会截断（缓冲 80 字节）→ 改成 128 字节。
5. ~~倒计时从两位数到一位数时屏幕残留一个字符~~ 复测后撤回：那一列是空格，不可见，v0.13 本来就没问题。

**v0.13.2**（对 v0.6 以来的全部内核代码逐行复审 + 8 组压力测试，修 14 处），和工具层相关的要点：

- 堆扩张失败会吞掉物理页（内存紧张时一次失败的大申请能把全部物理页吞光）→ `grow()` 中途失败时回滚。
- 页表页永不回收 → `paging_unmap` 发现页表全空时连页表一起释放。
- Ctrl+C / Ctrl+Z 会打出字符 → 键盘跟踪左右 Ctrl / Alt。
- 遥测流会和正在敲的命令粘成一行 → 串口层记录是否在行首（v0.14 的协议行也受益）。
- 栈溢出无法察觉 → 栈哨兵 + 水位，新增 `stack_check` 工具和 `inject_fault stack_use`。
- `heap_check` 遇链表成环会死循环 → 增加"next 往回指"检查。
- `sleep` 不计入空闲时间、`memcpy` 逐字节等其余修正。

复核结果：v0.13.2 在 `-M pc` 32MB 上 104/104，模拟用户 10 轮（80 次确认框、60 次故障注入）0 异常、0 失败，审计 231 条与调用数一致。

## 三条路径，同一个入口

| 调用方 | 入口 | 审计 `caller` |
|---|---|---|
| 人在命令行 | `tool <name> [args]` | `"shell"` |
| 宿主机 Agent | COM1 串口协议 `call{"name","args"}`（v0.14） | `"agent"` |
| ring 3 程序 | `int 0x80` 的系统调用 5（v0.16） | `"user"` |

三条路径共用 `decide()` 的权限判定、`confirm_ask()` 的确认框和同一本审计日志；区别只有 `caller` 字段。这也是后续阶段 A 的基础：协议从串口换成系统调用时，工具接口一行不用改——v0.16 的 `tools.c` / `tools.h` / `confirm.c` / `builtin_tools.c` / `toolcmd.c` 和 v0.15.1 逐字节完全相同，新增的只是 `usermode.c` 里的一个调用点。

### ring 3 调用工具的路径（v0.16）

系统调用号 5（`tool`），寄存器约定：`ebx` = name、`ecx` = args、`edx` = out、`esi` = cap，返回值在 `eax`（工具结果码，0 = ok）：

```text
用户程序：eax=5, int 0x80
内核：user_ok() 校验四个指针（范围 + 逐页 USER 位）
     → copy_user_str() 把 name / args 拷进内核缓冲
     → tools_invoke(name, args, "user", out)
     → 把 out 拷回用户指针（cap 截到 255 字节）
```

- **权限判定一模一样**：只读工具直接执行；破坏性工具要确认；系统级工具在默认模式被 `denied_by_policy` 拒绝，`devmode on` 之后才谈确认。用户程序不能靠系统调用绕过 `decide()`。
- **确认框一模一样**：需要确认时还是 `confirm.c` 画那个黄字蓝框，**只认物理键盘的 `y` / `n`**——这条规则对 ring 3 同样成立，因为答案根本不经过用户程序：`tools_invoke()` 在内核里等键盘，用户程序停在 `int 0x80` 里，既看不到击键也改不了结果。弹框前清空键盘缓冲区、20 秒超时算拒绝，都照旧。
- **审计一模一样**：同一条环形日志、同一个格式，`caller` 记成 `"user"`，和 `"shell"` / `"agent"` 一眼区分。
- **输出有上限**：`cap` 大于 255 会被截到 255（内核侧输出缓冲 `TOOL_OUT_MAX` 是 512 字节）；返回的是 `enum tool_outcome`（0 = `TOOL_OK`），失败原因文字在 `out` 里。

审计里三种调用方混在一起，格式示意（`toolcmd.c` 的打印格式）：

```text
  52.2s shell def get_uptime    readonly    ok
  61.3s user def get_uptime    readonly    ok
```

v0.16 的实测覆盖：演示程序 `run` 调用的是只读工具 `get_uptime`，串口输出和测试断言里能看到 `tool get_uptime -> 0: ...`；"ring 3 调破坏性工具 → 弹确认框"和另外两条路径走同一段 `DEC_CONFIRM` 分支，但 v0.16 的 7 项用户态断言里**没有**单独测这一条。

## 已知限制

| 项目 | 说明 |
|---|---|
| 用户态发起调用 | v0.16 起 ring 3 可以调；但演示程序只调只读工具，破坏性 / 系统级的确认框路径没有单独断言 |
| 开发者模式的物理门槛 | 设计里的"重启 + 物理按键"还没做，目前只要在键盘上确认 |
| 确认框会打断半行命令 | 行缓冲不丢，但屏幕上会被框隔开 |
| 工具只能串行 | 内核单线程，一次只有一个调用在进行；没有调度器（v0.17），`run` 也是同步的 |
| 审计只留最近 64 条 | 环形覆盖；`args` 只存前 24 字节 |

## 来源

- [v0.13 的 Release 说明](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/release-notes/v0.13.md)、[docs/agent-design.md](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/docs/agent-design.md)：工具层的定位、登记结构与权限表
- [v0.13 测试记录](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.13-tools/TEST-RESULTS.md)：11 个首发工具、权限判定与确认框用例
- [v0.16 测试记录](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.16-usermode/TEST-RESULTS.md)：系统调用表、7 项用户态断言
- [versions/v0.16-usermode/tools.c](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.16-usermode/tools.c)、[tools.h](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.16-usermode/tools.h)、[builtin_tools.c](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.16-usermode/builtin_tools.c)、[confirm.c](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.16-usermode/confirm.c)、[usermode.c](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.16-usermode/usermode.c)：登记表、判定、确认框与 syscall 5

---

**相关页面**：[用户态与系统调用](User-Mode-and-Syscalls) · [Agent 桥接协议](Agent-Bridge-Protocol) · [版本历史](Version-History)
