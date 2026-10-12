# UI Overview

Headers: `stapik/ui/**`. Everything is gtkmm 4. Classes here are mostly in the global namespace (see [Architecture Overview](Architecture-Overview#namespaces)); a few helpers are in `stapik::ui`.

All UI follows two rules: **labels are translation keys** and **widgets re-translate on `signalLocaleChanged`** — an app never has to rebuild a window when the language changes.

## StandardMenu

A ready-made menu bar (`Gtk::PopoverMenuBar`) attached to an application window.

```cpp
StandardMenuOptions options;
options.tutorialDirectory = AppPaths::resourcesDir() / "tutorial";
options.themes    = &application->themes();
options.undoStack = &m_undoStack;

StandardMenu menu(*this, options);
set_child(menu.menuBar());                   // place it in your layout

menu.addToMenu(StandardMenu::Target::File, [](Gio::Menu& m) { /* extra items */ });
menu.addMenu("menu.reports", [](Gio::Menu& m) { /* a whole extra menu */ });
menu.rebuild();                              // after changing items
StandardMenu::installShortcuts(*application);
```

| Menu (in this order) | Items |
|----------------------|-------|
| File | Connect to cloud (`win.connect`), Sync (`win.sync`) · items you add · Exit (`win.quit`) |
| Edit | Undo / Redo (`win.undo`, `win.redo`; labels carry the command `{description}`) · items you add |
| *extra menus* | whatever you add with `addMenu()` |
| Settings | Settings… (`win.settings`; language, theme and font size live in that dialog) · items you add |
| Help | Tutorial (`win.tutorial`, only with `tutorialDirectory`), View log (`win.viewLog`), About (`win.about`) · items you add |

Empty menus are left out. The library registers the actions for settings, about, log, tutorial, undo/redo and quit; **the cloud actions `win.connect` and `win.sync` (and anything you add) are yours to implement** on the window.

`StandardMenuOptions`: `cloudItems`, `undoRedoItems`, `aboutItem`, `logItem`, `settingsItem` (all `true`), `tutorialDirectory` (empty = no Tutorial item), `themes` (registry; enables the theme row), `undoStack`. `menu.settings()` is the `SettingsLayout` ([Settings Window and Themes](Settings-Window-and-Themes)).

Shortcuts installed by `installShortcuts`: **Ctrl+Z** undo, **Ctrl+Shift+Z** redo, **Ctrl+Q** quit, **F1** tutorial.

`RadioAction<T>` / `RadioOptions<T>` (`stapik::ui`) build a GIO radio action from a value↔id mapping — useful for view-mode menus: `detailedAction(value)` gives the string for a `Gio::Menu` item.

## Dialogs

All are subclasses of `StapikDialog` (consistent margins, Cancel/OK buttons, default width) and are shown with auto-deleting helpers, so you never manage their lifetime.

| Function | Purpose |
|----------|---------|
| `showMessageDialog(parent, primary, secondary)` | simple message |
| `showConfirmDialog(parent, ConfirmDialogOptions{title, message, confirmLabel, destructive}, onConfirm)` | yes/no; `destructive` styles the button |
| `showChoiceDialog(parent, ChoiceDialogOptions{title, message, choices, selectedIndex, confirmLabel}, onChosen(index))` | radio list |
| `showTextInputDialog(parent, TextInputDialogOptions{title, label, initialText, placeholder, confirmLabel, allowEmpty}, onAccept(text))` | one-line input; OK disabled when empty unless `allowEmpty` |
| `showConnectDialog(parent, prefill, onConfirmed(config))` | cloud URL, API key, optional E2E passphrase, "check connection" button (runs `checkConnection` in the background), URL hints for http / invalid |
| `showRestoreBackupDialog(...)` | [Documents and Backups](Documents-and-Backups) |
| `showSettingsDialog(parent, layout)` | [Settings Window and Themes](Settings-Window-and-Themes) |
| `showAboutDialog(parent[, appInfo])` | name, version, author, repository |
| `showUpdateAvailableDialog(parent, appInfo, release)` | [Application Lifecycle](Application-Lifecycle#update-checker) |
| `showLogViewerDialog(parent)` | [Logging](Logging) |
| `showTutorialWindow(parent, dir[, chapter])` | [Tutorial and Markdown](Tutorial-and-Markdown) |
| `showOpenFileDialog` / `showSaveFileDialog` / `showSelectFolderDialog` | [File Dialogs and Printing](File-Dialogs-and-Printing) |
| `openInBrowser(url)` | open a link with the system handler |

To write your own: derive from `StapikDialog` and show it with `showAutoDeletingDialog<MyDialog>(parent, …)`.

## Widgets

| Widget | What it is |
|--------|------------|
| `MoneyEntry`, `DatePicker`, `MonthPicker`, `SearchEntry` | inputs — [Input Widgets and Lists](Input-Widgets-and-Lists) |
| `ListColumnView<T>` | searchable, sortable list — [Input Widgets and Lists](Input-Widgets-and-Lists) |
| `StatusIndicator` | a label showing a `SyncStatus` (CSS class `stapik-sync-*`, text `sync.status.*`) |
| `CategoryChip` | colored label for a `domain::Category` (`stapik-category-<color>`) |
| `EmptyState` | icon + title + description + optional action button (`signalAction`), keys instead of text; defaults `folder-open-symbolic` / `emptyState.noData` |
| `SectionHeader` | title (key or literal) with `addAction(widget)` on the right |
| `MarkdownView` | read-only rendering of a parsed [Markdown](Tutorial-and-Markdown) document, emits `signalLinkActivated` |
| `CalendarButton` | base class of the date/month pickers (menu button + popover calendar) |

## Styling

`AppStyleProvider` loads the CSS of the selected theme and applies the font scale; `StapikApplication` owns one. See [Settings Window and Themes](Settings-Window-and-Themes#themes).

CSS classes used by the library and available to your own CSS: `stapik-sync-idle|syncing|offline|conflict|error`, `stapik-category-<color>`, `stapik-amount-invalid`.
