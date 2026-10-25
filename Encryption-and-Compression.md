# Encryption and Compression

Headers: `stapik/crypto/PayloadCipher.hpp`, `stapik/cloud/EncryptedCloudStorage.hpp`, `stapik/cloud/CompressedCloudStorage.hpp`.

Both are transparent decorators created by `createCloudStorage()` — apps using [`CloudSession`](Cloud-Sync) need no changes.

## End-to-end encryption

When the cloud config has an `encryptionPassphrase`, documents are encrypted on the device before sending, so the server only stores an opaque blob. The user enters the passphrase in the connect dialog (optional field); it is kept in the secret store next to the API key.

```cpp
CloudStorageConfig config{ .apiUrl = url, .apiKey = key, .encryptionPassphrase = passphrase };
auto storage = stapik::cloud::createCloudStorage(config, "budget");
```

### What the server sees

| Visible to the server | Hidden from the server |
|-----------------------|------------------------|
| API key, slot key, partition names, sizes | document content |
| time of every write, number of partitions | `lastUpdate` of the document, titles, amounts, everything inside the payload |

### Blob format

```json
{ "format": "stapik-e2e", "version": 1, "salt": "...", "nonce": "...", "ciphertext": "..." }
```

- `version` tells what the decrypted bytes are: `1` is the JSON text of the document, `2` is a raw gzip stream (see [Compression](#compression)). The version is part of the authenticated data, so it cannot be switched without failing authentication. `PayloadCipher::encrypt(plaintext, context, PayloadEncoding)` writes either; `decryptPayload()` returns the bytes with their `PayloadEncoding` (`Text` or `GzipStream`), `decrypt()` accepts only `Text`.
- Key: **Argon2id** (libsodium `crypto_pwhash`, *interactive* limits) from the passphrase and the blob's `salt`.
- Payload: **XChaCha20-Poly1305** (AEAD). Any change to the blob, a wrong passphrase or a wrong context fails authentication.
- The slot key and the document/partition name are authenticated too (`EncryptedCloudStorage(inner, passphrase, scope)`), so the server cannot present the 2025 partition as 2024 or the main document as a partition.
- Keys are derived once per salt and cached, so a sync does not pay for Argon2 on every request.

### Where the secrets are kept

The API key and the passphrase live in the system secret store ([Storage and Files](Storage-and-Files#cloud-connection-config--cloudstorageconfigstorage)). When the store cannot be read, `CloudStorageConfigStorage::load()` sets `secretsUnreadable` and saving does not delete the stored secrets. Without a secret store the secrets stay in `config.json`, readable only by the user; `CloudStorageConfigStorage::secretsKeptInConfigFile(appName).any()` tells the application to warn about it after saving and in its settings.

### Behaviour to know about

- A failed decryption throws `CloudDecryptionException` (a `CloudStorageException`). Sync reports it like any cloud failure and **keeps the local document**; nothing is written back while loading fails.
- Data saved *before* the passphrase was set is accepted as it is, with a log warning, and becomes encrypted on the next write. Until then the server could have replaced it — the price of a painless switch-over.
- The passphrase **cannot be recovered**. Losing it means losing the cloud copy; the local document is unaffected.
- Changing the passphrase on one device re-encrypts the cloud copy on that device's next write; other devices cannot read it until given the same passphrase.
- Data written by a newer format version is rejected ("encrypted by a newer version of the application"). An application built with an older stapik-common reports `version` 2 that way. Only large documents are affected (small ones keep `version` 1), but update all devices before turning on encryption for a large document.
- Files sent through `CloudAssetClient` are **not** encrypted.

## Compression

`createCloudStorage()` puts a `CompressedCloudStorage` in front of every cloud storage. A document whose JSON text is at least **32 KiB** (`DEFAULT_THRESHOLD_BYTES`) is gzipped and sent as a small JSON blob; smaller documents are sent as they are.

```json
{ "format": "stapik-gzip", "version": 1, "data": "<base64 of the gzip stream>" }
```

- Compression runs **before** encryption (encrypted data does not compress). Stack: `Compressed → Encrypted (if passphrase) → Client`. When both are on, `EncryptedCloudStorage` takes the gzip stream out of the blob and encrypts it directly as `version` 2, and puts the blob back after decrypting, so the stream is base64 encoded once (about 1.33 times the gzip size) and not twice (about 1.78 times). `CompressedBlob.hpp` (`isCompressedBlob`, `compressedBlobOf`, `gzipStreamOf`) is the shared description of the blob.
- If the base64 blob would not be shorter than the text, the document is sent as it is.
- Partitions are handled like the main document.
- Reading accepts both forms, so older uncompressed data keeps loading. Decompression is capped at **256 MiB** (`MAX_DECOMPRESSED_BYTES`).
- Damaged data or an unknown version throws `CloudStorageException`, reported by sync like any cloud failure.
- **Compatibility:** an app built with an older stapik-common cannot read a compressed document and reports it unreadable — update all devices before relying on large documents.
