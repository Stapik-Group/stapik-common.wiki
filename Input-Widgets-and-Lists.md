# Input Widgets and Lists

Headers: `stapik/ui/widget/*.hpp`, `stapik/ui/list/ListColumnView.hpp`.

## MoneyEntry

A `Gtk::Entry` for amounts. The text is checked with `domain::parseAmount`, so `12,50`, `12.50`, `1 234,56` and `1.234,56` are all accepted; the result is an integer count of minor units.

```cpp
MoneyEntry entry(currencyCatalog.find("PLN"));
entry.signalAmountChanged().connect([&entry] { saveButton.set_sensitive(entry.money().has_value()); });

entry.setAmount(1250);              // shows 12,50 in Polish and 12.50 in English
const auto money = entry.money();   // std::optional<domain::Money>
```

- Empty input is valid and yields no amount. Text rejected by `parseAmount` gets the `stapik-amount-invalid` CSS class and a tooltip with an example in the current language (`money.entry.invalid`).
- Fraction digits come from `Currency::decimalPlaces`; more digits are rejected.
- A valid amount is rewritten with the current language's separators on focus loss or Enter — without thousands grouping, so it stays easy to edit. Also when the language changes.
- The placeholder shows zero in the current language (`0,00`, `0.00`).
- `hasValidInput()` tells an empty field from a mistyped one (`amount()` and `money()` both return no value for either).

## DatePicker and MonthPicker

Menu buttons that open a popover with a `Gtk::Calendar`. The button shows the date in the current language (`formatDate`) or `YearMonth::label`; labels refresh when the language changes.

```cpp
DatePicker dueDate(std::chrono::year_month_day{2026y / October / 12d});
dueDate.signalDateChanged().connect([&] { filter.setDay(dueDate.date()); });

MonthPicker month(domain::YearMonth(2026, 10));
month.signalMonthChanged().connect([&] { view.show(month.month()); });
```

- The initial value is a constructor argument, so the app decides what "today" is (for example from its `IClock`). `DatePicker::setDate` throws `std::invalid_argument` for a date that does not exist.
- `DatePicker` changes its date with every calendar selection and closes the popover when a day of the shown month is clicked. Moving to another month keeps the popover open; the day is kept or cut to the last day of a shorter month and becomes the new date.
- `MonthPicker` follows the month shown by the calendar, so moving between months changes `month()` immediately; clicking a day of the chosen month closes the popover.
- `setDate` / `setMonth` emit the signal only when the value really changes.
- Month and weekday names *inside the calendar* come from GTK, so they follow the **system** language, not `LocaleManager`.

## SearchEntry

A `Gtk::SearchEntry` with a debounced signal: `signalQueryChanged()` fires `DEFAULT_DELAY` = 300 ms after the last keystroke (`SearchEntry(delay)`, `setDelay()`); `query()` returns the text.

## ListColumnView

The list every Stapik app ends up writing: a `Gio::ListStore` of items, a filter, a sorter and a `Gtk::ColumnView` inside a scrolled window. `ListColumnView<ItemType>` (in `stapik::ui`; `ItemType` is a `Glib::Object`) wires them once.

```cpp
class ProductRow : public Glib::Object { /* name(), category(), ... */ };

stapik::ui::ListColumnView<ProductRow> list;
list.addColumn({ .titleKey = "products.name",     .text = [](const ProductRow& r) { return r.name(); }, .expand = true });
list.addColumn({ .titleKey = "products.category", .text = [](const ProductRow& r) { return r.category(); } });
list.setSearchText([](const ProductRow& r) { return r.name(); });

list.setItems(rows);
list.signalActivated().connect([](const auto& row) { /* double click or Enter */ });
searchEntry.signalQueryChanged().connect([&] { list.setQuery(searchEntry.query()); });
```

| Call | What it does |
|------|--------------|
| `addColumn({titleKey, text, expand})` | adds a column; the title is a translation key and follows the language |
| `setItems`, `append`, `clear` | replace / extend / empty the content |
| `setSearchText(fn)` + `setQuery(text)` | show only items whose text contains the query, ignoring case and diacritics ([folding](Text-Search-and-Sorting)) |
| `setPredicate(fn)` | extra filter, combined with the query |
| `selectedItem()` | selected item or null |
| `visibleCount()` / `totalCount()` | after / before filtering |
| `signalActivated`, `signalSelectionChanged` | events |
| `columnView()` | the underlying `Gtk::ColumnView` for custom columns |

Clicking a column title sorts by that column's text using the current language's [collation](Text-Search-and-Sorting#sorting). Columns show text only; for a `CategoryChip`, a button etc. build the column by hand on `columnView()`.
