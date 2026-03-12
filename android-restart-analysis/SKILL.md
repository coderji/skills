---
name: android-restart-analysis
description: Analyzes Android device reboots and app process restarts using last_kmsg, tombstone, dropbox, logcat, and bugreport. Use when the user provides reboot/crash logs, or asks why the device rebooted, why an app restarted, kernel panic, watchdog, or tombstone analysis.
---

# Android 重启分析

根据 last_kmsg、tombstone、dropbox、logcat 等日志，区分**整机重启**与**应用/进程重启**，定位根因并给出可执行建议。

## 何时使用

- 用户提供或提及：last_kmsg、pstore、tombstone、dropbox、重启日志、崩溃、kernel panic、watchdog
- 用户问：为什么设备重启、为什么应用重启、崩溃原因、看 tombstone、看 last_kmsg

## 先区分重启类型

| 类型 | 含义 | 主要日志 |
|------|------|----------|
| **整机重启** | 系统/内核重启，设备掉电或复位 | last_kmsg、pstore、dropbox SYSTEM_RESTART / SYSTEM_LAST_KMSG、logcat boot |
| **进程重启** | 单进程崩溃或被杀后由系统/拉活重启 | tombstone、dropbox *crash、logcat crash/pid 消失 |

先根据用户提供的文件或描述判断分析哪一类，再走对应流程。

---

## 整机重启分析流程

按顺序执行，结论须有日志依据。

### 1. 确认重启与时间

- **dropbox**：搜索 `SYSTEM_RESTART`、`SYSTEM_LAST_KMSG`，记录时间、是否有 last_kmsg 附件。
- **logcat / mainlog**：搜索 `Boot completed`、`PowerManagerService` 开机相关、或 `Watchdog`、`kernel panic`，确定重启大致时间点。
- 在工作区或用户指定路径找 **last_kmsg**、**pstore** 等内核重启前日志（可能在 bugreport 内或单独提供）。

### 2. 分析 last_kmsg / pstore

- 从**文件末尾往前**看（重启前最后一段内核日志）。
- 重点搜索：
  - `Kernel panic`、`Oops`、`BUG:` → 内核异常/空指针等。
  - `Watchdog`、`watchdog:`、`soft lockup`、`hard lockup` → 看哪个 CPU、哪段堆栈导致看门狗超时。
  - `Out of memory`、`oom_reaper`、`Killed process` → 系统 OOM 或 kernel 内存不足。
  - `reboot`、`Restarting system` → 主动重启或上层触发。
  - `PM: suspend`、`suspend entry` → 与休眠/唤醒相关时再细看。
- 记录：最后一条 panic/oops/watchdog/oom 的**完整行**及**上面几行堆栈**，标明来源文件。

### 3. 系统负载与进程（若有）

- last_kmsg 中若有 `CPU:`、进程列表，看重启前 CPU 占用高的是哪些。
- logcat 中若有 PSI、lowmemorykiller，可作辅助（与 ANR 分析类似）。

### 4. 根因与建议（整机）

- 结合 **last_kmsg 末尾关键信息**（panic / watchdog / oom / reboot）给出根因类别。
- 给出 1～3 条具体建议（如：查某驱动/模块、减负载、查休眠策略、抓取更多 last_kmsg 等）。

---

## 进程重启分析流程

按顺序执行，结论须有堆栈或日志依据。

### 1. 确认进程退出与时间

- **logcat / mainlog**：搜索进程包名或 PID、`FATAL EXCEPTION`、`AndroidRuntime`、`kill`、`Process died`、`tombstone`。
- **dropbox**：搜索 `system_app_crash`、`data_app_crash`、`SYSTEM_TOMBSTONE`，记录时间与对应 tombstone 文件名。
- 在工作区搜索 **tombstone_XX**、**tombstone_00** 等，或 bugreport 中的 tombstone 片段。

### 2. Native 崩溃（tombstone）

- 打开对应 **tombstone** 文件，定位 **signal**（如 SIGSEGV 11、SIGABRT 6）、**fault addr**、**backtrace**。
- **backtrace**：从崩溃点往上看调用栈，找到第一条**用户态/应用 so** 的帧（如 libxxx.so），再结合 so 符号或源码。
- 常见：空指针、野指针、栈溢出、abort（可再查 abort 前 assert/日志）。

### 3. Java 崩溃（logcat）

- 搜索 **FATAL EXCEPTION**、**AndroidRuntime`**，下面会有 **Exception** 类型与 **at ...** 堆栈。
- 记录异常类型、消息、堆栈顶部几行（标明来源文件）。

### 4. 其他退出（OOM、被 kill）

- logcat 中 `am_proc_died`、`kill`、`lowmemorykiller`、`oom` 等，结合前后上下文判断是否 OOM 或系统杀进程。

### 5. 根因与建议（进程）

- 结合 **signal + backtrace**（native）或 **Exception + 堆栈**（Java）判断根因。
- 给出 1～3 条具体建议（如：空指针检查、栈大小、线程/锁、依赖库版本等）。

---

## 输出模板

报告须包含以下结构；引用需**完整行**并标明**来源文件名**。

```markdown
# Android 重启分析报告

## 概要
- 重启类型：整机重启 / 进程重启（包名/PID）
- 发生时间（若有）
- 原因（一句话）
- 修复建议（1～3 条）

## 数据来源
- 整机：last_kmsg / pstore / dropbox 文件路径 + 关键行
- 进程：tombstone / logcat / dropbox 文件路径 + 关键行

## 关键日志/堆栈
[粘贴 last_kmsg 末尾关键段 或 tombstone backtrace/Java 堆栈，标明来源]

## 根因
[类别] + 简要说明（对应哪条日志/堆栈）

## 修复建议
1. …
2. …
```

---

## 注意事项

- **结论必须有日志或堆栈依据**，不猜测。
- **整机重启**以 last_kmsg/pstore 末尾为主；若无 last_kmsg，在报告中说明并建议复现时抓取。
- **进程重启**须区分 Native（tombstone）与 Java（logcat），并对应到具体 backtrace/Exception。
- 信息不足时写明缺什么（如缺 last_kmsg、缺符号表），不编造。

## 更多参考

- 日志路径、信号含义、常见根因分类与命令见 [reference.md](reference.md).
