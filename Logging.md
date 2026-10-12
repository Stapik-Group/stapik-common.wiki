# Logging

Headers: `stapik/log/*.hpp`.

`stapik::log::debug/info/warning/error` format with `std::format` and hand a `LogRecord` (level, text, UTC time) to every registered `ILogSink`. The minimum level comes from `STAPIK_LOG_LEVEL` or `--log-level`; lower records are dropped before reaching any sink.

```cpp
stapik::log::warning("Export failed: {}", error.message());
```

## Sinks

| Sink | Destination |
|------|-------------|
| `ConsoleSink` | stderr, one `2026-10-11 12:00:00 [WARN] text` line per record |
| `FileSink` | a file, rotated while the app runs |
| `RingBufferSink` | newest N records in memory; `snapshot()` for a diagnostics dialog |

`log::sinks()`, `log::addSink()`, `log::setSinks()` manage the list (starts with one `ConsoleSink`). The logger calls sinks under its own lock: a sink needs no locking in `write()` and **must not log itself**. To add a destination implement `ILogSink::write()`.

## In-memory log

`AppContext::initialize()` registers a `RingBufferSink` of `MEMORY_LOG_CAPACITY` = **2000** records (`log::memoryLog()`), independent of `STAPIK_LOG_FILE`. Only records at/above the minimum level reach it, so `debug` lines need `--log-level debug`. `log::filterByLevel()`, `log::formatLogText()` and `log::formatBugReport()` turn a snapshot into text; the report adds app, version and platform.

## Log viewer

`StandardMenu` adds *Help → View log* (disable with `StandardMenuOptions::logItem = false`) which opens `showLogViewerDialog()`: filter by level, copy the report to the clipboard or save it. Without `StandardMenu` call `showLogViewerDialog(window)` from your own action.

## Log file

`AppContext::initialize()` adds a `FileSink` for `stapik.log` in the cache directory (`$XDG_CACHE_HOME/<app>` on Linux, `%LOCALAPPDATA%\<app>\cache` on Windows) and forwards GLib messages (`g_warning`, GTK, other libraries) to the sinks through `GLibLogBridge`. Each start writes a `---- started … UTC ----` line.

| Platform | File is written |
|----------|-----------------|
| Windows | always (GUI programs have no console) |
| Linux | only when stderr is **not** a terminal (launcher, service) |
| both | `STAPIK_LOG_FILE=off` disables it |

Rotation (`DEFAULT_FILE_ROTATION` = 1 MiB × 5 files): when `stapik.log` reaches 1 MiB it becomes `stapik.log.1`, `.1` → `.2` … up to `stapik.log.4`; the oldest is deleted. At most 5 MiB per app. Checked at start and before every write.

Raw writes to stderr by native libraries that bypass GLib are **not** captured in the file.

## Environment

| Variable | Effect |
|----------|--------|
| `STAPIK_LOG_LEVEL` | minimum level (`debug`, `info`, `warning`, `error`) |
| `STAPIK_LOG_FILE=off` | no log file |
