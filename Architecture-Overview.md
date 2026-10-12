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
| `app` | application class, context, command line, single instance, bundled runtime | TODO |
| `core`, `time`, `task`, `command` | `Result`, clock, background tasks, debounce, undo stack | TODO |
| `log` | logger, sinks, memory log, rotation | TODO |
| `storage` | atomic file, paths, directory lock, secrets, cloud config | TODO |
| `settings` | JSON settings store + observable values | TODO |
| `document` | versioned JSON document file, migrations, backups | TODO |
| `archive` | ZIP + application archive | TODO |
| `domain` | money, currency, year/month, ranges, categories, IDs | TODO |
| `locale` | translations, plurals, dates, relative time | TODO |
| `text`, `csv` | folding, collation, Base64, CSV | TODO |
| `http` | `IHttpClient`, libcurl, retry, proxy | TODO |
| `cloud`, `crypto`, `compression` | storage abstraction, assets, E2E, gzip | TODO |
| `sync` | sync coordinator, scheduler, session | TODO |
| `theme`, `ui` | themes, font scale, widgets, dialogs, menus, print | TODO and following |
| `update`, `tutorial`, `markdown` | update checker, help window, Markdown subset | TODO |

## Design conventions

- **Abstract at the boundary, fake in tests.** Time (`IClock`), HTTP (`IHttpClient`), cloud (`ICloudStorage`, `IAssetStorage`), secrets (`ISecretStore`) and log output (`ILogSink`) are interfaces. `tests/support/` holds fakes: `FakeClock`, `FakeHttpClient`, `FakeCloudStorage`, `FakeAssetStorage`, `FakeSecretStore`.
- **Errors by return type.** `Result<T, E>` when the caller can act on the reason; `std::optional` when "nothing" is the whole answer; `bool` for plain outcomes; exceptions only where a layer defines them (`CloudStorageException`, `UpdateCheckException`). See TODO.
- **Never half-write a file.** Every persistent write goes through `writeFileAtomically()`.
- **Documents are templates.** `DocumentFile<T>`, `SyncCoordinator<T>`, `AsyncSyncScheduler<T>`, `CloudSession<T>` work with any app document type that satisfies a small concept (see TODO).
- **Text is UTF-8.** Convert paths with `storage::pathText()` / `pathFromText()`, never `path::string()` (breaks on Windows).
- **Language-aware UI.** Widgets take *translation keys* and re-render on `signalLocaleChanged`.

## Namespaces

Most code is in `stapik::<module>`. Several older, widely used types are in the **global namespace**:

`AppPaths`, `LocaleManager`, `ThemeManager`, `FontSizeManager`, `Theme`, `CloudStorageConfig`, `ApiUrlStatus`, `CloudDocument`, `CloudWriteResult`, `CloudPartitionInfo`, `ICloudStorage`, `CloudStorageClient`, `CloudStorageException`, `CloudDecryptionException`, `CloudStorageConfigStorage`, and the dialogs / widgets / `StandardMenu` in `ui/` (the list view, print, window, settings and menu-radio helpers are in `stapik::ui`).

Check the header before assuming a namespace.

## Threading

- GTK and all signals live on the main thread.
- `BackgroundTaskRunner` runs work on one worker thread and delivers the result back on the main loop. `postToMainThread()` is the hand-off primitive.
- `AsyncSyncScheduler` does network work off-thread; its signals fire on the main thread.
- The logger serializes sink calls under its own lock.
- Run ThreadSanitizer for anything touching these classes (TODO).
