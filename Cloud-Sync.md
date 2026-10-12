# Cloud Sync

Headers: `stapik/sync/*.hpp`. Namespace `stapik::sync`. Everything here is a template over **your document type** and is independent of GTK except for the main-loop based scheduler.

## What your document must provide

```cpp
template<typename D>
concept SyncableDocument = document::PersistableDocument<D> && requires(const D& d) {
    { d.lastUpdate() }                       -> std::same_as<std::chrono::system_clock::time_point>;
    { d.lastKnownCloudUpdate() }             -> std::same_as<std::optional<std::chrono::system_clock::time_point>>;
    { d.withLastKnownCloudUpdate(time_point) } -> std::same_as<D>;
};
```

- `lastUpdate()` — when the **content** last changed (set by your app on every edit).
- `lastKnownCloudUpdate()` — the server's `updatedAt` from the last successful sync (the *baseline*). Persist it with the document.
- `withLastKnownCloudUpdate(t)` — copy with a new baseline.
- plus `toJson()` / `fromJson()` from [Documents and Backups](Documents-and-Backups).

## Layers

```
CloudSession<D>            ← what an app uses: config, connect, partitions, signals
 └ AsyncSyncScheduler<D>   ← debounce, background thread, retry with backoff
    └ SyncCoordinator<D>   ← the conflict logic (blocking, no threads)
       └ ICloudStorage     ← see Cloud Storage
```

## SyncCoordinator — the rules

Wire format: `SyncEnvelope{ lastUpdate, payload }` (`lastUpdate` is ISO-8601, see `Timestamp.hpp`). Times are compared **floored to whole seconds**.

**`resolveOnConnect(local)`** (first sync, "Sync now"):

| Cloud state | Result |
|-------------|--------|
| nothing / empty content | upload local → `Synchronized` |
| unreadable content | `RemoteUnreadable` (local kept) |
| remote content newer | adopt remote → `ServerWon` |
| same time | `Synchronized` (baseline updated) |
| local newer | upload (using the cloud's `updatedAt` as baseline) |
| `CloudStorageException` | `OfflineKeptLocal` |

**`pushLocalChange(local)`** uploads with `lastKnownCloudUpdate()` as the baseline. If the server answers with a conflict (HTTP 409) it returns its version; the coordinator retries **once** if the local content is still newer than the remote one, otherwise it accepts the server version → `LostRaceAcceptedServer`. An empty conflict body is retried once, then reported as `RemoteUnreadable`.

### Outcomes

| `SyncState` | Meaning | Replaces local doc? | `SyncStatus` shown |
|-------------|---------|---------------------|--------------------|
| `Synchronized` | local and cloud agree | no (baseline updated) | `Idle` |
| `ServerWon` | cloud had newer content | **yes** | `Idle` |
| `LostRaceAcceptedServer` | someone else wrote meanwhile | **yes** | `Conflict` |
| `OfflineKeptLocal` | cloud unreachable | no | `Offline` |
| `RemoteUnreadable` | cloud content cannot be parsed / decrypted | no | `Error` |

`SyncOutcome<D>{ state, document, message }` and `replacesLocal()`. Never overwrite the cloud with something you could not read: unreadable remote data is left alone.

`SyncStatus` = `Idle, Syncing, Offline, Conflict, Error`; helpers `syncStatusCssClass()` (`stapik-sync-*`) and `syncStatusKey()` (`sync.status.*` translation keys). The `StatusIndicator` widget renders it ([UI Overview](UI-Overview#widgets)).

## AsyncSyncScheduler

```cpp
AsyncSyncScheduler<Budget> scheduler(storage, AsyncSyncOptions{}, /*partition*/ std::nullopt);
scheduler.documentChanged(doc);   // debounced push (1500 ms)
scheduler.syncNow(doc);           // immediate resolve (connect / manual sync)
scheduler.flush();                // push pending work now (e.g. on exit)
scheduler.hasPendingWork();
scheduler.signalStatusChanged();  // SyncStatus
scheduler.signalOutcome();        // SyncOutcome<D>
```

`AsyncSyncOptions`: `debounceDelay` 1500 ms, `initialRetryDelay` 2000 ms, `maxRetryDelay` 300 000 ms (5 min).

- Edits are coalesced: a newer document replaces the queued one.
- Only one job runs at a time; a queued job is rebased onto the new baseline after a successful sync.
- On `OfflineKeptLocal` the job is re-queued and retried with **exponential backoff** (`backoffDelay`: initial, ×2 per consecutive failure, capped).
- After `ServerWon` / `LostRaceAcceptedServer` the queued push is dropped (the app replaces its document with the server's).
- Signals are delivered on the main thread. A completion that arrives after the scheduler was destroyed is dropped (see [Core Utilities](Core-Utilities#background-tasks)).

## CloudSession

The single object an app keeps. It owns the connection and one scheduler for the main document plus one per partition.

```cpp
CloudSession<Budget> session(stapik::sync::defaultCloudSessionHooks("budget"));   // loads saved config

session.signalDocumentReplaced().connect([&](const Budget& b) { replaceDocument(b); });
session.signalBaselineChanged().connect([&](auto t) { store baseline });
session.signalStatusChanged().connect([&](SyncStatus s) { indicator.setStatus(s); });

session.connectWith(config, document);   // saves config, activates, syncNow
session.pushChange(document);            // on every edit
session.syncNow(document);
session.flush();                         // before quitting
```

`CloudSessionHooks{ loadConfig, saveConfig, createStorage }` make the session testable; `defaultCloudSessionHooks(slotKey)` uses `CloudStorageConfigStorage` and `createCloudStorage()` (so [compression and E2E](Encryption-and-Compression) are applied automatically).

| Method | Purpose |
|--------|---------|
| `connectWith(config, doc)` | validate (`isConfigured`), persist, build storage, first sync; returns `false` if it could not activate |
| `isConnected()`, `config()`, `status()`, `hasPendingWork()` | state |
| `signalOutcome()` | every outcome (for messages) |

### Partitions

Independent named documents in the same slot, each with its own scheduler, baseline and status — for example **one per year**.

```cpp
session.loadPartition("2025", doc2025);          // first load: resolveOnConnect; no-op if loaded or busy
session.pushPartitionChange("2025", doc2025);
session.forgetPartition("2025");                 // mark as not loaded (reload on next loadPartition)
session.fetchAvailableYears();                   // background listing
session.signalAvailableYears().connect([](const std::optional<std::vector<int>>& years) { ... });
session.signalPartitionReplaced(); signalPartitionBaselineChanged(); signalPartitionStatusChanged(); signalPartitionOutcome();
```

`partitionKeyForYear(2025)` → `"2025"`, `yearFromPartitionKey("2025")` → `2025` (exactly four digits, else `nullopt`). `PartitionedSyncService<D>` is the synchronous equivalent for tools and tests (`resolve`, `resolveIfNotLoaded`, `push`, `availablePartitions`, `availableYears`).

## Testing

`tests/support/` has `FakeCloudStorage`, `FakeClock`, `SyncTestDocument` and `MainLoopPump` (drives GLib's main loop so the scheduler's callbacks run in a test). Use ThreadSanitizer for scheduler changes ([Quality and Testing](Quality-and-Testing)).
