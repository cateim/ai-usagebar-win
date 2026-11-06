# CLAUDE.md

Single source of truth for this repository. Read this before changing anything.

## Overview

`ai-usagebar-win` is a Windows system-tray app that shows AI plan usage at a
glance. It is a **thin wrapper** around the Rust CLI
[`ai-usagebar`](https://github.com/akitaonrails/ai-usagebar): the C# side runs
`ai-usagebar usage --json`, parses stdout, and renders it. It never calls
provider APIs and never handles credentials.

The project is a structural evolution of
[FranzoiDev/ai-usagebar-win](https://github.com/FranzoiDev/ai-usagebar-win).
The WPF UI was preserved; the internals were rewritten as the wrapper described
above.

## Tech stack

| Piece         | Version / notes                                          |
| ------------- | -------------------------------------------------------- |
| .NET          | 8 (`net8.0-windows10.0.19041.0`)                         |
| UI            | WPF, styled with WPF-UI 4.3.0 (Fluent, Mica, dark theme) |
| Tray icon     | H.NotifyIcon.Wpf 2.2.0                                   |
| Icon drawing  | System.Drawing.Common 9.0.0                              |
| Config format | TOML via Tomlyn 0.17.0                                   |
| Platforms     | `x64` and `arm64` (there is no `AnyCPU`)                 |
| Versioning    | CalVer, see below                                        |

## Architecture

```
Poller  ──runs──>  ai-usagebar usage --json  ──stdout──>  UsageJsonRoot
   │                                                           │
   └── raises Updated(Config, UsageJsonRoot) on the UI thread ─┘
                              │
                          Renderer
                              ├─> Rendered(Severity, Tooltip)  ─> TrayService
                              ├─> PopupModel                   ─> PopupWindow
                              └─> SettingsModel                ─> SettingsWindow
```

`Poller` never throws at the caller: every failure path (binary missing,
timeout, unparseable output, an exit code with nothing readable behind it) is
turned into a synthetic entry with id `UsageJsonEntry.SystemId` and status
`error`, so problems surface in the UI instead of disappearing. A non-zero exit
is not by itself such a failure: see the gotcha below. When a poll fails and the
last good report is under 15 minutes old, that report is published instead,
with `RefreshError` set, and the popup shows it under an amber notice.

Every launch of the CLI, from the poller, the settings window and the version
label alike, goes through `CliProcess.RunAsync`, which always runs on the thread
pool, drains both pipes together and kills the whole tree on timeout.

## Directory structure

```
AiUsageBar/
  App.xaml.cs              tray-first wiring, single instance, first-run shortcut
  Converters.cs            XAML value converters (severity to brush, etc.)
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

## Build and run

Always pass `-p:Platform=x64` (or `arm64`). The project declares those two
platforms only, and every command in CI and in the README specifies one.

```powershell
# Close a running instance first: it locks the .exe and the build fails with MSB3027.
Stop-Process -Name ai-usagebar-win -Force -ErrorAction SilentlyContinue

dotnet restore AiUsageBar.sln
dotnet build AiUsageBar/AiUsageBar.csproj -c Debug -p:Platform=x64

.\AiUsageBar\bin\x64\Debug\net8.0-windows10.0.19041.0\ai-usagebar-win.exe
```

`dotnet run` does not work here. It looks for the output under `bin\Debug\`,
while `Platform` puts it in `bin\x64\Debug\`, so it fails with "cannot find the
file". Run the produced `.exe` directly instead.

If the app then reports a missing .NET Desktop Runtime, the SDK was installed
privately (via `dotnet-install.ps1`) rather than by the official installer, and
the launcher cannot find it. Point it at the install once:

```powershell
[Environment]::SetEnvironmentVariable('DOTNET_ROOT', "$env:LOCALAPPDATA\Microsoft\dotnet", 'User')
```

This affects local builds only. Releases are published `--self-contained`, so
users never need a runtime installed.

Or open `AiUsageBar.sln` in Visual Studio, set the platform to x64, press F5.

For a local build you need `ai-usagebar` on `PATH` (`cargo install ai-usagebar`).
Local builds do not bundle the CLI, so `CliBinary` falls back to PATH. Without
it the app still starts and shows a "System Error" card explaining what failed.
Released builds need none of this: see "Bundled CLI" below.

`scripts/dotnet-install.ps1` is the stock Microsoft SDK installer kept for
convenience. CI does not use it (it uses `actions/setup-dotnet`).

## Development helpers

Two opt-in environment variables exist only to drive the UI into states that are
awkward to reach on demand. Neither has any effect unless set.

| Variable                   | Effect                                                                                                                                             |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `AIUSAGEBAR_WIN_FIXTURE`   | Path to a JSON file rendered instead of running the CLI. `scripts/demo-usage.json` holds the five-provider sample used for the README screenshots. |
| `AIUSAGEBAR_WIN_PIN_POPUP` | Set to `1` to stop the popup hiding on focus loss. Without it the popup cannot be screenshotted, since focusing a terminal dismisses it.           |

`scripts/capture-screenshots.ps1` captures the popup and settings windows and
redraws the tray tooltip (the shell owns that one, so it cannot be captured).
Launching the `.exe` a second time while one instance runs opens the running
instance's popup, which is how to show it without clicking the tray.

Failures nobody is watching (unhandled exceptions on any thread, failed polls,
a tray icon the shell refused) go to
`%LOCALAPPDATA%\ai-usagebar-win\logs\app.log`, capped at 256 KB with one rotated
copy. Read it first when a user reports a freeze or a crash. The settings
window's version tooltip shows the folder.

## Tests

There are none, deliberately. An empty `AiUsageBar.Tests` project was inherited
from the fork and never contained a single test, so it was removed along with
its solution entries and the CI `Test` step. If you reintroduce tests, note that
the app under test is a WPF assembly, so the test project needs `UseWPF`.

## Version reporting

The settings window prints both version numbers in its footer, opposite the
buttons: `App <CalVer>  ·  CLI <semver>`, with the resolved CLI path in the
tooltip. `Services/VersionInfo.cs` owns both.

They are shown together because they move independently. No release pins the
CLI, so two users on the same app version can be running different backends, and
a bug report naming only one of the two cannot be reproduced. The tooltip
distinguishes the third variable: whether the CLI came from the bundled copy in
`%LOCALAPPDATA%` or from `PATH`.

`App` is read from `AssemblyInformationalVersionAttribute`, which carries the
literal `<Version>` string rather than the four-part number .NET derives for
`AssemblyVersion`. The CLI's costs a process launch (`ai-usagebar --version`),
so it is fetched off the UI thread, together with the resolved path, and a
successful read is cached for the life of the process: the number cannot change
while the app runs, and reopening the window must not spawn again. A CLI that
cannot be run renders as `unavailable`, never as an exception, and that result
is not cached. The tooltip also names the log folder.

## Configuration

Two files, on purpose. A missing file or parse error falls back to defaults,
never an exception.

| Setting                                                 | File                                       | Owner        |
| ------------------------------------------------------- | ------------------------------------------ | ------------ |
| `poll_seconds` (refresh interval, default 60, floor 15) | `%APPDATA%\ai-usagebar-win\settings.toml`  | this app     |
| `[ui] primary` (vendor leading the tooltip and popup)   | `%APPDATA%\ai-usagebar\config\config.toml` | the Rust CLI |

Everything else in the CLI's file (providers, API keys, credentials) belongs to
the CLI. See `config.example.toml`.

## Bundled CLI

A released build embeds `ai-usagebar.exe`, so a downloaded executable works on a
clean machine with no Rust toolchain. The pieces:

- `release.yml` runs `cargo install ai-usagebar --locked` on the runner, copies
  the result to `AiUsageBar/Assets/ai-usagebar.exe`, and **runs the contract
  check against it**. A CLI that no longer matches `Interop.cs` fails the release
  instead of shipping a build that cannot read its own backend.
- The `.csproj` embeds that file _conditionally_ (`Exists(...)`), so local builds
  without it still compile.
- `CliBinary` extracts it to `%LOCALAPPDATA%\ai-usagebar-win\bin` on first use,
  re-extracting when the app version changes, and returns that path. **The
  bundled copy wins over PATH** so every user runs the CLI the release was tested
  with. With no resource embedded, it falls back to the `ai-usagebar` command.
- The binary is git-ignored. Never commit it.
- Redistribution is covered by `THIRD-PARTY-NOTICES.md` (the CLI is MIT).

The upstream version is **not pinned**: each release picks up whatever is current
on crates.io. That is a deliberate trade, chosen so upstream fixes arrive without
manual migration. The contract check is what makes it safe, and the release notes
record which CLI version each build shipped.

## Tracking the upstream CLI

Validated against **`ai-usagebar` 1.38.0** (2026-10-15). Upstream moves fast
(twenty-seven releases after 1.15.0, in five weeks), so treat
schema drift as expected rather than exceptional. Note the contract check covers
`usage --json` only: `CliSettings` also depends on the shape of `settings show`
and on `settings apply` accepting `schema_version`, `primary` and `keys`, where
each key entry is `{action: "set"|"clear", value}`. Re-check those by opening
the settings window after an upstream jump.

Contract changes since 1.15.0 that the app consumes:

| Since  | Change                                                                 | Where the app handles it            |
| ------ | ---------------------------------------------------------------------- | ----------------------------------- |
| 1.17.0 | top-level `schema_version: 1`, raised only for incompatible shapes     | `Renderer.Notice`, contract check   |
| 1.19.0 | metrics carry `group` (`"Breakdown"`, later `"Sessions"`)              | `Renderer.QuotaMetrics`, popup      |
| 1.20.2 | `usage` exits 0 whenever it printed a complete document                | `Poller` already parses first       |
| 1.21.0 | `primary` is an entry id (`anthropic@work`), not a vendor slug         | `Renderer.IsPrimary` via `VendorSlug` |
| 1.22.0 | metrics carry `headline: "percent"\|"value"`                           | `Renderer.MetricBar`                |
| 1.25.0 | Claude Code sessions listed as grouped rows in `metrics` (opt-in)      | `Renderer.QuotaMetrics`             |
| 1.36.0 | `entries` follow `[ui] overview_vendors`, also echoed at the top level | `Renderer.Ordered` keeps CLI order  |

Check whether the published app is behind upstream:

```powershell
pwsh -File scripts/sync-upstream.ps1
```

It compares three numbers: what crates.io publishes, what this machine has, and
what the last GitHub Release bundled (read back from the release notes, the only
record of it, since nothing pins the version). Add `-Release` to install the new
CLI, verify the contract against it, write the changelog entry and publish. A
failed contract check stops it before anything is committed.

**Any release is also a CLI catch-up.** Since nothing is pinned, a version cut
for an unrelated reason compiles the newest CLI and records it in its notes, so
`-Release` right afterwards would publish a version whose only stated change
already shipped. Run the script with no flags after publishing anything: when it
reports the app is up to date, there is nothing left to do. This is not
hypothetical, 2026.9.2 was cut that way and had to be thrown away unpushed.

`-Release` also **refuses to run while `[Unreleased]` has entries**, and it
checks that before the Rust build so a refusal never costs five minutes. The
reason: the release it cuts is described by a single line about the CLI bump, so
anything pending in `[Unreleased]` would ship inside that version undocumented,
and a published version does not get rewritten. Close the pending work into its
own release first, then run the catch-up. The HTML comment in the section is
ignored, so an untouched `[Unreleased]` counts as empty.

The steps it automates, if you need them by hand:

```powershell
cargo install ai-usagebar --force --locked
ai-usagebar --version
pwsh ./scripts/check-cli-contract.ps1
```

The check compares the live JSON against the fields in `Interop.cs`, the
severity strings in `SeverityRules.Parse`, and the section types `Renderer.cs`
handles. It exits non-zero when something the app depends on is gone.

Failure modes ranked by how they show up:

- **Loud and safe**: the command or its flags change. `Poller` catches it and
  renders a "System Error" card. Nothing to design around.
- **Silent**: a field is renamed. `System.Text.Json` ignores unknown fields and
  defaults missing ones, so the vendor renders as `ready` with no bars. This is
  what the contract script exists to catch.
- **Cosmetic**: a new vendor id appears. Nothing to do: the tooltip tag comes
  from the CLI's own `short_name`, and the first three letters of the id are
  only a fallback for a CLI too old to send one.

`usage --json` carries `schema_version` since 1.17.0, and upstream raises it only
for a shape older readers cannot handle. A value above `Renderer.SupportedSchema`
is shown as a warning in the popup and fails the contract check. Fields that are
renamed without a bump still slip through, so the script stays the real guard.

## Versioning and release

CalVer `YEAR.MONTH.REVISION`, month without a leading zero, revision restarting
at 1 whenever the year or month changes.

`<Version>` in `AiUsageBar/AiUsageBar.csproj` is the **single source of truth**.
`AssemblyVersion` and `FileVersion` derive from it, and `release.yml` reads it
to name the artifact and tag the release.

### Changelog

`CHANGELOG.md` follows [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/)
and is **persistent**: a notable change is written into `[Unreleased]` as it
lands, never reconstructed at release time.

- Only the six canonical section types, in this order: **Added, Changed,
  Deprecated, Removed, Fixed, Security**. The emoji prefix is decoration and
  must stay consistent with the Legend table at the bottom of the file. There is
  no `Performance` or `Documentation` type, those are `Changed`.
- Every version heading is `## [<version>] - <YYYY-MM-DD>` and needs a matching
  comparison link in the footer block. The bracket form is not cosmetic:
  `release.ps1` greps for `## [$next]` and `sync-upstream.ps1` inserts and
  matches on it. Reverting to a bare `## <version>` heading breaks both.
- Validate before reporting a changelog edit as done:

  ```powershell
  pwsh -File ~/.claude/skills/changelog/scripts/check-changelog.ps1
  ```

- `0.3.0` predates this repository, so its date is the fork point and its link
  points at the upstream project's releases page rather than a tag here.

### Release procedure

Use the script. It exists because every step below has been forgotten at least
once by hand:

```powershell
pwsh -File scripts/release.ps1 -Message "feat(ui): what changed"
pwsh -File scripts/release.ps1 -Message "..." -DryRun   # print, change nothing
```

The release notes are that version's section of `CHANGELOG.md`, then the bundled
CLI line, both written by the `release` workflow: never the notes GitHub generates
(`generate_release_notes`), which up to 2026.10.1 were only a comparison link
under the CLI line.

It refuses to run outside master, refuses to publish a version `CHANGELOG.md`
does not document, reuses a hand-made bump instead of skipping ahead, and asks
for the tag to be typed back before pushing. If you stop at that prompt, the
commit and tag stay local and it tells you how to push or undo them.

The manual sequence it replaces, for reference:

**A version bump is not done until the tag is pushed.** Bumping `<Version>` on
its own produces nothing anyone can download: the artifact exists only after the
tag triggers the workflow. Treat the four steps below as one unit.

1. Close the changelog: rename `## [Unreleased]` to
   `## [<version>] - <YYYY-MM-DD>`, open a fresh empty `[Unreleased]` above it,
   point the `[Unreleased]` footer link at the new tag and add the line for the
   version just cut.
2. Bump `<Version>` in `AiUsageBar/AiUsageBar.csproj` to the next CalVer value.
3. Commit both.
4. Tag and push, which triggers the `release` workflow:

   ```powershell
   git tag v<version>
   git push origin v<version>
   ```

Both lines in step 4 are required. `git tag` only creates the tag locally, and
`git push origin v<version>` is what publishes it. Pushing a tag that was never
created fails with `src refspec ... does not match any`.

**Standing order for agents:** whenever you bump the version, deliver the exact
`git tag` and `git push` commands in the same message as the bump, and state
plainly that the release is incomplete until they run. Never leave a bump in the
working tree without them, and never assume the tag step happened.

Alternative: run the `release` workflow manually from the Actions tab. It reads
`<Version>` and creates the tag itself. Use it only when no tag exists yet for
that version, since re-running it for an existing tag updates the current
release instead of creating a new one.

`release.yml` fails the run when a pushed tag disagrees with `<Version>`, so
never tag before the bump is committed.

To replace an already published version (same number, new binary), delete the
release and tag first, then recreate:

```powershell
gh release delete v<version> --yes --cleanup-tag
git tag -d v<version>            # only if it still exists locally
git tag v<version>
git push origin v<version>
```

## Conventions

- Default branch is `master`.
- Conventional Commits in English, lowercase title, body as a hyphen list with
  past-tense verbs.
- **No em dashes or en dashes anywhere**, including code comments and docs. Use
  a comma, colon, parentheses, or a new sentence.
- Comments explain _why_, not _what_. The existing comments carry the reasoning
  behind non-obvious decisions; preserve that when editing around them.
- Nullable reference types and implicit usings are enabled.

## Gotchas

**The CLI reports vendors the user never configured.** `usage --json` returns
every candidate vendor, and unconfigured ones come back with status `error`
("no API key", missing credential file). Since `GetWorstSeverity` maps any
non-`ready` status to `Critical`, rendering them all would pin the tray icon to
red permanently. `Renderer.ShouldShow` exists exactly to prevent that: it keeps
entries that are `ready`, the primary vendor (so a real outage still surfaces),
and the synthetic system entry. **Do not delete this filter.** It was removed
once by accident and had to be restored.

**Never write an app-only key into the CLI's config.** The CLI parses that file
with unknown top-level fields denied, so one stray key makes _every_ invocation
fail with a TOML parse error and the app shows nothing but a System Error. This
already happened once: `poll_seconds` was written there, so pressing Save in the
settings window bricked the CLI. Anything the CLI does not declare goes to
`Config.AppConfigPath()` instead. `Config.Save()` also removes the legacy
`poll_seconds` from the CLI file, repairing configs broken by older builds.

**An unrecognized severity must never read as healthy.** `SeverityRules.Parse`
maps an unknown string to `Severity.Unknown` (grey), not `Severity.Low` (green),
and both `GetWorstSeverity` and `Render` propagate a single `Unknown` instead of
letting a healthy sibling metric mask it. The reason: `Unknown` sorts below
`Low` in the enum, so a naive `Max()` would hide it. If the CLI renames a
severity level, the tray must say "no idea", never "all good" over a maxed-out
quota.

**A non-zero exit from the CLI does not mean there is no report.** `usage --json`
exits 1 when *every* vendor errored (`report_exit_code` in the CLI is "all
entries have an error"), which is exactly a fresh install with nothing signed in,
and it still prints a complete document naming what is wrong with each vendor.
`Poller` therefore parses stdout first and judges the exit code second. Reversing
that order threw the whole diagnosis away and rendered an empty
`Process exited with code 1:` card, and it also made `Renderer.NeedsSetup`
unreachable for every real user, since that path needs the per-vendor entries to
exist. It only ever fired under `AIUSAGEBAR_WIN_FIXTURE`, which is why the
first-run guidance looked fine in the screenshots for two releases.

**The CLI emits four section types: `metric`, `text`, `block`, `spacer`.** There
is no `fact`, and there never was. The app dispatched on one for several releases
while ignoring `text` and `block`, so every row that was not a quota bar was
dropped: vendors that report no bars at all (Grok, DeepSeek, Kilo) showed a name
over an empty card. `scripts/demo-usage.json` was written in the same invented
shape, which is why no screenshot ever revealed it. The contract check now
validates each type separately *and* runs the same assertions over the fixture,
so the fixture cannot drift from reality again.

**Never read one pipe to the end before touching the other.** `ReadToEnd()` on
stdout blocks until the child closes it, and a child that fills the untouched
stderr buffer (about 4 KB) blocks writing and never exits. Both sides then wait
forever, and a `WaitForExit(timeout)` placed after the reads cannot save it,
because it is never reached. This hung the entire UI thread, tray included, with
no exit but Task Manager. Start both readers, then wait. That logic now lives in
`CliProcess` alone, because three hand-written copies of it had drifted apart
(the version check was still reading the pipes one after the other). Never
start the CLI anywhere else.

**Nothing that spawns a process may run on the UI thread.** The tray icon, the
tooltip, the popup and both windows share one dispatcher, so a synchronous CLI
call anywhere freezes all of them. `CliProcess.RunAsync` always hops to the
thread pool, and that includes resolving `CliBinary.Executable`, which can
extract the bundled CLI. The settings window shows itself before it reads
anything.

**The CLI timeout must outlast the CLI's own.** `Poller.CliTimeout` is 60 s. The
CLI's HTTP client times out at 30 s per request and fetches vendors one after
another, so the old 10 s killed it mid-request during any slow provider or OAuth
token refresh, losing the whole report and possibly interrupting a token
rotation. The poll is off the UI thread and the previous report stays on screen,
so a long timeout costs nothing visible.

**H.NotifyIcon's defaults are wrong for this app, three times over.**

- `ForceCreate()` with no argument switches the whole process into Efficiency
  Mode: idle priority class, plus EcoQoS on Windows 11. Windows hands the idle
  class down to child processes, so the CLI ran at idle priority as well, and
  under CPU load the popup opened late and the CLI blew its timeout. That was
  the "freezing". Always `ForceCreate(enablesEfficiencyMode: false)`.
- The right-click command runs inside the native window procedure of
  H.NotifyIcon's message window, and the left-click command inside a synchronous
  `Dispatcher.Invoke(Action)` made from a `System.Threading.Timer` thread. An
  exception in either place bypasses `DispatcherUnhandledException` and kills
  the process. `TrayService` therefore only queues the work with
  `BeginInvoke`. Never do real work in a tray callback.
- Assigning `TaskbarIcon.Icon` disposes the previous `Icon`. The cache in
  `TrayIconFactory` survives that only because `Icon.FromHandle` does not own
  its handle, so that dispose is a no-op. Never build the cached icons with a
  constructor that owns the handle.

Creating the icon can also fail outright at logon, before Explorer's
notification area exists. `TrayService.Init` never throws and retries every 5
seconds; an exception there used to abort `OnStartup` before the poller started.

**The popup is placed once per opening.** `PopupWindow.Toggle` captures an
`Anchor` (cursor position, that monitor's work area, the taskbar edge) when the
popup opens, and every later `Refresh` places it against that same anchor. Never
read the cursor again while the popup is open: after a click on Refresh the
cursor sits on that button, and re-centring on it walked the popup sideways a
button's width on every click. That shipped in 2026.9.1 and went unnoticed until
2026.10, because a refresh that nobody clicked (the timer) leaves the cursor
wherever it was.

**Grouped metrics are not quota.** Since CLI 1.25.0, `metrics` also carries one
row per live Claude Code session (its context window, `group: "Sessions"`), and
SuperGrok files product slices under `group: "Breakdown"`. A session at 90% of
its context is not a quota at 90%, yet counting it painted the tray red while
every real quota sat at 29%. `Renderer.QuotaMetrics` lets grouped rows count only
when an entry has nothing else, the partition upstream applies in its own
frontends, and the popup draws them compactly under their heading.

**A failed poll keeps the last good report, for a while.** `Poller.WithLastGood`
republishes the previous report with `RefreshError` set for up to 15 minutes, and
the popup and tooltip say how old it is. Past that, the System Error card is
shown, since numbers that old would mislead. Do not drop the age from the UI:
stale numbers presented as current are worse than no numbers.

**Distinguish "no file" from "cannot read this file" before writing.** Falling
back to an empty table for both meant one unreadable moment (a hand-edited typo,
an antivirus holding the file) replaced the CLI's config, every stored API key
included, with two lines of `[ui]`. `Config.TryReadTable` returns false only for
the second case, and the write is skipped. Writes also go through a temp file and
a rename, so a crash mid-write cannot truncate a file full of credentials.

**Entry ids are not vendor slugs.** A named account is `anthropic@work` and a
custom provider is `custom:<id>`. `root.primary` is an entry id since CLI 1.21.0
(the first account of the configured vendor) but a bare vendor before that, and
the local config always holds a bare vendor. Comparing raw ids meant a user with
named accounts had no primary at all, so `ShouldShow` dropped an expired login on
the vendor they care about, and the tray went grey instead of red. Compare
through `Renderer.VendorSlug`, on both sides, which also keeps every account of
the primary vendor visible. `settings apply` takes a vendor, never an account id.

**The tooltip tag comes from the CLI's `short_name`.** It is unique per vendor
and the CLI validates uniqueness for custom providers too. The hardcoded table
that preceded it disagreed with the CLI for most vendors and collapsed every
custom provider into "cus". The truncation is kept only as a fallback for a CLI
old enough not to send the field.

**Publish flags live in the workflow, not the `.csproj`.** `SelfContained`,
`PublishSingleFile` and the RID are passed only on the `dotnet publish` command
line. Putting them in the `.csproj` would force a RID onto every `dotnet build`
and break it.

**The three flags that decide the download size** are `PublishReadyToRun`,
`EnableCompressionInSingleFile` and `SatelliteResourceLanguages`, and they only
make sense together. Measured on the 8.0.30 runtime packs:

| Build                                   |   Size |
| --------------------------------------- | -----: |
| plain self-contained single file        | 194 MB |
| plus ReadyToRun                         | 254 MB |
| plus compression and English-only       |  88 MB |

ReadyToRun precompiles the startup path and is what keeps the app from JITting
all of WPF on first launch; compression takes a little of that back at every
start and hands over 166 MB. The satellite languages are 15.5 MB of WPF error
strings in 13 languages this app never displays. `PublishTrimmed` is not an
option (unsupported for WPF), and `InvariantGlobalization` saves nothing on
Windows, where the runtime uses the OS copy of ICU rather than shipping
`icudt.dat`. Measure before changing any of them: `dotnet publish ... -o
"$env:TEMP\aub-test"` and read the size of the produced `.exe`.

**`Config.Save()` writes this app's file, not the CLI's.** It used to write
`[ui] primary` into the shared config through Tomlyn as well, which was both
redundant (`CliSettings.Apply` had already written it) and lossy: Tomlyn's model
API has no representation for a comment, so every Save stripped every comment
from a file the user had been told to hand-edit. The single exception left is
removing the legacy `poll_seconds`, and only when `Config.Load` actually saw it.

**Provider settings go through the CLI, not through Tomlyn.** `CliSettings`
wraps `ai-usagebar settings show` (non-secret metadata: `primary`,
`primary_choices`, and a `configured` flag per vendor) and `settings apply`
(a JSON patch on stdin). Two reasons it must stay that way: the CLI writes with
`toml_edit`, preserving comments and keys we know nothing about, and it validates
field names, so the app cannot brick the config the way a stray `poll_seconds`
once did. `Config.cs` still owns `poll_seconds`, which is ours alone.

**Never log or pass an API key as an argument.** Keys travel to the CLI only on
stdin, so they stay out of the process list. `settings show` never returns a key
value, only whether one exists, so the settings window cannot display existing
keys: a blank field means "unchanged", and clearing is an explicit action.

**Windows only.** WPF requires Windows 10 2004 (19041) or later. There is no
cross-platform build.
