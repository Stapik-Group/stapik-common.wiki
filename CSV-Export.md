# CSV Export

Header: `stapik/csv/CsvWriter.hpp`.

`CsvWriter` writes tables following RFC 4180: records end with CRLF; a field is quoted when it contains the separator, a quote or a line break; quotes inside are doubled. A row made of one empty field is written as `""` so it is not mistaken for a blank line.

```cpp
using namespace stapik::csv;

CsvWriter writer(CsvOptions::forExcel(LocaleManager::instance().languageCode()));
writer.addRow({ "Name", "Amount" });
writer.addRow({ "Milk, 2%", domain::formatAmount(350, 2, "pl", false) });

if (const auto saved = writer.saveTo(path); !saved)
    log::warning("Export failed: {}", saved.error().message());
```

`saveTo` writes atomically ([Storage and Files](Storage-and-Files)) and returns a `FileResult`.

## Options

| Option | Default | Meaning |
|--------|---------|---------|
| `separator` | `Comma` | `CsvSeparator::Comma` or `Semicolon` |
| `byteOrderMark` | `false` | UTF-8 BOM at the start so Excel reads `ąęł` correctly |

`CsvOptions::forExcel(languageCode)` turns the BOM on and picks the separator Excel expects: `;` where the decimal separator is a comma (Polish, German), `,` otherwise. Format numbers for the same language — for example `domain::formatAmount(..., languageCode, false)` — so `12,50` and `;` go together.

Combine with a save dialog: [File Dialogs and Printing](File-Dialogs-and-Printing).
