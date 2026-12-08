# 为什么开机不自动解锁：Fast Boot 跳过 DriverOrder

一句话：**`DriverOrder` 里的 DXE 驱动只在完整 BDS 阶段才被调度；BIOS 的 Fast Boot 打开时，
固件抄近路直接引导 Windows，驱动根本没被执行。** 关掉 Fast Boot 即恢复，与 EFI 代码、
NVRAM 内容、Windows 设置都无关。

## 1. 症状

- `[I]` 安装成功，`DriverOrder: present`、`S3 ARMED` 都在；
- 重启后 ESP 上没有新 `RUN*.TXT`，也没有 `ATTEMPT.FLG`（说明驱动入口没进，不是中途失败）；
- 同一天里有时解锁、有时不解锁，换的只是「冷启动还是重启」和「BIOS 设置」。

2026-12-06 两次重启都不解锁（`verify` 显示 `current_boot=false`，最近 RUN 还是 12-06 00:53），
当时 Fast Boot 是开着的。

## 2. 判定：Event 30 的 `LoadOSImageStart`

```powershell
Get-WinEvent -LogName System -FilterXPath `
  "*[System[(Provider/@Name='Microsoft-Windows-Kernel-Boot') and (EventID=30)]]" `
  -MaxEvents 5 | ForEach-Object {
    $x=[xml]$_.ToXml()
    $kv=($x.Event.EventData.Data | ForEach-Object { "$($_.Name)=$($_.'#text')" }) -join ' | '
    "$($_.TimeCreated) | $kv"
  }
```

`LoadOSImageStart` 是「固件开始加载 OS 镜像」相对 POST 起点的毫秒数：

| 值 | 含义 |
|---|---|
| **0** | FastBoot 抄近路：不做完整 BDS、不走 `DriverOrder`，直接引导 Boot0002 |
| **>10000** | 完整 BDS：设备枚举、`Driver####` 调度、按 `BootOrder` 引导 |

没有中间值——要么 0，要么一万多。本机实测：

| 时间 | 值 | 结果 |
|---|---:|---|
| 12-06 00:49 | 14046 | 完整 BDS，但安装尚未完成 |
| 12-06 00:53 | 18174 | RUN0001 |
| 12-06 10:59 | **0** | 无 RUN 日志 |
| 12-06 19:31 | **0** | 重启后仍无 |
| 12-07 00:00 | 24019 | RUN0002（关 Fast Boot 后） |
| 12-08 09:53 | 18126 | RUN0005 |

## 3. 根因

主板 ASUS ROG STRIX B550-I GAMING（AMI Aptio V），BIOS 4304。AMI 的 Fast Boot 实现在
「快速 POST」模式下把 `Driver####` 的调度与完整设备枚举一起跳过，直接链到 `BootOrder`
第一项。`DriverOrder` 变量本身没坏——`bcdedit /enum {fwbootmgr}` 能看到 `Driver0000`，
只是没人读它。

排除项：

- **不是 Windows 快速启动/Hiberboot**：`HiberbootEnabled=0`。
- **不是 `bcdedit` 的问题**：`/enum {fwbootmgr}` 里 `DriverOrder` 与 `BootOrder` 都在。
- **不是驱动自我禁用**：`ATTEMPT.FLG` 不存在，说明 `GuDisableDriverOption()` 没被触发。
- **不是空间/顺序**：ESP `\GPU-UNLOCK` 只是临时文件，空间充足。

同类现象在上游也有记录：BrightRaider 的 issue #27（MSI Z790，driver entry 不执行）被判为
「平台固件行为，不在代码范围内」。本板的表现与它一致，但本板有确定性开关（Fast Boot），
可以彻底解决。

## 4. 修复

BIOS → `Boot` → `Boot Configuration` → **`Fast Boot` = `Disabled`**（不同 BIOS 版本可能在
`Advanced` 下）。改完保存重启，Event 30 应立刻变成 1 万以上，ESP 出现新 `RUN` 日志。

代价：POST 从约 1–2 秒变成 12–20 秒（本机 NVMe、无外设枚举压力）。对一天开一两次的机器
可以接受；要 POST 快就必须放弃 `DriverOrder` 自动调度。

## 5. 与 S3 / 320 W 的关系

- **S3 保活不受影响**：`ShadowFACS` 由驱动在本次开机内配置，Fast Boot 关掉后驱动每次都跑，
  S3 唤醒的解锁由 DXE 侧的内存保持负责（[INCIDENT](INCIDENT-esp-takeover.md) 里
  「S3 ShadowFACS」一段）。
- **320 W override 不受影响**：那是 Vix 的注册表层，Windows 启动后才生效。
- **Secure Boot / Vanguard 不受影响**：本路线是 BootServices 驱动，不签名 EFI 应用。

## 6. 会复发的地方

- **BIOS 更新 / 清 CMOS** 会把 Fast Boot 重置为 Auto——升级 BIOS 后第一件事就是查 Event 30。
- **换主板**要重新确认这条：Fast Boot 在不同厂商固件里的实现不一致，有的只压缩 POST 不跳
  调度，那样 Event 30 会 >10000 且能解锁。
- **想要「开着 Fast Boot 也解锁」**：目前唯一已知形状是把加载器挂到 `BootOrder`（`Zihao-Wu06`
  的 `GPU Unlock (auto)` 启动项），Fast Boot 会走到 `BootOrder` 所以能执行；但它没有
  `ShadowFACS` 的 S3 保活，且未在本机验证，[LANDSCAPE](LANDSCAPE.md) §7。

## 7. 相关

- 安装与回滚：[SETUP.md](SETUP.md) §1
- 日志判读：[VERIFICATION.md](VERIFICATION.md) §2–3
- 事件记录：[HISTORY.md](HISTORY.md) §2
