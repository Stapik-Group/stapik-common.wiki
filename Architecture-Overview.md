# Architecture Overview

`stapik-common` is a single static library. Sources live in `src/stapik/<module>/`; each module is a folder with a small, focused public surface.

## Module map

```
              ┌────────────────────────── app ──────────────────────────┐
              │ StapikApplication · AppContext · CommandLine · Instance │
              └──────────────┬───────────────────────────┬──────────────┘
                             │                           │
                 ┌───────────▼──────────┐     ┌──────────▼──────────┐
                 │   ui (GTK widgets,   │     │ update · tutorial   │
                 │ dialogs, menus …)    │     │ markdown            │
                 └──────┬───────────────┘     └─────────────────────┘
                        │
   ┌────────────┬───────▼──────┬──────────────┬───────────────┐
   │   theme    │    locale    │   settings   │     sync      │
   └────────────┴──────┬───────┴──────┬───────┴───────┬───────┘
                       │              │               │
                       │        ┌─────▼─────┐   ┌─────▼──────┐
                       │        │ document  │   │   cloud    │── crypto · compression
                       │        │ archive   │   └─────┬──────┘
                       │        └─────┬─────┘         │
                       │              │            ┌──▼───┐
   ┌────────┬──────────▼──┬───────────▼──┬─────────┤ http │
   │ domain │ text · csv  │ storage      │ log     └──────┘
   └────────┴─────────────┴──────┬───────┴─────────┐
                                 │ core (Result) · time · task · command
```

In general lower layers do not depend on higher ones (the diagram is a simplification). `core`, `time`, `text`, `domain`, `markdown`, `csv` (apart from file writing) and most of `sync` have no GTK dependency and are fully unit-tested.

## Modules at a glance

| Module | Purpose | Wiki page |
|--------|---------|-----------|
| `app` | application class, context, command line, single instance, bundled runtime | [Application Lifecycle](Application-Lifecycle) |
| `core`, `time`, `task`, `command` | `Result`, clock, background tasks, debounce, undo stack | [Core Utilities](Core-Utilities) |
| `log` | logger, sinks, memory log, rotation | [Logging](Logging) |
| `storage` | atomic file, paths, directory lock, secrets, cloud config | [Storage and Files](Storage-and-Files) |
| `settings` | JSON settings store + observable values | [Settings](Settings) |
| `document` | versioned JSON document file, migrations, backups | [Documents and Backups](Documents-and-Backups) |
| `archive` | ZIP + application archive | [Application Archive](Application-Archive) |
| `domain` | money, currency, year/month, ranges, categories, IDs | [Domain Model](Domain-Model) |
| `locale` | translations, plurals, dates, relative time | [Localization](Localization) |
| `text`, `csv` | folding, collation, Base64, CSV | [Text Search and Sorting](Text-Search-and-Sorting), [CSV Export](CSV-Export) |
| `http` | `IHttpClient`, libcurl, retry, proxy | [HTTP Client](HTTP-Client) |
| `cloud`, `crypto`, `compression` | storage abstraction, assets, E2E, gzip | [Cloud Storage](Cloud-Storage), [Encryption and Compression](Encryption-and-Compression) |
| `sync` | sync coordinator, scheduler, session | [Cloud Sync](Cloud-Sync) |
| `theme`, `ui` | themes, font scale, widgets, dialogs, menus, print | [UI Overview](UI-Overview) and following |
| `update`, `tutorial`, `markdown` | update checker, help window, Markdown subset | [Application Lifecycle](Application-Lifecycle), [Tutorial and Markdown](Tutorial-and-Markdown) |

## Design conventions

- **Abstract at the boundary, fake in tests.** Time (`IClock`), HTTP (`IHttpClient`), cloud (`ICloudStorage`, `IAssetStorage`), secrets (`ISecretStore`) and log output (`ILogSink`) are interfaces. `tests/support/` holds fakes: `FakeClock`, `FakeHttpClient`, `FakeCloudStorage`, `FakeAssetStorage`, `FakeSecretStore`.
- **Errors by return type.** `Result<T, E>` when the caller can act on the reason; `std::optional` when "nothing" is the whole answer; `bool` for plain outcomes; exceptions only where a layer defines them (`CloudStorageException`, `UpdateCheckException`). See [Core Utilities](Core-Utilities#results-and-errors).
- **Never half-write a file.** Every persistent write goes through `writeFileAtomically()`.
- **Documents are templates.** `DocumentFile<T>`, `SyncCoordinator<T>`, `AsyncSyncScheduler<T>`, `CloudSession<T>` work with any app document type that satisfies a small concept (see [Documents and Backups](Documents-and-Backups) and [Cloud Sync](Cloud-Sync)).
- **Text is UTF-8.** Convert paths with `storage::pathText()` / `pathFromText()`, never `path::string()` (breaks on Windows).
- **Language-aware UI.** Widgets take *translation keys* and re-render on `signalLocaleChanged`.

## Namespaces

Most code is in `stapik::<module>`. Several older, widely used types are in the **global namespace**:

`AppPaths`, `LocaleManager`, `ThemeManager`, `FontSizeManager`, `Theme`, `CloudStorageConfig`, `ApiUrlStatus`, `CloudDocument`, `CloudWriteResult`, `CloudPartitionInfo`, `ICloudStorage`, `CloudStorageClient`, `CloudStorageException`, `CloudDecryptionException`, `CloudStorageConfigStorage`, and the dialogs / widgets / `StandardMenu` in `ui/` (the list view, print, window, settings and menu-radio helpers are in `stapik::ui`).

Check the header before assuming a namespace.

## Threading

- GTK and all signals live on the main thread.
- `BackgroundTaskRunner` runs its tasks one after another on the shared `ThreadPool` (at most 4 threads for the whole process) and delivers the result back on the main loop. `postToMainThread()` is the hand-off primitive.
- Destroying a runner cancels the task it is running; long operations poll `task::isCancellationRequested()` ([Core Utilities](Core-Utilities#background-tasks)).
- `AsyncSyncScheduler` does network work off-thread; its signals fire on the main thread.
- The logger serializes sink calls under its own lock.
- Run ThreadSanitizer for anything touching these classes ([Quality and Testing](Quality-and-Testing)).
