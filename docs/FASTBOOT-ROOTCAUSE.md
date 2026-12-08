# 根因复盘：BIOS Fast Boot 吞掉 `DriverOrder`（2026-12-06 → 12-08）

这份文档回答一个问题：**同一条常驻 DXE、同一块主板，为什么有的开机自动解锁、有的开机
完全没有动作？** 结论是 BIOS 的 `Fast Boot` 开关，不是 Windows 快速启动，不是驱动自禁用，
也不是"B550-I 不支持 `DriverOrder`"。

## 现象

常驻 DXE 装好之后（12-06 00:52，`Driver0000` 注册成功），当天出现两种开机：

| 开机 | 现象 |
|---|---|
| 12-06 00:53（安装器暖重启） | 自动解锁，写 `RUN0001.TXT` |
| 12-06 10:59 | 没解锁，无新日志 |
| 12-06 19:31 | 没解锁，无新日志 |

`verify` 当时报：`DriverOrder=[Driver0000] present`、`BootCurrent=Boot0002 Windows Boot
Manager`、`Latest Boot Log=RUN0001 current_boot=false`，`bench` 是 stock 档
（`f16/f32=89.25`）。也就是说：**驱动注册还在，但固件这一次没有 dispatch 它。**

## 排除法

| 假设 | 反证 |
|---|---|
| Windows 快速启动 | `HiberbootEnabled=0`，Event 27 `BootType=0`（完整启动，不是 hibernate resume） |
| 驱动装挂了/自禁用 | `RUN0001` 成功，`DriverOrder` 仍在，驱动失败路径会自摘并关机，实际没摘 |
| `ATTEMPT.FLG` 残留拦截 | 安装后已清理，且失败路径会写日志，实际无新日志 |
| 主板不支持 `DriverOrder` | 12-06 00:53 的暖重启成功；12-07 起的每次冷启也成功 |
| `BootCurrent` 指错条目 | `Boot0002` 就是 Windows Boot Manager |

## 关键证据：Kernel-Boot Event ID 30 的 FPDT 时间线

BIOS 有没有跑完整的 BDS（Boot Device Selection），看 `LoadOSImageStart` 这一个数就够：
它是"从固件入口到 OS loader 被加载"的毫秒数。Fast Boot 命中时，固件跳过 BDS 设备枚举与
驱动 dispatch，直接启动缓存里的 boot option，这个值塌到 **0**；完整 BDS 时是 **14–24 秒**。

```powershell
Get-WinEvent -LogName System -FilterXPath `
  "*[System[(Provider/@Name='Microsoft-Windows-Kernel-Boot') and (EventID=30)]]" `
  -MaxEvents 8 | ForEach-Object {
    $x=[xml]$_.ToXml()
    $kv=($x.Event.EventData.Data | ForEach-Object { "$($_.Name)=$($_.'#text')" }) -join ' | '
    "$($_.TimeCreated) | $kv"
  }
```

本机实测（2026-12-06 至 12-08）：

| 开机 | `LoadOSImageStart` | 是否解锁 |
|---|---:|---|
| 12-06 00:49（F8 → U 盘） | 14046 ms | —（手动路线） |
| 12-06 00:53（安装器暖重启） | 18174 ms | ✅ `RUN0001` |
| 12-06 10:59 | **0 ms** | ❌ 无日志 |
| 12-06 19:31 | **0 ms** | ❌ 无日志 |
| 12-07 00:00 | 24019 ms | ✅ `RUN0002` |
| 12-07 10:20 | 18121 ms | ✅ `RUN0004` |
| 12-08 09:53 | 18126 ms | ✅ `RUN0005` |

双峰非常干净：**0 = FastBoot 捷径，>14000 = 完整 BDS**，与是否解锁一一对应。

## 机制

1. `DriverOrder` 是 `{bootmgr}` 上的一个 load-option 列表，由固件在 **BDS 阶段**遍历并
   `LoadImage` 每一项。它天然依赖 BDS 被完整执行。
2. AMI Aptio V 的 `Fast Boot` 在"上次成功进 OS"后缓存启动路径，下一次直接跳转缓存目标，
   跳过设备枚举与驱动 dispatch——`DriverOrder` 整个被绕过，DXE 连入口都没进。
3. 为什么安装器那次能成功：安装流程结束时用 `EfiResetWarm` 暖重启，FastBoot 的缓存因为
   上次启动没正常完成而失效，于是退回完整 BDS，驱动被执行。
4. 为什么 12-06 10:59 / 19:31 失败：这两次之前都成功进了 Windows，缓存有效，FastBoot
   命中——正是"看起来随机"的来源。

GitHub 上同类现象：[`BrightRaider/universal-gpu-unlock` issue #27](https://github.com/BrightRaider/universal-gpu-unlock/issues/27)
（MSI Z790 + RTX 4060，UEFI Shell 手动加载同一 EFI 可解锁，自动冷启无日志），owner 定性
为"平台固件不派发 `DriverOrder`"，关闭为 not planned。本机与它同因不同厂：ASUS 的
FastBoot 开关是可用修复，MSI 那台需要自建 `Boot####` 链loader。

## 修复

**A（采用）：BIOS → `Boot` → `Boot Configuration` → `Fast Boot = Disabled`。**

- 保留完整 BDS（`LoadOSImageStart` 回到 18 秒量级），`DriverOrder` 每次冷启照常执行；
- S3/S4 休眠不受影响（S3 保活走 ShadowFACS，与 BDS 无关）；
- 代价：POST 从约 10 秒回到约 18 秒。

**B（未采用）：`BootOrder` 链loader。** 把 `\EFI\Drivers\AdaUnlockDxe.efi` 做成一个独立
`Boot####` 排在 `Windows Boot Manager` 前面，由它 `LoadImage` 完再转交
（Zihao-Wu06 安装器就是这种做法）。缺点：**不支持 S3**（唤醒不重跑 DXE，SM 解锁丢失），
且往 `BootOrder` 里插条目，Windows 更新可能重排。所以只作为备选记录。

## 复核清单

1. `verify --no-bench` 里 `Latest Boot Log` 的 `current_boot=true` —— 本次开机驱动跑过；
2. `logs scan` 能看到新的 `RUN00xx.TXT`（ESP `\GPU-UNLOCK\`）；
3. Event 30 的 `LoadOSImageStart` > 10 秒 —— BDS 没被跳过；
4. `bench` 的 `f16/f32 ÷ f16/f16` 接近 1.0（stock ≈ 0.5）。

四项全绿才算这次开机解锁成立。日常只跑第 1 项即可，见
[VERIFICATION.md](VERIFICATION.md)。

## 一个读数的坑

`verify`（非管理员）打印的 `DXE BootPhase: phase=1 status=0x5` 是**错位误读**：

- 固件写的变量是 `{ UINT32 version; UINT32 phase; UINT64 status }`；
- CLI 的 `read_dxe_boot_phase` 按 16 字节并取 `phase=buf[0..4]`、`status=buf[4..8]`；

所以真实含义是 `version=1, phase=5（处理完）, status=0x0（EFI_SUCCESS）`。不要拿它判断
"驱动跑没跑"，用 `Latest Boot Log` 的 `current_boot`。源码位置：
`pkg/src/dxe_main.c` 的 `ReportDxePhase()` 与 `pkg/src/win32.rs` 的
`read_dxe_boot_phase`。
