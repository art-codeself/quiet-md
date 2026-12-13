# 崩溃报告

这份文档规定 Quiet 的崩溃报告记什么、怎么发、哪些永远不记。新增任何字段之前先读它。

文中「**批注**」写的是这样定的理由和要注意的坑，给以后改这套体系的人看。

- 现有实现：`src/crash.rs`，服务端 `services/stats`，看板 stats.quiet.md 的「崩溃」页（代码不在本仓库）。
- 匿名使用统计（应用打开次数、CLI 命令计数）已于 2026-12 移除；本文只剩崩溃报告。

---

## 记什么、怎么发

一个独立开关 设置 › 网络与隐私 › **发送崩溃报告**（默认开，`crash_reports`；CLI `quiet settings --set crash_reports=off`）。为的是不再靠用户手动贴 `.ips` 来猜画板为什么崩。

**记什么**（`src/crash.rs`）：
- panic：出错的源码位置（`src/…:行:列`）、消息（去掉引号里的文字、非 ASCII、路径、`@`、长数字，最多 300 字）、线程名、栈（模块名 + 偏移，没有地址）。
- 原生崩溃：Linux/Android 用信号处理（SEGV、BUS、ILL、FPE、ABRT），Windows 用未处理异常过滤器，写同样的记录；macOS 下次启动时读系统的 `~/Library/Logs/DiagnosticReports/quiet_md-*.ips`，只抄出错线程的栈和异常类型，不抄路径。
- 「之前的操作」：最近 40 个操作名（如 `open.board`、`board.tool rectangle`），只有固定的名字，没有标题、文件名或内容。
- 版本、提交、系统、系统大版本、架构、日期、随机安装 ID（`crashes/.id`）。

**怎么发**：崩溃时只写本地文件（`<日志目录>/crashes/`），下次启动 20 秒后在后台 POST 到 `telemetry.quiet.md/v1/crash`，不弹窗。发完改名 `.sent.json`，最多留 30 份。开关关掉、`DO_NOT_TRACK`、`QUIET_NO_TELEMETRY`、`QUIET_NO_CRASH_REPORTS`、CI、预览和测试实例：只记本地，不发。

**服务端**（`services/stats`）：`crash_reports` 表按 `(install, rid)` 去重；签名 `sig` = panic 的位置和消息（数字换成 `#`），原生崩溃取异常类型加栈顶五个 Quiet 自己的偏移。看板 stats.quiet.md 的「崩溃」页按签名分组，显示次数、设备、版本、首次和最近，点开看栈。

**符号化**：发版时把调试符号（macOS dSYM、Windows PDB、Linux `.dwp`）用 `scripts/upload-symbols.sh` 传到私有 R2 桶 `quiet-md-symbols/<版本>/<系统>-<架构>/`（绝不进公开下载）。`node services/stats/symbolicate.mjs` 把还没符号化的签名解成函数名和行号，写回 `crash_symbols`，看板就显示可读的栈。

> **批注**：崩溃报告会带一段文字（panic 消息）。所以要过滤：消息只留 Rust 标准库和我们自己写的固定文字，用户的内容在源头就去掉了；服务端还会再校验一遍长度和字符。设置页的说明写的是「只包含出错位置和版本，不含文档内容」，新加字段如果超出这句话，就要退回重做。
