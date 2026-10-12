# Settings Window and Themes

Headers: `stapik/ui/settings/*.hpp`, `stapik/ui/dialog/SettingsDialog.hpp`, `stapik/theme/*.hpp`, `stapik/ui/style/AppStyleProvider.hpp`.

## Settings window

`StandardMenu` offers *Settings → Settings…*, which opens a dialog with the language and the theme. The dialog is built from a `SettingsLayout`: a list of rows, each bound to an [`ObservableSetting`](Settings#observablesetting). A change is applied and saved **at once**, and a change made elsewhere (for example a restored backup calling `reload()`) shows up in an open dialog.

```cpp
auto& settings = menu.settings();

settings.addBool("settings.autoSync", m_autoSync);
settings.addChoice("settings.dateFormat", m_dateFormat, {
    { DateFormat::Iso,   "2026-10-12" },
    { DateFormat::Local, "12.10.2026" } });
settings.addNumber("settings.fontSize", m_fontSize, { .min = 8, .max = 32 });
settings.addPath("settings.backupFolder", m_backupFolder, stapik::ui::PathKind::Folder);
```

The first argument is the translation key of the row label.

| Row | Setting type | Control |
|-----|--------------|---------|
| `addBool` | `ObservableSetting<bool>` | switch |
| `addChoice` | `ObservableSetting<T>` (any `T`) | drop-down of `ChoiceOption<T>{ value, label }` |
| `addNumber` | `ObservableSetting<T>` (integer or floating point) | spin button limited by `NumberRange<T>{ min, max, step, digits }` |
| `addPath` | `ObservableSetting<std::filesystem::path>` | text field + browse button (`PathKind::File` / `Folder`) |

Labels of a choice are **not** translation keys. Pass a function when they depend on the language; it is called again when the language changes:

```cpp
settings.addChoice<Unit>("settings.unit", m_unit, [] {
    const auto& loc = LocaleManager::instance();
    return std::vector<ChoiceOption<Unit>>{
        { Unit::Metric,   loc.translate("unit.metric") },
        { Unit::Imperial, loc.translate("unit.imperial") } };
});
```

`SettingsLayout` and `showSettingsDialog(parent, layout)` also work without `StandardMenu`. Turn the menu item off with `StandardMenuOptions::settingsItem = false`.

## Language, theme, font size

The language and theme rows are added by `StandardMenu` (the theme row only when `StandardMenuOptions::themes` is set). Underlying settings: `LocaleManager::languageSetting()`, `ThemeManager::themeSetting()`; `signalLocaleChanged` / `signalThemeChanged` fire only when the value really changes.

### Font size

A percentage scale of the theme's sizes — `MIN_FONT_SCALE_PERCENT` 70 … `MAX_FONT_SCALE_PERCENT` 200, default 100 — stored in the `fontScale` setting and edited as a number row. `FontSizeManager::instance()` holds it (`setScalePercent`, `scalePercent`, `scaleSetting`, `signalFontSizeChanged`); `StapikApplication` re-applies the theme when it changes.

`AppStyleProvider::apply(themeId, fontScalePercent)` scales every `font-size: <n>px` declaration of the theme files, keeping the proportions between sizes. Sizes in other units (`em`, `pt`, `%`) are not touched. `theme::scaleFontSizes(css, percent)` is the pure function behind it.

## Themes

A theme is a set of CSS files with an id. Shipped in `resources/themes/`: `classic`, `classic-pink`, `modern`, `dark`, `neoclassic` (translation keys `theme.<id>`).

- `ThemeRegistry` discovers themes in resource directories (`addDirectory`); an app can add its own CSS to a common theme (same id → extra file) or ship new themes. `themes()`, `find(id)`, `contains(id)`.
- `AppStyleProvider::withCommonThemes(appResourcesDir)` builds a provider over the common and the app directories. `apply(themeId, scale)` swaps the CSS providers.
- `ThemeManager::instance()` persists the choice in the `theme` setting (default `classic`); `setThemeId()`, `themeId()`, `themeSetting()`, `signalThemeChanged()`. The older `Theme` enum (`Classic, Modern, ClassicPink, Dark, Neoclassic`) and `themeToFileString` / `themeFromFileString` remain for compatibility.
- Every `CategoryColor` has a `.stapik-category-<color>` rule in the common themes; a custom theme must define them all.

To add a theme: drop `my-theme.css` into the app's `resources/themes/`, add `theme.my-theme` to the locale files, pass the registry to `StandardMenuOptions::themes`.
