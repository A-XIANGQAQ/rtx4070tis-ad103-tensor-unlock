# 文档地图

十二篇，各管一件事。标「现行」的随本机状态更新；标「存档」的只记历史，不再改数字。

## 按角色读

| 你是 | 按这个顺序 |
|---|---|
| 第一次打开这个仓库 | [STATUS](STATUS.md) → [SETUP](SETUP.md) §0–§1 → [VERIFICATION](VERIFICATION.md) §1 |
| 日常使用 / 每次开机复核 | [VERIFICATION](VERIFICATION.md) §1–§2，异常再看 §6 |
| 开机没解锁 / 换主板 / 升级 BIOS | [FASTBOOT](FASTBOOT.md) → [VERIFICATION](VERIFICATION.md) §3、§6 |
| 想改代码、换卡、重建 EFI | [SETUP](SETUP.md) §2–§4 → [PITFALLS](PITFALLS.md) → [HISTORY](HISTORY.md) 构建表 |
| 想核对某个数字 | [EVIDENCE](EVIDENCE.md) → [results/README](../results/README.md) → [HISTORY](HISTORY.md) |
| 想了解别人怎么做 | [LANDSCAPE](LANDSCAPE.md) → [APPLICATIONS](APPLICATIONS.md) |
| 想知道「我的应用会不会快」 | [APPLICATIONS](APPLICATIONS.md) → [DLSS](DLSS.md) |

## 全部文档

| 文档 | 回答什么 | 状态 |
|---|---|---|
| [STATUS.md](STATUS.md) | 现在是什么状态：在跑哪几层、最近实测数字、硬件、已知缺口 | 现行 |
| [SETUP.md](SETUP.md) | 怎么装：常驻 DXE（首选）/ U 盘（备选）、每个脚本的边界、换卡、从提交重建、320 W override | 现行 |
| [VERIFICATION.md](VERIFICATION.md) | 这一次开机到底解锁没有：10 秒判定、日志字段、Event 30、bench 比值、失败分诊 | 现行 |
| [EVIDENCE.md](EVIDENCE.md) | 数字背后的东西：仪器条件、全量表、日志原文、判据为什么是比值、断电对照 | 现行 |
| [FASTBOOT.md](FASTBOOT.md) | 为什么有的开机没解锁：BIOS Fast Boot 跳过 BDS、不派发 `DriverOrder` 的完整证据链 | 现行 |
| [PITFALLS.md](PITFALLS.md) | 移植期 19 个坑，每条「症状 → 原因 → 改法」 | 现行（条目稳定） |
| [HISTORY.md](HISTORY.md) | 时间线、每次 `RUN` 的结局、每次构建的哈希与上机记录、十七种判决怎么读、交接笔记 | 存档 + 现行状态注记 |
| [LANDSCAPE.md](LANDSCAPE.md) | 上游 84 个提交、同卡四个移植、机制对照、上游 2705 报告逐项对表、引用规则 | 存档（2026-10/11 快照） |
| [INCIDENT-esp-takeover.md](INCIDENT-esp-takeover.md) | ESP 接管那次事故：现象、逐一排除、三条恢复路线、结论 | 存档 |
| [DLSS.md](DLSS.md) | 为什么 DLSS 与帧生成没有收益，以及怎么自己测帧率 | 现行 |
| [APPLICATIONS.md](APPLICATIONS.md) | 第三方现场报告：哪些负载变快、哪些没变、数据怎么分级 | 存档（2026-10-26） |

仓库根的 [README.md](../README.md) 是入口与结果表；[results/README.md](../results/README.md)
讲每份原始采集的条件与统计口径；[bench/README.md](../bench/README.md) 与
[tools/README.md](../tools/README.md) 分别讲探针和脚本。

## 约定

- 日期为本地时间（Asia/Shanghai）。`RUNxxxx` 指一次开机的事务日志；6 位哈希是 sha256 前
  8 字节大写。
- **判据只有一个**：同一状态内 `f16/f32 ÷ f16/f16`，stock ≈ 0.50、解锁 = 1.00。
  绝对值随 SM 频率整体漂 6%，降频狠了 `f16/f32` 能落到 88，和没解锁一样。
- 文档里的 `G:\workspace\…`、`H:\…` 是这台机器的路径；换机器读没问题，按路径取文件要改。

## 四处容易搞混的

- **「解锁后」有两批数字**：285 W 那批与 320 W 那批，跨批不可比。全量表与推导见
  [EVIDENCE.md](EVIDENCE.md)。
- **`e4m3/f32` 是发射率探针，不是 GEMM**。同一张架构上真实的 FP8 GEMM，上游同卡只有
  1.003×（见 [LANDSCAPE.md](LANDSCAPE.md) §6.4）。
- **`SS0` 的 stock 值每次都不同**，别拿等号验「断电后回到 stock」；看 `SS1==0x1` 加
  `readout1` 的 `full=0`。
- **`mma_bench` 与 `gemm_check` 的源码不在本仓库**，`verify-unlock.ps1` 的 2/4、3/4 两节
  靠它们，见 [bench/README.md](../bench/README.md)。
