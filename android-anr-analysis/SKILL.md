---
name: android-anr-analysis
description: Analyzes Android ANR (Application Not Responding) using logcat, bugreport, and trace files. Use when the user provides ANR logs, bugreport, traces, or asks why an app is not responding, ANR cause, or how to analyze ANR.
---

# Android ANR 分析

根据 logcat、bugreport、`/data/anr/` 下 trace 定位 ANR 类型与根因，并给出可执行修复建议。

## 何时使用

- 用户提供或提及：logcat、bugreport、traces、anr 日志、应用无响应、卡死、主线程阻塞
- 用户问：ANR 原因、如何分析 ANR、为什么应用无响应

## 分析流程

按顺序执行，每步结论需有日志/堆栈依据。

### 1. 确定 ANR 与时间

- **Events log**：搜索 `am_anr`，记录包名、PID、Reason、时间。**须搜索所有 log 文件**（含 `events`、`events.001`、`events.002` 等轮转文件）。
- **Main log**：搜索 `ANR in`、`Reason:`，确认同一时刻、同一 PID。**须搜索** `mainlog`、`mainlog.001`、`mainlog.116` 等。
- 记录：包名、PID、ANR 类型（见下表）、时间戳。

| 类型 | Reason/Subject 特征 | 超时 |
|------|---------------------|------|
| Input dispatch | 主线程未及时处理输入、无焦点窗口 | 5s |
| Broadcast | Broadcast of Intent、onReceive 未完成 | 10–20s/60–120s |
| Service | Executing service、onCreate/onStartCommand 过慢 | 20s/200s |
| ContentProvider | ContentProvider 查询超时 | 由配置决定 |

### 2. 定位 Trace

- 在工作区搜索 `anr_*.txt`、`traces.txt` 等。
- **用 `Cmd line: <包名>` 或 `Process: <包名>` 匹配**，不要仅凭 Subject（Subject 可能为通用描述、无包名）。
- 目标进程可能是某 anr 文件**首部第一个 dump 块**（`----- pid` 或 `----- dumping pid` 后紧跟的 `Cmd line`），需检查首块是否为目标包名。

### 3. 分析主线程

- 在对应进程块内找名为 `main` 的线程，看**状态**与**堆栈顶部**。
- 常见对应关系：
  - **Native 空闲**（`nativePollOnce` / `Looper.pollOnce`）→ 主线程在等消息；若 Reason 为「无焦点窗口」则为无焦点类 ANR。
  - **Blocked**（`waiting to lock ... held by`）→ 锁竞争，查持锁线程。
  - **Runnable**（`handleBindApplication`、`ContentProvider` 等）→ 冷启动或 CP 过慢。
  - **Binder**（`BinderProxy.transact`）→ 慢 Binder 调用，查对端。

### 4. 系统负载（可选）

- 在 mainlog 中 `ANR in` 下方找 PSI：`/proc/pressure/memory`、`cpu`、`io`，看 **avg10**。
- 看 **CPU usage** 的 TOTAL 及前几名进程。压力最大项（memory/cpu/io）可作根因偏向参考。

### 5. 根因与建议

- 结合 **Reason + 主线程堆栈 + PSI** 判断根因类别（主线程慢、锁竞争、Binder、IO、无焦点窗口、广播/Service/CP 等）。
- 给出 1～3 条具体修复建议，并注明依据（哪条 log/哪段堆栈）。

## 输出模板

报告须包含以下结构；log 引用需**完整行**并标明**来源文件名**。

```markdown
# ANR 分析报告

## 概要
- 进程/包名、ANR 类型、发生时间
- 原因（一句话）
- 修复建议（1～3 条）

## 数据来源
- events：文件路径 + am_anr 完整行
- mainlog：文件路径 + ANR in / Reason 完整行
- trace：文件路径 + 主进程 Cmd line / 主线程堆栈摘要

## 主线程堆栈
[粘贴 main 线程状态与堆栈，标明来源]

## 系统负载（若有）
- PSI：memory/cpu/io avg10 或原文片段
- CPU：TOTAL 及前几进程

## 根因
[类别] + 简要说明（对应 Reason + 堆栈）

## 修复建议
1. …
2. …
```

## 注意事项

- **结论必须有日志或堆栈依据**，不猜测。
- **Logcat 须覆盖轮转文件**（events.001、mainlog.116 等），否则易漏 ANR。
- **Trace 须用 Cmd line/首块** 确认目标进程，不能只看 Subject。
- 信息不足时写明缺什么，不编造。

## 更多参考

- 详细术语、ANR 类型表、根因分类表与无焦点/Input 专项说明见 [reference.md](reference.md)。
