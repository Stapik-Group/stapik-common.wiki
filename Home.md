# stapik-common

**The shared foundation of every Stapik desktop app.** One C++20 / gtkmm-4 static library, consumed through CMake, that holds everything an app needs *besides* its own business logic.

---

## What you get

| Area | What it gives you | Page |
|------|-------------------|------|
| Application shell | `StapikApplication`, command line, single instance, window state, update check | [Application Lifecycle](Application-Lifecycle) |
| Core utilities | `Result`, clock, background tasks on a shared thread pool, cancellation, debounce, undo/redo, Base64, gzip, IDs | [Core Utilities](Core-Utilities) |
| Logging | sinks, in-memory log, log file rotation, log viewer | [Logging](Logging) |
| Storage | atomic writes, app paths, directory lock, secret store | [Storage and Files](Storage-and-Files) |
| Settings | `SettingsStore`, `ObservableSetting` | [Settings](Settings) |
| Documents | versioned JSON document, schema migration, backups | [Documents and Backups](Documents-and-Backups) |
| Archive | whole-application ZIP backup / restore | [Application Archive](Application-Archive) |
| Domain | `Money`, `Currency`, `YearMonth`, ranges, categories | [Domain Model](Domain-Model) |
| Localization | JSON translations, plurals, dates, relative time | [Localization](Localization) |
| Text & export | folding, Polish-aware sorting, CSV | [Text Search and Sorting](Text-Search-and-Sorting), [CSV Export](CSV-Export) |
| Network | HTTP client over libcurl | [HTTP Client](HTTP-Client) |
| Cloud | `ICloudStorage`, partitions, assets, E2E encryption, compression | [Cloud Storage](Cloud-Storage), [Encryption and Compression](Encryption-and-Compression) |
| Sync | conflict-aware sync, async scheduler, `CloudSession` | [Cloud Sync](Cloud-Sync) |
| UI | menus, dialogs, widgets, list view, settings window, themes | [UI Overview](UI-Overview), [Input Widgets and Lists](Input-Widgets-and-Lists), [Settings Window and Themes](Settings-Window-and-Themes) |
| Files & output | file dialogs, drag & drop, printing, PDF | [File Dialogs and Printing](File-Dialogs-and-Printing) |
| Help | Markdown subset + tutorial window | [Tutorial and Markdown](Tutorial-and-Markdown) |
| Packaging | DEB, Flatpak, AppImage, Windows bundle / installer | [Packaging Linux](Packaging-Linux), [Packaging Windows](Packaging-Windows) |
| Process | CI, releases, sanitizers, coverage, contributing | [CI and Releases](CI-and-Releases), [Quality and Testing](Quality-and-Testing), [Contributing](Contributing) |

## Where to start

1. New to the library - [Getting Started](Getting-Started)
2. Want the big picture - [Architecture Overview](Architecture-Overview)
3. Building an app - [Application Lifecycle](Application-Lifecycle), then the module you need
