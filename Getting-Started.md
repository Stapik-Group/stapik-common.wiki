# Getting Started

## Requirements

| What | Version | Notes |
|------|---------|-------|
| Compiler | C++20 (GCC / Clang) | CMake sets `CMAKE_CXX_STANDARD 20`, extensions off |
| CMake | **4.2+** | `cmake_minimum_required(VERSION 4.2)` in `CMakeLists.txt` |
| gtkmm | 4.0 | found with `pkg-config gtkmm-4.0` |
| sigc++ | 3.0 | `sigc++-3.0` |
| libcurl | any | `find_package(CURL)` |
| zlib | any | `find_package(ZLIB)`, linked privately |
| libsodium | 1.0.18+ recommended | `pkg-config libsodium`, linked privately; the version is *not* enforced by CMake |
| nlohmann/json | 3.11.3 | taken from the system if present, otherwise downloaded |
| libsecret | 1.x, optional (Linux) | without it the cloud API key falls back to a plain file |
| libx11 | optional (Linux) | without it the window position is not remembered |

Windows is built with MSYS2 (UCRT64 or MINGW64), see [Packaging Windows](Packaging-Windows).

## Adding the library to an app

```cmake
include(FetchContent)

FetchContent_Declare(
    stapik-common
    GIT_REPOSITORY https://github.com/Stapik-Group/stapik-common.git
    GIT_TAG        vX.Y.Z          # a release tag, never a branch
)
FetchContent_MakeAvailable(stapik-common)

target_link_libraries(my_app PRIVATE stapik::common)   # same target as "stapikcommon"
```

The static library target is `stapikcommon`, with the alias `stapik::common`. Pin `GIT_TAG` to a release tag so builds are reproducible. The version of this checkout is the `project(stapikcommon VERSION …)` line in `CMakeLists.txt`.

Headers are included as `#include <stapik/<module>/<Header>.hpp>`.

### Flatpak and installed-package builds

When the library is installed (`STAPIK_COMMON_INSTALL_PACKAGE`, on by default only for a top-level build) an application can use `find_package(stapikcommon)`. For offline builds, declare the dependency with `FIND_PACKAGE_ARGS`; see [Packaging Linux](Packaging-Linux).

## Declaring an application

`stapik_add_application()` (from `cmake/StapikApp.cmake`) creates the executable, copies resources and, depending on the platform, adds packaging targets.

```cmake
stapik_add_application(
    NAME            stapikbudgeting
    DISPLAY_NAME    "Stapik Budgeting"
    VERSION         1.0.0
    APPLICATION_ID  pl.stapik.Budgeting
    SOURCES         src/main.cpp
)
```

Common arguments: `NAME`, `DISPLAY_NAME`, `DESCRIPTION`, `VERSION`, `APPLICATION_ID`, `RESOURCES_DIRECTORY`, `PACKAGING_DIRECTORY`, `MAINTAINER`, `HOMEPAGE`, `LICENSE`, `SOURCES`, `LINK_LIBRARIES`, `DESKTOP_CATEGORIES`, `LOCALIZED_NAMES`, `KEYWORDS`, `MIME_TYPES` (full list in `cmake/StapikApp.cmake`). It also generates `stapik/app/version.hpp` ([Application Lifecycle](Application-Lifecycle)).

## Building and testing the library

```bash
cmake -S . -B build -DSTAPIK_COMMON_BUILD_TESTS=ON
cmake --build build
ctest --test-dir build --output-on-failure
```

Tests use GoogleTest 1.17 (system package if found, otherwise downloaded). See [Quality and Testing](Quality-and-Testing) for sanitizers and coverage.

## CMake options

| Option | Default | Meaning |
|--------|---------|---------|
| `STAPIK_COMMON_BUILD_TESTS` | `OFF` | build the unit tests |
| `STAPIK_COMMON_INSTALL_PACKAGE` | `ON` for a top-level build | install library, headers and CMake package files |
| `STAPIK_ENABLE_ASAN` / `UBSAN` / `TSAN` / `COVERAGE` | `OFF` | instrumentation, see [Quality and Testing](Quality-and-Testing) |
| `STAPIK_WARNINGS_AS_ERRORS` | `OFF` | add `-Werror` to Stapik targets (CI) |
| `STAPIK_WINDOWS_SIGN` | `OFF` | sign the Windows executable and installer |
| `STAPIK_WINDOWS_CONSOLE` | `OFF` | keep a console window in Windows builds |
| `STAPIK_FLATPAK_RUNTIME_VERSION` | `50` | `org.gnome.Platform` version for Flatpak |
| `STAPIK_APP_SYSTEM_PREFIX` | `/usr` | where launcher, `.desktop` and icon are installed |
