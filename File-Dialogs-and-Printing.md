# File Dialogs and Printing

Headers: `stapik/ui/dialog/FileDialogs.hpp`, `LastDirectory.hpp`, `FileDrop.hpp`, `stapik/ui/print/*.hpp`.

## File dialogs

`showOpenFileDialog`, `showSaveFileDialog`, `showSelectFolderDialog` wrap `Gtk::FileDialog`. A dismissed dialog calls nothing; a failure calls `onFailed` with the reason.

```cpp
const FileDialogOptions options{
    .title = LocaleManager::instance().translate("export.title"),
    .initialName = "report.csv",
    .lastDirectoryKey = "export.lastDirectory"};

showSaveFileDialog(window, options,
    [](const std::filesystem::path& path) { /* write it */ },
    [](const std::string& error) { /* optional */ });
```

### Last directory

With `lastDirectoryKey` set, the dialog opens in the directory of the previous choice and stores the new one in the application's `SettingsStore` (via `AppContext`). Dialogs that should share a directory use the same key. Skipped when the key is empty, when `AppContext` is not initialized, and for a directory that no longer exists. A chosen file stores its parent, a chosen folder stores itself.

`stapik::ui::loadLastDirectory(store, key)` / `saveLastDirectory(store, key, chosen)` do the same against any `SettingsStore`.

## Drag & drop

```cpp
stapik::ui::acceptFileDrop(
    window,
    [](const std::vector<std::filesystem::path>& files) { /* import them */ },
    { .extensions = { ".csv" }, .allowMultiple = false });
```

| Option | Default | Meaning |
|--------|---------|---------|
| `extensions` | empty | accepted extensions with leading dot, case-insensitive; empty = all |
| `allowMultiple` | `true` | when `false` only the first accepted file is passed on |

A drop with no acceptable file is rejected and the handler is not called. `filterDroppedFiles()` is the same filter without a widget.

## Printing and PDF

Describe a printout once as an `IPrintableDocument` and draw it with Cairo; the same document goes to the print dialog and to a PDF.

```cpp
class ReportDocument : public stapik::ui::IPrintableDocument
{
public:
    std::string title() const override { return "Monthly report"; }
    int  pageCount(const stapik::ui::PageSize& pageSize) const override;
    void drawPage(const Cairo::RefPtr<Cairo::Context>& context, int pageIndex,
                  const stapik::ui::PageSize& pageSize) const override;
};
```

`PageSize` is in points (1/72 inch); `A4_PORTRAIT` = 595 × 842. `pageCount` gets the size of the page that will be drawn — the printable area of the chosen paper when printing, the size you pass for a PDF. The Cairo state is saved before and restored after `drawPage`, so a page may change the transformation or font freely.

### Print

```cpp
stapik::ui::printDocument(window, std::make_shared<ReportDocument>(lines),
    [this](const std::string& error) { showError(error); });
```

Opens the system print dialog (`Gtk::PrintOperation`) and keeps the document alive until the job ends. Cancelling is not a failure. A document with no pages, an exception thrown by `drawPage`, or a print-system error reach the failure handler once.

### PDF

```cpp
if (const auto exported = stapik::ui::exportToPdf(document, path); !exported)
    log::warning("Export failed: {}", exported.error().message());
```

`exportToPdf` renders in memory and writes atomically ([Storage and Files](Storage-and-Files)), so a failed export never leaves a half-written file. Page size defaults to `A4_PORTRAIT`. `renderPdf(document, pageSize)` returns the PDF bytes as `Result<std::string, std::string>`.
