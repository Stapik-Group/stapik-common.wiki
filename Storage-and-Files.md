# Storage and Files

Headers: `stapik/storage/*.hpp`.

## Application paths — `AppPaths`

`AppPaths` is a global-namespace class with static functions.

| Function | Meaning |
|----------|---------|
| `userDataDir(app)` / `ensureUserDataDir(app)` | application data (`ensure…` also creates the directory) |
| `userConfigDir(app)` | settings, cloud connection config |
| `userCacheDir(app)` | log file, disposable data |
| `executableDir()` | directory of the running executable |
| `resourcesDir()` | app resources (`<exe>/resources` or `<exe>/../resources`) |
| `commonResourcesDir()` | locales, themes, currencies shared by all apps |
| `setRootOverride(root)` / `clearRootOverride()` | everything under `<root>/{data,config,cache}` (used by `--data-dir`, `--portable`) |
| `portableRoot()` | `portable/` next to the executable |

| | Linux | Windows |
|-|-------|---------|
| data | `$XDG_DATA_HOME/<app>` | `%APPDATA%\<app>\data` |
| config | `$XDG_CONFIG_HOME/<app>` | `%APPDATA%\<app>\config` |
| cache | `$XDG_CACHE_HOME/<app>` | `%LOCALAPPDATA%\<app>\cache` |

`XDG_*_HOME` is honoured on Windows too. Call `setRootOverride` before anything reads settings: stores created earlier keep their old paths.

When `HOME` (Linux) or `APPDATA` / `LOCALAPPDATA` (Windows) is not set, the directories fall back to `<temp>/<app>` and a warning is logged once: the files may be lost. `AppPaths::resolveResourcesDir(executableDir)` is the pure function behind `resourcesDir()`.

## Atomic writes — `writeFileAtomically`

```cpp
auto r = stapik::storage::writeFileAtomically(path, text);   // FileResult
```

Either the target is replaced completely or it stays as it was. Default permissions are `DEFAULT_FILE_PERMISSIONS` (0644); `OWNER_READ_WRITE` (0600) for secrets. The failure is logged too.

| Step | Linux | Windows |
|------|-------|---------|
| write | temp file in the same directory | temp file |
| flush | `fsync` | `FlushFileBuffers` |
| replace | `rename`, then directory `fsync` | `MoveFileExW(REPLACE_EXISTING \| WRITE_THROUGH)` with short retry when a virus scanner holds the file |

File permissions are not applied on Windows (profile ACLs apply).

## UTF-8 paths — `pathText`

`storage::pathText(path)` / `pathFromText(text)` give UTF-8 text for logs, UI and GLib. Never use `path::string()` for that: on Windows it converts to the ANSI code page and can lose characters or throw.

## Quarantine — `quarantineFile`

`storage::quarantineFile(file, now)` renames a damaged file to `<file>.corrupt-<yyyymmdd-hhmmss>` (`-2`, `-3`, … when that name exists) and returns the new path, or a `FileError` (`step` = `"move aside"`). `SettingsStore` and `DocumentFile` use it, so a damaged file is kept for inspection and never overwritten. The file must not be open when it is called: Windows refuses to move an open file.

## Directory lock — `DirectoryLock`

Advisory lock keeping two processes off the same user data directory; released on destruction or process end. `tryAcquire(dir)` returns `nullptr` **only** if another process holds it; for any other failure (read-only dir, no lock support) it returns an object that holds nothing, so the app still starts. See [Application Lifecycle](Application-Lifecycle#single-instance).

## Secrets — `ISecretStore`

```cpp
auto& secrets = stapik::storage::platformSecretStore();
secrets.store("service", "account", "secret");   // bool
secrets.lookup("service", "account");            // SecretLookup
secrets.remove("service", "account");
```

`lookup()` tells a secret that is not there from a store that could not be read: `SecretLookup` has `status` (`Found`, `Missing`, `Failed`), `secret`, and `isFound()` / `isFailed()`. A locked keyring is `Failed`, never `Missing`.

| Platform | Backend |
|----------|---------|
| Linux | Secret Service through libsecret (portal inside Flatpak) |
| Without libsecret (and not Windows) | an "unavailable" store: `store()` fails, so the cloud config keeps the secrets in `config.json` (owner-only, 0600) |
| Windows | Credential Manager (DPAPI, per user) |

## Cloud connection config — `CloudStorageConfigStorage`

`save(config, appName)` / `load(appName)` / `clear(appName)` (global-namespace class; every overload also exists with an `ISecretStore`, handy in tests).

- File: `<config dir>/config.json` always holds `apiUrl`.
- API key and E2E passphrase are stored in the secret store (service = app name, accounts `cloud-api-key` and `cloud-encryption-passphrase`). If the store refuses, they are kept in `config.json` (written with owner-only permissions) and a warning is logged.
- On `load()`, secrets found in the file are moved into the secret store as soon as one is available, and removed from the file.
- An empty secret is removed from the store.
- When the secret store cannot be read, `load()` returns the config with empty secrets and `secretsUnreadable` set, so the application can tell a locked keyring from a key that was never saved. Saving such a config does not remove the stored secrets: a failed read cannot delete them.
- `secretsKeptInConfigFile(appName)` returns `CloudSecretsInConfigFile{ apiKey, encryptionPassphrase }` with `any()`: which secrets are in `config.json` in plain text, so the application can warn about it.
- `clear(appName)` removes both secrets from the secret store and deletes `config.json` and the legacy file (used by `CloudSession::disconnect()`).
- Legacy location: `<data dir>/config.json`. It is migrated to the config dir and, when both exist, the old file is deleted because it may hold a plain API key.

## Where each thing lives

| File | Location | Written by |
|------|----------|------------|
| `settings.json` | config dir | [SettingsStore](Settings) |
| `config.json` | config dir | cloud connection |
| document file (+ `.bak`, `.bak.N`, `.corrupt-<time>`) | app-chosen | [DocumentFile](Documents-and-Backups) |
| `stapik.log`, `.log.1`–`.4` | cache dir | [Logging](Logging) |
| asset cache | app-chosen | [AssetCache](Cloud-Storage#asset-cache) |
