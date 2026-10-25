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
| `CloudAuthRejectedException` / `CloudDecryptionException` / `CloudDocumentTooLargeException` | `AuthRejected` / `DecryptionFailed` / `DocumentTooLarge` (local kept, not retried) |
| any other `CloudStorageException` | `OfflineKeptLocal` |

**`pushLocalChange(local)`** uploads with `lastKnownCloudUpdate()` as the baseline. If the server answers with a conflict (HTTP 409) it returns its version; the coordinator retries **once** if the local content is still newer than the remote one. If the remote one is the newer, it accepts the server version → `LostRaceAcceptedServer`. If the local one is still newer but the retry was already used up (the cloud changed again during the upload), the local document is kept with the new baseline → `LostRaceKeptLocal`, and the scheduler sends it again. An empty conflict body is retried once, then reported as `RemoteUnreadable`.

### Outcomes

| `SyncState` | Meaning | Replaces local doc? | `SyncStatus` shown |
|-------------|---------|---------------------|--------------------|
| `Synchronized` | local and cloud agree | no (baseline updated) | `Idle` |
| `ServerWon` | cloud had newer content | **yes** | `Idle` |
| `LostRaceAcceptedServer` | someone else wrote meanwhile | **yes** | `Conflict` |
| `OfflineKeptLocal` | cloud unreachable | no | `Offline` |
| `LostRaceKeptLocal` | the cloud changed again during the upload, local is still newer | no (baseline updated) | `Syncing` (sent again) |
| `RemoteUnreadable` | cloud content cannot be parsed | no | `Error` |
| `AuthRejected` | the cloud answered 401 / 403: wrong, expired or insufficient API key | no | `Error` |
| `DecryptionFailed` | wrong passphrase or tampered data | no | `Error` |
| `DocumentTooLarge` | the cloud answered 413 for the document | no | `Error` |

`SyncOutcome<D>{ state, document, message, retryAfter, discardedLocalChange }` and `replacesLocal()`. `retryAfter` is set when the cloud asked to wait (rate limit); `discardedLocalChange` is set when the outcome replaces the local document although the user changed it while the job was running (a warning is logged), so the application can tell the user. Never overwrite the cloud with something you could not read: unreadable remote data is left alone. `AuthRejected`, `DecryptionFailed` and `DocumentTooLarge` are not retried: retrying cannot help until the user changes the key, passphrase or document.

`SyncStatus` = `Idle, Syncing, Offline, Conflict, Error`; helpers `syncStatusCssClass()` (`stapik-sync-*`) and `syncStatusKey()` (`sync.status.*` translation keys). The `StatusIndicator` widget renders it ([UI Overview](UI-Overview#widgets)).

## AsyncSyncScheduler

```cpp
AsyncSyncScheduler<Budget> scheduler(storage, AsyncSyncOptions{}, /*partition*/ std::nullopt);
scheduler.documentChanged(doc);   // debounced push (1500 ms)
scheduler.syncNow(doc);           // immediate resolve (connect / manual sync)
scheduler.flush();                // push pending work now, without waiting
scheduler.drain(3s);              // push pending work and wait for it (e.g. on exit)
scheduler.hasPendingWork();
scheduler.signalStatusChanged();  // SyncStatus
scheduler.signalOutcome();        // SyncOutcome<D>
```

`AsyncSyncOptions`: `debounceDelay` 1500 ms, `initialRetryDelay` 2000 ms, `maxRetryDelay` 300 000 ms (5 min).

- Edits are coalesced: a newer document replaces the queued one.
- Only one job runs at a time; a queued job is rebased onto the new baseline after a successful sync.
- Jobs run on the shared thread pool of at most four threads ([Core Utilities](Core-Utilities#background-tasks)): an idle scheduler holds no thread, and the jobs of many partitions wait for a free one.
- A job that fails with something other than a `CloudStorageException` is kept and retried with the same backoff, the status becomes `Error` and the failure is logged.
- `drain(timeout)` cancels the debounce and the retry timer, waits for the running job, then sends the queued one and waits for that too, all within one `timeout`. The outcome of this last send is **not** reported through the signals, since nothing is left to show it.
- Destroying the scheduler asks the running job to stop; the cloud clients end the request with `CloudRequestCancelledException` ([Cloud Storage](Cloud-Storage#exceptions)).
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
session.flushAndWait();                  // before quitting: sends and waits (at most 3 s)
session.disconnect();                    // forget the connection and the saved config
```

`CloudSessionHooks{ loadConfig, saveConfig, clearConfig, createStorage, expiryMonitor }` make the session testable; `defaultCloudSessionHooks(slotKey)` uses `CloudStorageConfigStorage` (including `clear()`) and `createCloudStorage()` (so [compression and E2E](Encryption-and-Compression) are applied automatically).

| Method | Purpose |
|--------|---------|
| `connectWith(config, doc)` | validate (`isConfigured`), persist, build storage, first sync; returns `false` if it could not activate |
| `disconnect()` | send what is pending, forget the connection, call `hooks.clearConfig` (the default hooks remove the saved config, the API key and the passphrase, so the next start does not connect again); local documents are not touched. Emits `Idle` when it was connected |
| `flushAndWait(timeout = DRAIN_TIMEOUT)` | `drain()` of the main scheduler and of every partition within one timeout (`DRAIN_TIMEOUT` = 3 s). Call it when the application closes: destroying the session cancels what is still running |
| `flush()` | start the pending pushes without waiting |
| `isConnected()`, `config()`, `status()`, `hasPendingWork()`, `trackedPartitionCount()` | state |
| `signalOutcome()` | every outcome (for messages) |

### Partitions

Independent named documents in the same slot, each with its own scheduler, baseline and status — for example **one per year**.

```cpp
session.loadPartition("2025", doc2025);          // first load: resolveOnConnect; no-op if loaded or busy
session.pushPartitionChange("2025", doc2025);
session.forgetPartition("2025");                 // mark as not loaded (reload on next loadPartition); frees its scheduler once nothing is left to send
session.fetchAvailableYears();                   // background listing
session.signalAvailableYears().connect([](const std::optional<std::vector<int>>& years) { ... });
session.signalPartitionReplaced(); signalPartitionBaselineChanged(); signalPartitionStatusChanged(); signalPartitionOutcome();
```

`partitionKeyForYear(2025)` → `"2025"`, `yearFromPartitionKey("2025")` → `2025` (exactly four digits, else `nullopt`). `PartitionedSyncService<D>` is the synchronous equivalent for tools and tests (`resolve`, `resolveIfNotLoaded`, `push`, `availablePartitions`, `availableYears`).

## Connecting and disconnecting

A new connection (`connectWith()`, `connectPartitionsOnly()`) and `disconnect()` first send what is still pending to the storage they leave, waiting at most `DRAIN_TIMEOUT`. What could not be sent in that time stays in the local document, which the sync reconciles with the cloud on the next connection.

## Testing

`tests/support/` has `FakeCloudStorage`, `FakeClock`, `SyncTestDocument` and `MainLoopPump` (drives GLib's main loop so the scheduler's callbacks run in a test). Use ThreadSanitizer for scheduler changes ([Quality and Testing](Quality-and-Testing)).
