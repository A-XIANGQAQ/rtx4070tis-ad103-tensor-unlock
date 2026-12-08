# 历史与实验记录（2026-10-25 → 2026-12-08）

> **2026-12-08 注记**：U 盘路线之后，常驻 DXE（BrightRaider v2.2.1 `[I]`）已接管日常启动。
> 12-06 两次「开机没解锁」的根因是 BIOS Fast Boot 跳过 BDS（[FASTBOOT.md](FASTBOOT.md)）；
> 关闭后 12-07 起每次冷启自动解锁。当前状态见 [STATUS.md](STATUS.md)。
> 下面 2026-10 的记录保持原样，作为 U 盘路线的历史存档。

## 时间线

| 日期 | 事件 |
|---|---|
| 10-25 | stock 基线采集；第一次解锁尝试（EFI `5d5277c2`，该产物与日志已不在盘上） |
| 10-26 | `RUN0004` 解锁成功但假失败 halt；三处修复后 `RUN0005` 干净跑通（285 W） |
| 10-27 | 断电后 stock 复测（比值 0.501）；`RUN0006`（v1 override）解锁成功；ESP 接管事故 |
| 10-28 | 320 W override 下 six-fail（`RUN0007`–`0012`）→ blank 闸门修复 → `RUN0013` 成功；rebase 到 `d28c485` |
| 12-06 | 00:52 装常驻 DXE，`RUN0001` 自动解锁；10:59 / 19:31 两次失败（FastBoot 命中） |
| 12-07 | 关闭 BIOS Fast Boot；00:00 `RUN0002`、10:20 `RUN0004` 自动解锁 |
| 12-08 | 09:53 `RUN0005` 自动解锁；bench 比值 4.8×（后台 12% 占用）；文档重构 |

## 一、U 盘期

### 1.1 `RUN0005`：跑通的这一次（285 W，无 override）

`RUN0005.TXT`，13143 B，2026-10-26 23:45:42；Windows 启动 23:45:44（间隔 2 秒 = 干净交棒）。
184 行。三处修复的判据都在日志里：

```
:19   preflight[6] Snapshot=0 edges=180
:20   GPU children cached: count=3
:21   preflight[6b] CacheGpuChildren=0 children=3     ← 修复 A 生效
:184  TRANSACTION OK: … handoff check passed; …        ← 修复 C 生效
```

全文没有 `graph missing` / `finish incomplete` / `GPU finish after close` / `STOP:`。
注意 `children=3`，比 `Consumers counts: pci=1 child=2` 多一个，不影响结果，但说明两处
枚举口径不完全一致。`release: residual edges on GPU handles=1 expected=0` 仍出现，被容忍。

事务体：`result=0 safe=1 retained=0 started=1 quiesced=1 flrs=1 DMA_live=0`，
FLR 后 `SS0=0x88888888 SS1=0x00000008 readout1=0 full=1`。

同 boot 内复测：所有模式整体涨 6%（`f16/f32` 176.1 → 188.1），比值 1.006 → 1.001，
变的是频率不是门。

### 1.2 `RUN0004`：解锁成功了，被自己的假失败送掉

第四次 U 盘尝试（`RUN0004.TXT`，2026-10-26 23:04:08）。现场是「按 U 没反应、画面卡住、
按了重启键」。

**事务体全绿**（第 189 行）：`result=0 safe=1 retained=0 started=1 quiesced=1 flrs=1 DMA_live=0`，
`selector result: SS0=0x88888888 matched=1`、`SS1=0x8 matched=1`、post-FLR 读回一致。
**那次真的解锁成功了。**

死在后面两道纯软件的门上：

```
GPU finish after close status=0x8000000000000006 graph=160
finish incomplete status=0x8000000000000006 owned=0 safe=1
TRANSACTION OK: …                    ← 漏出来这一行，之后彻底静默
```

`owned=0 safe=1` → 容忍分支放行 → 打 `TRANSACTION OK` → 关日志 →
`GuMsiReadyForWindows()` 返回 FALSE → `goto failed` → `GuBootHalt()`。而 halt 跑在静默之后，
那行 `STOPPED.` 被吞掉。操作者看到冻住的画面，按了重启，重启正好清掉易失的 `SS0`/`SS1`。
**解锁是被静默路径送掉的，不是被机制送掉的。**

三个 bug（都已修，`cb3691b`）：

- **A. `GpuChild()` 依赖 device path，stage 3 正好把它拆掉。** stage 3 的
  `DisconnectController(Plan.pci, nv_agent)` 先卸载 console/GOP 驱动，CDC 解绑时把 device
  path 从这些 handle 上摘掉，`GpuChild()` 返 FALSE，该消失的边被判成 missing。修法：
  preflight 阶段扫 `AllHandles` 记进 `Plan.gpu_child[]`（`CacheGpuChildren()`），
  `GpuChild()` 先查缓存、未命中再回退路径匹配。
- **B. halt 提示被静默吞掉。** 加 `GuBootWake()` 再打 `STOPPED.`。看不到的停机和死机
  没区别，而死机的习惯处理是重启。
- **C. 关日志被记成硬件故障。** 旧 `GuLog()` 在 `!Log` 时直接 `Gu.fault=TRUE`，而 `app.c`
  的 `Gu.fault` 检查都在 `GuBootClose()` 之后。加 `Sealed` 标志：干净关闭后 `GuLog` 变
  静默 no-op，不再置 fault；并把 `GuMsiReadyForWindows()` 挪到关日志之前，让拒绝理由进日志。

三处都在硬件上验证过（`RUN0005`），离线回归 15 个场景全绿。

### 1.3 ESP 接管：已验证失败

把 `\EFI\Microsoft\Boot\bootmgfw.efi` 换成解锁 EFI、原版改名 `bootmgfw.orig.efi` 保留，
装上去后选 Windows Boot Manager 卡在 boot 阶段，断电重试同样。已排除：ESP 空间不足
（300 MB，资产 80.5 MB）、启动项顺序、自我链接（`bootmgfw.orig.efi` 两轮都完整：
3086680 B / `2d60a220`）、`#9` 三处改动没打（允许内置卷 / 同卷 / 链式改名都在）。

唯一存活线索是 `boot_io.c` 的 `Inspect()` 拒绝第二个 `MEDIA_HARDDRIVE_DP` 节点（假设，
未在 ESP 路径重测）。`W:\AD104-UNLOCK` 有没有被创建已无法确认——`-Rollback` 会删该目录。

恢复路线、旁证与结论见 [INCIDENT-esp-takeover.md](INCIDENT-esp-takeover.md)。结论：不要
劫持 `bootmgfw.efi`；要非易失就换形状（独立 FAT32 分区 + 固件启动项）。

### 1.4 320 W override 与 blank 入口态

用 `vbios-loader.exe` 载入改过功率表的 VBIOS 后，六次冷启动（`RUN0007`–`RUN0012`）全部停在
同一处，六份日志各 285 B、sha256 逐字节相同（`8F61DB14…`），只有三行：

```
cold-profile selector mismatch: SS0=0 SS1=0 wantSS1=0x1
STOP: stage=read-only-cold-profile status=0x8000000000000006 mutated=0 retained=0 fault=0
```

要点：

- mismatch 是 19 个 pin **全匹配之后**才打的，`fault=0`，所以 `0` 是真读值。
- 四个 payload 与原厂 ROM 逐字节比过：`0xBF89` = `power_default_w`、`0xBF8D` = `power_max_w`
  （u32，mW）。`v2` 与 `v1` 差 7 字节 / 4 段：默认档 285000→320000、两处输入电流槽
  `0xC206`/`0xC261` 各 `546f→d084`（28500→34000 mA）、`0xFBFF` 校验和。override 镜像里搜
  `0x0082381c`/`0x00823820`/`0x00823804`/`0x27304036`/`0x00410080`/`0x00000233` 全 0 命中
  ——**override 里没有 SM 寄存器初值**，冲突在初始化路径，不在覆盖。
- EFI 从 BAR0+`0x300000` 读的 1 MiB（pin `89097b63…`）与注册表 override 只有 **12.6%**
  字节相同（66047 / 522752）。override 窗口 `0xBF89` 是 `0x0004E200`（320000 mW），EFI 读到
  的那份同位置是 `0`，全文 320000 出现 0 次。**override 只改变驱动怎么看这张卡，EFI 读的
  还是原厂 flash**——两份成功日志 22 行 PROM/FWSEC/asset 哈希逐字相同，正对得上。
- `RUN0005`（无 override）与 `RUN0006`（v1 override）逐行比：都是 184 行，
  `Compare-Object` 只有 **10 行**不同，集中在冷启动 `SS0` 本身、两次 Falcon DMA 的缓冲区
  地址、以及跟着变的 `ss0=`。**override 没有改变解锁走的任何一步**。

改法在解锁侧，320 W 侧一字节没动：入口接受两种状态，stock 是 `SS1==1`，blank 是
`SS0==0 && SS1==0`。改动落在 `profile.c` 的 `Registers()` 与 `vendor/unlock_610.c` 的主闸门；
全链路本来就不写死 `SS1` 的值，blank 态 latch 后能自洽。验证方式是
`test_efi_transaction`：30 场景 × 4 permutation（3 stock 变体 + 1 blank），120 条
`EFI integration` 行，`TEST_EXIT=0`。

**真机验证：`RUN0013`（2026-10-28 07:43）**——`entry: plm=0xffffff8f ss0=0 ss1=0 wpr2_hi=0`，
两次 selector 写 `matched=1`，post-FLR 读回一致，`result=0`；同一次开机
`vbios-loader verify` 报 `state: override-active`、`nvidia-smi` 报 `320/320/320 W`。

> 日志自己会说明跑的是哪一版：blank 闸门是 `cef0935`（10-28 01:05）才进的代码，之前那版
> 匹配失败打 `wantSS1=0x1`，之后打 `stockSS1=0x1`。`RUN0007`–`RUN0012` 全是 `wantSS1=`，
> 说明那六次跑的是**还没有 blank 闸门**的版本——证明的是「override 下 `SS0`/`SS1` 读 0」，
> 不是「blank 闸门不管用」。

### 1.5 构建表：哪一版 EFI 上过机

`windows/ad103-2705/rebuild-efi.ps1 -Commit <hash>` 从任意提交重建并打印哈希。下表每行都在
2026-10-28 重编过，不是回忆。

> **表里 commit 是 rebase 前的 id。** 2026-10-28 已把分支 rebase 到上游 `d28c485`，33 个提交
> 全部重写（tip `517930f` → `5cc799c`，原 tip 保留为 tag `ad103-2705-pre-rebase-20261028`），
> 这些短 id 在分支上已查不到。要在当前分支复现某一行，用 `git log --grep='<关键词>'` 找，
> 或直接拿 tag 建临时 worktree。大小与哈希两列不受影响。

| commit | 大小 | sha256 前 8 | 上过机吗 |
|---|---|---|---|
| `cb3691b` | 104448 | `76FEE036` | **是。`RUN0005`（285 W）与 `RUN0006`（v1 override）都成功** |
| `c794f3e` | 104448 | `76FEE036` | 同上。只改 README，二进制没动 |
| `cef0935` | 104960 | `EE440D7F` | 没上过。第一版接受 blank 入口态 |
| `cdd55be` | 104960 | `EE440D7F` | 没上过。同一份二进制 |
| `6df9735` | 104960 | `64D70365` | 没上过 |
| `6a82336` | 104448 | `950689CB` | 没上过。撤掉九处图抖动容忍 |
| `6adb3ee` | 104448 | `AFB6524A` | 没上过。改 blank 注释措辞 |
| `e2e99c2`..`a96c26a` | 104448 | `AFB6524A` | 没上过。只动 rebuild-efi.ps1 与两个测试文件 |
| `68ee8c9` | 104448 | `9092110A` | 没上过。`boot_io.c` 改措辞，产物变 |
| `1ecaf35` | 104448 | `9092110A` | 没上过。只动 rebuild-efi.ps1 |
| `dcda05c`..`c80b09f` | 104448 | `BFC70FF1` | 没上过。`app.c` 把 release 后两种拒绝拆成两个 stage |
| `1fd73d4`..`cce9fda` | 105472 | `250C7EA1` | 没上过。十一处静默拒绝各自命名 |
| `34983b3`..`1b11c35` | 105472 | `75314A88` | 没上过。`GuEnableMaster()` 复比失败时报现场值 |
| `e3da9f9` | 105472 | `8BEEE6FE` | 没上过。`GuLatchEntrySelectors()` 报名字 |
| `baf9649` | 105984 | `DDE1A608` | 没上过。`GuFlr()` 五合一拒绝报名字 |
| `c0b470a` | 106496 | `208CDD40` | 没上过。`check_entry_selectors()` 报名字 |
| `517930f` | 106496 | `07052565` | **是。`RUN0013` 成功，320 W override 同时生效** |

两版真正解锁过这块卡：**`76FEE036`（两次）与 `07052565`（`RUN0013`）**。后者是唯一能在
320 W override 生效时走完事务的版本；前者挂 override 会被 `cold-profile selector mismatch`
拦在准备阶段。

`H:\EFI\BOOT\` 里还留着各版备份：`BOOTX64.EFI`（`07052565`，106496 B）、
`BOOTX64.VERIFIED-76FEE036.EFI`、`BOOTX64.PREV.EFI`，以及
`BOOTX64.EFI.bak-20261028-064335`（`BFC70FF1`）/`-065815`（`250C7EA1`）/`-070815`
（`75314A88`）/`-071718`（`8BEEE6FE`）/`-072818`（`DDE1A608`）/`-073748`（`208CDD40`）。

### 1.6 日志怎么判

```powershell
tools\classify-run.ps1                      # 最新那份
tools\classify-run.ps1 -File H:\AD104-UNLOCK\RUN0013.TXT
tools\classify-run.ps1 -All                 # 全部历史，一行一份
```

十七种判决；四种在真实日志上出现过（`TRANSACTION-COMPLETE`、`TX-OK-THEN-HALT`、
`ENTRY-REFUSED-SELECTOR`、`SKIPPED`），其余只有合成样例：

| 判决 | 含义 | 出处 |
|---|---|---|
| `TRANSACTION-COMPLETE` | `result=0`，事务跑完 | `RUN0004`–`0006`、`0013` |
| `TX-OK-THEN-HALT` | `result=0` 但随后 `STOP` | `RUN0001` / `0002` |
| `TRANSACTION-FAILED` | `result` 非 0，无 `STOP` | 合成 |
| `SELECTOR-WRITE-REFUSED` | 写后回读不对，没走到 reset；`result=-5` 是后果 | 合成 |
| `FLR-REFUSED` | reset 前被拒，事务没跑 | 合成 |
| `TRANSACTION-FAILED-THEN-STOP` | 非 0 后 `STOP` | 合成 |
| `ENTRY-REFUSED-SELECTOR` | 旧版无 blank 闸门，`SS0=0 SS1=0` 是正常拒绝 | `RUN0007`–`0012` |
| `ENTRY-REFUSED-NEITHER-STATE` | 新版落到第三种入口态 | 合成 |
| `SKIPPED` | 按了跳过键 | `RUN0003` |
| `BLANK-ACCEPTED-THEN-STOP` | blank 过，后面 `STOP` | 合成 |
| `BLANK-ACCEPTED` | blank 过，无 `STOP` | 合成 |
| `ENTRY-REFUSED-PIN` | 19 个 pin 有一个不对 | 合成 |
| `ENTRY-REFUSED-PREPARE` | 冷启动准备就拒，日志有 `cold-prepare:` | 合成 |
| `CLAIM-NOT-HELD` | 独占声明没拿住 | 合成 |
| `GATE-REFUSED-AFTER-RELEASE` | release 之后入口闸门复检拒 | 合成 |
| `TRUNCATED` | 三行以内 | 合成 |
| `STOPPED` | 兜底 | 合成 |

注意 `result=-5` 只是后果：`SELECTOR-WRITE-REFUSED` 与 `FLR-REFUSED` 才是原因。对
`TRANSACTION-COMPLETE` 脚本还会打 `nextBoot`：`+3s`/`+4s` 正常交棒，`RUN0004` 是 `+144s`
（拿着成功状态干等，最后被按重启）。

### 1.7 判读入口

进 Windows 后：

```powershell
# 比值判据，不带 -RunNumber 取最新那份
tools\verify-unlock.ps1
```

先读 `nvidia-smi` 频率/功耗/降频原因（不是 `0x1` 就打「本次绝对值不可用」），再算活比值；
末节 `overall` 四项全过才 `exit 0`。**不要按编号指定 `-RunNumber`**——那是复查历史用的
（`-RunNumber 5` 永远指 `RUN0005`），拿它验证新一轮会把旧结果当新结果。

看到 `STOPPED. Power OFF fully; …`：软件拒的，硬件安全，**不用断电**；Ctrl+Alt+Del 走
Windows Boot Manager 进去测。

## 二、常驻期（2026-12-06 →）

### 2.1 安装与第一次自动解锁

12-06 00:52 装 BrightRaider v2.2.1 `[I]`（细节见 [SETUP.md](SETUP.md) §1），安装器暖重启后
`RUN0001` 自动解锁。`DriverOrder=[Driver0000] present`、`BootCurrent=Boot0002`。

### 2.2 两次失败与根因

12-06 10:59、19:31 两次「停在 Windows、没解锁、无新日志」，bench 是 stock（`f16/f32=89.25`）。
排除快速启动（`HiberbootEnabled=0`、Event 27 `BootType=0`）、驱动自禁用、`ATTEMPT.FLG`
残留、主板不支持、`BootCurrent` 指错。定案证据是 Event 30 的 `LoadOSImageStart`：两次都是
**0 ms**（FastBoot 跳过 BDS），成功那几次 14–24 秒。机制：AMI FastBoot 缓存启动路径，
下次直接跳转，`DriverOrder` 整个被绕过；安装器暖重启因为上次没正常完成，缓存失效，所以
第一次反而成功。

修复 A（采用）：BIOS `Boot` → `Boot Configuration` → `Fast Boot = Disabled`。保留完整 BDS；
S3 走 ShadowFACS 不受影响；代价 POST 从约 10 秒回到约 18 秒。修复 B（未采用）：`BootOrder`
链 loader，不支持 S3。完整证据链见 [FASTBOOT.md](FASTBOOT.md)。

### 2.3 12-07 起的连续验证

| 时间 | 日志 | 结果 |
|---|---|---|
| 12-07 00:00 | `RUN0002` | ✅ `unlock_ok=true` |
| 12-07（第二次冷启，时刻未记） | `RUN0003` | ✅ |
| 12-07 10:20 | `RUN0004` | ✅ |
| 12-08 09:53 | `RUN0005` | ✅ `plm=0xffffffff`；bench 比值 4.8×（后台 12% 占用） |

12-08 那次的绝对值 `f16/f32 = 123.7–129.2` 被后台占用压低，但 `f16/f32 ÷ fp32 ≈ 4.8×`，
远高于 stock 的 3.0×，解锁未丢。空闲时应为 5.3×（154–160 / 25–30）。

## 三、没走通 / 没做

| 项 | 状态 | 原因 / 替代 |
|---|---|---|
| ESP 接管（替换 `bootmgfw.efi`） | 失败，不再使用 | 卡 boot；事故与恢复见 [INCIDENT](INCIDENT-esp-takeover.md) |
| `BootOrder` 链 loader（Zihao-Wu06 式） | 未采用 | 不支持 S3；Windows 更新可能重排 |
| U 盘路线当日常 | 降级为救援 | 每次插盘 + F8；U 盘会坏 |
| `76FEE036` + 320 W | 互斥 | 旧版读 `SS0=0 SS1=0` 会拒 |
| 长期 soak（10+ 冷启） | 未跑 | [STATUS.md](STATUS.md) 列为下一步 |

## 四、交接笔记

**三句关键事实**

- 解锁已经成立。`RUN0013`（10-28 07:43）在 320 W override 生效的同时完成解锁，
  `f16/f32 ÷ f16/f16 = 1.002`。常驻路线下每次冷启动自动重做。
- 判据只有一个：**`f16/f32 ÷ f16/f16` 的比值**（stock ≈ 0.50，解锁 = 1.00）。三次真正
  解锁过：`RUN0005`（285 W）、`RUN0006`（v1 override）、`RUN0013`（320 W）。
- 两个 EFI 选一个：`76FEE036` 只能 285 W；`07052565` 及以后 320 W（同时接受 stock 与
  blank 两种入口态）。

**关键数字（`RUN0013` 同 boot 最后一次）**

| 模式 | stock | 解锁 285 W | 解锁 320 W |
|---|---:|---:|---:|
| `f16/f32` | 88.0 | 176.1 | **181.3** |
| `bf16/f32` | 87.9 | 175.6 | **182.2** |
| `f16/f16` | 175.6 | 175.1 | 180.9 |
| `s8/s32` | 352.5 | 348.0 | 367.8 |
| `dp4a` | 87.0 | 87.7 | 89.8 |
| `ffma` | 41.8 | 41.5 | 41.7 |
| `e4m3/f32` ※ | 170.63 | 319.58 | 360.33 |

※ 发射率，不是 GEMM；`gemm_check` 六组 159870 cell 全部 `failures=0 max_abs=0`。

**目录地图**

| 目录 | 里面是什么 | 先看哪个文件 |
|---|---|---|
| `docs/` | 十二篇文档，约 130 KB | [README.md](README.md) 是索引 |
| `runlogs/` | 13 份 U 盘原始启动日志 | [../runlogs/](../runlogs/) |
| `runlogs/dxe-fastboot-fix/` | 5 份常驻 DXE 日志（`RUN0001`–`0005`） | 同上 |
| `results/` | 原始 benchmark 输出 + `SHA256SUMS` | [../results/README.md](../results/README.md) |
| `bench/` | 四个探针源码 + `build.cmd` | [../bench/README.md](../bench/README.md) |
| `tools/` | 七个脚本 | [../tools/README.md](../tools/README.md) |

**这个仓库没有的东西**

- **EFI 源码**：在 fork 分支 [`A-XIANGQAQ/gpu-unlock-ada`](https://github.com/A-XIANGQAQ/gpu-unlock-ada)
  的 `ad103-2705` 上，不在这里。
- **EFI 二进制**：不进仓库，可从源码重现，哈希稳定（[SETUP.md](SETUP.md) §2.2）。
- **两个外部探针源码**：`mma_bench.cu` 在上游 `diagnostics/bench/`（GPL-2.0-only，未分发）；
  `gemm_check` 本机只有 exe。
- **外部仓库副本**：LANDSCAPE 里第三方数字都是转述，没 clone、没编译、没复现。

**文档里的绝对路径**：`G:\workspace\…` 与 `H:\…` 指这台机器。换机器读没问题，按路径取
文件要改。`runlogs/` 就是为了让这件事少一处依赖。
