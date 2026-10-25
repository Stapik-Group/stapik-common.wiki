# Settings

Headers: `stapik/settings/*.hpp`. UI for settings: [Settings Window and Themes](Settings-Window-and-Themes).

## SettingsStore

A JSON key/value file with a schema version.

```cpp
stapik::settings::SettingsStore store(path /*, schemaVersion = 1 */);
store.load();                                  // LoadStatus: Loaded | Missing | Corrupted
store.set("window.width", 900);
int w = store.get("window.width", 800);        // default when missing or of the wrong type
auto saved = store.save();                     // FileResult, atomic
```

- File format: `{ "version": <schema>, "settings": { "<key>": <value>, … } }`.
- `get<T>(key, default)` returns the default if the key is missing **or** has the wrong type (the mismatch is logged).
- `contains`, `remove`, `serialize()`, `replaceFromText(text)` (used by [archive restore](Application-Archive)), `reset()`.
- A corrupted or structurally invalid file is moved aside to `<file>.corrupt-<yyyymmdd-hhmmss>` (`-2`, `-3`, … when that name is taken) by `storage::quarantineFile()`, so an earlier quarantined file is never overwritten, and the status is `Corrupted`; the app starts with defaults. The time comes from the `IClock` passed as the last constructor argument (`SettingsStore(path, schemaVersion = 1, clock = systemClock())`). If the file cannot be moved, a warning is logged and the status is still `Corrupted`.
- A file with a **newer** schema version is read; a warning is logged and the newer version number is kept so a downgrade does not rewrite it as older.

### App-wide store

`stapik::settings::appSettingsStore(appName)` returns the shared store for `<config dir>/settings.json` (`AppContext::instance().settings()` wraps it). `resetAppSettings(appName)` resets it and moves legacy `locale.txt` / `theme.txt` aside; `importLegacyTextSetting()` imports such a one-line file once.

Keys used by the library: `locale`, `theme`, `fontScale`, `window.*`, `update.*`, plus the last-directory keys chosen by the app (see [File Dialogs and Printing](File-Dialogs-and-Printing)). `reset()` moves the file aside as `settings.json.bak`.

## ObservableSetting

A typed value bound to one key, with change notification.

```cpp
stapik::settings::ObservableSetting<bool> autoSync(store, "sync.auto", true);

autoSync.signalChanged().connect([](const bool& v) { /* react */ });
autoSync.set(false);     // true if it changed: stores, saves, emits
autoSync.get();
autoSync.reset();        // back to default
autoSync.reload();       // re-read from the store, emit if different
```

- `T` must be `std::equality_comparable` and JSON-serializable.
- `set()` writes the store and calls `save()`; a failed save is logged (`Cannot persist setting '<key>'`) but the in-memory value changes anyway.
- The store may be replaced behind its back (archive restore, `--reset-settings`): call `reload()` on each setting afterwards.
- Non-copyable; keep it as a member of the object that owns the state.

`LocaleManager::languageSetting()`, `ThemeManager::themeSetting()` and `FontSizeManager::scaleSetting()` are `ObservableSetting`s.

## Command-line and settings

`--reset-settings` moves `settings.json` aside as `settings.json.bak` before the app starts; `--safe-mode` skips window state only. See [Application Lifecycle](Application-Lifecycle#command-line).
