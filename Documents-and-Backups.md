# Documents and Backups

Headers: `stapik/document/*.hpp`, `stapik/ui/dialog/RestoreBackupDialog.hpp`.

`DocumentFile<T>` stores one application document as a versioned JSON file: atomic save, schema migration, rotating backups and quarantine of damaged files.

## Your document type

```cpp
template<typename D>
concept PersistableDocument = requires(const D& d, const nlohmann::json& j) {
    { d.toJson() }       -> std::same_as<nlohmann::json>;
    { D::fromJson(j) }   -> std::same_as<D>;
};
```

`fromJson` should throw on invalid content; `DocumentFile` turns that into `LoadStatus::Corrupted`.

```cpp
stapik::document::DocumentFile<Budget> file(path, /*currentSchemaVersion*/ 3);
// or with migrations:
stapik::document::SchemaMigrator migrator(3);
migrator.addStep(1, [](nlohmann::json& j) { /* v1 → v2 */ })
        .addStep(2, [](nlohmann::json& j) { /* v2 → v3 */ });
stapik::document::DocumentFile<Budget> file(path, std::move(migrator) /*, clock */);
```

## API

| Call | Result | Notes |
|------|--------|-------|
| `load()` | `LoadResult<T>` | reads the managed file; a corrupted file is **quarantined** |
| `save(doc)` | `FileResult` | atomic; rotates backups first |
| `exportTo(doc, path)` / `importFrom(path)` | `FileResult` / `LoadResult<T>` | any path; `importFrom` never moves files |
| `serialize(doc)` / `deserialize(text, origin)` | `std::string` / `LoadResult<T>` | the file text without touching disk (used by [archives](Application-Archive) |
| `listBackups()` | `std::vector<BackupInfo>` | newest first |
| `loadBackup(info)` | `LoadResult<T>` | like `importFrom` |
| `setBackupCount(n)` | | default 1; 0 turns backups off |

`LoadResult<T>` = `{ status, std::optional<T> document, bool migrated, int fileVersion }`.

`LoadStatus`: `Loaded`, `Missing`, `Corrupted`, `NewerVersion` (file written by a newer app — not opened), `MigrationFailed`.

`SchemaMigrator::migrate()` reports `UpToDate`, `Migrated`, `FromNewerVersion`, `MissingStep`, `StepFailed`.

## File on disk

```json
{ "schemaVersion": 3, "document": { … output of toJson() … } }
```

Written with `writeFileAtomically` ([Storage and Files](Storage-and-Files)), indented, with a trailing newline. A file **without** the envelope (an older, unversioned format) is read as a bare document: version 0 if a migration step from 0 is registered, otherwise the current version.

A file that is not valid JSON, or whose content fails `fromJson`, is renamed by `load()` to `<file>.corrupt-<timestamp>` (`-2`, `-3`, … if that name is taken; see `quarantineFile` in [Storage and Files](Storage-and-Files#quarantine--quarantinefile)) so it is never overwritten (`NewerVersion` and `MigrationFailed` files are left in place). The time shown for a backup is the modification time of the backup file.

## Backups

Before every save the current file is copied: `<file>.bak` (newest), `<file>.bak.2`, … up to `setBackupCount()`. A file that is not valid JSON is never copied, so a broken file cannot push a good backup out. The date of a backup is when its contents were saved, not when it was copied.

### Restoring

```cpp
showRestoreBackupDialog(*this, m_documentFile.listBackups(),
    [this](const stapik::document::BackupInfo& backup)
{
    const auto result = m_documentFile.loadBackup(backup);
    if (result.status != stapik::document::LoadStatus::Loaded) { /* message */ return; }

    replaceDocument(*result.document);
    if (const auto saved = m_documentFile.save(*result.document); !saved)
        showMessageDialog(*this, ..., saved.error().message());
});
```

`showRestoreBackupDialog` lets the user pick by date/time (a message if there are none). A damaged backup is reported as `Corrupted` and stays where it is; an older schema is migrated. Saving the restored document makes the previous file the newest backup, so a restore can be undone the same way.

The menu item belongs to the app; the shared label is `menu.file.restoreBackup`:

```cpp
standardMenu.addToMenu(StandardMenu::Target::File, [](Gio::Menu& menu) {
    menu.append(LocaleManager::instance().translate("menu.file.restoreBackup"), "win.restoreBackup");
});
```
