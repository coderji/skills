# Android 重启分析参考

与 [SKILL.md](SKILL.md) 配合使用，需要时查阅。

## 日志路径与来源

| 类型 | 路径/来源 | 说明 |
|------|------------|------|
| 内核重启前日志 | last_kmsg、/sys/fs/pstore/、bugreport 中 pstore 或 last_kmsg | 重启前一段内核 log，末尾即原因 |
| Tombstone | /data/tombstones/tombstone_XX、bugreport 中 tombstone、dropbox 附件 | Native 崩溃现场 |
| Dropbox | /data/system/dropbox/、bugreport 中 dropbox | SYSTEM_RESTART、*_crash、SYSTEM_TOMBSTONE |
| Logcat | mainlog、system.log、bugreport 中 logcat | 开机、crash、Process died、Watchdog |

## 整机重启：last_kmsg 关键关键字

| 关键字 | 含义 | 方向 |
|--------|------|------|
| Kernel panic、Oops、BUG: | 内核异常 | 看堆栈第一行及上面几行，定位模块/驱动 |
| Watchdog、soft/hard lockup | 看门狗超时 | 看 CPU#、堆栈，常为某核卡死 |
| Out of memory、oom_reaper、Killed process | 内核/系统 OOM | 看被杀进程、内存相关 log |
| Restarting system、reboot | 主动或上层触发重启 | 结合上层 log 看是否用户/脚本/策略 |
| PM: suspend、suspend entry/exit | 休眠/唤醒 | 若重启发生在唤醒阶段则重点看 |

## 进程重启：Tombstone 信号简表

| Signal | 值 | 常见含义 |
|--------|----|----------|
| SIGSEGV | 11 | 段错误：空指针、野指针、非法地址访问 |
| SIGABRT | 6 | abort：assert 失败、主动 abort、堆损坏等 |
| SIGBUS | 7 | 总线错误：对齐、mmap 等 |
| SIGFPE | 8 | 算术异常：除零等 |
| SIGILL | 4 | 非法指令 |

backtrace 中第一帧为崩溃点；往上找到应用 so（如 libxxx.so）或 libc、libart，再结合 fault addr 判断读写哪类地址。

## 进程重启：Java 崩溃

- logcat 中 `FATAL EXCEPTION in main` 等，下方为 `Caused by:`、`at 包名.类.方法(文件:行)`。
- 常见：NullPointerException、IllegalStateException、OOM、未捕获异常。堆栈顶部即应用层崩溃点。

## 常用 adb/命令（供用户复现时使用）

- 整机重启后抓 last_kmsg：`adb shell cat /proc/last_kmsg` 或从 pstore 拉取（需 root/权限）。
- 拉 tombstone：`adb pull /data/tombstones/ ./tombstones`（需 root）。
- 拉 dropbox：`adb pull /data/system/dropbox/ ./dropbox`（需 root）。
- 抓 logcat：`adb logcat -b all -v threadtime`，重启前后各抓一段。

## 根因分类简表（进程）

| 堆栈/信号特征 | 根因偏向 | 建议方向 |
|---------------|----------|----------|
| SIGSEGV + fault addr 0x0 或小地址 | 空指针/野指针 | 空指针检查、生命周期 |
| SIGSEGV + 栈上地址、栈溢出 | 栈溢出 | 增大栈、减局部变量/递归 |
| SIGABRT + assert/CHECK | 断言失败 | 修逻辑或条件 |
| FATAL EXCEPTION NullPointerException | Java 空指针 | 空检查、判空 |
| OOM、OutOfMemoryError | 内存不足 | 减持有、泄漏排查、图片/缓存 |
