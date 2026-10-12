# Packaging Linux

Source: `cmake/StapikApp.cmake` and `cmake/templates/`. `stapik_add_application()` installs a launcher, a desktop entry and an icon, and with `cpack` builds a **DEB**. Flatpak and AppImage are extra targets. Windows: [Packaging Windows](Packaging-Windows).

## Desktop entry

Generated from `cmake/templates/application.desktop.in` (an app may provide its own `application.desktop.in` in its packaging directory).

| Argument | Desktop key | Example |
|----------|-------------|---------|
| `LOCALIZED_NAMES` | `Name[<lang>]` | `pl=Budżet de=Haushalt` |
| `LOCALIZED_DESCRIPTIONS` | `Comment[<lang>]` | `pl=Domowy budżet` |
| `KEYWORDS` | `Keywords` | `budget finance` |
| `LOCALIZED_KEYWORDS` | `Keywords[<lang>]` (comma list) | `pl=budżet,finanse` |
| `MIME_TYPES` | `MimeType`; `Exec` gets `%F` | `application/x-stapik-budget` |
| `WM_CLASS` | `StartupWMClass` | defaults to `APPLICATION_ID` |

`StartupWMClass` must match the application id for the shell to group windows under the launcher. A MIME type only makes the app appear in "Open with"; registering the type is the app's job.

## AppStream metainfo

With `LICENSE` (SPDX, e.g. `GPL-3.0-or-later`) the app also gets `<APPLICATION_ID>.metainfo.xml` in `share/metainfo`, from `application.metainfo.xml.in` (overridable). Software centers and Flathub read it.

| Metainfo | Source |
|----------|--------|
| `name`, `summary` | `DISPLAY_NAME`, `DESCRIPTION` (+ localized variants) |
| `description` | `LONG_DESCRIPTION` (or the description) |
| `developer`, `url` | `MAINTAINER` (id = `APPLICATION_ID` minus its last part), `HOMEPAGE` |
| `keywords`, `mediatype` | `KEYWORDS`, `MIME_TYPES` |
| `release` | `VERSION` and `RELEASE_DATE` (`YYYY-MM-DD`; the configure day when missing) |

Set `RELEASE_DATE` in release builds so the file does not change on every configure. Flathub also wants screenshots (a published URL): ship your own template. Validate: `appstreamcli validate --no-net <file>`.

## Flatpak

```
cmake --build build --target <name>_flatpak
```

Available when `flatpak-builder` and `flatpak` are found and the stapik-common sources are present. Generates `<name>-flatpak/<application id>.yml` and builds `<name>-<version>.flatpak` (the `org.gnome.Platform` runtime/SDK come from Flathub on the first run; version = `STAPIK_FLATPAK_RUNTIME_VERSION`, 50). The manifest:

- builds gtkmm 4, libsodium and nlohmann_json from `cmake/templates/flatpak/stapik-dependencies.yml` (versions are git tags in that file) because the GNOME runtime lacks them;
- builds stapik-common from the sources the app uses and installs it as a CMake package into `/app`, then builds the app with `FETCHCONTENT_TRY_FIND_PACKAGE_MODE=ALWAYS` so nothing is downloaded (offline build) — **the app must declare stapik-common with `FIND_PACKAGE_ARGS`**;
- grants network (cloud sync), Wayland + X11 and GPU. Files go through the file-chooser portal and the API key through the secret portal (libsecret uses it automatically in a sandbox).

Inside the sandbox the app installs to `/app` (= `STAPIK_APP_SYSTEM_PREFIX`); the launcher is then **not** installed. Flatpak exports only files that start with the application id, so the icon is installed as `<APPLICATION_ID>.svg|png`.

## AppImage

```
cmake --build build --target <name>_appimage
```

Exists when `linuxdeploy`, `linuxdeploy-plugin-gtk.sh` (and the AppImage plugin) are on `PATH`. Runs `cmake/templates/appimage/build-appimage.sh`: configures the app again in `<name>-appimage/build` (prefix `/usr`), installs into `<name>-appimage/AppDir` and packs with linuxdeploy (`DEPLOY_GTK_VERSION=4`). The executable finds `resources` and `share/stapik-common` next to itself, so no launcher is needed. The icon (`<name>.svg|png` in the packaging directory) is **required**.

Libraries of the build machine are bundled, glibc is not: build on the oldest distribution the AppImage must run on (an older Ubuntu container). Use `APPIMAGE_EXTRACT_AND_RUN=1` where FUSE is unavailable (most containers). The script also runs standalone, extra CMake arguments via `--cmake-arg`.

## DEB

`cpack` inside a build directory produces a `.deb`; dependencies are discovered with `dpkg-shlibdeps`, so build in an image of the target distribution (this is what [CI](CI-and-Releases) does).
