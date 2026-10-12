# Packaging Windows

Source: `cmake/StapikApp.cmake`, `cmake/templates/windows/`. stapik-common builds on Windows with **MSYS2** (UCRT64 or MINGW64, GCC, gtkmm-4.0). Apps ship as a self-contained folder, packed into a portable ZIP or an Inno Setup installer.

## What differs from Linux

| Area | Linux | Windows |
|------|-------|---------|
| Data dir | `$XDG_DATA_HOME/<app>` | `%APPDATA%\<app>\data` |
| Config dir | `$XDG_CONFIG_HOME/<app>` | `%APPDATA%\<app>\config` |
| Cache dir | `$XDG_CACHE_HOME/<app>` | `%LOCALAPPDATA%\<app>\cache` |
| Executable dir | `/proc/self/exe` | `GetModuleFileNameW` |
| Atomic write | temp, `fsync`, `rename`, dir `fsync` | temp, `FlushFileBuffers`, `MoveFileExW(REPLACE_EXISTING \| WRITE_THROUGH)` + short retry for virus scanners |
| Console output | stderr (+ log file if not a terminal) | stderr + log file always — [Logging](Logging) |
| Single instance | GApplication + `DirectoryLock` | named mutex + named pipe (`SingleInstanceGuard`) |
| Cloud API key | Secret Service (libsecret); `config.json` (0600) if missing | Credential Manager (DPAPI, per user) |
| TLS certificates | system | Windows store + `etc/ssl/certs/ca-bundle.crt` next to the exe |
| Proxy | `http_proxy` etc. | same, else Windows user settings — [HTTP Client](HTTP-Client#proxy) |

`XDG_*_HOME` is honoured on Windows too (tests, portable setups). File permissions are not applied on Windows. Always convert paths with `storage::pathText()`, never `path::string()`.

## Runtime of a bundled app

`AppContext::initialize()` calls `prepareWindowsRuntime()` first. It:

- points GLib/GTK at the data in the app folder (`GSETTINGS_SCHEMA_DIR`, `XDG_DATA_DIRS`, `FONTCONFIG_PATH`) and writes a copy of the gdk-pixbuf `loaders.cache` with that folder's loader paths (`GDK_PIXBUF_MODULE_FILE`);
- selects the **Cairo** renderer unless `GSK_RENDERER` is set (GTK 4's OpenGL fails or shows a blank window on VMs and old drivers; lists and forms need no GPU).

In portable mode the pixbuf cache still goes to `%LOCALAPPDATA%`. The second instance sends its files over `\\.\pipe\<applicationId>.<session>` to the first one and exits; if the first does not answer a message box is shown ([Application Lifecycle](Application-Lifecycle#single-instance)).

## Building

`stapik_add_application()` makes a GUI executable with version information (and an icon if the packaging directory has `<name>.ico`). `-DSTAPIK_WINDOWS_CONSOLE=ON` keeps a console window.

In an MSYS2 shell:

```
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build --target <name>_windows_bundle
```

→ `build/<name>-windows/`, runnable on a PC without MSYS2 (`bundle.sh`; fails if a DLL would be resolved from outside the folder).

Required MSYS2 packages (prefix `mingw-w64-ucrt-x86_64-`): `gcc cmake ninja pkgconf gtkmm-4.0 curl adwaita-icon-theme hicolor-icon-theme`. Installed gdk-pixbuf loaders are bundled (an SVG loader is not required).

### Portable ZIP

`--target <name>_windows_portable` → `build/<name>-<version>-windows-portable.zip` with one top-level folder `<name>-windows`. User data still goes to `%APPDATA%` / `%LOCALAPPDATA%`.

### Installer

`--target <name>_windows_installer` → `build/<name>-<version>-setup.exe` using `installer.iss.in` and **Inno Setup 6.3+** (`ISCC.exe` from `PATH`, usual install locations, or `STAPIK_ISCC`; `winget install JRSoftware.InnoSetup`). The installer:

- installs per user by default (`%LOCALAPPDATA%\Programs\<display name>`), per machine if the user chooses;
- offers English, Polish and German;
- adds Start menu entry, optional desktop shortcut, launch option on the last page;
- asks to close a running instance (the same session-local mutex as `SingleInstanceGuard`);
- uses an `AppId` derived from `APPLICATION_ID`, so each release upgrades the previous one;
- leaves `%APPDATA%\<app>` and `%LOCALAPPDATA%\<app>` alone on uninstall (user data).

## Code signing

`-DSTAPIK_WINDOWS_SIGN=ON`: `<name>_windows_bundle` signs `<name>.exe` (so ZIP and installer carry the signed exe) and `<name>_windows_installer` signs the installer. `sign.sh` uses `signtool.exe` (Windows SDK) and **fails when no certificate is configured**. The certificate comes from the environment, never build files:

| Variable | Meaning |
|----------|---------|
| `STAPIK_SIGN_COMMAND` | command that signs the file given as its last argument (Azure Trusted Signing, token tools) |
| `STAPIK_SIGN_PFX` (+ `STAPIK_SIGN_PFX_PASSWORD`) | path of a `.pfx` |
| `STAPIK_SIGN_THUMBPRINT` | SHA-1 thumbprint of a certificate in the Windows store |
| `STAPIK_SIGN_TIMESTAMP_URL` | RFC 3161 server, `http://timestamp.digicert.com` by default |
| `STAPIK_SIGNTOOL` | path of `signtool.exe` if not on `PATH` / in the SDK |

The first of the first three that is set is used. Signatures are verified with `signtool verify /pa` (except for `STAPIK_SIGN_COMMAND`). Only the app executable and the installer are signed — MSYS2 DLLs are not, nor is the uninstaller inside the installer.
