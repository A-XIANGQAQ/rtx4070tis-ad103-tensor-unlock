# 部署：常驻 DXE（首选）与 U 盘手动引导（备选）

> 适用：AD103 `10de:2705`（本机 RTX 4070 Ti SUPER）+ ASUS B550-I。
> 换卡见 §4，从提交重建见 §5。先看 [STATUS.md](STATUS.md) 确认当前状态，
> 判读与分诊在 [VERIFICATION.md](VERIFICATION.md)。

两条路线写的是同一组寄存器，**不要同时启用**（见 §6）。

## 0. 前置条件

BIOS：

| 项 | 值 | 为什么 |
|---|---|---|
| `Fast Boot` | **Disabled** | 常驻路线的硬前提。FastBoot 跳过 BDS 就不派发 `DriverOrder`，根因见 [FASTBOOT.md](FASTBOOT.md) |
| CSM | Disabled | 纯 UEFI；BrightRaider 要求 |
| Secure Boot | 可开（本机关） | v2.2.1 在 Secure Boot 开启下测过；U 盘路线不依赖它 |
| Re-BAR | Enabled | 本机 BAR1 16 GiB。关掉会改 BAR 几何，19 个 pin 对不上 |

Windows 侧：

- 管理员 PowerShell；有 BitLocker 的先 `manage-bde -protectors -disable C:`（本机未启用，跳过）。
- 装之前先跑一次 `verify --no-bench` 存底，装完才有对照。
- bench 前关掉吃 GPU 的进程（浏览器、Overlay、录屏、远程桌面）。

包：

| 项 | 值 |
|---|---|
| 包 | `BrightRaider/universal-gpu-unlock` v2.2.1，`Universal_GPU_Unlock_v2.2.1.zip` |
| SHA-256 | `A74C5FCC…DF67D`（完整值见下载页与本机 `研究记录`） |
| 本机解压位置 | `G:\workspace\52-GPU固件与解锁\工具\brightraider\pkg` |
| 安装器 | `Setup.bat`（菜单式） |
| 校验工具 | `bin\gpu-unlock.exe verify --no-bench` |

上游支持 GTX 16 / RTX 20 / 30 / 40 全系；本机只用 Ada `10de:2705` 这一档。

## 1. 路线 A：常驻 DXE（2026-12 起默认）

原理：把解锁 DXE 驱动放进 ESP，注册成 `{bootmgr}` 的 `Driver0000`，由固件在每次
BDS 阶段自动 `LoadImage`，早于 NVIDIA 驱动绑定。省掉「插 U 盘 + F8 + 按 U」。

### 1.1 安装做了什么

`Setup.bat` → `[I]` → 确认 `INSTALL`，动作三块：

1. **ESP 落盘**（本机 ESP 100 MiB，装完剩约 15 MiB）：

   | 路径 | 大小 | 作用 |
   |---|---:|---|
   | `\EFI\Drivers\AdaUnlockDxe.efi` | 253432 B | DXE 驱动本体 |
   | `\AD102-ASSETS\gsp_ga10x.bin` | 84277400 B | GSP 固件镜像（Ada 通用） |
   | `\AD102-ASSETS\booter_load_ad102.bin` | 57672 B | SEC2 booter |
   | `\AD102-ASSETS\gsp_boot_ad102.bin` | 36864 B | GSP boot 段 |
   | `\AD102-ASSETS\gsp_boot_desc_ad102.bin` | 84 B | 描述符 |
   | `\AD102-ASSETS\v67-ad102-610.43.03-four-plm.bin` | 64000 B | 四写 payload（含 `FEAT_OVR_PLM`） |
   | `\GPU-UNLOCK\RUN00xx.TXT` | ~21 KB/次 | 每次启动的事务日志 |

   合计约 84.6 MB。**AD102 资产名对 2705 同样适用**：RUN 日志里 `plm=0xffffffff`、
   `SS0=0x88888888`、`SS1=0x8` 全对，bench 比值也证明解锁生效。

2. **NVRAM 注册**：写一个 `Driver####` load option（`EFI_LOAD_OPTION`，
   `LO_DEFAULT_ACTIVE`），并把它的 GUID 前插到 `{bootmgr}` 的 `DriverOrder`。
   安装器回读校验；失败时自摘并关机，不会留下「半装」状态。

3. **重启**：安装器发 `EfiResetWarm` 暖重启，第一次由驱动接管即写 `RUN0001.TXT`。

### 1.2 每次开机的执行序列

```
固件 BDS
 └─ 读 {bootmgr} DriverOrder → LoadImage Driver0000 (AdaUnlockDxe)
     ├─ 入口即写 AdaUnlockBootPhase{version=1, phase=1}
     ├─ 早开 ESP 文件系统，读 \AD102-ASSETS\*（phase=2）
     ├─ ReadyToBoot 前：FWSEC/SEC2 拉起 → 四写 → SS0/SS1 → PCIe FLR → 回读校验
     │   └─ 写 \GPU-UNLOCK\RUN00xx.TXT（unlock_ok / plm / SS0 / SS1 / FLR / marker）
     ├─ 安装 ACPI FACS 影子（ShadowFACS），保住 S3 唤醒后的权限位（phase=5）
     └─ 交棒 bootmgfw.efi → Windows（phase=5, EFI_SUCCESS）
```

`verify` 里的 `S3 ARMED (Tier 2 ShadowFACS …)` 是第 4 步的落地证据；`DriverOrder=present`
是 NVRAM 注册的证据；`Latest Boot Log … current_boot=true` 是「这一次开机真的跑了」的证据。

### 1.3 安装步骤

1. 按 §0 设好 BIOS（`Fast Boot=Disabled`、CSM 关）。
2. 解压包，管理员运行 `Setup.bat`。
3. 选 `[I]` stickless NVRAM DXE → 确认 `INSTALL` → 等它写完 ESP、注册 `Driver0000`、自动重启。
4. 进 Windows 后跑：

   ```powershell
   & "G:\workspace\52-GPU固件与解锁\工具\brightraider\pkg\bin\gpu-unlock.exe" verify --no-bench
   & "G:\workspace\52-GPU固件与解锁\工具\brightraider\pkg\bin\gpu-unlock.exe" logs scan
   ```

   期望：`Latest Boot Log=RUN0001.TXT current_boot=true`、`Summary: [LOG_UNLOCK_OK]`、
   `DriverOrder: present`。
5. 连续冷启动 2 次，复核 `RUN0002`、`RUN0003` 递增。

### 1.4 最短验证

```powershell
$GU = "G:\workspace\52-GPU固件与解锁\工具\brightraider\pkg\bin\gpu-unlock.exe"
& $GU verify --no-bench
#   S3 Persistence : S3 ARMED (ShadowFACS Active)
#   DriverOrder    : present (Driver0000; order=[Driver0000])
#   Latest Boot Log: RUN0005.TXT (current_boot=true, unlock_ok=true, plm=0xffffffff)
#   Summary        : [LOG_UNLOCK_OK]
```

`plm=0xffffffff` 是 `FEAT_OVR_PLM` 四写的回读值；`SS0=0x88888888`、`SS1=0x8` 是 selector
写入；`unlock_ok=true` 是事务整体结论。三者任一缺失，看对应 `RUN*.TXT` 的 `result=`
与失败阶段。完整判读见 [VERIFICATION.md](VERIFICATION.md)。

### 1.5 回滚

首选菜单：`Setup.bat` → `[R] remove DXE`（摘 `DriverOrder`、删 `Driver####`、清
`\EFI\Drivers\AdaUnlockDxe.efi` 与 `\AD102-ASSETS\`，保留 `\GPU-UNLOCK\` 日志）。

手动兜底（先备份 BCD）：

```powershell
bcdedit /export C:\bcd-backup-$(Get-Date -Format yyyyMMdd).bak
bcdedit /enum {bootmgr}            # 看 DriverOrder / Driver0000
bcdedit /delete {Driver0000}       # 删 load option
# 若 DriverOrder 仍引用它，清空该列表：
bcdedit /set {bootmgr} DriverOrder ""
```

回滚后立即回到 stock（下次冷启 `SS1==0x1`、`readout1 full=0`）。320 W 的 VBIOS override
是注册表层，不受回滚影响；要一并回退见 [PITFALLS #13](PITFALLS.md)。

### 1.6 约束与已知坑

- **Fast Boot 必须关**。开着时 `LoadOSImageStart=0`，BDS 被跳过、驱动不执行、无新日志。
- **ESP 容量**：100 MiB 装 84.6 MB 后剩约 15 MiB。Windows 功能更新偶尔会扩 ESP；
  升级大版本前先看剩余空间，必要时 `[R]` 卸载重装。ESP 小于 100 MiB 的机器用安装器的
  `[3]`（隐藏 512 MB `GPU_UNLOCK` 分区）或先用 `[2]` 更新。
- **`verify` 非管理员**跑不了 `BootCurrent`/`DriverOrder`（`privilege_required`），但
  `Latest Boot Log` 仍可读——日常看这一行就够。
- **`DXE BootPhase` 读数错位**：CLI 按 16 字节解析 `{version, phase, status}`，打印的
  `phase=1 status=0x5` 实际是 `version=1 / phase=5 / status=0`。别拿它判断是否执行。
- **bench 绝对值会被后台占用压低**：12-08 实测后台 ~12% GPU 占用，`f16/f32` 从 154 掉到
  123–129；比值仍 ≈4.8×。判据用比值。
- **S3 与 S0ix**：ShadowFACS 只对 S3 生效。改成 Modern Standby（S0ix）的机器唤醒路径不同，
  需要重新验证（本机 `powercfg /a` 报 S3 可用）。

## 2. 路线 B：U 盘手动引导（备选 / 救援）

本卡的 EFI 源码在 fork 分支，不在本仓库：

```
https://github.com/A-XIANGQAQ/gpu-unlock-ada/tree/ad103-2705/windows/ad103-2705
```

### 2.1 取分支、填本机标识

```powershell
git clone https://github.com/JustAResearcher/gpu-unlock-ada
cd gpu-unlock-ada
git fetch https://github.com/A-XIANGQAQ/gpu-unlock-ada ad103-2705
git checkout FETCH_HEAD
cd windows\ad103-2705
# 照 boot_profile.example.h 建 local\boot_profile.h
#   本卡：partition size 614400 sectors，自己的 GPT partition GUID
#   这个文件故意不提交
```

### 2.2 编译

```powershell
.\Build-Experimental.ps1
#   产物 build\AD104-EXPERIMENTAL.EFI，末尾打印 sha256 与 verify 结果
#   MSVC 找不到就显式给：.\Build-Experimental.ps1 -VcVars64 'C:\...\vcvars64.bat'
```

构建可复现：本卡这份源码编出来应当是 **106496 B、sha256
`0705256564e57690ef51f282a81df99e9da5af411ae49b56fde110c6d99120c6`**（`RUN0013` 上机那版）。
哈希变了先看 [PITFALLS #18](PITFALLS.md)（`__LINE__` 会因注释行数变），再怀疑代码。

两个硬约束：

1. **firmware asset 必须从你自己的 VBIOS 生成**。`booter_load_ad102.bin`、
   `v67-…-four-plm.bin`、GSP 镜像都从 VBIOS 解出，不同 VBIOS 的 FWSEC 几何、Booter 签名
   选择、GSP 载荷都不同。别人的 asset 不能拿来用。
2. **`SS0/SS1` 的目标值要看你自己的卡**。本卡 `SS1` 冷启动恒为 `0x1`、`SS0` 每次随机
   ［见 [EVIDENCE.md](EVIDENCE.md)］；issue #39 的 Gigabyte 卡报 `0x25605026`/`4`，字段布局
   未必一致。`0x88888888` 的含义是「八个 4-bit 字段全填 8」（`vendor/unlock_610.c:28-31`），
   字段划分变了就重算目标值。

### 2.3 部署到 FAT32 U 盘

```powershell
cd <本仓库>
tools\deploy-usb.ps1 -Drive H -Profile unlock `
    -efi <gpu-unlock-ada>\windows\ad103-2705\build\AD104-EXPERIMENTAL.EFI
```

`deploy-usb.ps1` 的行为：

- 不带参数只列可移动卷；`-Profile unlock` → `AD104-UNLOCK`，`probe` → `AD104-PROBE`。
- 目标卷上已有同哈希 `BOOTX64.EFI` → 跳过备份、只打一行；不同 → 存成
  `BOOTX64.EFI.bak-<timestamp>`。
- **不格式化、不分区、不碰内置 ESP**；非可移动卷没有 `-Force` 直接拒。

### 2.4 开机

F8 选 U 盘 → 按 `U`（约 40 秒）→ 进 Windows → 可以拔盘。按 `S`/`Esc` 或等 30 秒跳过事务，
走 stock Windows。

### 2.5 两版 EFI 的差异（换回前先看）

| 要哪个 | 用哪个 EFI | 注册表 override | 功率 |
|---|---|---|---|
| 只要解锁 | `76FEE036`（104448 B） | 必须卸掉 | 285 W |
| 解锁 + 320 W | `07052565` 及以后（106496 B） | 保留 | 320 W |

`76FEE036` 二进制里搜不到 `blank selectors`（`wantSS1=` 还在），挂着 override 开机读到
`SS0=0 SS1=0` 会拒，就是 `RUN0007`–`RUN0012` 那六次。`07052565` 同时接受 stock
（`SS1==1`）与 blank 两种入口态。换回旧版和保留 320 W 目前互斥。

`H:\EFI\BOOT\BOOTX64.EFI` 就是 `07052565`；旧版备份在同一目录，文件名与哈希对照见
[HISTORY.md](HISTORY.md) 的构建表。

## 3. 从任意提交重建

想知道手上 EFI 是哪次提交编的，或要把某次提交重编：

```powershell
# 从任意提交重建并打印哈希（内部开临时 worktree，用完删）
windows\ad103-2705\rebuild-efi.ps1 -Commit 380c750     # 76FEE036，RUN0005/RUN0006
windows\ad103-2705\rebuild-efi.ps1 -Commit 5cc799c     # 07052565，RUN0013
windows\ad103-2705\rebuild-efi.ps1 -List
```

`-Commit` 用 rebase 后的 id。2026-10-28 rebase 把 33 个提交全部重写，旧 id 在分支上查不到；
新旧对照在 fork 的 `windows/ad103-2705/REBASE-2026-10-28.md`。旧 tip 保留为 tag
`ad103-2705-pre-rebase-20261028`，也能直接传。重建哈希稳定，所以脚本按 sha256 查表不受影响。

## 4. 换一张不同型号的卡

才需要 `tools/patch-target.py`：把 `windows/ad104-msi` 整棵树复制一份，逐项改写数值型 pin
（device id / subsystem / bus / BAR0 / device memory / ESP 几何 / bootmgr 尺寸与哈希 /
PROM 哈希），输出到 `windows/ad103-2705` 并打印 unified diff。

```powershell
python tools\gen_profile.py <capture>.json `
    --out build\profile.ad103.c --json-out build\capture-constants.json

python tools\patch-target.py `
    --constants build\capture-constants.json `
    --esp-guid '{0x45c441a7,0xd76a,0x4036,{0xab,0x75,0xec,0x51,0x0f,0xcc,0xa8,0x1e}}' `
    --bootmgr-size 3086680 `
    --bootmgr-sha 2d60a2203865122dad22772136b3d905167d9dcf926d602bb5f48b3b6668abec `
    --bar0-base 0xFB000000 --config-0x78 0x0012b410 `
    --esp-partition 1 --esp-lba 2048 --esp-sectors 614400 `
    --dry-run
```

- 九个 `--xxx` 缺一个就报错退出；`--dry-run` 只打 diff 不写盘；`--keep-existing` 不重拷树。
- 上面这组值就是本卡的，换卡要换掉；`--out` 默认写 `windows/ad103-2705`，先删再建。
- ESP 几何用 `Get-Partition` 自己查；bootmgr 尺寸与哈希对
  `C:\Windows\Boot\EFI\Microsoft\Boot\bootmgfw.efi` 算。注意这台机器有两个 bootmgfw，
  见 [PITFALLS #19](PITFALLS.md)；ESP 上装的是 3086680 那份。
- 它只覆盖数值型 pin。结构性改动（双显示节点、双 xHCI、级联断开、启动失败不 halt、身份
  缓存、关机可见、关日志不置 fault）得手改，或照分支已有写法。`profile.c` 是生成文件，
  重新生成前读 [PITFALLS #16](PITFALLS.md)。
- `profile.c` 由 `gen_profile.py` 从探针抓的 JSON 生成，要落到 `build\profile.ad103.c`。

## 5. 320 W VBIOS override（与 SM 解锁独立的另一层）

- 工具：`vbios-loader.exe`（Vix 的 Windows loader）。它**不刷 VBIOS**，是把改过功率表的
  镜像经注册表喂给驱动；加载后 `verify` 报 `state: override-active`、`nvidia-smi` 报
  `320/320/320 W`。
- 与解锁的关系：override 生效时冷启动 `SS0`/`SS1` 读 0（blank 入口态）。**只有
  `07052565` 及以后的 EFI 接受这个入口态**；旧版会停在 `cold-profile selector mismatch`。
- 回滚解锁（卸 DXE）不影响这一层；卸 override 用 [PITFALLS #13](PITFALLS.md) 的卸载一节。
- 机制细节（Power 表偏移、校验和、两份 ROM 只有 12.6% 字节相同）见 [PITFALLS #13](PITFALLS.md)
  与 [HISTORY.md](HISTORY.md)。

## 6. 两条路线的关系与切换

- 写的是同一组寄存器，**不要同时启用**。常驻驱动已经执行过的话，U 盘那次的闸门会看到
  `SS1==0x8` 的已解锁入口态。U 盘路线只在「常驻未执行」的开机上用。
- 常驻失败/被清理时，U 盘是救援路径：插盘 → F8 → `U` → 约 40 秒 → 进 Windows。
- 不做 `bootmgfw.efi` 替换式接管（[INCIDENT-esp-takeover.md](INCIDENT-esp-takeover.md)）。
  `DriverOrder` 已达到同样的免按键效果，且不碰启动关键路径。Zihao-Wu06 式 `BootOrder`
  链 loader 也没采用，因为它不支持 S3。

## 7. 出问题怎么退

- 看到 `STOPPED. Power OFF fully; …`：门是**软件**拒的，硬件安全，**不用断电**。
  直接 Ctrl+Alt+Del 走 Windows Boot Manager 进去测。断电会清掉 `SS0`/`SS1`。
- ESP 卡在 boot：先挂 ESP 读日志（`mountvol W: /S`），再决定回不回滚；三条恢复路线见
  [INCIDENT-esp-takeover.md](INCIDENT-esp-takeover.md)。
- 每次改动前留退路：确认 BIOS 有 `Boot From File` 能选到原版 `bootmgfw.orig.efi`；
  U 盘留作救援介质，不要当唯一路径。
