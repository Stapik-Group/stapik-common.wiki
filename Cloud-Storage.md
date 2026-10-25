# Cloud Storage

Headers: `stapik/cloud/*.hpp`. Most types are in the **global namespace** (`ICloudStorage`, `CloudStorageClient`, `CloudStorageConfig`, `CloudDocument`, …); asset types and decorators are in `stapik::cloud`.

Stapik Cloud is a small HTTP API with *slots*. The library talks to it through two abstractions, so sync logic can be tested against fakes.

## Connection config

```cpp
CloudStorageConfig config{ .apiUrl = url, .apiKey = key, .encryptionPassphrase = passphrase };
config.isConfigured();          // url and key set
config.isEndToEndEncrypted();   // passphrase set
config.secretsUnreadable;       // the secret store could not be read when the config was loaded
config.urlStatus();             // ApiUrlStatus: Empty | Invalid | Insecure (http://) | Secure (https://)
```

`normalizedApiUrl()` trims whitespace and trailing `/`. Plain `http://` is **allowed** but logged as a warning every time a client is created (the API key and documents would travel unencrypted), and the connect dialog shows a hint. Persistence: [Storage and Files](Storage-and-Files#cloud-connection-config--cloudstorageconfigstorage).

`checkConnection(config, http)` → `Result<void, ConnectionError>` with `ConnectionErrorKind` `Unreachable`, `InvalidApiKey`, `UnexpectedStatus` (+ `httpStatus`, `detail`); used by the connect dialog.

## ICloudStorage — documents

A *document* is JSON content plus the server's `updatedAt`.

| Method | Contract |
|--------|----------|
| `loadDocument()` | `std::nullopt` if it does not exist or storage is not configured; failures → `CloudStorageException` |
| `saveDocument(json, clientLastKnownUpdate)` | `CloudWriteResult{ document, conflict }`; `conflict == true` means the server rejected the write (HTTP 409) and returned **its newer version** in `document` |
| `listPartitions()` | all partitions except the main document → `CloudPartitionInfo{ partition, sizeBytes, contentHash, updatedAt }` |
| `loadPartition(name)` | `nullopt` if missing |
| `savePartition(name, json, baseline)` | creates on first write; same conflict contract |
| `deletePartition(name)` | `false` if nothing to delete |

Partitions are independent named documents in the same slot (for example one per archived year), each with its own content, version and conflict handling. Storages without partition support throw `CloudStorageException` from all four partition calls (default implementation).

`CloudStorageClient(config, slotKey, httpClient = defaultHttpClient())` is the HTTP implementation (8 s request timeout). It polls `task::isCancellationRequested()` during a request, so a request made on a `BackgroundTaskRunner` ends early when the runner is destroyed ([Core Utilities](Core-Utilities#background-tasks)). Helper `CloudPartitionProtocol` builds URLs (`encodePathSegment`, `partitionsUrl`, `partitionUrl`) and parses the list.

### Decorator stack

`createCloudStorage(config, slotKey, http)` assembles:

```
CompressedCloudStorage ─► EncryptedCloudStorage (only with a passphrase) ─► CloudStorageClient
```

Each decorator derives from `TransformingCloudStorage`, which applies `seal()` on writes and `open()` on reads to the main document and to every partition. See [Encryption and Compression](Encryption-and-Compression).

## IAssetStorage — binary files

A `BINARY_COLLECTION` slot (`/api/v1/assets/<slotKey>`). Same address and API key as documents, different slot.

| Method | Contract |
|--------|----------|
| `listAssets()` | `AssetInfo{ filename, mimeType, sizeBytes, checksumSha256, updatedAt }`; empty when the slot is missing or unconfigured |
| `downloadAsset(name)` | bytes or `nullopt` |
| `uploadAsset(name, mime, bytes[, hooks])` | overwrites an existing name; returns the new `AssetInfo` |
| `deleteAsset(name)` | `false` if nothing to delete |

`AssetUploadHooks{ onProgress, isCancelled }` run on the calling thread; `isCancelled` is also true when the `BackgroundTaskRunner` the upload runs on is destroyed. Exceptions (all `CloudStorageException`): `AssetTooLargeException` (HTTP 413 — retrying can never succeed), `AssetTransferCancelledException`, plain `CloudStorageException` for network/protocol errors including a key without write permission. **Asset files are not encrypted.**

- A file of 32 MiB or more is uploaded in 8 MiB chunks (`AssetChunking` changes both numbers); an interrupted chunk is found out by asking the cloud for the offset and sent again, at most three interruptions in a row. A cancelled or failed upload is aborted in the cloud, except one stopped by a long `CloudRateLimitedException`: that upload is kept, and uploading the same file again continues from the offset the cloud reports (or starts anew when the cloud no longer has it).
- Downloads are limited to 64 MiB. A slot that accepts larger files needs its `AssetSizeLimit` passed to `CloudAssetClient`: the limit is then the larger of the two, so every file that could be uploaded can be downloaded and backed up. A file above the limit fails with "The response is larger than the limit of N bytes".
- `CloudAssetClient(config, slotKey, http)` — HTTP implementation; uploads use `NO_TIMEOUT`. The constructor's last arguments are `AssetChunking`, an `ApiKeyExpiryMonitor` and an `AssetSizeLimit` (the limit of the slot). `CloudAssetProtocol` builds URLs, parses lists / metadata and computes `sha256Hex`.
- `SizeWarningAssetStorage(inner, AssetSizeLimit{maxBytes, warnPercent = 90}, handler)` reports a file that is *near* or *over* the limit just before upload. It never blocks: the server stays the authority.
- `AssetSizeLimit::assess(size)` → `Within`, `NearLimit`, `OverLimit` (`maxBytes <= 0` = unknown limit → always `Within`).

### Asset cache

`AssetCache(directory)` keeps downloaded assets by SHA-256: `find(info)`, `store(info, bytes)` (keeps nothing if the checksum mismatches or the write fails), `fetch(storage, info)` (cache first, download on a miss), `retainOnly(assets)` (drop entries no longer listed).

## Exceptions

| Type | Meaning |
|------|---------|
| `CloudStorageException` | network / protocol / unsupported operation |
| `CloudDecryptionException` | wrong passphrase, tampered or unsupported data |
| `CloudAuthRejectedException` | the cloud answered 401 or 403: the API key is wrong, expired or lacks permission |
| `CloudDocumentTooLargeException` | the cloud answered 413 for a document |
| `CloudRequestCancelledException` | the request was cancelled because its `BackgroundTaskRunner` is being destroyed |
| `CloudRateLimitedException` | HTTP 429 with a wait too long to be waited out in place |
| `AssetTooLargeException`, `AssetTransferCancelledException` | asset-specific |

Sync catches `CloudStorageException`: the permanent failures (`CloudAuthRejectedException`, `CloudDecryptionException`, `CloudDocumentTooLargeException`) become their own outcomes, everything else an *offline* outcome — see [Cloud Sync](Cloud-Sync).
