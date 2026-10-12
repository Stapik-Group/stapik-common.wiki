# Application Archive

Headers: `stapik/archive/*.hpp`.

One ZIP file with everything an application keeps: the document, the settings and the cloud files (assets). To the user it is a single operation — *Back up the whole application…* and *Restore the whole application…*.

Shared labels: `menu.file.exportArchive`, `menu.file.importArchive`, and `dialog.archive.import.*` for the confirmation before a restore. The menu items belong to the app (as with [backups](Documents-and-Backups)).

## Contents

| Entry | Content |
|-------|---------|
| `manifest.json` | format, application name and version, creation date, list of assets |
| `document.json` | text of the document file (with its schema version) |
| `settings.json` | text of the settings file; absent if the app has none |
| `assets/<file name>` | one entry per asset of the cloud storage |

The cloud connection (address and API key) is **not** archived: an archive can be passed around without leaking it, and a restore on another machine keeps that machine's connection.

## Backing up

```cpp
const stapik::archive::AppArchiveContext context{
    .appName    = "budgeting",
    .appVersion = APP_VERSION,
    .settings   = &settings,
    .assets     = cloudAssets.get()      // nullptr when not connected
};

const auto result = stapik::archive::exportAppArchive(m_documentFile, document, context, target);
if (!result) showMessageDialog(*this, ..., result.error().message());
```

- The document is written from memory, so unsaved changes are included.
- Assets are downloaded one by one — **run it on a `BackgroundTaskRunner`**.
- The archive appears under its final name only when complete (atomic write).
- A vanished asset, a file name that cannot be stored (`/`, `\`, control characters) or an unreachable cloud **fail the backup** instead of silently skipping files.

## Restoring

```cpp
const auto result = stapik::archive::importAppArchive(m_documentFile, source, context);
if (!result) { showMessageDialog(*this, ..., result.error().message()); return; }

replaceDocument(result->document);
m_themeSetting.reload();                       // every ObservableSetting
if (result->summary.assetsNotRestored > 0) { /* archive has files but no cloud connection */ }
```

The whole archive is read and validated first (manifest, application name, size and SHA-256 of every asset, CRC of every entry, document and settings). A damaged archive, one from another application (`WrongApplication`) or from a newer version (`Unsupported`) is refused **before anything changes**. Then, in order:

1. assets are uploaded; those already in the cloud with the same content are skipped, and cloud-only files are left alone — **a restore never deletes anything**;
2. the document is saved to its file; the previous file becomes a backup, so the restore can be taken back;
3. settings are replaced and saved. `summary.settingsRestored` tells whether that worked; the document is already restored at that point, so it is not reported as an error.

A failure in step 1 (network, a file refused as too big) leaves document and settings as they were; uploaded assets stay. Running the restore again continues where it stopped.

The returned document is already saved. `ObservableSetting` does not notice that the store was replaced — call `reload()` on each one ([Settings](Settings)).

## Lower level

- `writeAppArchive()` and `AppArchive` do the same without the document type: they carry the text of the document file (`DocumentFile::serialize()` / `deserialize()`).
- `ZipWriter` / `ZipReader` produce and read plain ZIP files, openable with any tool. Entries are deflated when that makes them smaller, otherwise stored. **Not supported:** ZIP64 (> 4 GiB or > 65534 files) and encrypted archives.
