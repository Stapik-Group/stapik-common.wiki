# Contributing

## Workflow

```
features/xyz  ──►  develop  ──►  master  ──►  tag vX.Y.Z
```

1. Branch off `develop`: `git switch -c features/my-change`.
2. Keep changes small and focused — one logical change per commit.
3. Add or update tests for everything you touch (`tests/<module>/`).
4. Open a pull request into `develop`, make sure CI is green. `master` receives pull requests only; a release is a tag like `v1.2.0`.
5. CI runs only on PRs from `develop` to `master` and on published releases ([CI and Releases](CI-and-Releases)).

## Repository layout

```
stapik-common/
├── src/stapik/<module>/   library sources (one folder per module)
├── tests/<module>/        GoogleTest tests + tests/support/ fakes
├── resources/             locales/, themes/, currencies.json (shared by all apps)
├── cmake/                 StapikApp / StapikQuality / StapikWarnings, templates/
├── docs/                  original per-topic notes (the wiki supersedes them)
├── CMakeLists.txt         library definition (explicit source list!)
└── README.md
```

## Adding code

- **New `.cpp` file:** add it to the matching `target_sources(stapikcommon PRIVATE …)` block in `CMakeLists.txt` and its test to `tests/CMakeLists.txt`. Header-only templates need only the header.
- **Public header:** `src/stapik/<module>/Name.hpp`, included as `<stapik/<module>/Name.hpp>`. Headers are installed automatically (`*.hpp`).
- **Style:** match the surrounding code — 4-space indent, braces on their own line, `m_` member prefix, `[[nodiscard]]` on queries and `Result`s, UTF-8 text, `std::format` for messages.
- **Testability:** take dependencies (clock, HTTP client, storage, secret store) through interfaces and constructor / last-parameter injection; write a fake in `tests/support/` if one is missing.
- **Errors:** follow the table in [Core Utilities](Core-Utilities#results-and-errors).
- **Files:** write through `writeFileAtomically`; handle paths with `pathText`.
- **Strings:** add translation keys to `en.json`, `pl.json` **and** `de.json`; `CommonLocaleKeysTest` / `CommonResourcesTest` guard the main groups of keys and the plural forms.
- **Threads:** callbacks to the UI go through `BackgroundTaskRunner` / `postToMainThread`; long work polls `task::isCancellationRequested()`; run the TSan build.
- **Windows:** the same tests run on Windows in CI. Make test paths with `fs::absolute()` where the code under test makes a path absolute, create temporary directories with `stapik::test::createTemporaryDirectory()`, and close a file before moving or deleting it.
- **New resources:** `resources/` is installed to `share/stapik-common`; anything you add there is available to every app.

## Documentation (this wiki)

- Pages live in the wiki repository, English `Name.md`.
- Every statement should be checkable in the headers; when you change behavior, update the page. Link to other pages with `[Text](Page-Name)`.