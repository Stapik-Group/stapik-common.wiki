# Localization

Headers: `stapik/locale/*.hpp`, global `LocaleManager`.

Translations are JSON files named after the language code (`en.json`, `pl.json`, `de.json` ship with the library). Apps add their own files next to the common ones; an **app key overrides a common key** with the same name, and a key missing in the selected language **falls back to English**.

## Languages

A language is the name of its JSON file without extension. Whatever files are found in the locales directories are the available languages — adding `fr.json` is enough to offer French. `language.name` inside the file is the name shown in the language menu.

```cpp
auto& loc = LocaleManager::instance();      // or instance("appName") on first use
loc.languages();         // codes and display names
loc.setLanguage("fr");
loc.languageCode();      // "fr"
loc.signalLocaleChanged().connect([] { /* refresh labels */ });
```

The selected code is stored in the `locale` setting (`languageSetting()`); the default is derived from the system language (`SystemLanguage`). A legacy `locale.txt` is imported in lower case. `LanguageRegistry` scans directories; `LocalizationEngine` does the lookup.

## Placeholders

`{name}` is replaced with the argument of the same name; unknown placeholders stay as they are.

```cpp
loc.translate("greeting", { { "name", "Ola" } });
```

## Plurals

A plural message has one entry per CLDR category: `<key>.one`, `.few`, `.many`, `.other` (`.zero`, `.two` for languages that need them).

```json
{ "transactions.one":  "{count} transakcja",
  "transactions.few":  "{count} transakcje",
  "transactions.many": "{count} transakcji" }
```

```cpp
loc.translatePlural("transactions", 1);    // 1 transakcja
loc.translatePlural("transactions", 3);    // 3 transakcje
loc.translatePlural("transactions", 12);   // 12 transakcji
```

- `{count}` is filled automatically; pass `count` explicitly to substitute e.g. a formatted number.
- Missing category → `<key>.other`; if the language has neither, English is tried with English rules.
- Negative numbers use their absolute value. Fractions are not supported.

| Languages | Categories for whole numbers |
|-----------|------------------------------|
| `pl` | `one` (1), `few` (2–4, 22–24…), `many` |
| `ru`, `uk` | `one` (1, 21…), `few`, `many` |
| `hr`, `sr`, `bs` | `one` (1, 21…), `few`, `other` |
| `cs`, `sk` | `one` (1), `few` (2–4), `other` |
| `fr`, `pt` | `one` (0 and 1), `other`, `many` (whole millions) |
| `es`, `it`, `ca` | `one` (1), `other`, `many` (whole millions) |
| `ja`, `zh`, `ko`, `vi`, `th`, `id`, `ms` | `other` |
| everything else (incl. `en`, `de`) | `one` (1), `other` |

Rules use the language part of the code (`pt-BR` follows `pt`).

## Dates and times

`DateFormatter.hpp` formats by language code. Functions take wall-clock `LocalSeconds` (`std::chrono::local_seconds`), so no time-zone database is needed; `toLocalTime(system_clock::time_point)` converts.

```cpp
using namespace stapik::locale;
const auto when = toLocalTime(std::chrono::system_clock::now());
formatDate(when, loc.languageCode());       // 30.09.2026
formatTime(when, loc.languageCode());       // 14:05
formatDateTime(when, loc.languageCode());   // 30.09.2026 14:05
```

| Languages | Date | Time | Date and time |
|-----------|------|------|---------------|
| `pl`, `de` | `30.09.2026` | `14:05` | `30.09.2026 14:05` |
| other | `09/30/2026` | `2:05 PM` | `09/30/2026, 2:05 PM` |

`formatTime` / `formatDateTime` take `withSeconds` last. The space before AM/PM is a no-break space. `formatDate` also accepts `std::chrono::year_month_day`.

### Relative time

`RelativeTime.hpp` renders "5 minutes ago", "yesterday", "3 days ago". It needs translations, so it takes a `LocaleManager` (or `LocalizationEngine`); `now` is passed in to keep it testable.

```cpp
formatRelativeTime(std::chrono::system_clock::now() - std::chrono::hours{3}, LocaleManager::instance()); // "3 godziny temu"
formatRelativeTime(when, now, LocaleManager::instance());                                              // LocalSeconds
```

| Distance | pl | en |
|----------|----|----|
| < 1 min | przed chwilą / za chwilę | just now / in a moment |
| < 1 h | 5 minut temu / za 5 minut | 5 minutes ago |
| < 1 day (elapsed time) | 2 godziny temu | 2 hours ago |
| one calendar day | wczoraj / jutro | yesterday / tomorrow |
| up to `maxRelativeDays` (6) | 3 dni temu / za 3 dni | 3 days ago |
| further | `30.09.2026` | `09/30/2026` |

`RelativeTimeOptions::maxRelativeDays` moves the last limit; `describeRelativeTime()` returns the decision as data (`RelativeTimeKind` + count). Keys: `time.relative.<minutes|hours|days><Ago|Ahead>.<category>` plus `justNow`, `soon`, `yesterday`, `tomorrow`.

## Adding a language

1. Copy `resources/locales/en.json` to `<code>.json`, set `language.name`.
2. Provide every plural category your language needs for each `time.relative.*` and other plural key.
3. Run the tests: `CommonLocaleKeysTest` / `CommonResourcesTest` check that all common keys exist and that each plural message has a form for every number the language can produce.

## Common keys

`resources/locales/*.json` carry the strings of the shared UI (menus `menu.*`, dialogs `dialog.*`, sync status `sync.status.*`, `time.*`, `month.*`, `currency.*`, themes `theme.*`, tutorial window keys…). An app overrides or extends them in its own files.
