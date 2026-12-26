# Changelog

All notable changes to **HowLongToBeat Reforged** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- **Reforged Edition (`v4.0.0`)**: Forked and modernized under **NiteForge** (`HowLongToBeat Reforged`, MIT License, preserving original Extension ID `playnite-howlongtobeat-plugin` and full attribution to `Lacro59`).
- **Modern SDK-Style Build & CI**: Converted `HowLongToBeat.csproj` to SDK-style `net462`, added `build.ps1`, `.github/workflows/build.yml`, `CONTRIBUTORS.md`, `.github/FUNDING.yml`, and NiteForge branding assets.

### Fixed
- **Settings Auth Status Not Updating After Login**: Ensured `SubscribeAuthEvents()` is wired on `ExecuteAuthenticate()`, triggered `RefreshAuthStateAsync()` after `Login()` closes, fired `LoginCompleted` once post-login `GetUserId()` finishes, and switched `PropertyChanged` UI updates to non-blocking `Dispatcher.BeginInvoke`.
- **Non-Blocking Search Auto-Trigger**: Replaced `Thread.Sleep(300)` + synchronous `Dispatcher.Invoke` in `HowLongToBeatSelect` with `Task.Delay(300)` + `Dispatcher.BeginInvoke` guarded by `IsLoaded` to prevent UI deadlocks when closing the dialog early.
