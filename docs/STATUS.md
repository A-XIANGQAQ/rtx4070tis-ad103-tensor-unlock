# 当前状态（2026-12-08）

> 一句话：这块卡在 Windows 下、**每次冷启动由 ESP 里的 DXE 驱动自动完成 SM 解锁**；
> 320 W 注册表 override 同时在线；S3 唤醒保持解锁；判据是 bench 比值，不是绝对值。

## 在跑的东西

| 层 | 状态 | 证据 |
|---|---|---|
| SM 解锁（selector + `FEAT_OVR_PLM`） | 冷启动自动执行 | `RUN0002`–`RUN0005` 连续 `unlock_ok=true, plm=0xffffffff`；最新 `RUN0005`（12-08 09:53） |
| NVRAM 注册 | `Driver0000` 在 `{bootmgr}` 的 `DriverOrder` 里 | `verify` 报 `DriverOrder: present` |
| S3 保活 | `ShadowFACS` 已装 | `verify` 报 `S3 ARMED (Tier 2 ShadowFACS)` |
| 320 W 功率表 override | `state: override-active` | `nvidia-smi` 报 `320/320/320 W`；`clocks.max.sm=3165 MHz` |
| BIOS Fast Boot | Disabled（12-07 起） | Event 30 `LoadOSImageStart` 回到 18–24 s |

## 最近一次实测（12-08 09:53 冷启动）

- `verify --no-bench`：`current_boot=true`、`unlock_ok=true`、`plm=0xffffffff`、`SS0=0x88888888`、`SS1=0x8`。
- bench：后台有 ~12% 外部 GPU 占用（ShellHost / explorer / NVIDIA Overlay），`f16/f32`
  落在 **123.7–129.2 TF/s**，`fp32` 25.9；**比值 `f16/f32 ÷ fp32 ≈ 4.8×`**（stock ≈ 3.0×），
  绝对值不可用，比值成立。空闲时该比值是 5.3×（154–160 / 25–30）。
- 功耗/频率：`nvidia-smi` 320 W 上限，SM 2640–2790 MHz。

## 硬件 / 软件

| 项 | 值 |
|---|---|
| GPU | RTX 4070 Ti SUPER，AD103，`10de:2705`，16376 MiB，66 SM，sm_89 |
| VBIOS | `95.03.45.40.c5` |
| 驱动 | 621.47（U 盘期 621.01） |
| 主板 | ASUS ROG STRIX B550-I GAMING，BIOS 4304，`Fast Boot=Disabled` |
| CPU | AMD Ryzen 7 5700X3D（无核显） |
| OS | Windows 11 专业工作站版 `10.0.26300` Build 26300，Secure Boot 关闭 |
| PCI | `0000:08:00.0`，BAR0 `0xFB000000`（16 MiB），BAR1 16 GiB（Re-BAR 开） |
| 功耗 | 出厂 285 W；320 W override 生效中（`RUN0013` 起） |

## 常驻层清单（ESP，100 MiB，装完剩约 15 MiB）

| 路径 | 大小 |
|---|---:|
| `\EFI\Drivers\AdaUnlockDxe.efi` | 253432 B |
| `\AD102-ASSETS\gsp_ga10x.bin` | 84277400 B |
| `\AD102-ASSETS\booter_load_ad102.bin` | 57672 B |
| `\AD102-ASSETS\gsp_boot_ad102.bin` | 36864 B |
| `\AD102-ASSETS\gsp_boot_desc_ad102.bin` | 84 B |
| `\AD102-ASSETS\v67-ad102-610.43.03-four-plm.bin` | 64000 B |
| `\GPU-UNLOCK\RUN00xx.TXT` | ~21 KB/次 |

## 最近五次开机

| 时间 | `LoadOSImageStart` | 日志 | 结果 |
|---|---:|---|---|
| 12-06 00:53 | 18174 ms | `RUN0001` | ✅（安装器暖重启） |
| 12-06 10:59 | **0 ms** | 无 | ❌ Fast Boot 跳过 BDS |
| 12-06 19:31 | **0 ms** | 无 | ❌ 同上 |
| 12-07 00:00 | 24019 ms | `RUN0002` | ✅ |
| 12-07 10:20 | 18121 ms | `RUN0004` | ✅ |
| 12-08 09:53 | 18126 ms | `RUN0005` | ✅ |

判据：`LoadOSImageStart == 0` = FastBoot 捷径，驱动不会执行；> 14000 = 完整 BDS。
根因与修复见 [FASTBOOT.md](FASTBOOT.md)。

## 已知缺口

1. **长期 soak 没跑**：目前是 4 次连续冷启动（12-07 起），未跑 10 次以上 + S3 循环。
2. **S0ix 未验证**：ShadowFACS 只对 S3；本机 `powercfg /a` 报 S3 可用，未测 Modern Standby。
3. **ESP 余量 15 MiB**：Windows 功能更新可能扩 ESP，大版本升级前要查剩余空间。
4. **`DXE BootPhase` 读数错位**：非管理员 `verify` 打 `phase=1 status=0x5`，实际是
   `version=1 / phase=5 / status=0`，别拿它判断执行。
5. **U 盘历史日志不在 ESP**：`RUN0001`–`RUN0013`（U 盘期）在 `H:\AD104-UNLOCK` 与本仓库
   `runlogs/`；ESP 上只有常驻期日志。
6. **换 BIOS / 换主板**要重跑 Fast Boot 结论（Event 30 判据），MSI/ASRock 有反例
   （[FASTBOOT.md](FASTBOOT.md) 的 issue #27）。
7. **BIOS 更新会重置 Fast Boot**；VBIOS 更新/驱动大版本会覆盖 320 W override（需重挂 Vix）。
8. **没做**：`bootmgfw.efi` 替换式接管（事故见 [INCIDENT](INCIDENT-esp-takeover.md)）、
   `BootOrder` 链 loader（不支持 S3）。

## 下一步候选

- 连续 10 次冷启动 soak，逐次记 Event 30 与 `RUN` 号（记录口径见 [VERIFICATION.md](VERIFICATION.md) §7）。
- S3 睡眠/唤醒 5 次，每次唤醒后跑一次 bench 比值。
- 若升级 BIOS：先确认 Fast Boot 选项还在、Event 30 是否仍双峰。
