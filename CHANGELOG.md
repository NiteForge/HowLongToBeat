# Changelog

All notable changes to **HowLongToBeat Reforged** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- **Reforged Edition (`v4.0.0`)**: Forked and modernized under **NiteForge** (`HowLongToBeat Reforged`, MIT License, preserving original Extension ID `playnite-howlongtobeat-plugin` and full attribution to `Lacro59`).
- **Modern SDK-Style Build & CI**: Converted `HowLongToBeat.csproj` to SDK-style `net462`, added `build.ps1`, `.github/workflows/build.yml`, `CONTRIBUTORS.md`, `.github/FUNDING.yml`, and NiteForge branding assets.

### Fixed
- **HLTB Auth Init Decompression, Single-Flight Lock, UA Binding & 2× Search Deduplication**: Enabled `AutomaticDecompression = GZip | Deflate` and `UseCookies = false` on the shared search `HttpClientHandler`, added a single-flight `SemaphoreSlim` lock + consecutive-failure backoff + diagnostic logging on `GetAuthToken()`, removed conflicting `User-Agent`/`Referer` overrides in `ApiSearch` so `POST /api/search/site` matches the exact `User-Agent` bound into `x-auth-token`, and changed `SearchTwoMethod` to compare normalized names case-insensitively (`OrdinalIgnoreCase`) to cut redundant API calls in half.
- **HLTB Search Auth Init & 3× Faster Rate Limit**: Fixed duplicate `Referer` header and updated `User-Agent` to modern Chrome 135 on `httpClient` so `/api/search/site/init` returns JSON instead of HTML (`JsonReaderException`), guarded against non-JSON responses, extended token cache TTL to 5 minutes, and raised default rate limit from `2 req/s` to `6 req/s` (burst 10).
- **Settings Auth Status Not Updating After Login**: Ensured `SubscribeAuthEvents()` is wired on `ExecuteAuthenticate()`, triggered `RefreshAuthStateAsync()` after `Login()` closes, fired `LoginCompleted` once post-login `GetUserId()` finishes, and switched `PropertyChanged` UI updates to non-blocking `Dispatcher.BeginInvoke`.
- **Non-Blocking Search Auto-Trigger**: Replaced `Thread.Sleep(300)` + synchronous `Dispatcher.Invoke` in `HowLongToBeatSelect` with `Task.Delay(300)` + `Dispatcher.BeginInvoke` guarded by `IsLoaded` to prevent UI deadlocks when closing the dialog early.
