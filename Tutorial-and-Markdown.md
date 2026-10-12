# Tutorial and Markdown

Headers: `stapik/markdown/*.hpp`, `stapik/tutorial/*.hpp`, `stapik/ui/widget/MarkdownView.hpp`, `stapik/ui/dialog/TutorialWindow.hpp`.

`showTutorialWindow()` opens a help window: a contents tree on the left, the chapter on the right, *Previous* / *Next* buttons and a button that hides the contents. The library provides the window and loader; **the text lives in the application** as Markdown files.

## Hooking it up

Give `StandardMenu` the directory — *Help → Tutorial* (F1) appears:

```cpp
StandardMenuOptions options;
options.tutorialDirectory = AppPaths::resourcesDir() / "tutorial";
StandardMenu menu(window, options);
```

An empty `tutorialDirectory` (default) leaves the item out. Open it from code, optionally on a chapter (e.g. first run):

```cpp
showTutorialWindow(window, AppPaths::resourcesDir() / "tutorial");
showTutorialWindow(window, AppPaths::resourcesDir() / "tutorial", "getting-started/first-steps");
```

There is one tutorial window: calling again raises the open one. It follows the language (reloads text on change) and remembers the contents pane width under `window.panes.tutorial`.

## Layout of the files

One folder per language, named like the language code. A language without a folder falls back to `en`.

```
resources/tutorial/
├── en/
│   ├── 01-getting-started/
│   │   ├── index.md
│   │   ├── 01-first-steps.md
│   │   └── 02-saving.md
│   ├── 02-tips.md
│   └── images/main-window.png
└── pl/ …
```

| Item | Becomes |
|------|---------|
| `*.md` file | a page |
| folder | a book (expandable) |
| `index.md` of a folder | the book's own page; without it a generated list of its pages |
| anything else, `.hidden` names | ignored; a folder without pages (`images/`) does not show |

- Entries sort by file name. A prefix like `01-` only sets the order and is not part of the id (use two digits).
- The chapter id is the path without prefixes and extension: `01-getting-started/02-saving.md` → `getting-started/saving`. It is what `showTutorialWindow()` and links use.
- The title is the first heading; without one it is made from the file name.
- Files are UTF-8.

`stapik::tutorial::loadTutorial(directory, languageCode)` returns the `Tutorial` tree (chapters, `find`, `next`, `previous`) with no GTK — also used by tests. `findLanguageDirectory()` implements the fallback.

## Supported Markdown

| Syntax | Result |
|--------|--------|
| `#` … `######` | headings (first three levels differ in size) |
| blank line | ends a paragraph; lines of a paragraph are joined |
| `-`, `*`, `+`, `1.` | list items; two spaces of indent per nesting level |
| `> text` | quote (good for tips) |
| fenced ``` block | code, shown as is |
| `![alt](images/x.png)` | image alone on a line; path relative to the file |
| `---` | separator |
| `**bold**`, `*italic*`, `` `code` `` | inline styles; `\*` for a literal marker |
| `[text](https://…)` | web link (`http`, `https`, `mailto`) opened in the browser |
| `[text](#getting-started/saving)` | link to another chapter by id |

**Not supported:** tables, HTML, `_italic_`, reference links. A missing image shows its description and logs a warning.

## Pieces

| Header | What it does |
|--------|--------------|
| `markdown/MarkdownParser.hpp` | `parseMarkdown()`, `parseInline()` — no GTK |
| `tutorial/TutorialLoader.hpp` | `loadTutorial()`, `findLanguageDirectory()` |
| `ui/widget/MarkdownView.hpp` | read-only view; `setDocument(doc, imageDirectory)`; `signalLinkActivated` |
| `ui/dialog/TutorialWindow.hpp` | `showTutorialWindow()` |

Translation keys of the window: `menu.help.tutorial`, `dialog.tutorial.title` (`{name}` = app name), `dialog.tutorial.contents`, `.previous`, `.next`, `.empty`.
