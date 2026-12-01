# Architecture

`ai-usagebar-win` is a Windows system-tray app that shows AI plan usage at a
glance. It is a thin WPF wrapper around the Rust CLI `ai-usagebar`: it runs the
CLI, parses its JSON and renders it. It never calls provider APIs and never
handles credentials beyond passing API keys to the CLI. How to build, release and
change it safely lives in [CLAUDE.md](./CLAUDE.md).

## Bird's eye view

```mermaid
flowchart LR
    Poller -- "CliProcess.RunAsync('usage --json')" --> CLI[ai-usagebar CLI]
    CLI -- stdout JSON --> Poller
    Poller -- "Updated(Config, UsageJsonRoot) on the UI thread" --> App
    App -- Renderer.Render --> Rendered
    Rendered -- "Severity, Tooltip, Percent" --> TrayService
    App -- "Toggle(Config, UsageJsonRoot)" --> PopupWindow
    PopupWindow -- Renderer.PopupModel --> PopupModel
    SettingsWindow -- Renderer.SettingsModel --> SettingsModel
    SettingsWindow -- "CliSettings: settings show / settings apply" --> CLI
    SettingsWindow -- "VersionInfo: --version" --> CLI
```

The app is tray-first: there is no main window. `App` wires one `Poller`, one
`TrayService` and the two windows on a single WPF dispatcher. Every launch of the
CLI, from the poller, the settings window and the version label alike, goes
through `CliProcess.RunAsync`, and the CLI binary itself is resolved by
`CliBinary`.

## Components

### App shell
- **What:** tray-first startup, single instance, first-run Start Menu shortcut,
  global exception logging.
- **Where:** `AiUsageBar/App.xaml.cs`, `AiUsageBar/App.xaml`.
- **Key names:** `InstanceMutexName`, `_showEvent`, `OnUpdated`, `OnTrayClicked`,
  `OpenSettings`.
- **Talks to:** `Poller` (subscribes to `Updated`), `Renderer.Render`,
  `TrayService.Update`, `PopupWindow.Toggle`, `ShortcutService`,
  `StartupService.RepairIfMoved`, `AppLog`. A second launch signals the running
  instance through a named event, which opens its popup.

### Poller
- **What:** background polling loop. Runs `usage --json`, parses it, and keeps
  the last good report.
- **Where:** `AiUsageBar/Services/Poller.cs`.
- **Key names:** `Poller`, `Updated`, `Start`, `TriggerRefresh`, `WithLastGood`,
  `CliTimeout`, `LastGoodLimit`, `ErrorRoot`.
- **Talks to:** `CliProcess` (process), `Config.Load` (refresh interval), and the
  UI thread through `Dispatcher.BeginInvoke`.
- **Details:** `CLAUDE.md` > "Gotchas", "Development helpers".

### CLI process runner
- **What:** the one process runner every CLI launch goes through. Always runs on
  the thread pool, drains stdout and stderr together, kills the whole tree on
  timeout.
- **Where:** `AiUsageBar/Services/CliProcess.cs`.
- **Key names:** `CliProcess`, `RunAsync`, `Result`.
- **Talks to:** `CliBinary.Executable` for the path to start.
- **Details:** `CLAUDE.md` > "Gotchas".

### Bundled CLI resolver
- **What:** resolves the CLI to run. Extracts the embedded `ai-usagebar.exe` to
  `%LOCALAPPDATA%\ai-usagebar-win\bin` on first use, otherwise falls back to the
  `ai-usagebar` command on `PATH`.
- **Where:** `AiUsageBar/Services/CliBinary.cs`.
- **Key names:** `CliBinary`, `Executable`, `Invalidate`.
- **Talks to:** the assembly's embedded resource `ai-usagebar.exe`, the file
  system.
- **Details:** `CLAUDE.md` > "Bundled CLI".

### Renderer
- **What:** turns the CLI JSON into the tray tooltip, the popup model and the
  settings model; decides which entries count and how severe the tray is.
- **Where:** `AiUsageBar/Services/Renderer.cs`.
- **Key names:** `Renderer`, `Render`, `Rendered`, `PopupModel`, `SettingsModel`,
  `ShouldShow`, `QuotaMetrics`, `GetWorstSeverity`, `VendorSlug`,
  `SupportedSchema`, `SeverityRules`.
- **Talks to:** nothing outside the process; pure transformation of
  `UsageJsonRoot` plus `Config`.
- **Details:** `CLAUDE.md` > "Gotchas", "Tracking the upstream CLI".

### JSON contract and view-models
- **What:** the C# shape of `ai-usagebar usage --json`, and the view-models the
  XAML binds to.
- **Where:** `AiUsageBar/Models/Interop.cs`, `AiUsageBar/Models/ViewModels.cs`.
- **Key names:** `UsageJsonRoot`, `UsageJsonEntry`, `UsageJsonMetric`,
  `UsageJsonSection`, `UsageJsonEntry.SystemId`, `RefreshError`, `PopupModel`,
  `VendorCard`, `SettingsModel`, `VendorSetting`.
- **Talks to:** checked against the live CLI by `scripts/check-cli-contract.ps1`.

### Tray
- **What:** the notification-area icon, its tooltip and click handling.
- **Where:** `AiUsageBar/Services/TrayService.cs`,
  `AiUsageBar/Services/TrayIconFactory.cs`.
- **Key names:** `TrayService`, `Init`, `Update`, `Clicked`, `TrayIconFactory.For`.
- **Talks to:** H.NotifyIcon.Wpf; queues tray callbacks onto the dispatcher.
- **Details:** `CLAUDE.md` > "Gotchas".

### Popup and settings windows
- **What:** frameless popup anchored above the taskbar; settings form for the
  primary vendor, API keys, refresh interval and start with Windows.
- **Where:** `AiUsageBar/Views/PopupWindow.xaml(.cs)`,
  `AiUsageBar/Views/SettingsWindow.xaml(.cs)`, converters in
  `AiUsageBar/Converters.cs`.
- **Key names:** `PopupWindow.Toggle`, `Anchor`, `CaptureAnchor`,
  `SettingsRequested`, `OnSave`, `LevelToBrushConverter`,
  `BoolToVisibilityConverter`.
- **Talks to:** `Renderer`, `CliSettings`, `VersionInfo`, `Config`,
  `StartupService`.

### Settings through the CLI
- **What:** wraps `ai-usagebar settings show` and `settings apply` (a JSON patch
  on stdin) for the primary vendor and API keys.
- **Where:** `AiUsageBar/Services/CliSettings.cs`.
- **Key names:** `CliSettings`, `LoadAsync`, `ApplyAsync`, `Snapshot`, `KeyChange`.
- **Talks to:** `CliProcess`.
- **Details:** `CLAUDE.md` > "Configuration", "Gotchas".

### App config
- **What:** TOML load and save for this app's own settings (`poll_seconds`).
- **Where:** `AiUsageBar/Services/Config.cs`.
- **Key names:** `Config`, `Load`, `Save`, `AppConfigPath`, `DefaultPath`,
  `TryReadTable`, `UiConfig`.
- **Talks to:** `%APPDATA%\ai-usagebar-win\settings.toml` (owned here) and reads
  `%APPDATA%\ai-usagebar\config\config.toml` (owned by the CLI).
- **Details:** `CLAUDE.md` > "Configuration".

### Support services
- **What:** local log, version info, Windows integration.
- **Where:** `AiUsageBar/Services/AppLog.cs`, `VersionInfo.cs`,
  `StartupService.cs`, `ShortcutService.cs`, `NativeMethods.cs`.
- **Key names:** `AppLog.Error`, `AppLog.Scrub`, `VersionInfo.App`,
  `VersionInfo.CliAsync`, `StartupService.SetEnabled`,
  `ShortcutService.EnsureStartMenuShortcut`, `NativeMethods`.
- **Talks to:** `%LOCALAPPDATA%\ai-usagebar-win\logs\app.log`, the HKCU Run key,
  the Start Menu, Win32 (cursor position, DPI), and `CliProcess` for
  `--version`.
- **Details:** `CLAUDE.md` > "Version reporting", "Development helpers".

### Tooling scripts
- **What:** release, upstream tracking, contract check, icon and screenshots.
- **Where:** `scripts/`, documented in `scripts/README.md`.
- **Key names:** `release.ps1`, `sync-upstream.ps1`, `check-cli-contract.ps1`,
  `generate-icon.py`, `capture-screenshots.ps1`, `demo-usage.json`.
- **Details:** `CLAUDE.md` > "Tracking the upstream CLI", "Versioning and release".

## Data flows

### Poll and render
1. `Poller` runs `usage --json` through `CliProcess.RunAsync`, off the UI thread.
2. It parses stdout first and judges the exit code second: a non-zero exit with
   a readable document is still a report.
3. Every failure path (binary missing, timeout, unparseable output, an exit code
   with nothing readable behind it) becomes a synthetic entry with id
   `UsageJsonEntry.SystemId` and status `error`. `Poller` never throws at the
   caller.
4. When a poll fails and the last good report is under 15 minutes old
   (`LastGoodLimit`), `WithLastGood` publishes that report instead, with
   `RefreshError` set; the popup shows it under an amber notice.
5. `Poller` raises `Updated(Config, UsageJsonRoot)` on the UI thread. `App`
   calls `Renderer.Render`, and `TrayService.Update` gets the `Rendered` result
   (severity, tooltip, percent).

### Open the popup
1. A tray click (or a second launch of the `.exe`) reaches `App`.
2. `PopupWindow.Toggle` captures an `Anchor` once, builds its model with
   `Renderer.PopupModel`, and places itself above the taskbar.

### Change settings
1. `SettingsWindow` shows itself first, then loads `CliSettings.LoadAsync`
   (`settings show`) and `VersionInfo.CliAsync` (`--version`) off the UI thread.
2. On save, `CliSettings.ApplyAsync` sends the primary vendor and key changes to
   `settings apply` on stdin; `Config.Save` writes `poll_seconds` to this app's
   own file; `StartupService.SetEnabled` updates the Run key.

### Release
1. A pushed `v*` tag (or a manual `workflow_dispatch`) starts `release.yml` on
   `windows-latest`.
2. It builds the CLI with `cargo install ai-usagebar --locked`, copies it to
   `AiUsageBar/Assets/ai-usagebar.exe` and runs `scripts/check-cli-contract.ps1`
   against it.
3. `dotnet publish` produces a self-contained single-file `win-x64` executable
   with the CLI embedded, attached to a GitHub Release whose notes are the
   version's `CHANGELOG.md` section plus the bundled CLI line.

## External integrations

- **`ai-usagebar` CLI** (Rust, crates.io): the only backend. Owned by
  `CliProcess` and `CliBinary`; contract in `Models/Interop.cs`. Its config file
  is `%APPDATA%\ai-usagebar\config\config.toml`.
- **GitHub Actions and Releases**: `ci.yml` builds on push to `master` and on
  PRs; `release.yml` publishes. No secrets beyond the workflow's own token.
- **Windows shell**: notification area (H.NotifyIcon.Wpf), HKCU Run key
  (`StartupService`), Start Menu shortcut (`ShortcutService`).

Development-only environment variables: `AIUSAGEBAR_WIN_FIXTURE`,
`AIUSAGEBAR_WIN_PIN_POPUP` (see `CLAUDE.md` > "Development helpers").

## Invariants and boundaries

- The app never calls a provider API; all usage data comes from the CLI.
- The CLI is started only through `CliProcess.RunAsync`, never anywhere else.
- Nothing that spawns a process runs on the UI thread.
- `Poller` never throws at its caller; failures surface as the `SystemId` entry.
- API keys reach the CLI only on stdin, never as an argument or in a log.
- The app writes only its own `settings.toml`; provider settings change only
  through `settings apply`. The single exception is `Config.Save` removing a
  legacy `poll_seconds` from the CLI's file.
- An unknown severity never reads as healthy (`SeverityRules.Parse` maps it to
  `Severity.Unknown`).
- `Renderer.ShouldShow` keeps unconfigured vendors out of the tray severity.

The reasons behind each of these are in `CLAUDE.md` > "Gotchas".

## Cross-cutting concerns

- **Config:** two TOML files, this app's and the CLI's (`CLAUDE.md` >
  "Configuration").
- **Logging:** `AppLog`, size-capped, scrubbed of secrets, at
  `%LOCALAPPDATA%\ai-usagebar-win\logs\app.log`.
- **Errors:** global handlers in `App.xaml.cs` log to `AppLog`; poll failures
  become a System Error card.
- **Threading:** one WPF dispatcher; CLI work on the thread pool; results return
  through `Dispatcher.BeginInvoke`.
- **Versioning:** `<Version>` in `AiUsageBar/AiUsageBar.csproj`, read by
  `VersionInfo` (`CLAUDE.md` > "Versioning and release").
- **Tests:** none, deliberately (`CLAUDE.md` > "Tests").

## Deploy topology

There is no server. The app runs on the user's Windows 10 2004 (19041) or later
machine as a single self-contained `.exe`. GitHub Actions (`windows-latest`)
builds it from a `v*` tag and publishes it as a GitHub Release asset; users
download it from there.

## Code map

```
AiUsageBar/
  App.xaml.cs              tray-first wiring, single instance, first-run shortcut
  Converters.cs            XAML value converters (severity to brush, etc.)
  Assets/
    app.ico                application icon
    ai-usagebar.exe        bundled CLI, written by release.yml, git-ignored
  Models/
    Interop.cs             JSON contract for `ai-usagebar usage --json`
    ViewModels.cs          popup and settings view-models bound by XAML
  Services/
    AppLog.cs              local log for crashes and failed polls, size-capped
    CliBinary.cs           resolves the bundled CLI, extracting it on first use
    CliProcess.cs          the one process runner every CLI launch goes through
    CliSettings.cs         `settings show` / `settings apply` (primary, API keys)
    Config.cs              TOML load/save for poll_seconds, this app's own file
    Poller.cs              background polling loop, keeps the last good report
    Renderer.cs            JSON to tooltip / popup / settings models
    VersionInfo.cs         this app's version and the CLI's, for the settings footer
    TrayIconFactory.cs     severity-tinted tray icon drawn in code
    TrayService.cs         H.NotifyIcon wrapper
    StartupService.cs      "Start with Windows" via the HKCU Run key
    ShortcutService.cs     Start Menu shortcut so Windows Search finds the app
    NativeMethods.cs       Win32 interop (cursor position, DPI)
  Views/
    PopupWindow.xaml       frameless popup anchored above the taskbar
    SettingsWindow.xaml    settings form
.github/workflows/
  ci.yml                   restore + build on push to master and on PRs
  release.yml              publish single-file .exe to a GitHub Release
scripts/
  README.md                how to run the tooling below, flags and prerequisites
  sync-upstream.ps1        detect a newer ai-usagebar and release the catch-up
  release.ps1              bump, commit, tag and push a release in one step
  check-cli-contract.ps1   verifies the installed CLI still matches Interop.cs
  generate-icon.py         draws Assets/app.ico (sparkle in a severity-banded ring)
  capture-screenshots.ps1  captures the windows, redraws the tray tooltip
  demo-usage.json          five-provider sample for AIUSAGEBAR_WIN_FIXTURE
  dotnet-install.ps1       stock Microsoft SDK installer, kept for convenience
```
