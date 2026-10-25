# HTTP Client

Headers: `stapik/http/*.hpp`. Namespace `stapik::http`.

`IHttpClient` sends one blocking HTTP request and returns the response. It is the **only** place that talks to libcurl, so everything built on it is testable without a network.

```cpp
stapik::http::Request request{
    .method  = stapik::http::Method::Put,
    .url     = "https://cloud.example/api/v1/documents/budget",
    .headers = { { "x-api-key", key } },
    .body    = stapik::http::toBytes(json.dump()),
    .timeout = std::chrono::seconds(8) };

const auto response = stapik::http::defaultHttpClient().send(request);
if (!response)
    showError(response.error().message);
```

## Behaviour

- **Any HTTP response is a success**, whatever its status. Only a request that got no response at all (connection, TLS, timeout, body above `maxResponseBytes`) is a `TransportError`, returned as a `Result` ([Core Utilities](Core-Utilities#results-and-errors)).
- **Three time limits** per request: `connectTimeout` (10 s), `stallTimeout` (30 s without data), `timeout` (30 s overall). `NO_TIMEOUT` removes the overall limit — used for large transfers such as asset uploads.
- `onProgress` receives bytes sent/received; `isCancelled` is polled during the transfer, and returning `true` aborts with a `TransportError` whose `cancelled` is set. Both run on the thread that called `send()`. The cloud clients fill `isCancelled` themselves (`task::cancellationCheck()`), so a request ends early when the `BackgroundTaskRunner` it runs on is destroyed ([Cloud Storage](Cloud-Storage#exceptions)).
- `Response::retryAfter` is the parsed `Retry-After` header (seconds or an HTTP date as a delay).
- Every thread keeps one libcurl handle and resets it after each request, so consecutive requests of a thread reuse the connection, the TLS session and the DNS answer; the requests of the shared background pool talk to the cloud over a few warm connections. A request made while the thread's handle is busy (from inside a progress callback) gets a handle of its own.
- `RequestBody` is `NoBody`, raw `Bytes` or one `MultipartFile`. `MultipartFile::content` is a `std::span` view: libcurl reads the upload straight from the caller's buffer instead of copying it, so the buffer has to stay alive until `send()` returns, and a recorded request must not outlive it.
- Headers: a `User-Agent` set on the request wins; otherwise `<internalName>/<version>` from `AppInfo` (`app::userAgentOf()`), or `stapik-common` before `AppContext` is initialized.

## Default client

`defaultHttpClient()` is libcurl with:

- protocols restricted to `http` and `https`,
- TLS 1.2 or newer,
- **no redirects**,
- wrapped in `RetryingHttpClient`: on **429 or 503** with a `Retry-After` ≤ 30 s it waits and retries, at most **2** times; otherwise the response is returned as is. The wait ends early with a cancelled `TransportError` when `isCancelled` says so. `RetryingHttpClient(inner, RetryPolicy{maxRetries, maxDelay})` can wrap any `IHttpClient`.

## Proxy

libcurl honours `http_proxy`, `https_proxy` and `all_proxy` on every platform. On Windows, when none is set, the Windows user proxy settings are used: PAC script or auto-detect, otherwise the fixed per-scheme proxy with its bypass list (`<local>` has no libcurl equivalent and is ignored). NTLM and Negotiate proxies authenticate as the current Windows user. The answer is cached for a minute per host. Code: `SystemProxy`, `ProxyList`, `CurlProxy`.

## Where it is used

`CloudStorageClient`, `CloudAssetClient`, `checkConnection()` and `createCloudStorage()` take an `IHttpClient` as their **last** argument; the update checker uses the same client. In tests pass `FakeHttpClient` (`tests/support/FakeHttpClient.hpp`): queue answers with `respondWith()` / `failWith()` and read what was sent from `requests`.

## Certificates

On Windows the system certificate store is used, plus `etc/ssl/certs/ca-bundle.crt` next to the executable. On Linux the system CA store.
