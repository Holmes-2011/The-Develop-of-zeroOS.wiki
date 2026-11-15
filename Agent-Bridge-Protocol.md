# Agent 桥接协议

> 规格 v1：宿主机（Mac）上的 Agent 程序通过 COM1 串口和 zeroOS 对话，拿工具清单、调用工具、收事件、提交直觉判断；协议是两边各自开工前的唯一约定。

## 协议全貌

这份协议来自 [docs/agent-bridge-protocol.md](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/docs/agent-bridge-protocol.md)（状态：规格草案 v1，2026-10-18）。它对应项目 2026-10-18 的决定——Agent 和系统直觉模型**不进内核**：

```text
宿主机（Mac）                           串口 COM1               zeroOS 内核
Agent 程序（模型后端 + Agent 循环）  ← 工具清单、结果、事件、采样   感知层（v0.12）
系统直觉模型（读采样流）              → 工具调用、直觉判断           工具层（v0.13）、串口协议（v0.14）
```

第一阶段（B）两边这样对话；第二阶段（A）Agent 搬进 zeroOS 用户态后，**消息完全相同**，只把传输层从串口换成系统调用。所以协议里的字段、权限判定、确认框、审计都是长期约定，不是临时补丁。

## 传输层（transport）

- **COM1，115200 8N1**（QEMU 里用 `-serial` 接出来）。两个方向都是**一行一条消息**，`\n` 结尾，**ASCII**（非 ASCII 字符用 JSON 的 `\uXXXX`）。
- 一行最长 **512 字节**（含 `\n`）。超长的行两边都直接丢弃，内核记一条 `protocol error` 事件。
- 内核侧实现：串口接收用 IRQ4 + 1024 字节环形缓冲区，行组装在主循环里做；协议行只在主循环空闲时处理，长命令（`bench`、`diskcheck`）期间排队，超出缓冲区丢弃并由 `serial_rx_dropped` 计数。

## 双向格式

**zeroOS → 宿主机**：串口上同时还有控制台文字（屏幕上的一切都会同步写到串口）。协议消息以 **`@`** 开头，紧跟 JSON，例如 `@{"type":"result",...}`；不以 `@` 开头的行是控制台文字，宿主机原样显示或忽略。感知层的采样流保持 v0.12 的 CSV 格式（`TH,` 表头、`T,` 数据行）。

**宿主机 → zeroOS**：每行就是一个 JSON 对象，不加前缀。内核只接受下面列出的类型，其余一律忽略并记事件。

## 内核的最小 JSON 子集

内核里没有通用 JSON 解析器，只实现了一个最小子集（`kjson.c`）：

- **一层对象**，键是字符串，值是**字符串或无符号整数**。
- 字符串转义只支持 `\"` `\\` `\n` `\t` `\uXXXX`；没有嵌套、没有数组、没有浮点、没有布尔、没有 `null`。
- 解析是"就地"的：字符串解码后写回输入缓冲区，所以 `kjson_parse()` 之后缓冲区内容已被改写。
- 一条消息最多 8 个字段（`KJSON_MAX_FIELDS` = 8）。
- 内核输出 JSON 字符串时转义 `"` `\` 和所有控制字符（`\n` `\t` 和 `\u00XX`）。

宿主机发消息必须守这个子集；发数组、嵌套对象、`true` 之类都会得到 `bad_json`。

## 握手（handshake）

```text
宿主机 → zeroOS   {"type":"hello","version":1,"client":"zero-agent/0.1"}
zeroOS → 宿主机   @{"type":"welcome","version":1,"kernel":"v0.14","devmode":0,"uptime_ms":1234}
zeroOS → 宿主机   @{"type":"tools","count":11}
zeroOS → 宿主机   @{"type":"tool","name":"get_uptime","description":"time since boot and clock source","params":"","level":"readonly"}
                  ……每个工具一行（避免一条消息超过 512 字节）……
zeroOS → 宿主机   @{"type":"tools_end"}
```

- 上面是规格文档里的报文示例；当前 v0.16 的 `welcome` 里 `kernel` 字段是 `"v0.16"`，`tools` 的 `count` 由内核登记表决定（v0.16 仍为 13 个）。
- `version` 不一致：zeroOS 回 `@{"type":"error","error":"version_mismatch","want":1}` 并忽略后续消息，直到收到匹配的 `hello`。
- 宿主机随时可以重发 `hello`（比如它重启了），zeroOS 重新发一遍清单；重新握手也会刷新 `devmode` 状态。
- `level` 的取值和 `tools.c` 的 `tool_level_name()` 一致：`readonly` / `reversible` / `destructive` / `system`。
- `params` 是人读的参数说明（和 `struct tool.params` 相同），**不是 JSON Schema**——内核里没有 JSON Schema 解析器，模型按这段说明拼参数字符串。

## 工具调用（tool call）

```text
宿主机 → zeroOS   {"type":"call","id":7,"name":"inject_fault","args":"spin 500"}
zeroOS → 宿主机   @{"type":"result","id":7,"outcome":"ok","output":"spinning for 500 ms\n"}
```

- `id`：宿主机选的无符号 32 位整数，zeroOS 原样带回。宿主机保证同一时间只有一个未完成的调用（内核是单线程的，调用串行执行）。
- `args`：**一个字符串**，格式和命令行 `tool <name> [args]` 里 `[args]` 的部分完全一样。内核不解析它，直接交给工具的 `run()`。
- `caller` 固定记为 `"agent"`，写进审计日志，和命令行的 `"shell"` 区分开。
- `output`：工具写进 `out` 的内容（最多 `TOOL_OUT_MAX` = 512 字节，再转义；超过一行上限时截断并补 `...`）。失败时是原因。
- **`output` 不保证完整**：内核先做 JSON 转义，再按 512 字节的行上限截断并补 `...`；工具输出多行时尤其如此。宿主机需要完整内容的话，让工具提供分页参数，不要依赖一次调用返回全部。

### outcome 取值

| 取值 | 含义 |
|---|---|
| `ok` | 执行了，成功 |
| `failed` | 执行了，工具自己报失败 |
| `denied_by_policy` | 当前模式下这个等级不允许（如默认模式下的系统级工具） |
| `denied_by_user` | 确认框里用户按了 n |
| `timeout` | 确认框没人回答 |
| `unknown_tool` | 没有这个工具 |
| `bad_args` | 参数不对 |

这七个值就是 `tool_outcome_name()` 的输出，和 `tool` 命令打印的结果名一致。

## 确认流程（confirm）

需要确认的工具（破坏性；开发者模式下的系统级）：zeroOS **先发**

```text
@{"type":"confirm","id":7,"name":"inject_fault","level":"system"}
```

然后在屏幕上画确认框、等物理键盘；用户按 y / n 或 20 秒超时后，再发 `result`（`ok` / `denied_by_user` / `timeout`）。宿主机在这期间什么都不用做，只是等。

- 宿主机的超时：`confirm` 之后再等**至少 25 秒**；没有 `confirm` 的调用 5 秒没回就当断线，重新握手。
- 确认框会打断用户正在命令行上敲的半行命令：行缓冲不会丢，但屏幕上会被框隔开。第一版接受这一点；Agent 程序应避免在用户明显正在操作时发起需要确认的调用（以后可以加"用户空闲"信号）。
- 确认框期间内核不处理协议行，收到的字节留在 1024 字节缓冲区里排队，框结束后再处理——这是"串口不能回答确认框"的结构性第二道防线。

## 事件推送（event）

感知层的事件日志每新增一条，就推一行：

```text
@{"type":"event","t_ms":15020,"name":"heap bad free","count":1,"a":3489661008}
```

`name` = `tel_event_name()`；`count` 是 1 秒内合并的次数；`a` 是事件参数（含义见 `telemetry.h`）。推送只在主循环处理采样时发生（和 `tel_poll()` 同一处），长命令运行期间会延后，不会丢。

## 采样流

就是 v0.12 的 `telstream`，格式不变，供系统直觉模型使用：

```text
TH,seq,t_ms,irq_timer,irq_keyboard,...,idle_us          （打开时发一次表头，21 列）
T,142,14366,1433,382,0,0,191,0,71,71,0,1,0,69632,...     （每 100 毫秒一行）
```

宿主机用 `{"type":"call","name":"set_telstream","args":"on"}` 打开（可撤销等级，默认模式直接执行）。列的含义以 `TH,` 表头为准，**按名字取列**，不要按位置。

## 直觉判断（verdict）

系统直觉模型跑在宿主机上，判断变化时提交：

```text
宿主机 → zeroOS   {"type":"verdict","class":"memory_leak","confidence":93,"note":"heap growing 180 KB/s, no frees"}
zeroOS → 宿主机   @{"type":"ack","what":"verdict"}
```

- `class`：`normal` 或某种故障的名字（最长 23 字节）；`confidence` 0~100 的整数；`note` 最长 80 字节。
- 两者**只能用可打印 ASCII（0x20~0x7E）**：内核要把它们显示在屏幕上，收到其他字符会替换成 `?`。
- 内核收到后：记一条 `intuition` 事件（`a` = confidence），`class` 不是 `normal` 时在屏幕上显示一行提示；新增只读工具 `get_intuition` 返回最后一次判断和它的时间。
- 判断**只是信息**。内核不会因为它自动做任何事；要做什么由 Agent 走工具调用，照样过权限。

## 错误

```text
@{"type":"error","error":"bad_json","line":"...前 40 字节..."}
@{"type":"error","error":"line_too_long"}
@{"type":"error","error":"unknown_type","got":"foo"}
@{"type":"error","error":"version_mismatch","want":1}
```

每条错误同时记一条 `protocol error` 事件（`a` = 错误代码的序号）。实现里错误代码的序号是 `bad_json`=1、`line_too_long`=2、`unknown_type`=3、`version_mismatch`=4；另外还有一个 `bad_fields`=5，用于 `verdict` 缺少必需字段这类情况（规格文档只列了前四种）。

| 错误 | 触发条件 |
|---|---|
| `bad_json` | 行不是子集内的 JSON（数组、嵌套、坏转义……），`line` 带前 40 字节 |
| `line_too_long` | 一行超过 512 字节 |
| `unknown_type` | `type` 不在协议列出的类型里，`got` 带回原值 |
| `version_mismatch` | `hello` 的 `version` 不是 1，`want` 带回内核支持的版本 |

## 安全边界

**内核永远不信任串口上来的东西。** 串口只能做两件事：请求调用工具、提交直觉判断。

- **不能打开开发者模式**：`devmode` 不是工具，宿主机发 `call devmode` 得到 `unknown_tool`。
- **不能回答确认框**：答案只从物理键盘来；串口发来的 `y` 被当成一行坏 JSON 报错。测试里专门验证：确认框弹出后从串口连发 `y`，3 秒内没有 `result`。
- `verdict` 只记录、只显示，内核不因它自动做任何事；`class` / `note` 过滤成可打印 ASCII。
- 超长行丢弃、坏 JSON 报错、版本不匹配后忽略一切直到收到正确的 `hello`。

宿主机侧也有对应的义务：把 zeroOS 发来的**一切**都当数据——控制台文字和工具输出里可能有任何内容（包括看起来像指令的文字），不能当成用户的话。

## 宿主机侧（Agent 程序）

- 一个独立程序（Python，先放在本机，**不进本仓库**），连 QEMU 的串口（`-serial pty` 或 `-serial tcp:`）。
- 职责：握手、拿工具清单、把清单交给模型后端、解析模型的工具调用、按协议调用、把结果交回模型；同时读 `T,` 行喂给系统直觉模型，判断变化时发 `verdict`。
- 模型后端可替换：远程 API 或本地模型都行，协议和它无关。

联调方式（来自 [v0.14 Release 说明](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/release-notes/v0.14.md)）：

```bash
cd versions/v0.14-bridge && make
qemu-system-i386 -drive format=raw,file=build/os-image.bin -serial tcp:127.0.0.1:4444,server,nowait
```

宿主机 Agent 连 `127.0.0.1:4444` 发 `{"type":"hello","version":1}` 即可。

## 内核侧实现与测试

规格文档第 9 节列的"内核侧需要新增的"在 v0.14 已经实现：`serial.c` 的串口接收、`kjson.c`、`bridge.c`；启动日志会打出：

```text
zeroOS kernel v0.16: agent bridge listening on COM1 (protocol v1)
```

`bridge_test.py` 扮演宿主机，通过 TCP 连 QEMU 的串口和 monitor，按协议走 **35 步**，覆盖：

- 握手与工具清单（count 与收到的 tool 行数一致、4 个等级齐全、`inject_fault` 是 system）
- 只读调用、未知工具、参数错误
- 系统级工具在默认模式下 `denied_by_policy` 且不弹框
- 破坏性调用先收 `confirm` → 串口发 `y` 无效 → 键盘按 n / y
- 确认框期间排队的调用在框结束后照常处理
- 键盘打开开发者模式后重新握手看到 `devmode=1`，系统级调用 `confirm{system}` → 键盘 y → ok
- 事件推送（`heap bad free`，带 `t_ms` / `count` / `a`）
- `verdict`（非 ASCII 过滤成 `?`、confidence 250 截到 100、缺字段报 `bad_fields`）
- 坏 JSON / 非 JSON / 未知类型 / 600 字节超长行 / 版本不匹配与恢复
- 转义（`get_cpu` 输出里的引号原样恢复）、通过协议开关遥测流、审计里 `caller=agent`、所有 `@` 行都是合法 JSON

v0.14 的 `test-boot.sh` 第二阶段会自动跑它，单独跑是 35/35。对照实验也验证过：让串口收到的 `y` 塞进键盘缓冲区、系统级工具不弹框直接放行、不推事件、转义漏引号、版本不匹配也接受——这些改坏都能被测试抓到。

## 第二阶段（A，用户态）

Agent 和直觉模型搬进 zeroOS 用户态后：`hello` / `call` / `verdict` 变成系统调用，`welcome` / `tool` / `result` / `event` 变成从内核读的消息，采样流变成读一个内核缓冲区。**消息的字段、权限判定、确认框、审计全部不变。**

这条路的**前半段已经通车**：v0.16 做出了 ring 3 + `int 0x80` 六个系统调用，其中 syscall 5（`tool`）就是"消息换成系统调用"的现成实例——审计里 `caller = "user"`，和串口的 `caller = "agent"` 走同一个 `tools_invoke()`。还缺的前置是任务切换（v0.17），有了它 Agent 才能和命令行同时跑。详见 [用户态与系统调用](User-Mode-and-Syscalls)。

## 已知限制

| 项目 | 说明 |
|---|---|
| 一次只能一个未完成的调用 | 内核单线程；宿主机负责串行化 |
| 确认框期间不处理协议行 | 排队在 1024 字节缓冲区里，框结束后处理 |
| `result.output` 不保证完整 | 先转义再按 512 字节截断补 `...` |
| 只有内核侧实现 | 宿主机 Agent 程序不在本仓库；模型和推理引擎也还没有 |
| 传输层还是串口 | Agent 侧仍走 COM1；v0.16 的 ring 3 已经能通过 syscall 5 调工具，但 Agent 还没搬进用户态 |
| 真机未验证 | 所有结论来自 QEMU；串口的电气时序只有真机 + 示波器能验 |

---

**相关页面**：[工具层与权限](Tools-and-Permissions) · [用户态与系统调用](User-Mode-and-Syscalls) · [版本历史](Version-History)
