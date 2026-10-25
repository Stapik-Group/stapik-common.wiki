# CI and Releases

Templates: `cmake/templates/github/pull-request.yml`, `release.yml`. stapik-common ships **reusable GitHub Actions workflows** that apps call instead of writing their own. They cover Linux (in Docker images, so a `.deb` is built per supported distribution) and Windows (MSYS2 UCRT64).

> The reusable workflows (`.github/workflows/build.yml`, `publish.yml`) are referenced by the templates as `Stapik-Group/stapik-common/.github/workflows/<file>@v1.6.0`. Their inputs below are taken from the project's `docs/ci.md`; check them against the workflow files of the tag you use.

## Branch and release flow

```
features/xyz  ──►  develop  ──►  master  ──►  tag vX.Y.Z (a published release)
```

| Event | What happens |
|-------|--------------|
| push to any branch | nothing |
| pull request `develop` → `master` (or `main`) | build + tests on Linux and Windows |
| merge into `master` / `main` | nothing |
| release published (creates its tag) | `.deb` per image, Windows installer and portable ZIP are attached to the release |

"Nothing" simply means no trigger: apps must not add a `push` trigger.

## Using the workflows

Copy `cmake/templates/github/*.yml` into the app's `.github/workflows/` and adjust the marked values. They reference the reusable workflows of this repository **by tag** — pin `@v…` to the stapik-common release you use, like `GIT_TAG`.

### `pull-request.yml`

Calls `build.yml` for PRs to `main` / `master`, skipped unless the source branch is `develop`. Inputs of `build.yml`:

| Input | Default | Meaning |
|-------|---------|---------|
| `application-name` | | `NAME` of `stapik_add_application()`; needed for Windows packages |
| `images` | `["ubuntu:24.04"]` | JSON array of Docker images for the Linux build |
| `cmake-args` | | extra configure arguments for both systems — the place to turn tests on |
| `apt-packages` | | extra apt packages |
| `msys2-packages` | | extra MSYS2 packages in pacboy syntax (`libarchive:p`) |
| `run-tests` | `true` | run `ctest` (Linux inside `xvfb-run`) |
| `windows` | `true` | also build on Windows |
| `package` | `false` | build packages and upload as workflow artifacts (used by the release) |

Linux installs gtkmm 4, libcurl, libsodium, zlib, libsecret, libx11 via apt and CMake + Ninja via pip (so the CMake version does not depend on the distribution). Windows installs the packages listed in [Packaging Windows](Packaging-Windows).

### `release.yml`

Runs when a release is published. `build` calls `build.yml` with `package: true`:

- one `.deb` per image, built by `cpack` *inside* that image so `dpkg-shlibdeps` matches the distribution; the image is appended to the name (`my-app-1.2.0-Linux-ubuntu-24.04.deb`);
- `<name>-<version>-setup.exe` and `<name>-<version>-windows-portable.zip`, **signed** if the repo has the secrets `WINDOWS_SIGN_PFX_BASE64` (the `.pfx` in Base64) and `WINDOWS_SIGN_PFX_PASSWORD`, otherwise unsigned.

`publish` calls `publish.yml`, which collects all artifacts and attaches them to the release (`gh release upload --clobber`, so a rerun replaces files). Only that job has write access; builds run read-only.

Tests run before packaging — a failing test stops publishing. The package version is the `VERSION` in the app's `CMakeLists.txt`: **bump it before creating the tag**.

## Sanitizers in CI

Pass `-DSTAPIK_ENABLE_ASAN=ON` etc. through `cmake-args` ([Quality and Testing](Quality-and-Testing)), for example `-DSTAPIK_ENABLE_ASAN=ON -DSTAPIK_ENABLE_UBSAN=ON`, from a separate caller workflow.

## CI of stapik-common itself

`.github/workflows/ci.yml` checks the library on pull requests from `develop` to `main` / `master` and on release tags:

| Job | What it does |
|-----|--------------|
| `test` | build with warnings and `ctest` on Ubuntu |
| `windows-build` | build and `ctest` on Windows (MSYS2 UCRT64), so the Windows specific code is covered by tests |
| `sanitizers` | `ctest` of a build with AddressSanitizer and UBSan, and of a build with ThreadSanitizer |
| `coverage` | `ctest` of an instrumented build; the `gcovr` report is uploaded as the `coverage-report` artifact |
| `release` | packages the library once `test` has passed (tags only) |

The sanitizer jobs use the options described in [Quality and Testing](Quality-and-Testing). Suppression files in `.github/sanitizers/` keep out what the library cannot fix: `lsan.supp` ignores leaks reported from the graphics stack (fontconfig, pango, cairo, gtk, X11), `tsan.supp` ignores races reported inside GLib, which is not instrumented, so ThreadSanitizer cannot see its internal synchronization. ThreadSanitizer is the job that watches the threads of `BackgroundTaskRunner`, `AsyncSyncScheduler` and the `MainThread` hand-off.
