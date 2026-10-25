# Quality and Testing

Sources: `cmake/StapikQuality.cmake`, `cmake/StapikWarnings.cmake`, `tests/`.

## Unit tests

GoogleTest 1.17 (system package if found, else downloaded). One executable, `stapikcommon_tests`, with tests mirroring the module layout: `tests/<module>/<Class>Test.cpp`.

```bash
cmake -S . -B build -DSTAPIK_COMMON_BUILD_TESTS=ON
cmake --build build
ctest --test-dir build --output-on-failure
```

### Test support (`tests/support/`)

| Helper | Fakes / helps with |
|--------|--------------------|
| `FakeClock` | `IClock`; `set()` / `advance()` |
| `FakeHttpClient` | `IHttpClient`; `respondWith()`, `failWith()`, recorded `requests` |
| `FakeCloudStorage` | `ICloudStorage` (documents + partitions) |
| `ForwardingCloudStorage` | an `ICloudStorage` that forwards to a `FakeCloudStorage`, so a test can wrap it in a decorator (encryption, compression) and still inspect the fake |
| `FakeAssetStorage` | `IAssetStorage` |
| `FakeSecretStore` | `ISecretStore` |
| `SyncTestDocument` | a minimal `SyncableDocument` |
| `pumpFor(ms)` / `pumpUntil(cond, timeout = 3 s)` (`MainLoopPump.hpp`) | run the GLib main loop so background-task / debounce callbacks fire |
| `ScopedEnvironment` | changes an environment variable (e.g. `XDG_*_HOME`) for one test and restores it |
| `setEnvironment(name, value)` (`Environment.hpp`) | sets or removes an environment variable on every platform (Windows has no `setenv`) |
| `createTemporaryDirectory(prefix)` / `TemporaryDirectory` (`TemporaryDirectory.hpp`) | a fresh directory under the system temp directory; `TemporaryDirectory` removes it on destruction |
| `thrownMessage<Exc>(fn)` | the `what()` of the exception `fn` throws |

The helpers live in namespace `stapik::test`.

Resource tests (`CommonLocaleKeysTest`, `CommonResourcesTest`) check that every language translates specific groups of common keys (months, category colors, money-entry hint, empty state, settings window, tutorial window) and that every plural message has a form for every number its language can produce. When you add a string, add it to **all** locale files.

## Sanitizers and coverage

Four options instrument every Stapik target (library, tests and apps built with `stapik_add_application()`). GCC and Clang; other compilers get a warning and build without them.

| Option | Effect |
|--------|--------|
| `STAPIK_ENABLE_ASAN` | AddressSanitizer: out-of-bounds, use-after-free, leaks |
| `STAPIK_ENABLE_UBSAN` | UndefinedBehaviorSanitizer; a finding aborts, so a test fails |
| `STAPIK_ENABLE_TSAN` | ThreadSanitizer: data races, lock-order inversions |
| `STAPIK_ENABLE_COVERAGE` | gcov instrumentation, `-O0 -g` |

ASan and TSan exclude each other (configure fails if both are on); ASan + UBSan combine. Use a **separate build directory per sanitizer**.

```bash
cmake -S . -B build-asan -DSTAPIK_COMMON_BUILD_TESTS=ON -DSTAPIK_ENABLE_ASAN=ON -DSTAPIK_ENABLE_UBSAN=ON
cmake --build build-asan && ctest --test-dir build-asan --output-on-failure

cmake -S . -B build-tsan -DSTAPIK_COMMON_BUILD_TESTS=ON -DSTAPIK_ENABLE_TSAN=ON
cmake --build build-tsan && ctest --test-dir build-tsan --output-on-failure
```

Run **TSan** for threaded code: `BackgroundTaskRunner`, `ThreadPool`, `AsyncSyncScheduler`, the `MainThread` hand-off.

### In CI

The `sanitizers` and `coverage` jobs of `.github/workflows/ci.yml` run these configurations on every pull request from `develop`, and a `windows-build` job runs the same suite on Windows; see [CI and Releases](CI-and-Releases#ci-of-stapik-common-itself). The tests do not use POSIX only calls, so the suite is portable: tests that need POSIX behavior (permissions, an unsearchable directory, `flock`) skip themselves on Windows.

### Coverage

```bash
cmake -S . -B build-coverage -DSTAPIK_COMMON_BUILD_TESTS=ON -DSTAPIK_ENABLE_COVERAGE=ON
cmake --build build-coverage && ctest --test-dir build-coverage
gcovr --root . --filter src --html-details build-coverage/coverage.html build-coverage
```

`gcovr` is not part of the build. The options are cache variables, so an app that pulls stapik-common in with `FetchContent` turns them on for its own targets and the library with the same `-D` flags; in CI pass them through `cmake-args` ([CI and Releases](CI-and-Releases)).

## Warnings

`stapik_enable_warnings(target)` (`StapikWarnings.cmake`) adds `-Wall -Wextra -Wpedantic -Wconversion` (GCC / Clang) privately to the target; `-DSTAPIK_WARNINGS_AS_ERRORS=ON` adds `-Werror` (meant for CI).
