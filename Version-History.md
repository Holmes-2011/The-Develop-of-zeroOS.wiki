# 版本历史

> 从 v0.0.1 的三重故障引导层到 v0.16 的 ring 3 用户态，每一版都有源码目录、测试记录和原始串口日志可追溯。

## 版本总表

来自 [versions/README.md](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/README.md) 的版本总表（精简）：

| 目录 | 新增内容 | 测试结论 |
|---|---|---|
| `v0.0.1-bootloader/` | 项目起点：只有引导层 | 2×2 对照实验；**原版会三重故障重启** |
| `v0.1-hello/` | 文本模式打印 Hello | 10/10（修了两个缺陷之后） |
| `v0.2-serial/` | COM1 串口调试输出 | 通过；覆盖面比 v0.3 之后窄 |
| `v0.3-idt/` | IDT 异常处理 | **50/50**（修后） |
| `v0.4-nosource/` | 补齐校验 + 去掉多余 `sti` | 未测；**只有说明，没有文件** |
| `v0.5-pic/` | PIC 重映射 + IRQ 入口 | 通过，但查出 4 处错误码分类错误 |
| `v0.5.1/` | 修掉那 4 处 + 引导层 / 构建修正 | **32/32 向量 + 回归全过 + 60 秒浸泡** |
| `v0.6-pit/` | PIT 定时器 100 Hz + IRQ0 计数 | **pc 10/10、q35 10/10，10.5 秒 10 次 tick** |
| `v0.6.1/` | 内存上限检查、`.bss` 清零、`cld`、伪中断、可移植构建 | **pc / q35 10/10 + 2 组对照实验** |
| `v0.7-keyboard/` | PS/2 键盘（IRQ1）+ 行输入回显 | **pc / q35 10/10（sendkey）+ 压力测试 + 2 组对照实验** |
| `v0.8-shell/` | 屏幕文字输出 + 内核命令行 | **pc / q35 10/10（22 项含显存核对）+ 16/64/128 MB + 2 组对照实验** |
| `v0.9-memory/` | 内核搬到 1MB + 物理页分配 + 分页 + 内核堆 | **pc / q35 10/10（31 项）+ 4MB~4GB 共 7 种配置 + 6 组对照实验** |
| `v0.10-float/` | FPU / SSE2 + 数学函数 + 速度实测 | **pc / q35 10/10（43 项）+ 486 / Pentium / Pentium III + 3 组对照实验** |
| `v0.10.1/` | 时钟改用 TSC + 堆归还内存 | **pc / q35 10/10（45 项）+ 时钟新旧对比** |
| `v0.11-disk/` | 块设备接口 + ATA PIO 硬盘驱动 | **pc 10/10（57 项）、q35 10/10（52 项）+ 64MB 全盘校验 + 143GB 处 LBA48 + 3 组对照实验** |
| `v0.12-telemetry/` | 感知层：计数器 + 采样 + 事件日志 + 按需分页 | **pc 10/10（73 项）、q35 10/10（68 项）+ 多配置 + 3 组对照实验** |
| `v0.13-tools/` | 工具层：登记 + 权限 + 确认框 + 审计 | **pc 10/10（100 项）、q35 10/10（95 项）+ 486 / Pentium III / 4MB / 4GB + 4 组对照实验** |
| `v0.13.1/` | 工具层复审修正 4 处（1 处复测撤回） | **pc / q35 10/10 + 模拟用户 10 轮（80 次确认框）** |
| `v0.13.2/` | 全量复审 + 8 组压力测试，修 14 处 | **pc 10/10（104 项）、q35 10/10 + 2MB~4GB + 8 组对照实验 + 模拟用户 10 轮** |
| `v0.14-bridge/` | 串口桥接协议内核侧 | **协议 35/35；pc 140 / q35 135 项；486 / 2MB / 4GB；5 组对照实验** |
| `v0.15-highhalf/` | 高半内核：0 ~ 3GB 留给用户态 | **pc 140 / q35 135 项；486 / 2MB / 1GB / q35 4GB；`memtest` 26/26** |
| `v0.15.1/` | 新增 `shutdown`：ACPI 关机 | **pc / q35 全绿（含 shutdown 阶段）；ACPI 真实断电** |
| `v0.16-usermode/` | 用户态：ring 3 + TSS + `int 0x80` 系统调用 | **pc 151/151、q35 146/146、486 146/146、2MB 147/147；用户态 7 项断言；模拟用户 10 轮** |

`experiments/` 是不属于版本线的独立实验（图形模式画圆环）。

## 每版一句话

- **v0.0.1** — 项目起点：一个 512 字节的 MBR 引导扇区，还没有配套的新内核；实测会因缺 `cli` 三重故障重启。
- **v0.1** — 直接开机 → 清屏 → 停机，屏幕保持纯黑（`v0.1-hello/` 里另有一份更早的"打印 Hello"草稿）。
- **v0.2** — 新增 COM1 串口调试输出，屏幕仍纯黑，用于验证内核跑到哪一步。
- **v0.3** — 新增 IDT 异常处理，捕获 0~31 号 CPU 异常并打印后安全停机，不再静默三重故障。
- **v0.4** — 上游修了两处正确性（Makefile 补齐 / 校验内核、去掉多余的 `sti`）；**这一版没有收到源码**。
- **v0.5** — 新增 PIC 重映射 + IRQ0~15 入口，把硬件中断号挪到 32~47；新增 `io.h`。
- **v0.5.1** — 本地修正版：修 17/21/29/30 号异常的错误码分类，引导层补 `cli`，镜像补零，macOS 原生构建。
- **v0.6** — 新增 PIT 定时器（100 Hz），解除 IRQ0 屏蔽并开中断，内核第一次收到硬件中断。
- **v0.6.1** — 底层修正，运行行为不变：内存上限检查、`.bss` 清零、中断入口 `cld`、伪中断处理、GitHub Actions。
- **v0.7** — 新增 PS/2 键盘驱动（IRQ1）：Shift / Caps Lock / 退格 / 回车，行输入回显到串口。
- **v0.8** — 屏幕文字输出（80×25、滚屏、光标）+ 内核命令行 `help` / `clear` / `echo` / `uptime` / `mem` / `version`。
- **v0.9** — 内存管理：LBA 读盘 + E820、内核搬到 1MB、物理页分配、分页（第 0 页不映射）、内核堆、`memtest`。
- **v0.10** — 开启 FPU / SSE2、数学函数、`cpu` / `mathtest` / `bench`；核心代码与浮点代码分开编译。
- **v0.10.1** — 开机时间改用 TSC（满负荷时不再变慢）；堆释放时归还末尾多余的页。
- **v0.11** — 块设备接口 + ATA PIO 硬盘驱动（支持 LBA48，只读）；`disks` / `diskread` / `diskcheck` / `diskbench`。
- **v0.12** — 感知层：18 个计数器、每 100 毫秒采样、事件日志、按需分页区；`metrics` / `events` / `telstream`。
- **v0.13** — 工具层：11 个工具、4 级权限、内核绘制的确认框、开发者模式、审计日志；Agent 以后只能通过这一层做事。
- **v0.13.1** — 复审修正 `spin` 参数越界读、故障注入后 `memtest` 误报、确认框文字截断等 4 处（另 1 处复测后撤回）。
- **v0.13.2** — 全量复审 + 8 组压力测试，修 14 处：堆扩张失败吞页、页表不回收、Ctrl 组合键漏字符、遥测流粘连等。
- **v0.14** — 桥接协议内核侧：串口接收（IRQ4，115200）、最小 JSON、hello / call / confirm / result / event / verdict；`bridge_test.py` 走 35 步协议。
- **v0.15** — 高半内核：内核搬到 `0xC0100000`，物理内存映射到 `0xC0000000` 起（窗口 768MB），0 ~ 3GB 留给用户态。
- **v0.15.1** — 新增 `shutdown`：写 ACPI PM1a_CNT 让宿主机断电（QEMU pc / q35 都能关），ACPI 不可用时退化成停机。
- **v0.16** — 用户态：GDT 扩到 6 项 + TSS、`int 0x80` 六个系统调用、用户页 4MB/8MB 与指针校验；内嵌两个 ring 3 程序，`run` / `run fault` 启动，程序出错只杀自己。

## 里程碑叙事

### v0.0.1：起点与三重故障实测

项目最原始的状态：`boot.asm`（3298 字节）由 BIOS 载入 `0x7C00`，负责读盘、开 A20、切到 32 位保护模式。问题在 `lgdt` 和 `mov cr0, eax` 之间没有 `cli`——进保护模式时中断开着，而 IDT 寄存器里还是实模式的向量表，保护模式按"描述符"格式解析它就是一堆垃圾。第一个时钟中断一到 → 三重故障 → 整机重启。

这一版用 **2×2 对照实验**证明缺陷不是推测：内核相同，只换引导层和入口垫片的 `cli`。原版组合采样到 10 种 EIP、只有 33% 落在内核区；其余三种组合都是 1 种、100%。两处 `cli` 任选其一即可。

### v0.3：IDT 异常处理

新增 `idt.c` / `idt.h` / `isr.asm`，256 项 IDT，注册 0~31 号异常，捕获后打印异常名并安全停机。测试还顺带发现了另一个缺陷：**21 KB 的镜像被 AHCI 控制器拒绝启动**，`q35` 及现代真机静默黑屏；二分定位出 ≤256 KB 失败、≥512 KB 成功，从此镜像补零到 512 KB。

### v0.5：PIC 重映射

新增 8259 PIC 重映射，把硬件中断从 0~15 挪到 32~47，避开 CPU 异常号。这一版测试发现 `isr.asm` 把 17/21/29/30 号异常标成了无错误码，而 CPU 触发它们时会多压一个错误码——当前无害（异常处理不返回），但将来加异常恢复会弹错返回地址。

### v0.5.1：本地修正

修掉上述 4 处错误码分类（依据 Intel SDM / AMD APM 的异常表），并补上引导层 `cli`、镜像补零到 512 KB、Makefile 改为 macOS 原生构建、`test-boot.sh` 跨平台。回归测试：32 个异常向量全扫 32/32，真实 #GP 错误码路径与修复前逐位一致，`pc` / `q35` 累计启动各 45/45。

### v0.6：PIT 定时器

新增 `pit.c` / `pit.h`：通道 0、方式 3、100 Hz，解除 IRQ0 屏蔽并 `sti`，内核第一次收到硬件中断；主循环每 100 tick 打一行 `timer tick`。`elf_to_bin.py` 替代会卡住的 `zig objcopy`；`test-boot.sh` 改成必须等到 tick 出现才算通过。

### v0.6.1：地基

运行行为不变，只修审查中发现的隐患：构建时检查内核（含 `.bss`）不能长到 `0x7C00`、`entry.asm` 清零 `.bss`、中断入口 `cld`、处理 IRQ7/15 伪中断、`KERNEL_SECTORS` 只维护一处、构建可移植、GitHub Actions 自动编译 + QEMU 启动测试。后面每一步都建立在这块地基上。

### v0.7：键盘

PS/2 键盘驱动（IRQ1）：扫描码第 1 套转美式布局字符，Shift / Caps Lock / 退格 / 回车，环形缓冲区，行输入最长 79 字符。测试用 QEMU monitor 的 `sendkey` 自动打字；这也是以后 Agent 确认框的物理输入来源。

### v0.8：屏幕与 shell

`vga.c`（80×25、16 色、硬件光标、滚屏）、`console.c`（屏幕 + 串口同步）、`shell.c`（`help` / `clear` / `echo` / `uptime` / `mem` / `version`），异常信息红字显示在屏幕上。命令表是 Agent 设计文档里"工具登记表"的第一版；测试直接读显存核对屏幕内容。

### v0.9：内存

引导扇区改 LBA 扩展读 + 向 BIOS 要 E820 地图 + 把内核搬到 1MB；`pmm.c` 位图管理 4KB 物理页、`paging.c` 分页（第 0 页不映射）、`heap.c` 的 `kmalloc` / `kfree`、`memtest` 自检。空指针和越界写堆都会被缺页异常准确报出。

### v0.10：浮点

开启 FPU / SSE2，补齐 `sqrtf` / `expf` / `logf` / `powf` / `sinf` / `cosf` / `tanhf` 等数学函数，`cpu` / `mathtest` / `bench` 命令；核心代码与浮点代码分开编译，中断处理绝不碰 XMM 寄存器。`bench` 量出的速度（1B ≈ 15 秒 / 词、3B ≈ 47 秒 / 词）成为 Agent 路线图的现实约束。

### v0.10.1：TSC 与堆归还

模拟用户使用发现两个问题：CPU 忙时系统时钟变慢（实测最多慢 19%），改用 TSC 并在开机时校准；堆只长不缩，跑一次 `bench` 有约 6MB 被占着，改为释放时归还末尾多余的页（保留 64KB 余量）。

### v0.11：磁盘

块设备接口 + ATA（IDE）PIO 驱动，支持 LBA48（128GB 以上），只读；`disks` / `diskread` / `diskcheck` / `diskbench` 和测试硬盘生成器。QEMU 里约 7–8 MB/s，读 3GB 约 7.4 分钟。AHCI / NVMe 以后挂同一个接口。

### v0.12：感知层

系统内置 Agent 的第一层：中断、键盘、堆、物理页、缺页、CPU 空闲时间等 18 个计数器；时钟中断里每 100 毫秒采样一次；事件日志同类事件 1 秒内合并；按需分页区让缺页成为可观测信号；`metrics` / `events` / `telstream` 三个命令。**Agent 第一次看得见系统内部。**

### v0.13：工具层

工具登记表 + 4 级权限 + 内核绘制的确认框（只认物理键盘、弹框前清空键盘缓冲、20 秒超时）+ 开发者模式 + 审计日志；11 个内置工具，含 `heap_check` / `pmm_check` 诊断和 `inject_fault` 故障注入。人用的 `tool` 命令和 Agent 调用走同一个入口。这也是 v0.13.1 / v0.13.2 两轮复审的对象。

### v0.13.1 / v0.13.2：复审

v0.13.1 逐行复审 + 模拟用户 10 轮，修 4 处（`spin` 越界读、`demand_touch` 后 `memtest` 误报、按需分页撞页、确认框说明截断），第 5 处复测后撤回。v0.13.2 对 v0.6 以来的全部代码做逐行复审 + 8 组专项压力测试，筛出 14 处并全部修掉，其中真实造成故障的有：堆扩张失败吞物理页、页表页永不回收、Ctrl 组合键漏字符、遥测流和命令行粘连。这一版还新增了 `stack_check` 工具和栈哨兵 / 水位。

### v0.14：桥接

内核侧实现 [Agent 桥接协议](Agent-Bridge-Protocol) v1：串口接收（IRQ4 + 1024 字节环形缓冲区，波特率 38400 → 115200）、最小 JSON 子集（`kjson.c`）、`bridge.c` 的 hello / welcome / tools / call / confirm / result / event / verdict / ack / error，新增 `get_intuition` 工具和 `intuition` / `protocol error` 事件。安全边界同工具层：串口调用走同一个 `tools_invoke()`，`caller=agent`，确认框只认物理键盘，串口开不了开发者模式，`verdict` 只记录不执行。

### v0.15：高半内核

内核从虚拟地址 `0x100000` 搬到 `0xC0100000`，物理内存整体映射到 `0xC0000000` 起（直接映射窗口 768MB）；堆挪到 `0xF0000000`、按需分页区挪到 `0xF8000000`；0 ~ 3GB 的虚拟地址空出来留给 v0.16 的用户态。对用户行为不变，`memtest` 新增 2 项（显存经窗口可达、`0xB8000` / `0x100000` 这些低地址不再映射），共 26/26。代价是物理内存上限从 3GB 降到 768MB。

### v0.15.1：关机

新增 `shutdown` 命令：往 ACPI 的 PM1a 控制寄存器（`0x604`）写 SLP_EN，让宿主机自己断电。q35 用 16 位写 `0x3400`（S5：SLP_TYP=5 | SLP_EN），pc 的 PM1a_CNT 只认字节写，高低字节各写一次（= `0x2000`）；关不掉时退化成 `cli; hlt` 停机并打印 "ACPI power off not available"，不假装成功。`io.h` 新增 `outw`。

### v0.16：用户态

程序第一次和内核分开跑。GDT 从 `entry.asm` 里写死的 2 个段扩到 6 项（ring 3 代码 / 数据段 DPL=3 + 32 位 TSS，`esp0` 指向独立的 8KB 系统调用栈），IDT 里加上唯一一个 DPL=3 的门 `int 0x80`，六个调用：`exit` / `write` / `getkey` / `uptime` / `tool` / `sleep`。用户程序被复制到 4MB 起的用户页（`PAGE_USER`），栈在 8MB 顶，退出 / 被杀后页面全部还给物理页分配器；系统调用里的指针先查范围再逐页查 USER 位。ring 3 出任何异常只杀这个程序、回到 shell——v0.15.1 及以前是整机停机。内嵌了两个程序：`run` 跑演示（打印、uptime、拒绝内核地址、调 `tool get_uptime`、正常退出），`run fault` 故意读内核地址验证"只杀程序"。工具调用从此有了第三条入口，审计 `caller = "user"`，和 shell / agent 走同一个 `tools_invoke()`。详见 [用户态与系统调用](User-Mode-and-Syscalls)。

## Release 约定

- 推送 `v*` 形式的标签会触发 [release.yml](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/.github/workflows/release.yml)：从 `release-notes/<标签名>.md` 读说明文字，标题取文件第一行（去掉开头的 `# `），然后创建 Release；已存在则用 `gh release edit` 更新说明。
- 每个版本只需要在 `release-notes/` 下维护一个 `<标签名>.md`。当前仓库有 22 个说明文件（含 `v0.16.md`），**没有 `v0.4.md`**（v0.4 没有收到源码）。
- [backfill-releases.yml](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/.github/workflows/backfill-releases.yml) 负责补齐历史 Release：扫描所有 `v*` 标签（`sort -V` 排序），已有 Release 的跳过、缺说明文件的打 warning 跳过，**幂等**，可重复运行。早于 v0.6 的版本当时还没有自动 Release，需要它补一次。
- [build-test.yml](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/.github/workflows/build-test.yml) 是另一条线：每次推送 / PR 在干净的 Linux 上编译当前版本（`VERSION_DIR`，v0.16 起是 `versions/v0.16-usermode`），并用 QEMU 跑 `-M pc`、`-M q35`、128 MB、4GB、486 五种配置。
- 浏览入口：[Releases](https://github.com/Holmes-2011/The-Develop-of-zeroOS/releases) 与 [Tags](https://github.com/Holmes-2011/The-Develop-of-zeroOS/tags)。当前共 **22 个标签 / 22 个 Release**（`v0.16` 已发布）。
- `v0.16` 标签打在 `6634947`（用户态那一版）。标签之后 `main` 上还有两笔**不改变行为**的提交：`e61f19b`（文档口径）与 `e2715bb`（`version` 命令改用 `kernel_version_string()`、`tools.h` 注释）。它们会随下一次发布（v0.17）进入归档；`v0.16` 的 Release 页面内容仍是打标签时的快照。

## 如何查看某一版

| 想看的 | 位置 |
|---|---|
| 这一版是什么、测了什么、查出什么缺陷、证据在哪 | `versions/<目录>/TEST-RESULTS.md` |
| 用该版本自己的源码重建后抓的原始串口输出 | `versions/<目录>/serial-output.txt` |
| 协议阶段日志（v0.14 起） | `versions/<目录>/bridge-test.log` |
| Release 说明 | `release-notes/<标签名>.md` |
| Release 页面 | `https://github.com/Holmes-2011/The-Develop-of-zeroOS/releases/tag/vX.Y.Z` |

复现某一版：

```bash
./versions/build-and-test.sh v0.3-idt     # 早期版本（内核 ≤ 40 扇区、模块少）
cd versions/v0.16-usermode && make && ./test-boot.sh   # v0.13 之后的版本
```

`build-and-test.sh` 用版本目录里的源码（以及该版本实际拥有的文件）重新构建、启动 QEMU、抓串口日志；v0.13 之后模块数到 30+、内核预留 128 KB，该脚本跑不了，要用各版本目录里的 `test-boot.sh`（README 与 `versions/README.md` 均已注明）。

## 版本档案目录约定

- 仓库根目录**只有 `README.md` 和 `LICENSE`**，所有源码都在 `versions/` 下。
- 当前版本是 `versions/v0.16-usermode/`——要编译就进这个目录跑 `make`；其余目录是历史快照，用来追溯每一版改了什么、测过什么。
- 每个版本目录都有 `TEST-RESULTS.md`；v0.1 / v0.2 等早期版本只有 `kernel.c`，v0.3 / v0.5 保留了上游原始 zip。
- 所有版本共用一套测试环境：macOS 26.6.2（Apple Silicon）、QEMU 10.0.2、默认 `-M pc`、兼容 `-M q35`、32 MB 内存、clang 21.0.0（`--target=i386-unknown-none`）+ NASM 3.02 + Zig 0.16.0 的 LLD。

## 版本号与诚实标注

- 项目整体阶段仍是 README 开头写的 **V0.0.1（早期）**；引导层与内核已经推进到 **v0.16**。两者不矛盾：前者是项目阶段，后者是内核版本。
- `versions/README.md` 特别说明：上游 README 里的 v0.1 是"清屏 + 停机、无任何输出"，而 `v0.1-hello/` 里是**打印 Hello** 的更早草稿、版本号没有标注；`v0.0.1-bootloader/` 是 GitHub 仓库推送前的原始状态。
- 没有被实测证实的也如实标注：17 号 `#AC` 的对齐检查（QEMU 未实现该功能，4 种 CPU 型号都触发不出，修正是依规范做的）；串口 `0x3F8` 的电气时序（只有真机 + 示波器能验）。所有"失败"结论都经过对照实验验证。

---

**相关页面**：[工具层与权限](Tools-and-Permissions) · [版本历史](Version-History)
