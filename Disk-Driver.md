# 硬盘驱动

> v0.11 先定一个统一的块设备接口，再实现 ATA（IDE）PIO 只读驱动，支持 LBA48（48 位逻辑块寻址，logical block addressing）；配套的测试盘生成器让每一块盘、每一个扇区都可校验——这一页说明驱动的分层、命令用法、实测速度和已知边界。

## 为什么 Agent 需要硬盘

启动镜像 `build/os-image.bin` 会被补零到 512 KB，内核本身限制在 128 KB（`KERNEL_SECTORS` = 256 个扇区）。模型权重是 GB 级的，无论如何都装不进启动镜像，只能从第二块磁盘读——这就是 v0.11 的出发点。v0.11 的路线是"轻量"：先做最简单的块设备接口 + ATA PIO，AHCI（advanced host controller interface，SATA 模式）和 NVMe（NVM Express）以后挂在同一个接口下，上层代码不用改。

## 块设备接口 blockdev

所有硬盘驱动都实现同一个读函数，上层（现在的测试命令、以后的文件系统）只认它：

```c
struct block_device {
    char               name[8];        /* "ata0"、"ata1"…… */
    char               model[41];      /* 硬盘自己报的型号 */
    unsigned long long sectors;        /* 一共多少个扇区 */
    int                lba48;          /* 支持 48 位寻址（能访问 128GB 以上） */

    int (*read)(struct block_device *dev, unsigned long long lba,
                unsigned int count, void *buf);

    void *driver_data;
};
```

| 约定 | 内容 |
|---|---|
| 统一入口 | `blockdev_read(dev, 扇区号, 扇区数, 缓冲区)`，越界和 `count == 0` 在接口层就拒绝，不交给驱动 |
| 注册 / 查找 | `blockdev_register()`、`blockdev_get()`、`blockdev_find()`、`blockdev_count()`，最多 8 个设备 |
| 扇区大小 | 512 字节（`SECTOR_SIZE`） |
| 一次读多少 | 接口允许一次读很多扇区，由驱动按硬件上限自己分批 |
| 缓冲区 | 调用方缓冲区按 4KB 对齐；`blockdev_alloc_buffer()` 负责申请，因为 `kmalloc` 只保证 8 字节对齐 |
| 写 | **没有**。写盘属于"破坏性"操作，届时要接上 Agent 设计里的权限检查 |

接口按以后 DMA 驱动的需要设计：一次读很多扇区、4KB 对齐。ATA PIO 用不上这两点，但现在就这样约定，以后换驱动时上层不用改。

## ATA PIO 驱动（v0.11）

### 探测

ATA（advanced technology attachment，即 IDE）驱动探测两个通道的主 / 从盘，共 4 个位置：

| 通道 | 命令块端口 | 控制端口 |
|---|---|---|
| 主 | `0x1F0` | `0x3F6` |
| 从 | `0x170` | `0x376` |

对每个位置发 IDENTIFY（`0xEC`）命令：状态读到 `0xFF` 说明总线"悬空"（这个通道没有控制器）；状态为 0 说明没接设备；IDENTIFY 之后 `LBA1` / `LBA2` 非 0 说明是光驱（ATAPI）或别的东西，直接跳过。型号来自 IDENTIFY 返回的第 27 ~ 46 个字（每个字里两个字节是反的），容量看第 83 字的第 10 位判断是否支持 LBA48：支持就读第 100 ~ 103 字，不支持读第 60 ~ 61 字。

找到的盘按顺序注册成 `ata0`、`ata1`……`ata_init()` 返回找到的硬盘数。

### PIO 读

PIO（programmed input/output）不做 DMA（direct memory access），CPU 通过 `0x1F0` 数据端口一次搬 2 字节，用 `rep insw` 搬完一个扇区。轮询状态寄存器，不用中断（`nIEN` 置位）；每次选盘、发命令后读 4 次备用状态寄存器凑约 400 纳秒的延迟；每一次等待 BSY 清零或 DRQ 置位都有 2 秒超时。

| 寻址 | 命令 | 单条命令最多扇区 | 扇区计数写法 |
|---|---|---|---|
| LBA28 | `0x20` | 256 | 256 写成 0 |
| LBA48 | `0x24` | 65536 | 65536 写成 0；每个寄存器先写高字节、后写低字节 |

LBA48 的寄存器写入顺序是**先高后低**。v0.11 的对照实验里故意把顺序写反，8MB 校验、LBA28/LBA48 交界扇区、143GB 扇区、`diskbench` 全部失败——测试能抓到这类错误。

ATA 初始化放在开中断之后（`kmain` 里 `sti` 之后），因为等待超时要用时钟。

### q35 上什么也找不到

QEMU 的 `q35` 机型、以及现代电脑的 SATA 控制器默认工作在 AHCI 模式，没有这些老式 IDE 端口。驱动在那里不会卡住，只是找不到硬盘，启动日志打 `no ATA disks`。

## 四个命令

### disks

```text
ata0: 512 KB, LBA48, "QEMU HARDDISK"
ata1: 143 GB, LBA48, "QEMU HARDDISK"
```

容量显示规则：小于 1GB 显示 KB 或 MB，更大显示 GB。没有硬盘时提示 `no disks found (only ATA/IDE is supported for now; AHCI/NVMe come later)`。

### diskread `<盘> <扇区>`

读一个扇区，打印前 64 字节（十六进制 + 可打印字符），再单独报告最后两个字节是不是引导签名 `55 AA`。v0.11 实测读启动盘第 0 扇区，结尾正是 `55 AA`。参数越界报 `sector out of range`，盘名不存在报 `no such disk`，参数不是数字报用法。

### diskcheck `<盘> <起始> <数量>`

逐扇区校验测试图案，每次读 2048 个扇区（1MB）——这个大小超过 LBA28 单条命令的 256 上限，顺带测到驱动的 LBA48 大块读和分批路径。

图案由 `fill_pattern()` 按扇区号现算（和 `gen_testdisk.py` 一致），不占额外内存。v0.13.2 起：数量超出盘尾时裁到盘尾并说明；内存紧张时按 2048 → 512 → 128 … 缩小每次读的块，而不是直接报内存不足。

### diskbench `<盘> <MB>`

读指定 MB（1 ~ 4096），测总毫秒数，算 KB/s，并估算读 1GB / 1.5GB / 3GB 要多久。核心代码不能做 64 位除法，所以 KB/s 拆成"整数部分 + 余数部分"计算，每一步都在 32 位以内——v0.11 第一次实现时用了 64 位除法，链接报 `undefined symbol: __udivdi3`，后来拆开了。

v0.15.1 档案里的实际输出：

```text
diskbench ata1 8
diskbench: read 8 MB in 2326 ms = 3521 KB/s
  loading 1 GB would take about 297 s, 1.5 GB about 446 s, 3 GB about 893 s
```

## 测试盘生成器 gen_testdisk.py

```bash
python3 gen_testdisk.py <输出文件> <大小MB> [额外写入的扇区号 ...]
```

每个扇区 512 字节的内容都能由扇区号算出来：

| 偏移 | 内容 |
|---|---|
| 0 ~ 7 | ASCII `zeroOSdk` |
| 8 ~ 15 | 扇区号 LBA（64 位，小端） |
| 16 ~ 511 | 124 个 32 位数：xorshift32 序列，种子由 LBA 算出 |

`diskcheck` 里是同一套 `fill_pattern()`，所以逐字节比对就能发现任何一位错误。额外扇区号可以远远超过"大小 MB"，文件会被扩展成**稀疏文件**——v0.11 用它在一块逻辑大小 143GB、实际只占约 9MB 的盘上测 48 位寻址。

## 实测结果（v0.11 档案）

| 测试项 | 结果 |
|---|---|
| `pc` 重复 | 10/10，每次 57/57 项检查 |
| `q35` 重复 | 10/10，每次 52/52（没有老式 IDE 端口，正常启动并报告没有 ATA 硬盘） |
| 486 / Pentium III / 4MB / 4GB（pc）/ 4GB（q35） | 52/52、52/52、53/53、57/57、52/52 |
| 64MB 全盘校验（131072 个扇区，每次读 1MB） | 0 个错误 |
| 启动盘第 0 扇区 | 读出的正是引导代码，结尾 `55 AA` |
| 错误输入（扇区越界、不存在的盘、参数不是数字） | 都给出提示，不崩溃 |

测试盘布局：8MB 连续图案，加上 LBA28 能访问的最后一个扇区 268435455、只有 LBA48 才能访问的第一个扇区 268435456、以及约 143GB 处的扇区 300000000；逻辑大小 143GB，实际约 9MB。

### 读盘速度

| 每次读 | 速度 | 读 1GB | 读 1.5GB | 读 3GB |
|---|---|---|---|---|
| 128KB（256 扇区） | 约 4.1 MB/s | 约 4 分钟 | 约 6 分钟 | 约 12.6 分钟 |
| 1MB（2048 扇区） | 约 7–8 MB/s | 约 2.5 分钟 | 约 3.7 分钟 | 约 7.4 分钟 |

PIO 是 CPU 一次搬 2 字节，在模拟器里每次端口读写都要软件模拟，所以慢；以后的 AHCI / NVMe 用 DMA 会快很多。上表是 v0.11 的记录，也是 README 和设计文档引用的那组数字。

> 单次运行差异很大：v0.15.1 档案里的 `diskbench ata1 8` 是 3521 KB/s（约 3.4 MB/s），比上表低。v0.12 的测试记录里出现过类似现象——宿主机很忙时 QEMU 会停顿，内核记的是真实时刻。引用数字要注明出处，不要混着比。

### 对照实验

| 实验 | 结果 |
|---|---|
| 测试盘第 5000 扇区改掉 1 位 | `diskcheck: 16384 sectors, 1 bad (first at sector 5000)` |
| LBA48 寄存器写入顺序写反 | 8MB 校验、交界扇区、143GB 扇区、`diskbench` 全部失败 |
| 只接启动盘、不接第二块盘 | 只找到 `ata0`；访问 `ata1` 提示没这块盘，系统照常运行 |

## AHCI / q35 兼容性

这里有两件不同的事，容易混：

1. **驱动层面**：ATA PIO 只认老式 IDE 端口。`q35` 和现代真机默认是 AHCI，这个驱动什么也找不到——要等以后的 AHCI 驱动挂在 blockdev 接口下。
2. **启动镜像层面**：构建时镜像被补零到 512 KB。原因是 AHCI 路径下 SeaBIOS 要按容量推算磁盘几何，盘太小会推算失败，于是它认为"这不是一块可启动的盘"，连引导扇区都不载入，表现为静默黑屏。实测阈值：≤256 KB 失败，≥512 KB 成功；补零后 `pc` 15/15、`q35` 15/15。

第二件事和驱动无关——引导扇区压根没被执行时，里面写什么都无所谓。细节见 [兼容性与故障排查](Compatibility-and-Troubleshooting)。

## 为什么是只读，为什么先 ATA

- **只读**：写盘是"破坏性"操作，要过工具层的权限检查才允许。v0.11 先把读路径做扎实，写以后再做。
- **先 ATA PIO**：接口简单、不依赖 DMA 和中断，能把"块设备抽象 + 测试盘 + 校验方法"这套骨架先立起来。AHCI / NVMe 以后实现 `read`、注册到 blockdev 即可，上层命令和文件系统不用改。

对 Agent 路线的意义很直接：3GB 权重按 7–8 MB/s 读要约 7.4 分钟（v0.11 记录），这是"把模型放进本机"必须先接受的现实；要更快就得等 DMA 驱动。

## 已知限制

| 项目 | 说明 |
|---|---|
| 只支持 ATA/IDE | q35、SATA（AHCI 模式）、NVMe、U 盘都找不到——要等以后的驱动 |
| 只读 | 写盘以后做，要过权限检查 |
| 只认硬盘 | 光驱（ATAPI）跳过 |
| LBA28-only 老硬盘 | 走"每次最多 256 扇区"的分批路径，代码有，但 QEMU 模拟不出这种硬盘，**没有实测** |
| 扇区号显示 | `diskcheck` 显示的扇区号是 32 位，2TB 以上的位置显示会不对（读本身没问题） |
| 真机 | 只在 QEMU 的 `pc` 机型上跑过 ATA 路径；真机 SATA / NVMe 未测 |

## 来源

- [README.md](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/README.md)：v0.11 版本记录、测试盘用法、镜像补零兼容性
- [versions/README.md](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/README.md)：版本总表与测试环境
- [v0.11-disk/TEST-RESULTS.md](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.11-disk/TEST-RESULTS.md)：57 / 52 项检查、64MB 全盘校验、143GB 寻址、速度与对照实验
- [docs/agent-design.md](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/docs/agent-design.md)：硬盘驱动对 Agent 路线的作用
- [versions/v0.15.1/blockdev.h](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.15.1/blockdev.h)、[ata.c](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.15.1/ata.c)、[disktest.c](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.15.1/disktest.c)、[gen_testdisk.py](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.15.1/gen_testdisk.py)
- [versions/v0.15.1/serial-output.txt](https://github.com/Holmes-2011/The-Develop-of-zeroOS/blob/main/versions/v0.15.1/serial-output.txt)：`disks` / `diskread` / `diskcheck` / `diskbench` 原始输出

---

**相关页面**：[架构总览](Architecture) · [兼容性与故障排查](Compatibility-and-Troubleshooting) · [浮点与性能](Float-and-Performance) · [Agent 路线图](Agent-Roadmap)
