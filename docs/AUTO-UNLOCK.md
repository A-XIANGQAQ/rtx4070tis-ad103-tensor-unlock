# 常驻自动解锁：BrightRaider v2.2.1 `[I]`（stickless NVRAM DXE）

这条路解决"每次开机按 F8 选 U 盘"。原理：把解锁 DXE 驱动放进 ESP，注册成 `{bootmgr}` 的
`Driver0000`，由固件在每次 BDS 阶段自动 `LoadImage`，早于 NVIDIA 驱动绑定。2026-12-06 安装，
2026-12-07 起连续冷启动验证通过；**前提是 BIOS `Fast Boot=Disabled`**，原因见
[FASTBOOT-ROOTCAUSE.md](FASTBOOT-ROOTCAUSE.md)。

## 用到的包

| 项 | 值 |
|---|---|
| 包 | `BrightRaider/universal-gpu-unlock` v2.2.1 的 `Universal_GPU_Unlock_v2.2.1.zip` |
| SHA-256 | `A74C5FCC…DF67D`（完整值见 `研究记录` 与下载页） |
| 本机解压位置 | `G:\workspace\52-GPU固件与解锁\工具\brightraider\pkg` |
| 安装器 | `Setup.bat`（菜单式，`[I]` = stickless NVRAM DXE） |
| 校验工具 | `bin\gpu-unlock.exe verify`（v2.2.1） |

上游项目同时支持 GTX 16 / RTX 20 / 30 / 40；本机只用 Ada（`10de:2705`）这一档。

## 安装做了什么

`Setup.bat` → `[I]` → 确认 `INSTALL`，动作分三块：

1. **ESP 落盘**（本机 ESP 为 100 MiB，安装后剩余约 15 MiB）：

   | 路径 | 大小 | 作用 |
   |---|---:|---|
   | `\EFI\Drivers\AdaUnlockDxe.efi` | 253432 B | DXE 驱动本体 |
   | `\AD102-ASSETS\gsp_ga10x.bin` | 84277400 B | GSP 固件镜像（Ada 通用） |
   | `\AD102-ASSETS\booter_load_ad102.bin` | 57672 B | SEC2 booter |
   | `\AD102-ASSETS\gsp_boot_ad102.bin` | 36864 B | GSP boot 段 |
   | `\AD102-ASSETS\gsp_boot_desc_ad102.bin` | 84 B | 描述符 |
   | `\AD102-ASSETS\v67-ad102-610.43.03-four-plm.bin` | 64000 B | 四写 payload（含 `FEAT_OVR_PLM`） |
   | `\GPU-UNLOCK\RUN00xx.TXT` | ~21 KB/次 | 每次启动的事务日志 |

   合计约 84.6 MB。**AD102 资产名对 2705 同样适用**——本机 RUN 日志里
   `plm=0xffffffff`、`SS0=0x88888888`、`SS1=0x8` 全对，bench 比值也证明解锁生效。

2. **NVRAM 注册**：写一个 `Driver####` load option（`EFI_LOAD_OPTION`，`LO_DEFAULT_ACTIVE`），
   并把它的 GUID 前插到 `{bootmgr}` 的 `DriverOrder`。安装器会回读校验；失败时自摘并关机，
   不会留下"半装"状态。

3. **重启**：安装器发 `EfiResetWarm` 暖重启，第一次由驱动接管即写 `RUN0001.TXT`。

## 每次开机的执行序列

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

`verify` 里的 `S3 ARMED (Tier 2 ShadowFACS …)` 就是第 4 步的落地证据；`DriverOrder=present`
是 NVRAM 注册的证据；`Latest Boot Log … current_boot=true` 是"这一次开机真的跑了"的证据。

## 安装步骤（复现）

1. 关 BIOS `Fast Boot`（见根因文档），Secure Boot 可留开（本机为关），CSM 关。
2. 有 BitLocker 的先 `manage-bde -protectors -disable C:`；本机未启用，跳过。
3. 解压包，运行 `Setup.bat`（管理员）。
4. 选 `[I]` stickless NVRAM DXE → 确认 `INSTALL` → 等它写完 ESP、注册 `Driver0000`、自动重启。
5. 开机进 Windows 后跑：

   ```powershell
   & "G:\workspace\52-GPU固件与解锁\工具\brightraider\pkg\bin\gpu-unlock.exe" verify --no-bench
   & "G:\workspace\52-GPU固件与解锁\工具\brightraider\pkg\bin\gpu-unlock.exe" logs scan
   ```

   期望：`Latest Boot Log=RUN0001.TXT current_boot=true`、`Summary: [LOG_UNLOCK_OK]`、
   `DriverOrder: present`。然后连续冷启动 2 次复核 `RUN0002`、`RUN0003` 递增。

## 验证与判读

完整清单见 [VERIFICATION.md](VERIFICATION.md)。最短版：

```powershell
# 管理员
& "…\pkg\bin\gpu-unlock.exe" verify --no-bench
# 期望关键行
#   S3 Persistence : S3 ARMED (ShadowFACS Active)
#   DriverOrder    : present (Driver0000; order=[Driver0000])
#   Latest Boot Log: RUN0005.TXT (current_boot=true, unlock_ok=true, plm=0xffffffff)
#   Summary        : [LOG_UNLOCK_OK]
```

`plm=0xffffffff` 是 `FEAT_OVR_PLM` 四写的回读值；`SS0=0x88888888`、`SS1=0x8` 是 selector
写入；`unlock_ok=true` 是事务整体结论。三者任一缺失，看对应 `RUN*.TXT` 的 `result=`
与失败阶段。

## 已知坑

- **Fast Boot 必须关**。开着时 `LoadOSImageStart=0`，BDS 被跳过、驱动不执行、无新日志。
  判据见根因文档。
- **`verify` 非管理员**跑不了 `BootCurrent`/`DriverOrder`（`privilege_required`），但
  `Latest Boot Log` 仍可读——日常看这一行就够。
- **`DXE BootPhase` 读数错位**：CLI 按 16 字节解析 `{version, phase, status}`，打印的
  `phase=1 status=0x5` 实际是 `version=1 / phase=5 / status=0`。别拿它判断是否执行。
- **bench 绝对值会被后台占用压低**：12-08 实测后台有 ~12% GPU 占用（ShellHost、explorer、
  NVIDIA Overlay 等），`f16/f32` 从 154 掉到 123–129；比值 `f16/f32 ÷ fp32` 仍 ≈4.8×，
  解锁未丢。判据用比值。
- **ESP 容量**：100 MiB ESP 装 84.6 MB 后剩约 15 MiB；Windows 功能更新偶尔会扩 ESP，
  升级大版本前先确认剩余空间，必要时 `[R]` 卸载重装。
- **S3 与 S0ix**：ShadowFACS 只对 S3 生效；改为 Modern Standby（S0ix）的机器唤醒路径不同，
  需要重新验证（本机 `powercfg /a` 报 S3 可用）。

## 回滚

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
是注册表层，不受回滚影响；要一并回退见 [PITFALLS #13](PITFALLS.md) 的 override 卸载一节。

## 与 U 盘路线的关系

- 常驻路线失败/被清理时，`tools\deploy-usb.ps1` 的 U 盘手动引导仍是可用救援路径
  （EFI 产物与 U 盘流程见 [REPRODUCE.md](REPRODUCE.md)）。
- 两条路写的是同一组寄存器，不要同时启用：常驻驱动已经执行过的话，U 盘那次的闸门会看到
  `SS1==0x8` 的已解锁入口态。U 盘路线只在"常驻未执行"的开机上用。
- 本仓库不做 `bootmgfw.efi` 替换式接管（[INCIDENT-esp-takeover.md](INCIDENT-esp-takeover.md)），
  `DriverOrder` 已经达到同样的"免按键"效果，且不碰启动关键路径。
