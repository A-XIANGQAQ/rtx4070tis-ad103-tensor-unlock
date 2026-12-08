# 验证手册：这一次开机到底解锁了没有

所有命令都在管理员 PowerShell 里跑（非管理员只能读部分字段）。常驻路线的工具记作 `$GU`：

```powershell
$GU = "G:\workspace\52-GPU固件与解锁\工具\brightraider\pkg\bin\gpu-unlock.exe"
```

## 1. 十秒判定（常驻路线）

```powershell
& $GU verify --no-bench
```

只看三行：

```
S3 Persistence : S3 ARMED (ShadowFACS Active)              # S3 唤醒保活已装
DriverOrder    : present (Driver0000; order=[Driver0000])  # NVRAM 注册在
Latest Boot Log: RUN0005.TXT (current_boot=true, unlock_ok=true, plm=0xffffffff)
```

`current_boot=true` **且** `unlock_ok=true` = 本次开机由 DXE 完成解锁。`plm=0xffffffff`
是四写回读值，缺了说明 payload 没跑完。stock 状态会显示 `current_boot=false`，bench 比值 ≈0.5。

## 2. 日志层面

```powershell
& $GU logs scan                 # 列出所有 RUN*.TXT（含 ESP 隐藏卷）
& $GU logs scan --include-esp
```

`RUN00xx.TXT` 在 ESP 的 `\GPU-UNLOCK\`，每次冷启动 +1。关键字段：

| 字段 | 期望 | 含义 |
|---|---|---|
| `result=0` | 0 | 事务成功 |
| `safe=1` | 1 | 收尾安全（FLR 后 DMA 静止） |
| `retained=1` | 1 | 寄存器保持 |
| `started=1 quiesced=1` | 1 | FWSEC 起停正常 |
| `flrs=1 DMA_live=0` | — | FLR 执行且无 DMA 在飞 |
| `SS0=0x88888888` `SS1=0x00000008` | 固定 | selector 写入值 |
| `readout1=0 full=1` | full=1 | 回读一致 |
| `marker_ok=1` | 1 | `0x67b00001` marker |
| `plm=0xffffffff` | 全 1 | `FEAT_OVR_PLM` |
| `ATTEMPT.FLG` 已清理 | — | 守卫文件无残留 |

2026-12 的五份日志在 [../runlogs/dxe-fastboot-fix/](../runlogs/dxe-fastboot-fix/)，
`SHA256SUMS` 可复核。

## 3. 固件有没有跳过 BDS

```powershell
Get-WinEvent -LogName System -FilterXPath `
  "*[System[(Provider/@Name='Microsoft-Windows-Kernel-Boot') and (EventID=30)]]" `
  -MaxEvents 5 | ForEach-Object {
    $x=[xml]$_.ToXml()
    $kv=($x.Event.EventData.Data | ForEach-Object { "$($_.Name)=$($_.'#text')" }) -join ' | '
    "$($_.TimeCreated) | $kv"
  }
```

判读：`LoadOSImageStart` 为 **0** = FastBoot 跳过 BDS（驱动不会执行）；**>10000** =
完整 BDS。2026-12-08 实测：12-06 19:31 是 0（失败），12-07 起 18121–24019（成功）。
根因见 [FASTBOOT.md](FASTBOOT.md)。

## 4. 算力层面（bench）

```powershell
Push-Location "G:\workspace\52-GPU固件与解锁\repo-ad103\bench"
.\cublas_gemm.exe
Pop-Location
```

判据是**比值**，不是绝对值：

| 量 | stock | 解锁 |
|---|---:|---:|
| `fp16/fp32acc` | 91 左右 | 154–160（空闲） |
| `fp32` | 30 | 25–30（不变档） |
| `fp16/fp32 ÷ fp32` | ≈3.0 | ≈4.8–5.3 |
| `fp16/fp32 ÷ fp16/fp16` | ≈0.50 | ≈1.00 |

跑之前关掉占 GPU 的进程（浏览器、Overlay、录屏、远程桌面）。12-08 那次后台有 ~12% 占用，
`fp16/fp32` 只有 123.7–129.2，但比值 4.8× 仍成立——**先看比值再看绝对值**。

`mma_bench`（发射率）与 `gemm_check`（数值校验）不在本仓库，条件与全量数字见
[EVIDENCE.md](EVIDENCE.md)。

## 5. 驱动与功率

```powershell
nvidia-smi --query-gpu=name,driver_version,power.limit,clocks.current.sm,power.draw `
           --format=csv,noheader
```

期望：`621.47`、`320.00 W`、SM 2640–2790 MHz（负载时）。`power.limit` 掉回 285 说明 Vix
注册表 override 没生效（另一层，与 SM 解锁独立）。

## 6. S3 唤醒测试（常驻路线）

1. 睡前记一次 `RUN` 号与 `verify` 三行。
2. `powercfg /a` 确认 S3 可用；`Start-Sleep` 不行，用开始菜单睡眠或 `rundll32 powrprof.dll,SetSuspendState 0,1,0`。
3. 唤醒后立刻跑 `verify --no-bench`：`current_boot` 可能仍是本次开机（S3 不重启），
   看 bench 比值是否仍 ≈1.0。
4. 再冷启动一次，确认 `RUN` 号 +1 且 `unlock_ok=true`。

ShadowFACS 只对 S3 生效；S0ix（Modern Standby）机器唤醒路径不同，需重新验证。

## 7. 失败分诊表

| 症状 | 先查 | 处理 |
|---|---|---|
| `current_boot=false`，无新 RUN 日志 | Event 30 `LoadOSImageStart=0`？BIOS Fast Boot 是否被打开/更新重置 | 关 Fast Boot；BIOS 更新后重设 |
| `LoadOSImageStart>10s` 但仍无日志 | `DriverOrder`/`Driver0000` 是否还在；ESP 剩余空间 | 重跑 `[I]` 安装；清 ESP 腾空间 |
| 有日志但 `unlock_ok=false` | 该 `RUN*.TXT` 的 `result=`/阶段行；`SS0/SS1` 入口态 | 看 [PITFALLS.md](PITFALLS.md) 对应条目；必要时 U 盘 `[U]` 重写入口态 |
| `verify` 报 `privilege_required` | 是否管理员 | 用管理员终端；或只看 `Latest Boot Log` |
| bench 比值 <1.0 且 `current_boot=true` | 是否被后台占用拖垮 | 关占用进程复测；比值优先 |
| `plm` 不是 `0xffffffff` | payload 是否被换过/资产缺失 | 核对 `\AD102-ASSETS\` 五个文件大小 |

## 8. 记录口径

每次复核把三项写进 [HISTORY.md](HISTORY.md)：`RUN` 文件名与时间、Event 30 的
`LoadOSImageStart`、bench 的 `fp16/fp32 ÷ fp32` 比值。绝对 TF/s 只作参考，跨批次不可比。

U 盘路线的判读（`classify-run.ps1`、十七种判决、`-RunNumber` 的陷阱）见
[HISTORY.md](HISTORY.md) §1.6 与 [tools/README.md](../tools/README.md)。
