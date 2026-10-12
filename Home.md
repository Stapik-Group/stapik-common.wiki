# stapik-common

**The shared foundation of every Stapik desktop app.** One C++20 / gtkmm-4 static library, consumed through CMake, that holds everything an app needs *besides* its own business logic.

---

## What you get

| Area | What it gives you | Page |
|------|-------------------|------|
| Application shell | `StapikApplication`, command line, single instance, window state, update check | TODO |
| Core utilities | `Result`, clock, background tasks, debounce, undo/redo, Base64, gzip, IDs | TODO |
| Logging | sinks, in-memory log, log file rotation, log viewer | TODO |
| Storage | atomic writes, app paths, directory lock, secret store | TODO |
| Settings | `SettingsStore`, `ObservableSetting` | TODO |
| Documents | versioned JSON document, schema migration, backups | TODO |
| Archive | whole-application ZIP backup / restore | TODO |
| Domain | `Money`, `Currency`, `YearMonth`, ranges, categories | TODO |
| Localization | JSON translations, plurals, dates, relative time | TODO |
| Text & export | folding, Polish-aware sorting, CSV | TODO |
| Network | HTTP client over libcurl | TODO |
| Cloud | `ICloudStorage`, partitions, assets, E2E encryption, compression | TODO |
| Sync | conflict-aware sync, async scheduler, `CloudSession` | TODO |
| UI | menus, dialogs, widgets, list view, settings window, themes | TODO |
| Files & output | file dialogs, drag & drop, printing, PDF | TODO |
| Help | Markdown subset + tutorial window | TODO |
| Packaging | DEB, Flatpak, AppImage, Windows bundle / installer | TODO |
| Process | CI, releases, sanitizers, coverage, contributing | TODO |

## Where to start

1. New to the library: [Getting Started](https://github.com/Stapik-Group/stapik-common/wiki/Getting-Started)
2. Want the big picture: [Architecture Overview](https://github.com/Stapik-Group/stapik-common/wiki/Architecture-Overview)
3. Building an app: [Application Lifecycle](https://github.com/Stapik-Group/stapik-common/wiki/Application-Lifecycle)
