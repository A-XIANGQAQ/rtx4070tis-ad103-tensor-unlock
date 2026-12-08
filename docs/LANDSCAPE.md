# 生态与对照：上游、同卡移植、机制、引用规则

> 状态：2026-10/11 的快照。**第三方数字全部是转述**，没有 clone、编译、复现；
> 标「本仓库复核」的才是拿原始日志或 `results/` 核过的。引用前先看 §8。
> 本移植自己的历史在 [HISTORY.md](HISTORY.md)，应用层收益在 [APPLICATIONS.md](APPLICATIONS.md)。

## 1. 上游与本移植

血缘：`Zagitta/gpu-unlock`（Linux 内核模块，机制原创）→ `JustAResearcher/gpu-unlock-ada`
（Ada 内核模块）→ `windows/ad104-msi`（Windows UEFI 端口）→ 本仓库的
`windows/ad103-2705`（fork 分支 `A-XIANGQAQ/gpu-unlock-ada @ ad103-2705`）。

本移植的 base 是上游 `4e7fefc`。2026-10-28 核对：
`gh api repos/JustAResearcher/gpu-unlock-ada/compare/4e7fefc...main` 给出 **ahead_by = 84**，
228 个文件集中在 `docs/`、`diagnostics/bench`、`kernel/gpu_unlock` 与各卡报告，
**`windows/` 与 `firmware/` 下各 0 个文件**——改动集不相交，rebase 不需要解冲突。

其中与本卡有关的前十条：

| 日期 | commit | 内容 |
|---|---|---|
| 10-26 | `26fffa6` | 正式接纳 RTX 4080 SUPER（AD103，`10de:2702`） |
| 10-26 | `da96e3f` | **PLM 已打开时记 skipped，不再当解锁失败** |
| 10-26 | `d28c485` | 笔记本功耗上限读不到时接受 N/A |
| 10-26 | `5d2867e` | sm_89 以下 fp8 项打 `n/a` |
| 10-25 | `a13b3ea` | 补测 FP8（E4M3）发射率 |
| 10-25 | `86c28b1` | 新增 4070 Ti SUPER（`10de:2689`，AD102 家族） |
| 10-25 | `16978f9` `6dfb7d2` | AD103M 4090 Mobile（`10de:2757`）走 AD102 资产 |
| 10-25 | `e807ea3` | 接纳 4070（AD103，`10de:2709`） |
| 10-25 | `cd50969` `18f858f` | 4070 Ti（AD104 `2782`）、4070 SUPER（2783） |
| 10-25 | `b6b0c00` | 3050 6GB（GA107 `2584`）走 GA102 Booter 路径 |

`da96e3f` 与我们在 `RUN0007`–`RUN0012` 遇到的是同一件事，处理方向相反：上游**跳过**，
本仓库**接受 blank 入口态并继续事务**。两条都能走通，区别是上游不写寄存器，我们写完之后
`SS0`/`SS1` 一定是要的那一对。

**rebase 记录（2026-10-28）**：`517930f` → `d28c485`，33 个提交干净重放，tip 变 `5cc799c`，
原 tip 打成 tag `ad103-2705-pre-rebase-20261028`（未 force-push）。硬验收：
`windows/ad103-2705` 子树哈希前后同为 `70a027c1`；重建 EFI 仍为 106496 B、
sha256 `0705256564e57690ef51f282a81df99e9da5af411ae49b56fde110c6d99120c6`
（与 rebase 前逐字节相同）。结果同时记在 fork 的 `CHANGES.md` 与 [HISTORY.md](HISTORY.md)。

## 2. 同卡 `10de:2705` 的移植

| 仓库 | 更新 | 做法 | 与本仓库的关系 |
|---|---|---|---|
| `wyx1277348872-a11y/gpu-unlock-4070tis-ad103-win` | 10-25 | fork `Zihao-Wu06/gpu-unlock-for-windows`（再上游 Zagitta + gpu-unlock-ada），加 2705 profile 与一处拓扑修复 | **独立复现了我们的 PITFALLS #2**；另有非易失装法 |
| `HumbleUser33/gpu-unlock-ada-ad103-2704` | 10-27 | AD103 4080（`10de:2704`，Dell OEM），带 transaction journal 与 stock/unlocked 对照 | 邻卡；journal 结构可与 `RUN*.TXT` 对照 |
| `NeoChen1024/gpu-unlock-ad103` | 10-24 | AD103（4080 / 4080S），只读 preflight + 已复核 benchmark | 邻卡；preflight 思路与我们的 `preflight[6]` 同源 |
| `xHeaVeNxyz/gpu-unlock-ada-windows-ad103` | 10-27 | AD103 Windows 移植 | 未读源码，标题级 |

`wyx` 的 `PORT-2705.md`（330 W 上限、cuBLAS 8192³、8 次预热后 25 次取最好，**对方自述**）：

| 路径 | stock | 解锁 | 比值 |
|---|---:|---:|---:|
| FP32（CUDA core，对照） | 29.70 TFLOPS | 29.42 | **0.99×** |
| FP16 → FP32 累加 | 84.92 | 149.67 | **1.76×** |
| FP16 → FP16 累加（对照） | 85.96 | 149.08 | 1.73× |

两个对照是重点：标量 FP32 不动，解锁后 FP32 累加追平本来没被限速的 FP16 累加。GEMM 比值
低于发射率的 2×，因为 cuBLAS 还受带宽与调度限制。

同一处拓扑坑（对应 [PITFALLS #2](PITFALLS.md)）的原文：

> This board's firmware binds **two** child controllers to the target GPU. One exposes a
> Graphics Output Protocol and drives the console; the other exposes **no GOP at all**…
> Upstream's `DisplayChild()` required every child to be a valid GOP display and returned
> `EFI_UNSUPPORTED` for the second one, which made `GuFindReleaseOwner()` fail, which aborted
> the run at `stage=ownership` before any GPU write.

他们改 `efi/windows/uefi/ownership.c`，三个文件约 90 行，`vendor/` 一字没动。我们走
`GpuChild()` 前缀匹配 + 结构校验 + `CacheGpuChildren()` 缓存。两边独立撞同一处，说明这块板
的拓扑不是个例。

`SS0`/`SS1` 扛过 FLR 与 GOP 重连（`POST-GOP SS0=0x88888888 SS1=0x00000008`），无 `NVRM Xid`，
`nvidia-smi` 正常，两台显示器都回来——与我们的 `verify-unlock.ps1` 结论一致。

## 3. 机制对照：`physicsdolphin/nv-uefi-unlocker`

Rust UEFI 解锁器，★52，10-27 仍在更新（**对方自述**）。链条与我们的完全一致：

```
SEC2 scrubber → FWSEC-FRTS（WPR2）→ 签名 Booter 启动 GSP-RM
  →（门控后）V67 四写 payload → 读回验证 → FLR → 链式交回 Windows Boot Manager
```

**四写 payload 就是我们在跑的那份**（sha256 `44c36b2d…`，64000 B）。四写目标由本地 payload
逐字节解出（值字/地址字成对）：

| # | payload 偏移（值 / 地址） | 写值 | 目标寄存器 |
|---|---|---|---|
| 1 | `0xf948` / `0xf960` | `0xfffff0ff` | WPR_CFG `0x1fa7cc` |
| 2 | `0xf974` / `0xf984` | `0xffffffff` | FBPA `0x9a0148` |
| 3 | `0xf998` / `0xf9a8` | `0xffffffff` | WPR `0x1fa7c4` |
| 4 | `0xf9bc` / `0xf9cc` | `0xffffffff` | FEAT_OVR_PLM `0x823804` |

随后在 mailbox0 置 marker `0x67b00001`（`0xf9e0`）并跳 cleanup（`0xf9fc`）。我们的读回检查
（`vendor/unlock_610.c:337-342`）列的正是这四项，其中 FBPA `required=false`——观测项、不计
必过，与上游 `ada-2705-report.md` 的「第四个 FBPA 字段仍读 `0xffffff0f`、不计入解锁」一致。

这四个目标里**没有** `SS0`（`0x82381c`）/`SS1`（`0x823820`），所以四写与 blank 入口态
（[PITFALLS #13](PITFALLS.md)）**正交**：它既不是 blank 的成因，也绕不开 blank。

它周边比我们完整的四条（可借）：

1. **回放/诊断模式**：不放 `v67-*.bin` 就走完整链、零写入。我们只能自己注释 payload。
2. **多卡**：逐张处理，`EALREADY` 让位下一张，单张失败只对那张 emergency FLR；
   `tx-select-bdf.txt` 钉卡（`bb:dd.f`），对不上就拒绝猜测。
3. **武装模式**：`i_know_what_i_am_doing.txt` 存在时确认变 5 秒倒计时（无人值守）。
4. **链回目标钉定**：`chain-target.txt` 可链到 Limine 而非 Windows Boot Manager。

两条负面结论我们文档原来没有：**Linux RTD3 会擦掉解锁**（issue #9）、
**Thunderbolt / 热插拔 eGPU 是易失解锁的敌对环境**（`4f8b9ab`）。跨系统使用前要先补。

它自己的实测两代（**对方自述**）：

| 卡 | 结果 |
|---|---|
| RTX 4060 Laptop `28e0`（AD107M） | FP16 GEMM 29.89 → 49.33 TFLOPS（1.65×），四 PLM 读回一致 |
| RTX 2070 `1f07`（TU106） | FP32 累加 GEMM 36 → 60–63 TFLOPS（+67~75%） |
| RTX 2060 Super `1f06` | 同链通过（issue #12，社区实测） |

Turing 与 Ada 的差异它列了表：FEAT 块在 `0x4096xx`、**FLR 会重锁 PLM**、Windows 侧要先切
GSP 模式。对只做 Ada 的我们没有直接影响，但「FLR 会重锁 PLM」值得在本卡复核一次——我们的
post-FLR `SS0/SS1` 是读回来的，不是假设。

## 4. `impacifist/Windows-GPU-UNLOCK`：差距在哪

Windows UEFI 路线的原始实现；`windows/ad104-msi` 明确说改编自它的
`internal-boot/boot/prepare-console.c`。

### 4.1 显示子节点数量不是固定的

v0.3.1 变更记录：

> Fixed preflight rejection when ASUS firmware exposes **three** RTX display children instead
> of exactly two. The wrapper now discovers and validates **up to four** unique RTX display
> children, then releases each guarded EDID connection before the NVIDIA GOP.

本移植的 `GpuChild()` 用 `PciPath` 24 字节前缀 + ACPI ADR 尾节点匹配，本身不限数量，但
`Consumers()` 里还留着计数假设（`gfx!=1`、`text>1` 会误拒 3+ child 的固件）。本机稳定 1–2 个，
换到同厂商 3 个的板子上会撞墙。要移植到 3+ child 的机器，应照它的做法：枚举全部 RTX display
child，逐个校验、逐个释放 EDID，计数改成集合校验。

### 4.2 没有第二显示 GPU 时的 console 拓扑

v0.3.0：

> New aggregate-console headless topology (`GU_CONSOLE_AGGREGATE`) for hosts **without a
> second display GPU**: nvgop owns the target PCI function, the AMI GOP combo splitter serves
> the console through an aggregate GOP, and the wrapper releases the nv-gop/EDID/combo/text
> chain instead of the two-child nv-gop console used on the B650M profile.

本机（Ryzen 7 5700X3D，无核显）正是这个拓扑，但我们的通过方式是**把 `Consumers()` 的
text/virtual 放宽到允许 0**，靠「记录不断言」过关，不是理解 aggregate 的所有权链。这是
真实技术债：现在是在这台机器上观测到 `text=1 virtual=1` 才过的，固件 ConSplitter 行为一变
就退回 `text=0` 再依赖放宽逻辑。

### 4.3 headless 不需要按键

它 headless 路线：显示器全接 RTX、独立 1 GiB ESP、F8 启动项、不按 T/U/Enter，自动解锁后
直接进 Windows。本移植保留 `U` 确认，这是刻意选择（易失性 + 可中断），不是能力差距。

### 4.4 对照表

| 问题 | 本移植 | impacifist |
|---|---|---|
| 多个显示子节点 | 前缀匹配，计数放宽 | **显式枚举最多 4 个，逐个释放 EDID** |
| 无第二显示 GPU | 靠观测值放宽计数 | **`GU_CONSOLE_AGGREGATE` 显式建模** |
| 需要按键 | 需要 `U` | headless 不需要（可选） |
| 机器 profile | 单目标，pin 在 `profile.c` | 编译期 profile 常量，多机器 |

前两项是真实差距：能在这台机器上跑通，但那两处是靠「放宽断言」过的，不是靠「理解拓扑」过的。

### 4.5 两处代码级出入

- **它的非 aggregate 路线只有 2 个 stage，且不断开 GPU owner**：`prepare-console.c` 文件头写
  「Only `DisconnectController` on the RTX GOP child and two validated `DriverBindingHandle`s
  is permitted. **The NVIDIA GPU owner and shared AMI runtime EDID/input driver are never
  stopped.**」，循环是 `for(stage=1;stage<=2;stage++)`。`ad104-msi` 改成 3 个 stage，第三个
  断开 `Plan.nv_agent`（GPU 的 PciIo owner），再靠 `ClaimRestore()` 重拿独占。本机三 stage
  全部 `status=0` 且事务成功，但这是**偏离上游的设计**，不是上游验证过的路径。
- **`GU_CONSOLE_AGGREGATE` 的判据是「无 path、无 framebuffer 的 GOP」**。本机 GOP 有真实
  framebuffer（`fb=0x7800000000 fbsz=0x1900000`），且释放后 `Gops()` 在 stage<3 时仍枚举到 1 个，
  既不是 aggregate，也不是它那两个 profile 的 headless 形态。**它是第三种形态：单个正常 GOP +
  ConSplitter 保留。** 我们的「放宽 text/virtual 到允许 0」正是在这种形态下过 preflight 的，
  所以 aggregate 代码不能照搬。

### 4.6 值得抄的一条：残留边断言

`headless-policy.h`：

```c
if(e->handle==Gu.handle)return FALSE; /* No driver/child may remain on GPU. */
```

本移植的 `Expected()` 把 `Removed()` 为真的边直接跳过——只证明「不该消失的边还在」，从不
证明「该消失的边确实消失了」。已在 `GuMsiReleased()` 加了一条只记录不阻断的计数：

```c
GuLog("release: residual edges on GPU handles=%zu expected=0\n",(size_t)residual);
```

不改成硬断言，是因为 3-stage 是偏离上游的路径，收紧会让一个没被上游验证过的设计更脆。

### 4.7 两条不打算抄

- **console 协议完整副本逐字节比对**：比「只比指针」严格，但会改变 `Alive()` 语义，风险大于收益。
- **所有观测都在 `TPL_NOTIFY` 内**：本移植只在 `Snapshot()` 前后 `RaiseTPL`。真实缺口，但单核
  启动阶段竞态概率很低。

## 5. 其他实现与方向

- **`Zagitta/gpu-unlock`**：机制原创（`SS0/SS1` + FLR、`FEAT_OVR_PLM` 语义）。本移植没直接读
  它的代码，机制经 `gpu-unlock-ada` 的 `vendor/unlock_610.c` 间接沿用。10 月的发展：`09305c4`
  把 driver 重构成 **recipe driven**（一张卡一份 recipe）；`0532473` Release 2.0；`1fc6d62`
  加 Unraid 支持。我们的等价物是 `patch-target.py`，同一思路的雏形，还没到数据/代码分离。
- **`unitypit71/rtx4070tisuper-tensor-unlock`**：同型号 Linux 路线（韩文）。交叉参考其
  `CASE-STUDY.md`：FWSEC 描述符 → Booter 头 → GSP 镜像的解析顺序；「selector 是 volatile，
  热重启不能代替冷启动」；睡眠/唤醒后 selector 不保持。它明确排除 VBIOS 刷写、内核模块与
  驱动补丁，边界与本移植一致。
- **`bjrasmussen-jpg/windows_rtx3090_unlock`**：impacifist 的 EVGA 3090 再移植。作为「同一套
  代码换板卡要重做 machine profile」的佐证。
- **`NeoChen1024/gpu-unlock-ad103`**：AD103 只读 preflight，同家族，扩展 4080 时值得对照。
- **`Goldlionren/gpu-unlock-4080s`**：AD103 4080 SUPER 的 Windows/UEFI 完整流程（自签 EFI +
  证书登记进固件 db + Secure Boot 开启），带 matched 性能表。FP8 E4M3 GEMM 199.4 → 310.4 /
  298.7 TF/s（1.56× / 1.50×），作者注明 FP8 波动大、不用于判定。
- **`KohakuBlueleaf/KohakUnlock`**：3090（370→360 W）PyTorch FP16→FP32 8192³
  73.03 → 122.76 TFLOPS（+68.1%）。
- **`miounet11/gpu-unlock-site`**：gpu-unlock.com 文档站（Ampere/Ada/Turing，7 语言），适合
  当入口页，不是代码参考。
- **`impacifist` 的 `c403e8f`**：「把 GPU 家族特征、共享固件、机器 profile pin 分开」。本移植
  19 个 pin 全塞在 `profile.c` 一个函数里，换卡要重跑生成器、重核 19 项。按它的刀切：家族级
  （`PMC_BOOT_0` 形状、FEAT 偏移）、固件级（FWSEC 几何、WPR2 区间）、机器级（BAR、device、
  分区 GUID）各一层。结构性建议，代价是 `profile.c` 生成模板重写。

其余生态（2026-10-24 之后仍活跃的四十多个仓库里的相关项）：

| 仓库 / 变化 | 日期 | 内容 |
|---|---|---|
| `miounet11/gpuunlock` | 10-27 | 把 gpu-unlock-ada 与 gpu-unlock 合并成一个内核模块；文档站 |
| `hdcdn/rtx40-ada-unlock-notes` | 10-26 | 逐卡实测 + 辟谣；4070 Ti SUPER E4M3 GEMM 59.326 → 59.495（+0.3%） |
| `lemonaide152/gpu-unlock-3070-lhr` | 10-28 | 3070 LHR，判据写成 mma ratio 0.507 → 1.000 |
| `RainbowWizard-coder/gpu-unlock` | 10-28 | fork Zagitta，只读 SM 发射率诊断 + Blackwell 笔记 |
| Linux 集成 | 10 月 | `nonkronk/unraid-3090-unlock`、`tabilzad`/`wickeddoc` 的 unraid 版、`sw1313/synology-gpu-unlock-ada`、`Sticzu/nixos-gpu-unlock`、`Yunor743/gpu-unlock.nix`、`rPlakama/gpu-unlock-nix`、`Twilight0/nouveau-dkms` |
| 安装器 / GUI | 10-26 | `Zihao-Wu06/gpu-unlock-for-windows`（一键安装 + GUI，`wyx` 的上游）、`EEEEgoose/unlockGPU4Unraid` |
| 研究笔记 | 10-27 | `kael-odin/tu102-22g-unlock-notes`（TU102，FWSEC 标定、15 坑、4096³ GEMM 95.87 TF）；`SSS-Sunshine/rtx4090-gpu-unlock-evaluation`（4090 48G，FP8/BF16/NCCL 遥测） |
| Blackwell | 9–10 月 | `IzzieBoopers/5080-Unlock_Linux`、`SuperMewio/5080-unlock-linux`（尝试，未成） |
| 噪声 | — | `ShyVortex/dlss-unlocked`（DLSS 功能解锁）、`sabre64fury/*`/`maxthegamer257/*`（驱动站）、`nicoyxb/*`/`Shijiuwei/gpu-unlock-mirror-494`（镜像）、`jtskxx/NVPARADISE`（SM 数/fusing） |

**四种目录摆法**（看这层比看 README 快）：

| 仓库 | 顶层 | 特点 |
|---|---|---|
| 本仓库 | `bench/` `build/` `docs/` `results/` `tools/` | EFI 源码不在本仓库，在 fork 分支 |
| fork 分支 | `app.c` `boot_io.c` `checks.c` `compat.c` `format.c` `msi_release.c` + `compat/` `diagnostic/` `LICENSES/` + `Build-Experimental.ps1` `benchmark.py` `compare.py` | `boot_profile.h` 是机器 profile，`profile.c` 生成 |
| `wyx` | `docs/` `efi/` `installer/` `tools/` | **安装器单独一层** |
| `nv-uefi-unlocker` | `loader/` `sim/` `docs/` `tools/` `release/` `assets/` | 有 **`sim/`（宿主仿真）** 与 `release/` 两层 |

值得抄的是后两行：`installer/` 与 `sim/` 我们都没有（等价物是散在 `tools/` 的
`deploy-usb.ps1` 与源码树里的离线测试套件）。

## 6. 上游 2705 报告逐项对照（2026-10-28）

一句话：**同一张卡、同一份 payload、同一套探针，比值一致到小数点后两位；绝对值差 4–8%，
来源是 SM 时钟而不是机制。**

### 6.1 两份样本

| | 上游 `gpu-unlock-ada` | 本仓库 |
|---|---|---|
| 文档 | `docs/ada-2705-report.md`（11695 B，2026-10-23） | `README.md` + [EVIDENCE.md](EVIDENCE.md) |
| 路线 | Linux 内核模块（`a7bcce01`，`.ko` sha256 `a2afbed0…`） | UEFI 应用（fork `windows/ad103-2705`） |
| 系统 / 驱动 | Linux `5.15.0-177-generic` / `580.178.04` | Windows 11 build 26300 / `621.01`（现 621.47） |
| 功率帽 | **240 W** | **285 W** / **320 W**（override） |
| 卡 | 4070 Ti SUPER `10de:2705`，66 SM | 同型号，66 SM，16376 MiB |
| 负载 | `mma_bench`：20000 iter、3 次计时 | 同一套：20000 iter、`reps=5` |
| 判据 | 同模式解锁/stock 倍数 | 同状态内 `f16/f32 ÷ f16/f16` |

两边都加载同一份四写 payload（`44c36b2d…`，64000 B），都读到 marker `0x67b00001`，都写
`SS0=0x88888888` / `SS1=0x8` 并做 FLR 后读回。

### 6.2 同口径对表（TF/s，发射率）

| 模式 | 上游 stock | 上游解锁 | 上游倍数 | 我们 stock | 285 W | 320 W | 我们倍数 |
|---|---:|---:|---:|---:|---:|---:|---:|
| `f16/f32` | 95.0 | 189.9 | 2.00× | 88.0 | 176.1 | 181.3 | 2.06× |
| `bf16/f32` | 95.0 | 189.7 | 2.00× | 87.9 | 175.6 | 182.2 | 2.07× |
| `f16/f16` | 189.9 | 189.9 | 1.00× | 175.6 | 175.1 | 180.9 | 1.03× |
| `s8/s32` | 379.5 | 379.5 | 1.00× | 352.5 | 348.0 | 367.8 | 1.04× |
| `dp4a` | 94.4 | 94.4 | 1.00× | 87.0 | 87.7 | 89.8 | 1.03× |
| `ffma` | 45.4 | 45.5 | 1.00× | 41.8 | 41.5 | 41.7 | 1.00× |

比值判据：

| 状态 | 上游 | 我们 |
|---|---|---|
| stock | 95.0 ÷ 189.9 = **0.500** | 88.0 ÷ 175.6 = **0.501** |
| 解锁 | 189.9 ÷ 189.9 = **1.000** | 320 W：181.3 ÷ 180.9 = **1.002**；285 W：176.1 ÷ 175.1 = **1.006** |

这一栏是两边真正可比的东西，**一致到小数点后两位**。上游另外用只读 RM getter 看三个 3-bit
字段（FMLA32 / IMLA2 / IMLA4 由 1 变 0），我们看 `readout1` 九个字段——同一件事的两个观测口。

### 6.3 绝对值差 4–8% 从哪来：SM 时钟

可核对三点：

| 项 | 上游 | 我们 |
|---|---|---|
| 实测 SM 时钟 | stock 2820 MHz；解锁 2670–2820 | `*-live` 组 **2640 MHz**（`clocks.max.sm=3165`） |
| 归一化后 `f16/f16` | 189.9 | 175.6 × (2820/2640) ≈ **187.6**（差 −1.2%） |

把 2640 → 2820 补回去，绝对发射率落在 1% 以内。剩下的差异是驱动与 OS 调频策略，不是 unlock
机制。上游也写明 200 ms 采样不足以给出可持续功率；我们只有
`clocks_throttle_reasons.active=0x1`（只命中 `gpu_idle`）这一条旁证。

**因此引用时用比值（0.50 → 1.00），不要把两边的 TF/s 并排放进同一张表还说「我们更快/更慢」。**

### 6.4 FP8 是四个仪器，别混

| 仪器 | 是什么 | 数字 |
|---|---|---|
| 本仓库 `e4m3/f32` | **发射率**，寄存器空转 | 170.63 → 319.58 / 374.28（1.87–2.19×） |
| `Goldlionren` 的 FP8 E4M3 GEMM（AD103 4080S） | 真 GEMM | 199.4 → 310.4 / 298.7（1.56× / 1.50×） |
| 上游 matched E4M3 CUTLASS GEMM（本卡，`m=n=k=4096`，240 W） | 真 GEMM | 59,325.8 → 59,495 GFLOP/s（**1.0029×**） |
| 上游 FP16/FP32 CUTLASS（`4096³`，240 W，无 stock 对照） | 真 GEMM | 177,543 GFLOP/s（不能当倍数） |

同一架构、同一权限位，倍数差一倍以上：发射率探针把访存与占用率全拿掉，看的是纯上限；GEMM
要真读 A/B、写 C，240 W 下先撞功率墙。「FP8 快 N 倍」必须说清仪器、形状、功耗帽。

### 6.5 机制逐条对上

| 项 | 上游 2705 报告 | 本仓库 |
|---|---|---|
| 四写 payload | `44c36b2d…`、64000 B | `profile.c:19` 钉同一 sha256；`payload-report.py` 可复跑 |
| marker | `0x67b00001`、SEC2 halted | 每份 `RUN*.TXT` 都有 |
| 三项权限写 | "the three required permission writes" | `unlock_610.c:339-341`：FBPA / WPR / FEAT，FBPA `required=false` |
| 第四个字段 FBPA | 仍读 `0xffffff0f`，不计入 | 同：观测项，不计必过 |
| selector 写值与 FLR 后保持 | `0x88888888` / `0x8`，post-FLR 一致 | `RUN0004+` 的 post-FLR 行 |
| 已打开 PLM | `da96e3f`：记 skipped | `unlock_610.c:1301-1303` 返回 `-EALREADY`，`RUN0003` 记 `SKIPPED` |
| 断电 | 第二次 AC 循环 selector 恢复，吞吐未复测 | `RUN0002` 确认 `SS0`/`SS1` 被清回 stock |

差别只有一处，是我们独有的：**320 W override 下 `SS0`/`SS1` 读 0 的 blank 入口态闸门**。
上游报告没有这个入口态，因为那份样本是 stock VBIOS + Linux 模块直跑，不经过 Windows 侧
VBIOS override。

## 7. 非易失那条路

[INCIDENT](INCIDENT-esp-takeover.md) 的结论：要非易失就换形状，独立 FAT32 分区 + 固件启动项，
别劫持 `bootmgfw.efi`。`Zihao-Wu06` / `wyx` 这条线做的正是这件事：

> The installer creates a hidden 300 MiB FAT32 partition with no drive letter, or uses a
> FAT32 USB drive you choose. It copies a small UEFI program there and adds a firmware boot
> entry, `GPU Unlock (auto)`, ahead of Windows.

边界：解锁本身仍然易失——断电清 `SS0`/`SS1` 没变，它省掉的是「插 U 盘 + F8 + 按 U」。
本仓库最终采用的是 BrightRaider 的 `[I]`（`DriverOrder` + S3 ShadowFACS），比 `BootOrder`
链 loader 多支持 S3，见 [SETUP.md](SETUP.md) §1。

## 8. 引用规则

1. 引**比值**用本仓库的数（0.50 → 1.00，或 2.06×），并注明判据与状态。
2. 引**绝对值**必须带四要素：功率帽、系统/驱动、SM 时钟、探针名。缺一项只能当线索。
3. 上游 2705 报告的数字一律标「上游自述，单卡 canary」；它的第二次 AC 只复了 selector，
   没复吞吐。
4. 不要引 `results/cublas-contaminated.txt`（污染样本，[PITFALLS #11](PITFALLS.md)），也不要引
   `fp16/f16acc` 的 4588 / 4744 TF/s（alpha 宽度 bug，[PITFALLS #12](PITFALLS.md)）。
5. 第三方应用层数字的分级（一级可复核 / 二级有前后但条件未对齐 / 三级只有结果表）见
   [APPLICATIONS.md](APPLICATIONS.md) §4；只有一级能进「预期值」讨论。

## 9. 共同限制

两份 2705 样本都只是一张卡的一次冷启动 canary。上游原话：
"This does not establish support for every AD103 board." 本仓库同样只声明这一张卡、
这一个 VBIOS（`95.03.45.40.c5`）、这一套构建。跨板型、跨 VBIOS 仍是空白。
