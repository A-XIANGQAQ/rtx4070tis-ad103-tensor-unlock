![RTX 4070 Ti SUPER AD103 tensor unlock](assets/readme/banner.png)

# RTX 4070 Ti SUPER (AD103, `10de:2705`) — Windows UEFI tensor unlock

把上游 [`JustAResearcher/gpu-unlock-ada`](https://github.com/JustAResearcher/gpu-unlock-ada) 的
MSI AD104 Windows UEFI 端口移植到一张 **ASUS B550-I + AD103 4070 Ti SUPER**，在 NVIDIA 驱动
绑定之前改掉 SM 的权限位，拿到 FP32-累加 tensor 路径的 2× 算力。

> **2026-12-08 状态**：常驻 DXE（BrightRaider v2.2.1 `[I]`）已接管日常启动，
> `RUN0002`–`RUN0005` 连续冷启动全部自动解锁，320 W override 与 S3 保活同时在线。
> 前提是 BIOS `Fast Boot=Disabled`——12/06 两次「开机没解锁」的根因就是 AMI FastBoot
> 跳过 BDS、不派发 `DriverOrder`，证据链见 [docs/FASTBOOT.md](docs/FASTBOOT.md)。
> 当前状态与最近实测数字固定在 [docs/STATUS.md](docs/STATUS.md)。

## 结果

`mma_bench`，register-resident 指令发射率，20000 iter，66 SM，sm_89。

| 模式 | stock | 解锁 285 W | 解锁 320 W | 倍数 | 角色 |
|---|---:|---:|---:|---:|---|
| `f16/f32`（FP16 in, FP32 acc） | 88.0 | 176.1 | **181.3** | **2.06×** | 目标 |
| `bf16/f32`（BF16 in, FP32 acc） | 87.9 | 175.6 | **182.2** | **2.07×** | 目标 |
| `e4m3/f32`（FP8 in, FP32 acc）※ | 170.63 | 319.58 | **360.33** | 1.87–2.19× | 目标 |
| `f16/f16`（FP16 acc） | 175.6 | 175.1 | 180.9 | 1.00× | 对照 |
| `s8/s32`（INT8） | 352.5 | 348.0 | 367.8 | 0.99× | 对照 |
| `dp4a` | 87.0 | 87.7 | 89.8 | 1.01× | 对照 |
| `ffma`（scalar FP32） | 41.8 | 41.5 | 41.7 | 0.99× | 对照 |

※ 这一行是 `mma.m16n8k32.e4m3.e4m3.f32` 的**指令发射率，不是 GEMM**，和其余六行不是同一个
仪器。上游在真 GEMM 上量到 FP8 只有 0.3%。两件事不矛盾，理由见 [docs/EVIDENCE.md](docs/EVIDENCE.md)。

单位 TF/s。对照组不动，说明改的只是 FP32-累加那条路径。

**判据只用比值，不用绝对值：`f16/f32 ÷ f16/f16`，stock ≈ 0.50、解锁 = 1.00。**
绝对值会随 SM 频率整体漂 6%，降频狠了 `f16/f32` 能落到 88，和没解锁的样子一样。

数值校验 `gemm_check` 六组共 **159870 个 cell**，全部 `failures=0 max_abs=0`。
原始输出在 [results/](results/)，仪器条件与全量数字在 [docs/EVIDENCE.md](docs/EVIDENCE.md)。

## 现在怎么用

```powershell
# 1) 十秒判定：current_boot=true 且 unlock_ok=true 才算这一次开机解锁了
& "G:\workspace\52-GPU固件与解锁\工具\brightraider\pkg\bin\gpu-unlock.exe" verify --no-bench

# 2) 看事务日志（ESP 的 \GPU-UNLOCK\ 每次冷启动 +1）
& "G:\workspace\52-GPU固件与解锁\工具\brightraider\pkg\bin\gpu-unlock.exe" logs scan

# 3) 算力层：看比值，不看绝对值
cd bench; .\cublas_gemm.exe
```

完整判读、Event 30 检查、失败分诊见 [docs/VERIFICATION.md](docs/VERIFICATION.md)。

## 两条路线

| 路线 | 什么时候用 | 怎么装 | 代价 |
|---|---|---|---|
| **A. 常驻 DXE**（默认） | 日常 | BrightRaider v2.2.1 `[I]`，ESP + `DriverOrder`，BDS 阶段自动执行 | 占用 ESP ~85 MB；依赖 BIOS `Fast Boot=Disabled` |
| **B. U 盘手动引导**（救援） | 常驻驱动被清理时 | fork 分支编译 → `deploy-usb.ps1` → F8 → `U` | 每次开机插盘、约 40 秒 |

安装、验证、回滚、换卡、从提交重建，全部命令在 [docs/SETUP.md](docs/SETUP.md)。

## 方法

三步，全部在开机的 UEFI 阶段完成，早于 NVIDIA 驱动绑定（常驻路线由 DXE 驱动在 BDS 阶段
自动执行同样三步）：

1. 读显卡 VBIOS，解析 FWSEC 描述符，释放 WPR2。
2. 从 GSP Falcon 里以 heavy-secure 模式拉起 FWSEC，再走 SEC2 Booter。
3. 写 `FEAT_OVR_PLM=0xffffffff`、`SS0=0x88888888`、`SS1=0x8`，然后对 GPU 做一次 PCIe FLR，
   验证三个值在 FLR 后仍然保持。

第 2 步里 V67 payload 实际做的是**四写**：WPR_CFG `0x1fa7cc` ← `0xfffff0ff`、FBPA `0x9a0148`
← `0xffffffff`、WPR `0x1fa7c4` ← `0xffffffff`、FEAT_OVR_PLM `0x823804` ← `0xffffffff`，
随后置 marker `0x67b00001` 并停 SEC2；第 3 步是 EFI 侧补的 selector 写入。四个目标与偏移
可用 `python tools\payload-report.py` 从本机 payload 复算。

驱动随后加载时看到的是「权限已全开」的硬件状态。改动的寄存器原文见
[docs/EVIDENCE.md](docs/EVIDENCE.md)。

## DLSS 和帧生成：没有收益

| 路径 | 用什么硬件 | 受这次解锁影响吗 |
|---|---|---|
| 帧生成（Frame Generation） | Optical Flow Accelerator，独立单元 | **否** |
| DLSS 超分 | tensor core `HMMA.16816.F16`（FP16 累加） | **否** |
| 本次解锁 | `HMMA.16816.F32` / `BF16.F32` / `FP8.F32`（FP32 累加） | 是 |

3DMark 实测 `+0.09%` / `+0.21%`，都在噪声内。`f16/f16` 解锁前后都是 175–188，已是 sm_89 的
FP16 tensor 峰值，DLSS 超分走的就是那条；帧生成根本不碰 tensor core。
完整证据与「想自己测帧率」的四步见 [docs/DLSS.md](docs/DLSS.md)。

## 易失性

`SS0` / `SS1` 是 volatile 寄存器。**完全断电后 `SS1` 回到 `0x1`、`SS0` 回到某个新的随机值**。
常驻路线下这不是问题：DXE 在每次冷启动的 BDS 阶段重写一遍；S3 睡眠靠 ShadowFACS 保活
（`verify` 里 `S3 ARMED` 即该项生效）。只有「冷启动 + Fast Boot 跳过 BDS」这一种组合会漏，
所以 Fast Boot 必须关。

U 盘路线保留作救援：「断电后回到 stock」别拿 `SS0` 的等号去验，它每次冷启动都不同；
看 `SS1==0x1` 加 `readout1` 的 `full=0` 就够了。实测见
[docs/EVIDENCE.md](docs/EVIDENCE.md)。

## 硬件

| 项 | 值 |
|---|---|
| GPU | NVIDIA RTX 4070 Ti SUPER，AD103，`10de:2705`，16376 MiB，66 SM |
| VBIOS | `95.03.45.40.c5` |
| 驱动 | 621.47（U 盘期 621.01，两侧都验证过） |
| 主板 | ASUS ROG STRIX B550-I GAMING，BIOS 4304（`Fast Boot=Disabled`） |
| CPU | AMD Ryzen 7 5700X3D（无核显） |
| OS | Windows 11 专业工作站版 `10.0.26300` Build 26300，Secure Boot 关闭 |
| PCI | `0000:08:00.0`，BAR0 `0xFB000000`（16 MiB），BAR1 16 GiB（Re-BAR 开） |
| 功耗 / 频率 | 出厂 285 W；320 W VBIOS override 生效中。`clocks.max.sm` 3165 MHz，PCIe Gen4 ×16 |

## 仓库结构

```
windows/ad103-2705/       本卡的移植（在 fork 分支上，不在这里）
bench/                    四个探针 + build.cmd，见 bench/README.md
tools/                    七个脚本 + BrightRaider v2.2.1 包，见 tools/README.md
results/                  原始 benchmark 输出 + SHA256SUMS，见 results/README.md
runlogs/                  13 份 U 盘原始启动日志 + SHA256SUMS
runlogs/dxe-fastboot-fix/ 5 份常驻 DXE 日志（RUN0001–0005）+ SHA256SUMS
docs/                     十二篇文档，见 docs/README.md
```

`bench/*.cu`、`bench/build*.cmd`、`tools/` 下除一个文件外都是自己写的 MIT，首行带 SPDX。
例外是 `tools/gen_profile.py`，它内嵌上游 `profile.c` 的函数体，按 GPL-2.0 算衍生作品，
标的是 `GPL-2.0-only`。

`results/` 里有两份故意留着的异常样本：`cublas-contaminated.txt`（后台有游戏占 GPU）和旧
cuBLAS 采样里 `fp16/fp16acc` 4588 那条（alpha 宽度 bug，每个 GEMM 输出全零矩阵）。
两条都记在 [docs/PITFALLS.md](docs/PITFALLS.md)。

## 边界

- **只声明这一张卡、这一个 VBIOS、这一次构建**。跨板型、跨 VBIOS 是空白；换卡要重做
  machine profile（[docs/SETUP.md](docs/SETUP.md) §4）。
- **比值才是结论**。任何绝对值都要带功率帽、驱动、SM 时钟、探针名四要素，否则只能当线索。
- **`e4m3` 行是发射率**，不是对 FP8 负载的预测；真实 GEMM 受带宽与功率墙约束。
- **EFI 源码不在本仓库**，在 fork 分支；二进制不进仓库（可从源码重现，哈希稳定）。
- **第三方数字都是转述**，没有 clone、编译、复现，分级见 [docs/APPLICATIONS.md](docs/APPLICATIONS.md)。

## License

MIT，见 [LICENSE](LICENSE)。例外：`tools/gen_profile.py` 是 `GPL-2.0-only`。

## 致谢

- [`JustAResearcher/gpu-unlock-ada`](https://github.com/JustAResearcher/gpu-unlock-ada)：
  本移植的上游，MSI AD104 Windows UEFI 端口的原作者
- [`BrightRaider/universal-gpu-unlock`](https://github.com/BrightRaider/universal-gpu-unlock)：
  v2.2.1 的 `[I]` 常驻 DXE 方案（`DriverOrder` 注册、S3 ShadowFACS、免 U 盘安装器）
- [`impacifist/Windows-GPU-UNLOCK`](https://github.com/impacifist/Windows-GPU-UNLOCK)：
  上游 snapshot/delta 策略来源；它在多显示子节点与 aggregate console 上更成熟，差距记在
  [docs/LANDSCAPE.md](docs/LANDSCAPE.md)
- [`unitypit71/rtx4070tisuper-tensor-unlock`](https://github.com/unitypit71/rtx4070tisuper-tensor-unlock)：
  同型号的 Linux 侧完整案例
- [`Zagitta/gpu-unlock`](https://github.com/Zagitta/gpu-unlock)：机制的最初实现
