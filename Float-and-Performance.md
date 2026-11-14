# 浮点与性能

> v0.10 用 CPUID 判断 CPU 是否支持浮点单元（floating-point unit, FPU）与 SSE2（streaming SIMD extensions 2），支持就打开、不支持就照常启动；再配上自己写的数学函数和 `bench` 实测速度——这一页说明浮点是怎么开起来的、数学函数准不准、以及那组速度数字对 Agent 路线意味着什么。

## 为什么先做浮点

项目决定把模型和 Agent 放进 zeroOS 本机运行（见 [Agent 路线图](Agent-Roadmap)），推理全是浮点矩阵运算。v0.10 是这条路线上的第一块砖：没有浮点，后面的推理引擎无从谈起；没有实测速度，也就不知道 1B ~ 3B 的模型到底能不能跑。

这一版同时补了 `kstring.c` 里 `memset` / `memcpy` 等函数——编译器在裸机上也可能生成对它们的调用。

## CPUID 检测与开启（v0.10）

CPUID 是 x86 的"问 CPU 自己"指令，能读出厂商、型号和特性位。这一节说 zeroOS 怎么先确认这条指令存在，再据此决定开不开浮点。

### 先确认 CPU 支持 CPUID

有些老 CPU（早期 486）没有 CPUID 指令，执行它就是非法指令。`cpu.c` 的做法是翻转 EFLAGS 的第 21 位（ID 位），能翻转就说明支持 CPUID：

```c
pushfl; popl before;
movl before, after; xorl $0x200000, after;
pushl after; popfl; pushfl; popl after;
```

不支持时 `cpu` 命令显示厂商 `(no CPUID)`，然后直接返回——这种 CPU 也不可能支持 SSE2。

### 读特性位

| 信息 | CPUID 位置 |
|---|---|
| 厂商字符串 | 叶 0 的 EBX / EDX / ECX 拼成，如 `GenuineIntel` |
| FPU / FXSR / SSE / SSE2 / SSE3 | 叶 1：EDX 第 0 / 24 / 25 / 26 位，ECX 第 0 位 |
| TSC（time-stamp counter，时间戳计数器） | 叶 1 EDX 第 4 位 |
| 型号字符串 | 扩展叶 `0x80000002` ~ `0x80000004`，每叶 16 字节 |
| 恒定 TSC | 扩展叶 `0x80000007` EDX 第 8 位 |

### 开启 FPU + SSE2

四个条件全满足（FPU、FXSR、SSE、SSE2）才开：

- **CR0**：清 EM（第 2 位，置 1 表示"没有浮点单元、浮点指令一律报错"），置 MP（第 1 位）和 NE（第 5 位，浮点错误走 `#MF` 异常而不是老式 IRQ13）；
- **CR4**：置 OSFXSR（第 9 位，开启 SSE 指令）和 OSXMMEXCPT（第 10 位，SSE 浮点错误走 `#XM`）；
- 最后 `fninit` 把 x87 复位到默认状态。

MXCSR（SSE 控制与状态寄存器）开机默认 `0x1F80`：所有 SSE 浮点异常都被屏蔽，所以除零得到 inf、`0/0` 得到 NaN，而不是报异常——这正是数值计算想要的行为，`mathtest` 里也实测了这两条。

`cpu` 命令的输出（v0.15.1 档案）：

```text
vendor: GenuineIntel
model:  QEMU Virtual CPU version 2.5+
features: fpu fxsr sse sse2 sse3 tsc
floating point: enabled (x87 + SSE2)
clock: TSC at 1000 MHz
```

### 没有 SSE2 的机器怎么办

v0.10 实测过 `-cpu 486`、`pentium`、`pentium3`（都没有 SSE2）：**系统正常启动，浮点自动关闭**，`mathtest` / `bench` 提示不可用，`memtest` 照常通过。486 / Pentium / Pentium III 三组各 39/39 项检查（v0.10.1 为 40/40；v0.15.1 的 486 配置是 138/138、`memtest` 26/26）。

## kmath：推理要用的数学函数

`kmath.c` 提供单精度函数，每个都对应推理里的一个位置：

| 函数 | 用途 | 实现方式 |
|---|---|---|
| `sqrtf` | RMSNorm / LayerNorm 归一化 | 直接调 SSE 的 `sqrtss`，硬件保证正确舍入 |
| `expf` | softmax、SiLU / GELU 激活 | 拆成 `2^n · e^r`（Cody-Waite），`e^r` 用 7 阶泰勒多项式 |
| `logf` | RoPE（rotary position embedding，旋转位置编码）的频率 | 拆成 `e·ln2 + ln m`，再用 `2·atanh(s)` 级数 |
| `powf` | RoPE 的 `10000^(-2i/d)` | `expf(y * logf(x))`；负数的幂返回 NaN |
| `sinf` / `cosf` | RoPE 的旋转 | 先规约到 `[-π/4, π/4]`（π/2 拆成三段），再按象限选多项式 |
| `tanhf` | GELU 的近似 | `1 - 2/(expf(2x)+1)`；极小值直接用 x |
| `floorf`、`fabsf`、`isnan`、`isinf` | 辅助 | 位操作 / 类型转换 |

`kmath.h` 里写明了规矩：**这个文件用 SSE 编译，只能在主循环里调用，不能在中断里调用**。打印浮点数的 `console_write_float()` 也放在这里，因为 `console.c` 属于核心代码、不能碰浮点。

## mathref.h 与误差怎么算

`mathref.h` 由 `gen_mathref.py` 生成，不用手改。脚本用 Python 双精度的 `math` 库算参考值，并且**先把输入舍入成 float**，这样比较才公平。误差定义：

```text
误差 = |zeroOS 结果 - 参考值| / max(|参考值|, floor)
```

`floor = 1` 时接近绝对误差（sin、cos、tanh、log 在 1 附近）；`floor` 很小时接近相对误差（exp、sqrt、pow）。最后以 float 的机器精度 `eps = 2^-23` 为单位报出来。

`mathtest` 实测的最大误差（v0.10 档案，与 v0.15.1 串口输出一致）：

| 函数 | 测试点 | 最大误差 | 门槛 |
|---|---|---|---|
| `sqrtf` | 12 | 0.19 eps | 1 |
| `expf` | 82（-87 ~ 88） | 0.56 eps | 4 |
| `logf` | 23（1e-30 ~ 3e38） | 0.47 eps | 4 |
| `sinf` | 45（含 12345.678） | 0.34 eps | 4 |
| `cosf` | 45 | 0.25 eps | 4 |
| `tanhf` | 44 | 0.30 eps | 4 |
| `powf` | 21（RoPE 的 `10000^(-2i/d)` 等） | 2.89 eps | 32 |

## mathtest：12 项自检

`mathtest` 检查 12 件事，通过与否用绿 / 红显示，最后一行汇总：

1. 基本浮点运算；
2. `1/0 = +inf`（不报异常）；
3. `0/0 = nan`（不报异常）；
4. `sqrtf` 精度；
5. `expf` 精度；
6. `logf` 精度；
7. `sinf` 精度；
8. `cosf` 精度；
9. `tanhf` 精度；
10. `powf` 在 32 eps 内（RoPE 频率用得到）；
11. 特殊值：`expf(-200)`、`expf(200)`、`logf(0)`、`logf(-1)`、`sqrtf(-1)`；
12. **中断不破坏 XMM 寄存器**（等 30 次时钟中断后比对 xmm0 ~ xmm7）。

v0.15.1 档案里的实际输出：

```text
  [ok]   sqrtf: 12 points, max error 0.19 eps (limit 1)
  [ok]   expf : 82 points, max error 0.56 eps (limit 4)
  [ok]   logf : 23 points, max error 0.47 eps (limit 4)
  [ok]   sinf : 45 points, max error 0.34 eps (limit 4)
  [ok]   cosf : 45 points, max error 0.25 eps (limit 4)
  [ok]   tanhf: 44 points, max error 0.30 eps (limit 4)
  powf : max error 2.89 eps
  [ok]   powf within 32 eps (RoPE frequencies)
  [ok]   special values (exp/log/sqrt)
  [ok]   xmm0-7 survive 30 timer interrupts
mathtest: 12/12 passed
```

## bench：实测矩阵运算速度

### 测什么

语言模型生成一个词，绝大部分时间花在"矩阵 × 向量"上，每个参数做一次乘加。所以 `bench` 测每秒能做多少次乘加，就能估算每个词要多久：`每词时间 ≈ 参数个数 ÷ 每秒乘加次数`。

测试矩阵 `1024 × 1024`（约等于一个小模型里一层的大小），每 32 个权重一组共用一个缩放系数，三种权重格式各跑至少 1 秒：

| 格式 | 每权重占用 | 说明 |
|---|---|---|
| f32 | 4 字节 | 不量化 |
| q8 | 1 字节 | `-127 ~ 127` |
| q4 | 半个字节 | `-8 ~ 7`，两个权重挤在一个字节里 |

v0.10.1 起计时改用 TSC。以前数时钟中断，满负荷时会丢中断、把时间算短、测出的速度偏高——Mac 满载时跑 `bench`，数中断读到的时间慢了 **19.36%**，TSC 只差 **-0.28%**。

### v0.10 的记录

| 权重格式 | 速度 | 1B 模型 | 3B 模型 |
|---|---|---|---|
| f32 | 80.7 M 次乘加 / 秒 | — | — |
| q8 | 64.4 M 次乘加 / 秒 | 15.5 秒 / 词 | 46.6 秒 / 词 |
| q4 | 62.9 M 次乘加 / 秒 | 15.9 秒 / 词 | 47.7 秒 / 词 |

`docs/agent-design.md` 的"实测约束"表把这一组概括为：QEMU 软件模拟 x86 下**约 6 千万次乘加 / 秒**，**1B ≈ 15 秒 / 词，3B ≈ 47 秒 / 词**。只算矩阵运算、单核。QEMU 在非 x86 的 Mac 上逐条模拟 x86 指令，真机会快很多倍——但本机没有 x86 硬件，**真机速度没有实测**。

### 数字怎么引用才诚实

同一台机器、同一条命令，不同次运行的差别可以很大。v0.15.1 档案里的一次运行为 `f32 43.0`、`q8 20.7`、`q4 31.8 M 次乘加 / 秒`，对应 8 位 1B ≈ 48.3 秒、3B ≈ 144.8 秒，4 位 1B ≈ 31.4 秒、3B ≈ 94.3 秒。v0.12 的测试记录里出现过类似现象：Mac 很忙时 QEMU 会停顿，内核记的是真实时刻。**引用具体数字时要注明是哪一次记录**，不要混着比。

`bench` 需要约 6MB 内存。4MB 配置下它正确报 `not enough memory` 并返回，其余检查照常通过。

## 为什么核心代码和浮点代码要分开编译

zeroOS 现在只有一条执行流。中断处理程序属于"核心代码"，用 `-mno-sse -mno-80387` 编译，根本不碰浮点 / XMM 寄存器，所以 SSE 计算被中断打断后，回来时寄存器原封不动——不需要在中断里保存 XMM。

Makefile 里是两组完全不同的编译选项：

| 组 | 文件 | 关键选项 |
|---|---|---|
| 核心代码 | 所有中断处理、`kernel.c`、`console.c`、`heap.c`…… | `-march=i486 -mno-mmx -mno-sse -mno-sse2 -mno-avx -mno-80387` |
| 浮点代码 | `kmath.c`、`floattest.c`、`bench.c`、`simd_test.asm` | `-march=pentium4 -msse -msse2 -mfpmath=sse -mno-avx -mstackrealign` |

这个前提有三道防线：

1. **编译器**：核心代码里写浮点运算直接链接失败（实测报 `undefined symbol: __addsf3`）；
2. **构建检查**：链接后用 `objdump` 扫核心目标文件，出现 `%xmm` / `%mm` / `%st` 指令就报错；同时全内核禁止 AVX（`%ymm`）；
3. **运行时测试**：`mathtest` 实测 30 次中断后 xmm0 ~ 7 不变。

核心代码还要按 486 生成指令。不写 `-march` 时 clang 默认按 Pentium 4 生成，会用到 `cmov`（Pentium Pro 才有）——v0.10 用 `-cpu 486` 实测崩在 `pit_init` 的 `cmovnel`，才发现 **v0.6 ~ v0.9 实际上要求 Pentium Pro 以上**。现在构建时会扫 `cmov`，有就报错。

以后有了多任务（路线图里的 v0.17），切换任务时必须用 FXSAVE / FXRSTOR 保存和恢复浮点上下文，这条"中断不碰 XMM"的前提就不够用了。

## simd_test.asm 怎么验证中断不破坏 XMM

这段汇编把 32 个已知的 float 装进 xmm0 ~ xmm7，然后循环 `sti; hlt` 等 30 次中断（时钟每 10 毫秒一次，约 0.3 秒），最后把 8 个寄存器存回内存，由 C 代码逐个比对。测试同时检查等待期间 `pit_ticks()` 至少前进了 25，确保真的经过了中断。

## 这些数字对 Agent 路线的约束

| 约束 | 数字 | 影响 |
|---|---|---|
| 内存 | 32 位地址空间，只用 3GB 以下 | 3B 模型必须 **4 位量化**（约 1.5GB）；1B 可以 8 位（约 1GB）。更大的模型要先升级到 64 位 |
| 速度 | QEMU 下约 6 千万次乘加 / 秒 | 1B ≈ 15 秒 / 词，3B ≈ 47 秒 / 词；真机快很多倍但仍是单核 |
| 权重读取 | GB 级 | 装不进启动镜像，需要 [硬盘驱动](Disk-Driver) 从第二块磁盘读 |

换句话说，v0.10 的 `bench` 不只是"跑个分"：它把"模型放在哪、要不要量化、为什么必须先有硬盘驱动"这些问题用实测数字定了下来。

## 未实测与已知限制

| 项目 | 状态 |
|---|---|
| 真机速度 | 没有 x86 硬件，只有 QEMU 软件模拟的数字；真机快很多倍是推断，未实测 |
| 浮点异常 | MXCSR 保持默认（SSE 浮点异常全屏蔽），只实测了 inf / NaN 路径；打开异常的情况没测 |
| AVX | 明确禁止使用（不是所有 x86 CPU 都有），构建时扫描 |
| 老 CPU 浮点 | 没有 SSE2 的 CPU 上浮点整体关闭，`mathtest` / `bench` 不可用 |
| 多任务浮点上下文 | 还没有多任务；FXSAVE / FXRSTOR 要等 v0.17 |

## 来源

- [README.md](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/README.md)：v0.10 / v0.10.1 版本记录、`cpu` / `mathtest` / `bench` 命令说明
- [docs/agent-design.md](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/docs/agent-design.md)：「实测约束」表与路线图
- [v0.10-float/TEST-RESULTS.md](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.10-float/TEST-RESULTS.md)：精度、bench、486 配置与对照实验
- [v0.10.1/TEST-RESULTS.md](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.10.1/TEST-RESULTS.md)：TSC 与数中断的计时对比
- [versions/v0.15.1/cpu.c](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.15.1/cpu.c)、[kmath.c](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.15.1/kmath.c)、[bench.c](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.15.1/bench.c)、[floattest.c](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.15.1/floattest.c)、[simd_test.asm](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.15.1/simd_test.asm)、[Makefile](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.15.1/Makefile)
- [versions/v0.15.1/serial-output.txt](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.15.1/serial-output.txt)：`cpu` / `mathtest` / `bench` 原始输出

---

**相关页面**：[架构总览](Architecture) · [硬盘驱动](Disk-Driver) · [Agent 路线图](Agent-Roadmap) · [测试与验证](Testing-and-Verification)
