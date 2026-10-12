# Text Search and Sorting

Headers: `stapik/text/TextFolding.hpp`, `stapik/text/Collation.hpp`.

## Folding for search

`TextFolding.hpp` prepares text for comparison. It uses GLib Unicode data, which does **not** depend on the system locale.

```cpp
using namespace stapik::text;

foldCase("ŁÓDŹ");                        // łódź
foldForSearch("Zażółć gęślą jaźń");      // zazolc gesla jazn
containsFolded("Kraków", "KRAKOW");      // true
```

- `containsFolded` is enough for a search box. When one query is checked against many items, fold it once with `foldForSearch` and use `std::string::find`.
- `foldForSearch` removes diacritics of Latin and Greek letters, including letters Unicode does not decompose (`ł`, `đ`, `ø`), and spells out ligatures (`œ`=`oe`, `æ`=`ae`, `þ`=`th`, `ı`=`i`).
- Transliterations are **not** matched: `Müller` is found by `muller`, not `mueller`.
- Marks belonging to a letter in another script stay: Cyrillic `й` ≠ `и`.
- The result is decomposed (NFKD): use it for comparing only, never for display.
- Invalid UTF-8 is read as U+FFFD instead of failing.

## Sorting

`Collation.hpp` orders text by the alphabet of a language. `Glib::ustring::collate_key` is deliberately not used: it follows the system locale (in the "C" locale `ł` sorts after `z`), while list order should follow the language chosen in the app.

```cpp
std::ranges::sort(names, TextLess(LocaleManager::instance().languageCode()));
// abc, ąbc, cukier, ćma, lato, Łódź, ogórek, olej, sad, śliwka, tort, zebra, zło, źle, żaba
```

- `compareText(a, b, lang)` → negative / zero / positive.
- `collationKey(text, lang)` → compute once per item for long lists, then sort keys with `operator<`.
- `TextLess(lang)` — comparator functor.

| Language | Diacritics |
|----------|------------|
| `pl` | `ą ć ę ł ń ó ś ź ż` are separate letters: `a < ą < b`, `z < ź < ż` |
| other | tie-breakers only: `Lodz < Łódź < mama`; `ß` sorts as `ss`, `œ` as `oe` |

Order of significance: letters → diacritics → case (lower first: `anna < Anna`). Symbols sort before digits, digits before letters, other alphabets (Cyrillic, Greek) after Latin. Digits compare one by one (`10` before `2`). Texts that differ only in Unicode normalization compare equal.

### Language coverage

Only Polish has its own alphabet. English, German (`ä`=`a`, DIN 5007-1) and French (accents) come out right with the default rules; French accents are compared from the start of the word (`coté < côte`), whereas traditional dictionaries compare from the end.

**Not tailored yet** (sorted like English until added to `Collation.cpp`): Spanish `ñ`, Swedish/Danish/Norwegian `å ä ö æ ø`, Czech/Slovak (`č ř š`, `ch`), Turkish `ı ç ğ ş`.

## Used by

[`ListColumnView`](Input-Widgets-and-Lists#listcolumnview): column sorting uses `Collation`, the query filter uses folding. `SearchEntry` only debounces the typed query.
