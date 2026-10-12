# Core Utilities

Small building blocks used everywhere. Headers: `stapik/core`, `time`, `task`, `command`, `text/Base64.hpp`, `compression`, `domain/IdGenerator.hpp`.

## Results and errors

`stapik::Result<ValueType, ErrorType>` (`stapik/core/Result.hpp`) is a small subset of `std::expected` (not available in C++20). `Result<void, E>` is for operations that only succeed or fail; create a failure with `Failure(error)`.

```cpp
stapik::storage::FileResult saved = documentFile.save(document);
if (!saved)
    showError(saved.error().message());
```

`value()` on a failure and `error()` on a success throw `BadResultAccess`; check with `hasValue()` or `if`. `valueOr(fallback)` returns the value or the fallback.

### Which return type to use

| Use | When |
|-----|------|
| `Result` | the caller can act on the reason (show it, tell a full disk from missing permission) |
| `std::optional` | "nothing" is the whole answer (parsing, lookup) |
| `bool` | questions, or outcomes without a cause (e.g. `ObservableSetting::set()` → "did it change?") |
| exceptions | where a layer defines them: `CloudStorageException`, `UpdateCheckException` |

### File errors

`storage::FileResult` = `Result<void, storage::FileError>`. `FileError` has `path`, `step` (`"create directory"`, `"rename"`, …) and `std::error_code`, so portable conditions work:

```cpp
if (saved.error().code == std::errc::no_space_on_device) { ... }
```

Returned by `writeFileAtomically()`, `SettingsStore::save()` / `reset()`, `resetAppSettings()`, `DocumentFile::save()` / `exportTo()`, `WindowState::save()`, `CloudStorageConfigStorage::save()`, `CsvWriter::saveTo()`, `exportToPdf()`. The failure is **logged where it happens**.

## Clock

Code that needs "now" takes a `stapik::time::IClock` (`stapik/time/Clock.hpp`) instead of reading the system clock. It is always the **last** parameter and defaults to `stapik::time::systemClock()`.

```cpp
class FixedClock final : public stapik::time::IClock
{
public:
    [[nodiscard]] stapik::time::TimePoint now() const override { return m_now; }
    stapik::time::TimePoint m_now;
};
```

Tests use `FakeClock` (`tests/support/FakeClock.hpp`), which stays put until `set()` / `advance()`.

## Background tasks

`task::BackgroundTaskRunner` — one worker thread, FIFO queue.

```cpp
runner.run([] { heavyWork(); }, [] { /* on the main loop */ });

runner.submit(
    [] { return computeSomething(); },                  // worker thread
    [this](std::optional<Result> r) { show(*r); });     // main thread
```

`submit` passes the result as `std::optional`: it is **empty when the work threw** (the exception is logged as a warning and swallowed). The completion callback is posted to the main loop and is **dropped if the runner was destroyed in the meantime**, so it never touches a dead owner. Tasks run one after another. For a one-off hand-off from any thread use `task::postToMainThread(callback)`.

## Debounce

`task::DebouncedAction(delay, action)` runs `action` once, `delay` after the **last** `trigger()` (GLib main loop). `cancel()`, `flush()` (run now if pending), `pending()`, `setDelay()`. `SearchEntry` (300 ms) and the sync scheduler (1500 ms) are built on it.

## Undo / redo

`command::ICommand` — `execute()`, `undo()`, optional `description()` and `mergeWith(next)` (return `true` to absorb the next command, e.g. consecutive typing).

`command::UndoStack(maxDepth = 100)`: `execute(cmd)`, `undo()`, `redo()`, `clear()`, `breakMergeChain()`, `setMaxDepth()`, `canUndo()/canRedo()`, `undoDescription()/redoDescription()`, `signalChanged()`. `CompositeCommand` groups several commands into one undo step.

Hook it to the menu with `StandardMenuOptions::undoStack = &stack` — `UndoActions` creates the `undo` / `redo` actions and keeps their enabled state and labels (`menu.edit.undo.described`, `{description}`) in sync.

## Encoding and compression helpers

- `text::base64Encode(bytes)` → `std::string`; `text::base64Decode(text)` → `std::optional<std::string>` (empty on invalid input) — `text/Base64.hpp`.
- `compression::gzipCompress(content)` and `gzipDecompress(compressed, maxDecompressedSize)` → `GzipResult` = `Result<std::string, GzipError>` (`CompressionFailed`, `Malformed`, `TooLarge`; `describe(error)` gives text) — `compression/Gzip.hpp`. Used by cloud compression.

## Identifiers

`domain::generateId()` — random 64-bit id as 16 lowercase hex digits; `domain::generateUuid()` — UUID v4 (36 chars). Both thread-safe. `formatHexId` and `formatUuidV4` are the deterministic building blocks used by tests.
