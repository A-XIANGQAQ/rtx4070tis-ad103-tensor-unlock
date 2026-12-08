# 这条路走到哪（2026-12-08 更新）

> **2026-12-08 状态变更**：U 盘路线之后，常驻 DXE（BrightRaider v2.2.1 `[I]`）已接管日常
> 启动。12-06 那两次"开机没解锁"的根因是 BIOS Fast Boot——它跳过 BDS、不派发 `DriverOrder`；
> 关闭后 12-07 起每次冷启与 S3 唤醒自动解锁（`RUN0002`–`RUN0005` 连续四份
> `unlock_ok=true`）。详见 [FASTBOOT-ROOTCAUSE.md](FASTBOOT-ROOTCAUSE.md)、
> [AUTO-UNLOCK.md](AUTO-UNLOCK.md)、[VERIFICATION.md](VERIFICATION.md)。
> 以下 2026-10-28 的记录保持原样，作为 U 盘路线的历史存档。

**U 盘手动引导这条路已经走通。** `RUN0005` 是修好的版本第一次跑成功：写寄存器 → FLR →
干净交棒给 `bootmgfw.efi`，Windows 起来后 `f16/f32 ÷ f16/f16 = 1.006`，对照组不动。
同一次 boot 内隔一段时间再测，绝对值整体涨 6%，比值是 1.001（见下表）。

没走通的只有 ESP 接管那条，装上去卡在 boot 阶段，见下。

## 已验证成立的

`mma_bench`，register-resident 发射率。两轮都取 best，同一 boot 内、中间没重启：

| 模式 | stock | `RUN0005` 首次 | 同 boot 复测 |
|---|---:|---:|---:|
| `f16/f32` | 88.0 | 176.1 | **188.1** |
| `bf16/f32` | 87.9 | 175.6 | **187.5** |
| `e4m3/f32` | 170.63 | 319.58 | **374.28** |
| `f16/f16` | 175.6 | 175.1 | 188.0 |
| `s8/s32` | 352.5 | 348.0 | 374.9 |
| `dp4a` | 87.0 | 87.7 | 93.3 |
| `ffma` | 41.8 | 41.5 | 44.8 |

复测那一列整体比首次高约 6%，因为卡跑在 2640 MHz 而不是更低频。变的只有频率：
两轮的 `f16/f32 ÷ f16/f16` 分别是 1.006 和 1.001，比值不动。

事务日志：`result=0 safe=1 retained=0 started=1 quiesced=1 flrs=1 DMA_live=0`，
FLR 后 `SS0=0x88888888 SS1=0x00000008 readout1=0 full=1`。
数值校验 `failures=0 max_abs=0`（每个模式 79935 个 cell，FP16 与 BF16 两种累加合计
159870 个）。

**这条路径有 Windows 内实测数据的有三批**：10/25 23:18 那次（`RESULT.md` 记 EFI
`5d5277c2`，100864 B；System 日志 23:15:55 有一次启动，2 分半后就是那批数据，对得上。
但那份 EFI 和它的 `RUNxxxx.TXT` 现在都不在盘上了）、`RUN0005`（EFI `76FEE036`）和
`RUN0013`（EFI `07052565`，320 W override 同时生效，原始输出在
`results/*-320w-run0013.txt`）。`RUN0004` 与 `RUN0006` 的事务体也是全绿，但 `results/`
里没有对应的采集，所以只在这份文档里当过程记录，不进对照表。

不算的几次，理由都是实的：

| 日志 | 结果 | 为什么不计数 |
|---|---|---|
| `RUN0001`（00:28:48） / `RUN0002`（00:32:08） | 事务体全绿，但在 `release-exclusive-claim` 被 halt | 两次都没有对应的启动事件：10/25 23:15 之后直到 10/26 20:09 之间系统没启动过，所以它们从未进 Windows |
| `RUN0003`（20:09:26） | 按了跳过键 | 没有事务；20:09:30 那次启动是 stock |
| `RUN0004`（23:04:08） | **解锁成功**（`result=0`，`SS0`/`SS1` matched），但交棒假失败 → 静默 halt | 卡了 144 秒（23:04:08 → 启动事件 23:06:32）后用户按重启，成果丢掉 |

判据：`f16/f32 ÷ f16/f16`，stock ≈ 0.50，解锁 = 1.00。这个比值乘掉了频率，跨频点可比。

## RUN0005：跑通的这一次

`H:\AD104-UNLOCK\RUN0005.TXT`，13143 B，2026-10-26 23:45:42；Windows 启动 23:45:44
（间隔 2 秒 = 干净交棒，没有卡）。184 行。

三处修复的判据都在这份日志里：

```
:19  preflight[6] Snapshot=0 edges=180
:20  GPU children cached: count=3
:21  preflight[6b] CacheGpuChildren=0 children=3     ← A 生效
:184 TRANSACTION OK: … handoff check passed; …        ← C 生效（拒绝理由已被记进日志）
```

全文没有 `graph missing` / `finish incomplete` / `GPU finish after close` / `STOP:`，
一条都没有，A 那道假失败彻底消失。

注意 `children=3`，比预期的 2 多一个（`Consumers counts: pci=1 child=2` 之外还有一个）。
多出来的那个不影响结果，但说明这里的枚举口径和 `Consumers()` 不完全一致。

`release: residual edges on GPU handles=1 expected=0` 仍然出现，被容忍，不致命。

## ESP 接管：已验证失败

**ESP 接管**：把 `\EFI\Microsoft\Boot\bootmgfw.efi` 换成解锁 EFI，让它解锁后
`StartImage` 原版（改名成 `bootmgfw.orig.efi`）。装上去之后，在固件启动菜单里
**选 Windows Boot Manager，卡在 boot 阶段进不去**。断电重试同样。

现场状态（回滚前）：

```
ESP bootmgfw.efi       = 解锁 EFI（哈希未记录；install state 被 -Rollback 一起删了）
ESP bootmgfw.orig.efi  = 3086680 B / 2d60a220…（原版，完好）
ESP 容量               = 300 MB
AD104-ASSETS           = 5 个文件，80.5 MB
```

**排除掉的原因**：

| 候选 | 结论 | 依据 |
|---|---|---|
| ESP 空间不足（INCIDENT 第 3 条） | **排除** | 300 MB，资产只占 80.5 MB |
| 启动项顺序把 USB 排前面 | **排除** | 是主动选 Windows Boot Manager 时卡住 |
| 自我链接（链式目标指向自己） | **排除** | `bootmgfw.orig.efi` 两轮都完整（3086680 / `2d60a220`） |
| `#9` 的三处改动没打 | **排除** | 允许内置卷、允许同卷、链式改名都在装的版本里 |

`W:\AD104-UNLOCK` 有没有被创建过，已经无法确认：`install-esp.ps1 -Rollback` 会删除
该目录。卡住时先挂 ESP 读日志，再决定回不回滚。

## RUN0004：解锁成功了，然后被自己的假失败送掉

第四次 U 盘尝试（`RUN0004.TXT`，2026-10-26 23:04:08）的实际结果与当时的现场判断相反。
现场是「按 U 没反应、画面卡住、按了重启键」。

**事务体全绿**。`RUN0004.TXT` 第 189 行：

```
Transaction result=0 safe=1 retained=0 started=1 quiesced=1 flrs=1 DMA_live=0
```

加上 `selector result: SS0=0x88888888 matched=1`、`SS1=0x8 matched=1`、
`post-FLR … SS0=88888888 SS1=00000008 WPR2=1ffffe00:00000000`。
**那次是真的解锁成功了的**，寄存器写进去了，FLR 也扛住了。

死在后面两道纯软件的门上：

```
GPU finish after close status=0x8000000000000006 graph=160
finish incomplete status=0x8000000000000006 owned=0 safe=1
TRANSACTION OK: …                                    ← 漏出来这一行，之后彻底静默
```

`owned=0 safe=1` → `app.c` 的容忍分支放行 → 打 `TRANSACTION OK` → 关日志 →
`GuMsiReadyForWindows()` 返回 FALSE → `goto failed` → `GuBootHalt()`。
而 `GuBootHalt()` 跑在 `GuBootSilence()` 之后，那行 `STOPPED.` **被吞掉了**。
操作者看到的是一帧冻住的画面，合理解读只有「卡死」，于是按了重启键，
而重启正好清掉易失的 `SS0`/`SS1`。**解锁是被这条静默路径送掉的，不是被机制送掉的。**

### 三个 bug（都已修，`cb3691b`）

**A. `GpuChild()` 依赖 device path，而 stage 3 正好把它拆掉。**

`Removed()` 的 stage 3 分支是 `e->handle==Plan.pci || GpuChild(e->handle)`，
意思是「GPU 根和它所有显示子节点上的边都该消失」。`GpuChild()` 靠
`HandleProtocol(h, &DevicePathGuid)` 拿路径再比 24 字节 PCI 前缀。但
stage 3 的 `DisconnectController(Plan.pci, nv_agent)` 会先卸载 console/GOP 驱动，
**CDC 解绑时把 device path 从这些 handle 上摘掉**，然后级联才释放 handle。
于是 `GpuChild()` 返 FALSE，那条边不再被算作「计划内消失」，
`Expected(3,FALSE)` 就把它判成 missing。日志里的自证：

```
GPU graph missing: handle=0xc6b2bb18 agent=0xc8684918 controller=0xc6b2bb18
                   protocol=0x387477c2 attributes=0x10 count=1
```

`0xc6b2bb18` 就是第 47 行打印的 `gop`，`0xc8684918` 是 `out_agent`，
`0x387477c2` 是 Simple Text Output 的 GUID。**这正是 stage 3 按计划拆掉的那条
TextOut 边**。修法：preflight 里路径还活着的时候扫一遍 `AllHandles` 记进
`Plan.gpu_child[]`（`CacheGpuChildren()`），`GpuChild()` 先查缓存、未命中再回退到
路径匹配。

**B. halt 时的提示被自己的静默吞掉。** `GuBootHalt()` 加了 `GuBootWake()`
（新增的 `GuBootWake()` / `Silent=FALSE`）再打 `STOPPED.`。看不到的停机
和死机没区别，而死机的习惯处理是重启，重启就把成果清掉了。

**C. 日志关闭被记成硬件故障。** 旧 `GuLog()` 在 `!Log` 时直接 `Gu.fault=TRUE`。
而 `app.c` 的所有 `Gu.fault` 检查都排在 `GuBootClose()` 之后，等于关日志这个
**主动动作**自动污染了后面每一道门。加法：`Sealed` 标志，干净关闭之后
`GuLog` 变静默 no-op，不再置 fault。

把 `GuMsiReadyForWindows()` 挪到关日志之前，这样拒绝的理由能进日志；
否则日志停在 `TRANSACTION OK` 上，什么都没解释。

三处都已在硬件上验证（见上面 RUN0005 一节）。离线回归 `test-app-flow.exe` 15 个场景全绿。

## 唯一的存活线索（假设，未验证）

USB 与 ESP 的唯一已知路径差异在 `boot_io.c` 的 `Inspect()`：

```c
/* 改前 */
if(n!=sizeof(HARDDRIVE_DEVICE_PATH)||++hd!=1)return FALSE;
```

`++hd!=1` 会**拒绝第二个 `MEDIA_HARDDRIVE_DP` 节点**。

- 从 U 盘启动：路径里是 `USB()` 节点，`hd=0`，这段不触发 → 能过
- 从 ESP 启动：路径里有 `HD()` 节点，多盘机器上可能不止一个 → `Inspect()` 返回
  `FALSE` → `GuBootOpen` 返回 `EFI_ACCESS_DENIED` → `app.c` 第 39 行
  `if(s!=EFI_SUCCESS)return s;` → **静默返回，屏幕无提示，无日志**

`c9f215d` 已改成接受多个 harddrive 节点（`hd>16` 为上界），并给 `GuBootOpen`
的六个静默出口加了屏显。但这个改动从未在 ESP 路径上重测过，是假设，不是结论。
`test_boot_io` 现在把两侧都钉住了：一个无关卷在前面时仍认出 Windows 卷，
十六个 harddrive 节点仍放行，十七个被拒；六条拒绝串连同状态码逐字断言。
不过这些是夹具，不是这台机器的固件枚举结果。

注：这台机器的 ESP 是 disk 3 分区 1，300 MB。`Inspect()` 的多盘容忍和上面三个
bug 的修复在同一个 EFI 里，所以 U 盘上那份就包含它们。走 U 盘这一路不需要 ESP
那部分，只有回头试 ESP 时才用得上。本场景现在挂在哪一份镜像上，看下面的构建表和
`H:\EFI\BOOT\BOOTX64.EFI` 那一段；这里不重复写哈希，免得又过期。

## 320 W VBIOS override 与 SM 解锁的冲突（改在解锁侧，未上硬件）

字节级比对（Power 表偏移、校验和算法、四个 payload 搜索、两份 ROM 的 12.6% 重合）和
五行引脚表的完整版在 [PITFALLS.md](PITFALLS.md) #13；下面把结论和用到的数字再列一遍。

用 `vbios-loader.exe` 载入改过功率表的 VBIOS 之后，六次冷启动（`RUN0007`–`RUN0012`）
全部停在同一个地方，六份日志 sha256 逐字节相同（`8F61DB14…`），只有三行：

```
AD104 MSI EXPERIMENTAL v0.5.4: hardware unvalidated; ...
cold-profile selector mismatch: SS0=0 SS1=0 wantSS1=0x1
STOP: stage=read-only-cold-profile status=0x8000000000000006 mutated=0 retained=0 fault=0
```

几点实测结论：

- `cold-profile selector mismatch` 是 19 个 pin **全匹配之后**才打的；`fault=0`。
  所以 `0` 是真读出来的值，不是读失败的兜底。
- 四个 payload 加原厂 ROM 逐字节比过：`0xBF89` 是 `power_default_w`、`0xBF8D` 是
  `power_max_w`（u32，mW）。`v2` 与 `v1` 差 7 字节 / 4 段：`0xBF89` 的默认档
  （285000→320000）、两处输入电流槽 `0xC206` 与 `0xC261` 各 `546f→d084`
  （28500→34000 mA）、`0xFBFF` 一个 additive checksum；只差 3 字节的是
  `v1 → b320`（默认档加校验和，没动电流槽）。四个镜像里搜
  `0x0082381c` / `0x00823820` / `0x00823804` / `0x27304036` / `0x00410080` /
  `0x00000233` 全部 0 命中，**override 里没有 SM 寄存器初值**。冲突不在覆盖，
  在初始化路径。
- 这两份镜像还不是同一份字节。EFI 从 BAR0+`0x300000` 读的那 1 MiB
  （`profile.c` pin 的 `89097b63…`）与注册表里那份 override 只有 12.6% 的字节相同
  （66047 / 522752），前 631 字节一致、`0x277` 之后分叉。override 窗口 `0xBF89`
  是 `0x0004E200`（320000 mW），而 EFI 读到的那一份在同一个位置是 `0x00000000`，
  全文里 320000 出现 **0 次**、285000 出现 3 次。所以 **override 只改变驱动怎么看
  这张卡，EFI 从物理 flash 读到的还是原厂那一份** —— 两份成功日志里 22 行
  PROM / FWSEC / asset 哈希逐字相同，正对得上。
- `RUN0006`（10-27 20:54:40）读到 `ss0=0x27104036 ss1=0x1`，事务一路跑通；此后
  六次全部读 0。但那次开机挂着哪一份 override 没有直接证据：`load-v2.log`
  （21:06:32）的 `before.vbios` 是 v1 的窗口哈希，证明那一刻注册表里是 v1，而
  `loader-payload.bin` 的 mtime 是 20:44，20:44 到 21:06 之间没有任何 load 日志；
  唯一的注册表快照是 23:21:37 取的，里面已经是 v2。所以「v1 能过、v2 不能过」
  只有时间顺序的旁证。
- `RUN0005`（无 override 的成功那次）与 `RUN0006`（v1 override 的成功那次）逐行比过：
  两份都是 184 行，`Compare-Object` 只有 **10 行** 不同，而且全部集中在五处 ——
  冷启动 `SS0` 本身（`0x7300036` vs `0x27104036`）、两次 `Falcon DMA` 里 `src` 指向的
  缓冲区地址（`0xb3a4d000`/`0xb3a5c700` vs `0xb390c000`/`0xb391b700`）、
  `AD102 payload result` 与 `selector read` 里跟着变的 `ss0=`，其余 179 行包括
  PROM、FWSEC 的十四行、五个 asset 的哈希、`mmu layout`、`residual edges`、
  `PCI status drift` 全部逐字相同。**override 没有改变解锁走的任何一步**，
  变的只有冷启动那一刻 `SS0` 的值 —— 这既解释了为什么 v1 那次能过，
  也说明六次失败是 `SS0`/`SS1` 的值变了，不是代码路径变了。

改法在解锁侧，`320 W` 那一侧一个字节都没动：入口接受两种状态，stock 是 `SS1==1`，
blank 是 `SS0==0 && SS1==0`。改动落在

- `profile.c` 的 `Registers()`
- `vendor/unlock_610.c` 的主闸门

全链路本来就不写死 `SS1` 的值，所以 blank 态 latch 之后能自洽：`GuEntrySelectorsMatch`
比的是 `Ss1==EntrySs1`（不是 `==1`）、`GuLatchEntrySelectors` 的上界是 `Ss1>0xfU`、
`GuSelectorPhase` 比的是 `ss1==entry1`、`check_entry_selectors` 比的是
`b!=work->ss1_entry`，pre/post-FLR 要求的是写入后的目标值 `0x88888888`/`0x8`，与入口态无关。

验证方式是 `test_efi_transaction`：30 个场景 × 4 组 permutation（3 个 stock 变体 +
1 个 blank），共 120 条 `EFI integration` 行，`TEST_EXIT=0`。数条数而不是看日志文本，
成功的 permutation 是静默的。

**这一步已经在真机上过了。** `RUN0013`（2026-10-28 07:43）就是 blank 态走完事务的那一次：
`entry: plm=0xffffff8f ss0=0 ss1=0 wpr2_hi=0`，`selector write: SS0=0x88888888` 与
`SS1=0x8` 各自 `matched=1`，post-FLR 读回 `SS0=88888888 SS1=00000008`，
`Transaction result=0`。同一次开机 `vbios-loader verify` 报 `state: override-active`、
`match: true`，`nvidia-smi` 报 `320/320/320 W`。

### 哪一版 EFI 上过机（每次构建都能重算，不是回忆）

`windows/ad103-2705/rebuild-efi.ps1 -Commit <hash>` 从任意提交重建并打印哈希，
脚本里带着这张对照表。下面每一行都在 2026-10-28 重编过一遍，不是回忆。

> **表里的 commit 是 rebase 前的 id。** 2026-10-28 已把分支 rebase 到上游 `d28c485`，
> 33 个提交全部重写（tip `517930f` → `5cc799c`，原 tip 保留为 tag
> `ad103-2705-pre-rebase-20261028`），所以这些短 id 在分支上已经查不到。要在当前分支上
> 复现某一行，用 `git log --grep='<该行描述里的关键词>'` 找对应提交，或直接拿 tag 建一个
> 临时 worktree 重建。大小与哈希这两列不受影响 —— rebase 后重建的 `07052565` 与表里一致。

| commit | 大小 | sha256 前 8 | 上过机吗 |
|---|---|---|---|
| `cb3691b` | 104448 | `76FEE036` | **是。`RUN0005`（285 W）与 `RUN0006`（v1 override）都解锁成功** |
| `c794f3e` | 104448 | `76FEE036` | 同上。这提交只改了 README，二进制没动 |
| `cef0935` | 104960 | `EE440D7F` | 没上过。第一版接受 blank 入口态 |
| `cdd55be` | 104960 | `EE440D7F` | 没上过。与 `cef0935` 同一份二进制 |
| `6df9735` | 104960 | `64D70365` | 没上过 |
| `6a82336` | 104448 | `950689CB` | 没上过。撤掉九处图抖动容忍 |
| `6adb3ee` | 104448 | `AFB6524A` | 没上过。改掉 blank 那句注释的措辞 |
| `e2e99c2` .. `a96c26a` | 104448 | `AFB6524A` | 没上过。四个提交只动 rebuild-efi.ps1 与两个测试文件，产物没变 |
| `68ee8c9` | 104448 | `9092110A` | 没上过。`boot_io.c` 那句话改成不声称 pin，产物跟着变 |
| `1ecaf35` | 104448 | `9092110A` | 没上过。只动了 rebuild-efi.ps1 |
| `dcda05c` .. `c80b09f` | 104448 | `BFC70FF1` | 没上过。`app.c` 里 release 之后两种拒绝拆成两个 stage，`app.c` 是编进镜像的 |
| `1fd73d4` .. `cce9fda` | 105472 | `250C7EA1` | 没上过。`GuAd104Prepare()` 里十一处静默拒绝各自命名，镜像因此长了约 1 KiB |
| `34983b3` .. `1b11c35` | 105472 | `75314A88` | 没上过。`GuEnableMaster()` 里选择器复比失败时把现场值和闸门存下的值一起打出来 |
| `e3da9f9` | 105472 | `8BEEE6FE` | 没上过。`GuAd104Prepare()` 里最后一处静默拒绝（`GuLatchEntrySelectors()`）也报名字了 |
| `baf9649` | 105984 | `DDE1A608` | 没上过。`GuFlr()` 里 reset 前那个五合一静默拒绝也报名字了 |
| `c0b470a` | 106496 | `208CDD40` | 没上过。`check_entry_selectors()` 在事务内部也报名字了 |
| `517930f` | 106496 | `07052565` | **是。`RUN0013` 解锁成功，320 W override 同时生效**。`GuSelectorPhase()` 三闸各自报名字（多了三条串，但产物长度没变）|

**两版真正解锁过这块卡：`76FEE036`（两次）和 `07052565`（`RUN0013`）。** 后者是唯一能在
320 W override 生效时走完事务的版本；前者挂着 override 会被
`cold-profile selector mismatch` 拦在准备阶段。

`H:\EFI\BOOT\BOOTX64.EFI` 现在是 `07052565`（106496 B），已经跑过 `RUN0013`。从 `250C7EA1`
往后这五版的改动都只影响被拒时屏上有几个字，不影响放行时的行为：

- `GuAd104Prepare()` 把十一个检查从两个状态码里拆出来，每一处各打一行
  `cold-prepare: ...`，末尾那一处 `GuLatchEntrySelectors()` 也一样。它拒的是
  `0xffffffff`、`0xbadf0000..`、已解锁的一对、以及 `SS1>0xf`。
- `GuEnableMaster()` 有十一条 `goto fail`，而 `fail:` 只打状态字，所以拒绝时分不出是哪
  一条。其中「选择器在最后一次比对与使能 BME 之间被改写」是 override 环境下最可能
  发生的一条，现在它把现场的 `SS0`/`SS1` 与闸门存下的一对一起打出来。
- `GuFlr()` 把 reset 前五个前置条件折进一个 `EFI_NOT_READY`，而 `pcie_flr()` 把它变成
  `-EIO`，事务日志里就只剩一个裸的 `result=-5`。现在它打
  `FLR refused: verified=.. fault=.. latched=.. SS0=.. SS1=.. entry=.. .. phase=..`。
- `check_entry_selectors()` 在事务内部还有三个调用点，每个都把拒绝变成一个 `-EIO`
  或 `-EPROTO`，日志上只有数字。现在它打
  `entry selectors refused: saved=.. verified=.. read=../.. SS0=.. SS1=.. entry=.. ..`，
  并且只在原来那段短路会读 BAR0 的情况下才去读。
- `GuSelectorPhase()` 本身有三闸（转移顺序、六个开关、写后回读），`unlock_transaction_selector()`
  把每个 `FALSE` 都变成裸的 `-EIO`。现在分别打 `selector phase refused:` / `selector phase gate refused:` /
  `selector phase rejected:`，最后一条带 `SS0` / `SS1` / `entry` 三个值。这一条很关键：
  入口时 `SS0=0` 与写完乘以后又读回 `SS0=0` 是两个不同的问题。

`RUN0013` 是这一版的第一次硬件尝试，也是第一次就成功。`76FEE036` 那份同时留在
`H:\EFI\BOOT\BOOTX64.VERIFIED-76FEE036.EFI`；`DDE1A608`、`8BEEE6FE`、`75314A88`、`250C7EA1`、
`208CDD40` 分别留作 `BOOTX64.EFI.bak-20261028-072818`、`BOOTX64.EFI.bak-20261028-071718`、
`BOOTX64.EFI.bak-20261028-070815`、`BOOTX64.EFI.bak-20261028-065815`、
`BOOTX64.EFI.bak-20261028-073748`，`BFC70FF1` 那份留作 `BOOTX64.EFI.bak-20261028-064335`。

换回去也能用，但只在注册表里没挂 VBIOS override 的时候，那就是 285 W。
`76FEE036` 的二进制里没有 blank 入口态那道闸门（搜 `blank selectors` 命中 0，
搜 `wantSS1=` 命中 1），所以挂着 320 W override 开机时，它读到 `SS0=0 SS1=0` 一样会拒，
结果就是 `RUN0007`..`RUN0012` 那六份 285 字节的日志。也就是说「换回能解锁的那版」
和「保留 320 W」这两件事目前是互斥的。

日志自己会说明是哪一版打的。blank 闸门是 `cef0935`（10-28 01:05）才进的代码，之前那版
匹配失败时打 `wantSS1=0x1`，之后那版打 `stockSS1=0x1`。`RUN0007`–`RUN0012` 六份全是
`wantSS1=`，也就是说那六次跑的是**还没有 blank 闸门**的版本 —— 它们证明的是「320 W
override 下 `SS0`/`SS1` 读 0」，不是「blank 闸门不管用」。带 `stockSS1=` 的版本一次都
没上过机，`RUN0013` 才是它的第一次。翻日志先看这一处，能省一轮冷启动。

判读用 `tools\classify-run.ps1`，不用自己数长度：

```powershell
# 最新那份日志
powershell -NoProfile -ExecutionPolicy Bypass -File tools\classify-run.ps1
# 指定某一轮
powershell -NoProfile -ExecutionPolicy Bypass -File tools\classify-run.ps1 -File H:\AD104-UNLOCK\RUN0013.TXT
# 全部历史，一行一份
powershell -NoProfile -ExecutionPolicy Bypass -File tools\classify-run.ps1 -All
```

它给十七种判决（不含 `UNKNOWN` 那个占位），下表是全部十七种。四种在真实日志上出现过
（`TRANSACTION-COMPLETE`、`TX-OK-THEN-HALT`、`ENTRY-REFUSED-SELECTOR`、`SKIPPED`），
其余十三种只有合成样例：`TRANSACTION-FAILED`、`TRANSACTION-FAILED-THEN-STOP`、
`SELECTOR-WRITE-REFUSED`、`FLR-REFUSED`、`ENTRY-REFUSED-NEITHER-STATE`、
`BLANK-ACCEPTED-THEN-STOP`、`BLANK-ACCEPTED`、`ENTRY-REFUSED-PIN`、
`ENTRY-REFUSED-PREPARE`、`CLAIM-NOT-HELD`、`GATE-REFUSED-AFTER-RELEASE`、
`TRUNCATED`、`STOPPED`。`RUN0013` 是从 blank 入口态进来的，判决却落在
`TRANSACTION-COMPLETE`，所以两条 `BLANK-*` 到现在仍只有合成样例：

| 判决 | 含义 | 出处 |
|---|---|---|
| `TRANSACTION-COMPLETE` | `Transaction result=0`，事务跑完了，进 Windows 后验算力 | `RUN0004`–`RUN0006`、`RUN0013` |
| `TX-OK-THEN-HALT` | `Transaction result=0`，但随后某段 `STOP` | `RUN0001` / `RUN0002` |
| `TRANSACTION-FAILED` | `Transaction result` 非 0，没有 `STOP` | 合成样例 |
| `SELECTOR-WRITE-REFUSED` | 选通器写完后被自己的回读判为不对，没走到 reset，`result=-5` 只是后果 | 合成样例 |
| `FLR-REFUSED` | `GuFlr()` 在 reset 前就拒了，事务一次都没跑，`result=-5` 只是后果 | 合成样例 |
| `TRANSACTION-FAILED-THEN-STOP` | `Transaction result` 非 0，随后某段 `STOP` | 合成样例 |
| `ENTRY-REFUSED-SELECTOR` | 那版 EFI 还没有 blank 闸门，`SS0=0 SS1=0` 是它正常的拒绝 | `RUN0007`–`RUN0012` |
| `ENTRY-REFUSED-NEITHER-STATE` | 这版已接受两种入口态，选通器落到了第三种状态 | 合成样例 |
| `SKIPPED` | 按了跳过键，没做事 | `RUN0003` |
| `BLANK-ACCEPTED-THEN-STOP` | blank 态过了，后面某段 `STOP` | 合成样例 |
| `BLANK-ACCEPTED` | blank 态过了，没有 `STOP` | 合成样例 |
| `ENTRY-REFUSED-PIN` | 19 个 pin 里有一个不对，没走到选通器 | 合成样例 |
| `ENTRY-REFUSED-PREPARE` | 冷启动准备就拒了，日志里有 `cold-prepare: ...` 说清是哪一处 | 合成样例 |
| `CLAIM-NOT-HELD` | 驱动放开 GPU 之后独占声明没拿住，事务一次都没跑 | 合成样例 |
| `GATE-REFUSED-AFTER-RELEASE` | 入口闸门在驱动放开 GPU 之后又跑了一次并拒绝 | 合成样例 |
| `TRUNCATED` | 日志三行以内，任何闸门都没来得及报 | 合成样例 |
| `STOPPED` | 没有匹配上任何特征，只有兜底 | 合成样例 |

`ENTRY-REFUSED-PREPARE` 这一条有额外信息量：旧 EFI 在同一个位置只给
`status=0x8000000000000006`、一行日志都不打，所以这一判决出不来本身就是
「你跑的还是旧版」的证据。新版把十一处各自命名 —— 前六个 `Gu.*` 标志、
资产校验、读 PROM 出错、PROM 不是本 build pin 的那份、FWSEC 描述符被拒、
以及读取过程中 config 或选通器发生了变化。报告里的 `prepare :` 那行直接给名字。

`SELECTOR-WRITE-REFUSED` 与 `FLR-REFUSED` 排在最前面，它们都是「还没进 reset 就被自己的闸门拦下」，
所以 `result=-5` 是后果不是原因。报告里 `flr :` 那行打五个前置条件的现场值
（`verified` / `fault` / `latched` / `SS0` / `SS1` / `entry` / `phase`），`selector :` 那行打选通器那三闸里
哪一个拒的以及它看到的 `SS0` / `SS1` / `entry`。

其余几条的分界是 `Transaction result` 后面那个数：`=0` 才叫 OK。以前只看这一行在不在，
于是 `result=-5` 之后再 `STOP` 也会被归到 `TX-OK-THEN-HALT` —— 判决名里带 OK，
内容却是失败的。`app.c:73-76` 在 `result` 非 0 时会直接 `goto failed`，所以真机上
这两种新判决一定伴随 `STOP: stage=firmware-transaction`。

对 `TRANSACTION-COMPLETE` 它还会打 `nextBoot`：日志写完到下一个 Windows 启动事件的秒数。
`+3s` / `+4s` 是正常交棒；`RUN0004` 是 `+144s`，那 144 秒就是它拿着已经成功的硬件状态
干等、最后被按了重启键。光看 `Transaction result=0` 看不出这件事。

如果停在 `blank selectors` 之后，说明被拒的位置在 `unlock_610.c` 的主闸门或更后面，
`STOP:` 行里的 `stage=` 会指明是哪一段。

`CLAIM-NOT-HELD` 与 `GATE-REFUSED-AFTER-RELEASE` 都发生在驱动解绑之后、事务之前，
所以都不会去启动 Windows；区别在拒绝发生在哪一步。前者是 `GuMsiReleased()` 报 false，
即独占声明没拿住；后者是日志里出现 `cold-entry ...`，即入口闸门复检没过。这两种拒绝
以前共用 `stage=MSI-release` 这个标签，与 `GuMsiRelease()` 本身同名，`STOP` 行读不出
是哪一种——`app.c` 现在把它们拆成 `release-not-held` 与 `post-release-gate`，
`refusedAt :` 那一行直接给出 stage 名。

`gate :` 行只在后者出现，带上具体是哪一项没过（`blocked` / `Config()` / `Registers()` /
`GuEntrySelectorsMatch`），四种原因的处置完全不同：`blocked` 看 `started/fault/retained`，
`Registers()` 是 19 个 pin 不对，`GuEntrySelectorsMatch` 是选通器在 release 之后变了。

## 开机后怎么确认（照这个做）

进 Windows 后立刻跑：

```powershell
# 判据：f16/f32 ÷ f16/f16 的比值，而不是绝对值
G:\workspace\rtx2705\bench\mma_bench.exe 20000 5
```

比值 ≈ 1.00 = 解锁在；≈ 0.50 = 不在（stock）。别用绝对值判断：降频能把绝对值
从 188 打到 88，看上去跟没解锁一模一样。

想更省事：不带 `-RunNumber` 直接跑，它取 `H:\AD104-UNLOCK` 里最新那份日志。

```powershell
G:\workspace\repo-ad103\tools\verify-unlock.ps1
```

它会先读 `nvidia-smi` 的频率/功耗/降频原因（不是 `0x1` 就打「本次绝对值不可用」），
再算 `f16/f32 ÷ f16/f16` 这个活比值并据此判定；末节 `overall` 汇总四项，
`exit 0` 表示全过、`exit 1` 表示有不过的。日志里没有 `Transaction result=` 时它会打一行
`why:`，按日志措辞分出旧版 EFI / 有闸门但落到第三态 / pin 不符 / 跳过 / 认不出来。

**不要按编号指定 `-RunNumber`。** 那个参数是用来复查历史日志的（`-RunNumber 5` 永远
指着 `RUN0005`，一次已经成功的、没有 override 的旧跑），拿它验证新一轮会把旧结果
当成新结果。跑 `RUN0013` 之后要的是最新那份，不传就行。

真出现 `STOPPED. Power OFF fully; …` 说明门是软件拒的，硬件安全，**不用断电**：
直接 Ctrl+Alt+Del 走 Windows Boot Manager 进去测。断电会清掉 `SS0`/`SS1`。

## 一条与机制无关的测量陷阱

`bench/cublas_gemm.cu` 原来对 `fp16/fp16acc` 也传 `float alpha=1.0f`。cuBLAS 的
`cublasGemmEx` 按 `computeType` 的**宽度**读这个 `const void*`，于是它把 `1.0f` 的低
两字节 `0x0000` 读成 `__half 0.0`，于是每个 GEMM 输出全零矩阵、实际工作量塌成几乎零，
计时器报出 **4588 / 4744 TF/s**。

这个数字比这张卡的物理峰值高一个数量级。现在每个用例末尾都打 `nonzero C: …`，全零
直接标 `<-- BROKEN`，细节见 [PITFALLS.md](PITFALLS.md) #12。

## 重试前必须先做的事

1. **先建立退路**。在做任何 ESP 改动之前，确认 BIOS 有 `Boot From File`，能选到
   `\EFI\Microsoft\Boot\bootmgfw.orig.efi`。这是不依赖外部介质的唯一恢复路径。
2. **先看日志再回滚**。`install-esp.ps1 -Rollback` 要删 `AD104-UNLOCK`，现在它会先
   把里面每个 `RUN*.TXT` 的名字、大小、时间打出来再拒绝，除非给 `-Force`——那是这种事
   发生过一次之后才加上的。卡住时先挂 ESP 读日志（`mountvol W: /S`），再决定是否回滚。
3. **U 盘留作救援**，不作为日常介质。U 盘会坏，这是它不适合当唯一路径的原因。

要非易失，换形状：独立 FAT32 分区 + 固件启动项，不劫持 `bootmgfw.efi`。容量要求与
代价见 [INCIDENT-esp-takeover.md](INCIDENT-esp-takeover.md) 结论节。

## 拉起来需要什么

- `windows/ad103-2705` 分支：`https://github.com/A-XIANGQAQ/gpu-unlock-ada/tree/ad103-2705/windows/ad103-2705`
  基于上游 `4e7fefc`（2026-10-24）。**2026-10-28 核对：上游 `main` 已到 `d28c485`，落后 84 个
  提交（ahead 84 / behind 0 / 228 文件），其中 `windows/` 下 0 个文件** —— 本分支的改动集与
  上游不相交，rebase 不需要解决冲突。核对命令：
  `gh api repos/JustAResearcher/gpu-unlock-ada/compare/4e7fefc...main`。
  **2026-10-28 已 rebase 到 `d28c485`**（原 tip `517930f` 打成 tag
  `ad103-2705-pre-rebase-20261028`，rebase 后 33 个提交重写为 tip `5cc799c`）：
  `windows/ad103-2705` 子树哈希 rebase 前后同为 `70a027c1`，重建的 EFI 仍为 106496 B、
  sha256 `0705256564e57690ef51f282a81df99e9da5af411ae49b56fde110c6d99120c6`（即下面表里
  `07052565` 那份，哈希不变才说明 rebase 没碰产物）。上游那 84 个提交里 `firmware/` 下 0 个
  文件，所以 payload 的三个 pin 也不受影响。
  三个 bug 的修复在 `cb3691b`，`c794f3e` 只改文档，
  `6a82336` 恢复九处图检查的硬失败并加 blank 入口态
  （这三个是 rebase 前的 id；按提交信息里的标题在 `git log --grep` 里查更稳）
- 本仓库 `docs/PITFALLS.md`：19 条，每条「症状 → 原因 → 改法」。移植阻塞点之外
  还有 4 个「拆完之后还要验证」的坑（6b 身份要缓存、10b 停机要可见、10c 关日志≠故障、
  10d `%p` 会静默整份日志）、#12 cuBLAS alpha 宽度、#13 override 让 SS0/SS1 读 0、
  #14 `Sealed` 从不复位、#15 为绕过 `GpuChild()` 而放宽的图检查、
  #16 `profile.c` 是生成文件手改会丢、#17 工作区里启动的进程写不了工作区外、
  #18 改注释行数会通过 `__LINE__` 改变产物哈希、#19 这台机器有两个 `bootmgfw.efi`
  （3086848 与 3086680，差 168 字节，ESP 上装的是后者）
- 本仓库 `docs/PRIOR-ART.md`：邻域实现对比，含本移植做错的两处
- `bench/`：四个 benchmark 源（`mma_bench` 在上游 `diagnostics/bench/` 下；`gemm_check`
  本机只有 exe，源码不在盘上），各自测什么见 `bench/README.md`，口径与 `results/` 一致

