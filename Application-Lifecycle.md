# Application Lifecycle

Headers: `stapik/app/*.hpp`, `stapik/ui/window/*.hpp`, `stapik/update/*.hpp`.

`StapikApplication` (a `Gtk::Application`) is the entry point of every Stapik app. It wires up the context, command line, theme, single-instance protection, window state and the update checker.

```cpp
const stapik::app::AppInfo info{
    .applicationId = "pl.stapik.Budgeting",
    .internalName  = std::string{stapik::app::build::NAME},
    .displayName   = std::string{stapik::app::build::DISPLAY_NAME},
    .version       = std::string{stapik::app::build::VERSION},
    .author        = "Stapik Group",
    .repositoryUrl = "https://github.com/Stapik-Group/stapik-budgeting",
};

stapik::app::StapikApplicationOptions options;
options.resourcesDir    = AppPaths::resourcesDir();
options.checkForUpdates = true;

auto app = stapik::app::StapikApplication::create(info, options);
return app->run(argc, argv);
```

## AppInfo

| Field | Used for |
|-------|----------|
| `applicationId` | GApplication id, `.desktop` / AppStream id, Windows installer `AppId`, single-instance pipe name |
| `internalName` | directory names (`$XDG_*_HOME/<internalName>`), HTTP `User-Agent` |
| `displayName` | window titles, About dialog |
| `version` | About dialog, `--version`, update comparison, `User-Agent` |
| `author`, `repositoryUrl` | About dialog; `repositoryUrl` must be `https://github.com/<owner>/<repo>` for update checks |

## StapikApplicationOptions

| Option | Default | Effect |
|--------|---------|--------|
| `singleInstance` | `true` | one instance per user (see below) |
| `rememberWindowState` | `true` | remember size / position / panes |
| `checkForUpdates` | `false` | check GitHub Releases in the background |
| `resourcesDir` | empty | the app's own resources (locales, themes, tutorial); common ones are found automatically |

Useful members: `appInfo()`, `commandLine()`, `styleProvider()`, `themes()`, `requestQuit()`, `rememberPanedPosition(paned, name)`; override `windowStateKey(window)` to remember extra windows.

## AppContext

`AppContext::initialize(appInfo)` is called by the application class early. It:

- stores the `AppInfo` and exposes the shared `SettingsStore` (`AppContext::instance().settings()`),
- prepares logging: file sink, in-memory log, GLib bridge — see [Logging](Logging),
- on Windows calls `prepareWindowsRuntime()` (bundled GLib/GTK paths, pixbuf loaders cache, Cairo renderer) — see [Packaging Windows](Packaging-Windows).

Do **not** touch settings, `AppPaths` or `LocaleManager` before `run()`: command-line options like `--data-dir` would no longer take effect.

## Command line

All flags are handled in `on_handle_local_options`, before settings are loaded.

| Flag | Effect |
|------|--------|
| `--version` | print `<name> <version>` and exit |
| `--log-level=LEVEL` | `debug`, `info`, `warning`, `error`; overrides `STAPIK_LOG_LEVEL` |
| `--data-dir=DIR` | keep data, settings and cache in `DIR/{data,config,cache}` |
| `--portable` | like `--data-dir` with `portable/` next to the executable; cannot be combined with `--data-dir` |
| `--reset-settings` | move `settings.json` (and legacy `locale.txt`, `theme.txt`) aside as `*.bak` |
| `--safe-mode` | window state neither restored nor saved; apps can read `commandLine().safeMode` |

Remaining arguments are files: `commandLine().files` (absolute paths). To receive them set `Gio::Application::Flags::HANDLES_OPEN` and override `on_open`.

## Single instance

| Platform | Mechanism |
|----------|-----------|
| Linux | GApplication primary instance + advisory `DirectoryLock` on the user data directory |
| Windows | `SingleInstanceGuard`: named mutex + named pipe `\\.\pipe\<applicationId>.<session>`; the second instance sends its files (`InstanceMessage`, header `stapik-instance/1`) and exits |

The first instance emits `open` (when `HANDLES_OPEN` is set and there are files) or `activate`, and raises its window. If the first instance does not answer, the second one shows a message box.

`DirectoryLock::tryAcquire()` returns `nullptr` only when another process holds the lock; if locking is impossible for another reason the app still starts.

## Window state

Written when the window is asked to close, restored when it is added to the application, through the app's `SettingsStore`.

| Key | Meaning |
|-----|---------|
| `window.width`, `window.height` | size while neither maximized nor fullscreen |
| `window.maximized` | restored maximized at the last normal size |
| `window.x`, `window.y` | position while neither maximized nor fullscreen |
| `window.panes.<name>` | `Gtk::Paned` divider in pixels |

Out-of-range values are ignored (`WindowState`: size 100–32768, coordinates within ±100000). A saved position outside the screen is skipped. Position support: X11 (needs libx11 at build time) and Windows; **not Wayland** (only size).

Opt in to a divider once the widget exists: `application->rememberPanedPosition(m_paned, "sidebar");` (names must be unique within the app). `stapik::ui::rememberPanedPosition()` does the same against any `SettingsStore`.

## Update checker

Nothing is downloaded or installed; the dialog offers to open the release page.

- The repository comes from `AppInfo::repositoryUrl`.
- `AppInfo::version` is compared (SemVer 2.0, optional leading `v`) with the tag of `releases/latest` from `api.github.com`. Drafts and prereleases are not offered. Non-SemVer on either side → check skipped with a warning.
- Runs in the background through the shared [HTTP client](HTTP-Client) (response limit 2 MiB).
- At most once per 24 h (`UpdateChecker::CHECK_INTERVAL`); each version is announced once. A failed lookup is not counted.

| Setting key | Meaning |
|-------------|---------|
| `update.checkEnabled` | `false` disables the check (default `true`; expose it in the app's settings) |
| `update.lastCheck` | time of the last successful lookup |
| `update.announcedVersion` | version the user was already told about |

Without `StapikApplication`: `UpdateChecker::forApp(appInfo, settings)`, connect `signalUpdateAvailable()`, call `check()`; `showUpdateAvailableDialog()` is the stock dialog.

## Name and version

`stapik_add_application()` generates `stapik/app/version.hpp` into the build directory and adds it to the include path (it replaces the old `STAPIK_APP_NAME` / `STAPIK_APP_DISPLAY_NAME` / `STAPIK_APP_VERSION` definitions).

| Constant | From |
|----------|------|
| `stapik::app::build::NAME` | `NAME` |
| `stapik::app::build::DISPLAY_NAME` | `DISPLAY_NAME`, or `NAME` |
| `stapik::app::build::VERSION` | `VERSION`, or the project `VERSION` |

All are `std::string_view` constants. `app::userAgentOf(info)` builds `<internalName>/<version>`.

## Resources lookup

`AppPaths::resourcesDir()` is `resources/` next to the executable, otherwise `../resources`. Common resources (locales, themes, currencies) are searched in this order by `AppPaths::commonResourcesDir()`: `<exe dir>/resources/stapik-common`, `<exe dir>/../share/stapik-common`, then the source tree path compiled in as `STAPIK_COMMON_SOURCE_RESOURCES_DIR` (development builds). See [Storage and Files](Storage-and-Files).
