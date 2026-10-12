# Domain Model

Headers: `stapik/domain/*.hpp`. Namespace `stapik::domain`. No GTK; fully unit-tested.

## Money and currency

`Currency` is a plain struct: `code` (`"PLN"`), `symbol`, `symbolBeforeAmount`, `decimalPlaces` (0–`MAX_DECIMAL_PLACES` = 6, default 2), plus `nameKey()` (`currency.<code>` translation key) and `minorUnitsPerMajor()`.

`CurrencyCatalog::instance()` is the list of known currencies, loaded from `resources/currencies.json` with `addFromFile()` (apps may `add()` their own). `find("PLN")` returns a pointer or `nullptr`.

`Money` stores an **integer count of minor units** plus its `Currency` — no floating point in the arithmetic.

```cpp
Money a(1250, pln);                    // 12.50 PLN
Money b = a + Money(300, pln);         // same currency required, else std::invalid_argument
Money c = a * 3;                       // integer factor
Money d = a.percent(23);               // HalfUp by default; RoundingMode::HalfEven available
auto parts = Money(1000, pln).allocate(3);                     // {334, 333, 333}: nothing is lost
auto split = Money(1000, pln).allocateProportionally({1,1,2}); // by ratios
```

| Member | Notes |
|--------|-------|
| `zero(c)`, `fromMajor(double, c)` | factories |
| `minorUnits()`, `toMajor()`, `currency()` | accessors |
| `isZero()`, `isNegative()` | |
| `+ - -x += -= * *=` | mixed currencies throw `std::invalid_argument`; overflow throws `std::overflow_error` |
| `multiply(num, den, mode)` / `percent(num, den, mode)` | exact rational scaling with rounding; zero denominator throws `std::invalid_argument` |
| `allocate(n)`, `allocateProportionally(ratios)` | the sum is preserved; leftover minor units go to the first parts (`allocate`) or to the largest fractional share (`allocateProportionally`); zero parts or negative ratios throw `std::invalid_argument` |
| `== <=>` | ordering requires the same currency |

### Formatting and parsing

```cpp
formatMoney(money, "pl");                       // "1 250,00 zł" (no-break spaces; symbol position per currency)
formatMoney(money, "en", { .withSymbol = false, .groupThousands = false });
formatAmount(350, 2, "pl", false);              // "3,50"
parseAmount("1 234,56", 2);                     // std::optional<int64_t> 123456
```

`numberFormatFor(lang)` gives decimal/group separators. `parseAmount` accepts `12,50`, `12.50`, `1 234,56`, `1.234,56` and rejects more fraction digits than `decimalPlaces`. The matching input widget is [MoneyEntry](Input-Widgets-and-Lists#moneyentry).

## Months, years, ranges

| Type | What |
|------|------|
| `YearMonth(year, month)` | year 1–9999, month 1–12; `tryCreate`, `fromKey("YYYY-MM")`, `fromDate`, `current(clock)`; `toKey()` (sorts chronologically as text), `addMonths`, `next`, `previous`, `monthsUntil`, `daysInMonth`, `firstDay`, `lastDay`, `monthName(locale)`, `label(locale)`; full `<=>` |
| `YearMonthRange(first, last)` | inclusive, iterable with range-for, `size`, `contains` |
| `DateRange(first, last)` | inclusive calendar days; `ofMonth`, `dayCount`, `contains`, `overlaps`, `intersection`, `months()` |
| `YearRange(first, last)` | whole years; `contains(year/month)`, `overlaps`, `intersection`, `months()`, `days()` |

Constructors throw `std::invalid_argument` for unsupported values or `last < first`. `YearMonth` is the natural *partition key* for [cloud partitions](Cloud-Sync#partitions) (`sync::partitionKeyForYear`).

```cpp
for (const YearMonth& m : YearMonthRange(YearMonth(2026, 1), YearMonth(2026, 6))) { ... }
```

## Categories

`Category { id, name, color }` with `CategoryColor`: `Red, Orange, Yellow, Green, Teal, Blue, Purple, Pink, Brown, Gray`. Helpers: `allCategoryColors()`, `categoryColorId()`, `categoryColorFromId()`, `categoryColorNameKey()` (translation key), `categoryColorCssClass()` → `stapik-category-<id>`. Every color has a matching CSS rule in the common themes; use [CategoryChip](UI-Overview#widgets) to display one.

## Identifiers

`generateId()` (16 hex chars) and `generateUuid()` (UUID v4): see [Core Utilities](Core-Utilities#identifiers).
