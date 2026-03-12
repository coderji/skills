# Android ANR 分析参考

与 [SKILL.md](SKILL.md) 配合使用，需要时查阅。

## 术语

| 场景 | 用法 |
|------|------|
| 线程 | 主线程 / 后台线程 |
| 问题 | Crash / ANR / Exception / Error |
| 堆栈 | 调用堆栈（Stack Trace） |
| 阻塞 | 阻塞（Block）/ 卡顿（Jank） |

## ANR 类型与超时

| 类型 | 关键词/Subject | 超时 |
|------|----------------|------|
| Input dispatch | 主线程未处理输入、无焦点窗口 | 5s |
| Broadcast | Broadcast of Intent、onReceive 未完成 | 10–20s(前台)/60–120s(后台) |
| Execute service | Executing service、onCreate/onStartCommand 过慢 | 20s/200s |
| Content provider | ContentProvider 查询超时 | 由配置 |
| No focused window | Application does not have a focused window | 5s |

## Trace 结构

- **多进程**：`----- pid xxx -----` 或 `----- dumping pid xxx -----` 分隔；用 **Cmd line:** 匹配包名（目标常为首部第一块）。
- **主线程**：名 `main`，tid 常为 1；堆栈顶部即卡点。
- **锁**：`waiting to lock ... (held by thread N)` 表等待锁，需查线程 N。

## 主线程状态与方向

| 主线程状态 | 堆栈特征 | 方向 |
|------------|----------|------|
| Native 空闲 | `nativePollOnce`、Looper | 结合 Reason，如无焦点窗口 |
| Blocked | `waiting to lock ... held by` | 锁竞争，查持锁线程 |
| Runnable | `handleBindApplication`、ContentProvider | 冷启动/CP 慢 |
| Binder | `BinderProxy.transact` | 慢 Binder，查对端 |
| 图形 | `syncAndDrawFrame`、draw | 查 RenderThread/GPU |

## 根因分类简表

| 堆栈特征 | 根因 | 建议方向 |
|----------|------|----------|
| nativePollOnce、Looper 空闲 | 可能误判/无焦点 | 看 ANR 类型与窗口/焦点 |
| waiting to lock、held by | 锁竞争 | 减锁、避免主线程争用 |
| Binder.execTransact | 慢 Binder | 移子线程或优化服务端 |
| FileInputStream、SQLite、网络 | 主线程 IO | 移子线程/协程 |
| handleBindApplication | 冷启动慢 | 优化启动、延迟初始化 |
| onReceive | 广播慢 | goAsync + 子线程 + finish |
| ContentProvider.query | CP 慢 | 优化查询、减 Binder 占用 |

## 无焦点类 ANR

Reason 含 `Application does not have a focused window` 或 `Waiting because no window has focus` 时：

1. 主线程常为 `nativePollOnce`（空闲），并非主线程卡死。
2. 根因多为：应用在超时内未提供可聚焦窗口（relayout/attach 慢、多窗口焦点未赋予等）。
3. 建议：保证前台 Activity 尽快完成 relayout/attach、检查多窗口/分屏下焦点与 FLAG_NOT_FOCUSABLE。

## PSI 与 CPU

- **PSI**：memory/cpu/io 的 avg10；哪个高偏向哪类（memory→内存/LMK，cpu→调度，io→磁盘）。
- **CPU**：TOTAL 50–79% 中等、80%+ 高；iowait>10% 关注 IO；前几有 kswapd0 表示内存压力。
