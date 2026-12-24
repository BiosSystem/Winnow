# Changelog

Document all notable Winnow changes in this file. Releases before 4.0.0 were published under the project's former name, WinSwift.

Follow [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Releases archive page under `docs/releases/`. (#145)
- 23 more apps can be removed: Windows App and Surface, plus OEM software from Acer, ASUS (GlideX, ScreenXpert), HP (OMEN Gaming Hub), Lenovo (Smart Appearance), LG, MSI (MSI Center, MSI Center Pro) and Samsung (Bixby, Flow, Gallery, Notes, Quick Share, SmartThings and others). The OEM preset includes the new OEM apps. Names and descriptions follow upstream's, which match the names Windows shows.

### Changed

- The Spanish (es-ES) catalogue now translates all 115 features: label, tooltip, apply text and undo text. It covered 7 before, so a Spanish UI showed mostly English labels on the Tweaks tab and English progress text while applying. Windows' own Spanish names are used where they exist (Contenido destacado de Windows, Encontrar mi dispositivo, Vínculo móvil, Teclas especiales, Espacio aislado de Windows, Subsistema de Windows para Linux); product names without an established translation are kept (Click to Do, Drag Tray, Recall). The Tweaks tab dropdowns (group labels, tooltips and options) and the "No Change" option are translated as well: language catalogues gained an optional `UiGroups` section, keyed by group and by each option's English text, and the en-US copy is checked against Features.json so it cannot drift.
- Saved settings, logs and registry backups moved to `%LOCALAPPDATA%\Winnow` (`Config\LastUsedSettings.json`, `Logs\`, `Backups\`), so they survive the launcher and the standalone build deleting their run folder. The first run copies `LastUsedSettings.json` and the registry backups from the script folder and the old `%TEMP%\Winnow` folder; the old copies are left in place. Without `LOCALAPPDATA` (some deployment task sequences) they stay next to the script as before.
- "Disable Drag Tray" is retired. Microsoft removed Drop Tray (formerly Drag Tray) from Windows 11, starting with builds 26100.9168 and 26200.9168. The option is gone from the Tweaks tab and the defaults, and `-DisableDragTray` is skipped with a warning. It stays in the catalog, so undo and older registry backups that include it keep working.

### Fixed

- In Spanish, the description under the app removal scope dropdown kept saying apps would be removed for all users and from the Windows image, whichever scope was selected. The description was chosen by matching the dropdown text against English, and that text is translated. It now matches the item's name, and the current-user and target-user descriptions are translated too.
- Deferred winget uninstalls never ran. The RunOnce entry was `powershell.exe -EncodedCommand` with a Base64 command, 262 to 366 characters for every app in the catalog, and Windows does not run a RunOnce command longer than 260 characters. This affected the sign-in uninstall of user-scope winget apps, `-User` and `-Sysprep` winget removals, and the Edge uninstall scheduled for `-Sysprep`: each was reported as scheduled and then silently skipped. The entry now starts `winget.exe` directly with the app id as one quoted argument (at most 125 characters for the current catalog), and a command that would still be too long is refused instead of written. RunOnce values are not run through a shell, so characters such as `&` in an id stay literal.
- Feature switches given on the command line were applied whatever the Windows build, while the GUI and config import skip features a build does not support (for example `-DisableRecall` on Windows 10, or `-HideChat` on 24H2). They are now skipped with a warning naming the build range, and left out of the run summary and saved settings.
- A config file's deployment values were read with a `[bool]` cast, so a hand-written `"false"` switched `CreateRestorePoint` on and did not skip the Explorer restart. `true`/`false` as JSON or text (any case) and `1`/`0` are now read as booleans; anything else is ignored with a warning. The config window's summary and checkboxes read them the same way.
- MyASUS and Armoury Crate were never removed: their catalog entries used `B9ECED6F.MyASUS` and `B9ECED6F.ASUSArmouryCrate`, which match no installed package. They now use the published package names `B9ECED6F.ASUSPCAssistant` and `B9ECED6F.ArmouryCrate`; the old ids stay as second ids so saved selections that name them still resolve.
- A registry restore, including automatic rollback after a failed apply, stopped at the first key it could not restore and left every key after it unchanged. Each key is now restored on its own; the restore still reports failure, with a warning per key and one error listing every key that failed.
- PowerShell's common parameters (`-ErrorAction`, `-WarningAction`, `-OutVariable` and the rest) were taken for feature IDs: they were reported as unknown features, and passing one on its own skipped the GUI. They are now control parameters.
- The app list read during removal and a `-VerifyProfile` file were read in the ANSI code page, so a file saved as UTF-8 without a BOM lost its non-ASCII text. Both are read as UTF-8, like the rest of Winnow's JSON.

### Security

- Restoring a registry backup is stricter about what the file may do. Backups are saved in a folder the user can write without elevation and are restored elevated, so a changed or damaged file could do more than undo Winnow's changes:
  - A key snapshot without `Exists` was read as "did not exist" and the restore deleted the whole key. `Exists` must now be `true` or `false`.
  - "Did not exist" on a key that features only write values in (for example `Explorer\Advanced`) deleted the whole key tree. It now removes just those values, and the key only when nothing else is left in it. Keys a feature deletes outright keep the whole-tree restore.
  - A snapshot could carry sub-keys under a key that features capture without sub-keys, and restoring it rebuilt the whole tree. That is now rejected.
  - Values Windows runs as a program (shell `open\command` verbs, `RunOnce`, COM server and context menu handler registrations) had their data restored as is. Their data must now match what Winnow's own .reg files write; anything else is listed in a warning and restored only if the user confirms it. Automatic rollback after a failed apply restores from the copy held in memory instead of re-reading the file.
- The download launcher (`Scripts/Get.ps1`) verified nothing and ran Winnow elevated from `%TEMP%\Winnow`, a fixed folder the standard user controls and that the launcher reused between runs. It now downloads the release's `Winnow-v*.zip` asset and refuses to run it unless it matches the SHA-256 GitHub publishes for that asset (a release without the asset or its digest is refused; `-Dev` downloads the branch archive and says it cannot be verified). The elevated step copies the archive into a new folder under `%SystemRoot%\Temp` that only Administrators and SYSTEM can change, checks the copy against the hash taken right after the download, and unpacks and runs Winnow from there. The folder is removed after the run.
- The standalone build extracted into a locked folder inside the user's own `%TEMP%`, where a standard user can still rename the folder away and put another in its place. It now extracts under `%SystemRoot%\Temp`.

## [4.4.4] - 2026-10-17

### Fixed

- The Tweaks tab showed its feature labels, tooltips and category headers in English whatever the selected language. The language was applied to the feature table at startup, but the tab was built from a fresh, untranslated read of Features.json, and the category headers never went through the translation lookup at all. In Spanish the tab now shows the translated labels (for example "Desactivar Microsoft Copilot") and category names. Combo group labels and the "No Change" option are not translated by any catalogue yet.

## [4.4.3] - 2026-10-17

### Fixed

- In Spanish, the app selection window pushed the "Only show installed apps" checkbox off its left edge ("ar solo las aplicaciones instaladas"). The footer was a right-aligned row that overflowed to the left when the translated label was too long; it is now a grid where the label wraps in the free space. English renders exactly as before.

## [4.4.2] - 2026-10-17

### Fixed

- The Spanish home screen cut off the Custom Setup button label ("Configuración personalizada"). The two home buttons had a fixed width inside a fixed-width card; they now share a two-column grid with a minimum width and the card a minimum width, so both grow to fit the longer label and stay equal. English renders exactly as before.

## [4.4.1] - 2026-10-17

### Fixed

- Feature steps that run outside the registry import now count as failures when they fail, instead of the run finishing as "All changes have been applied successfully!" with exit code 0. This covers the telemetry scheduled tasks behind `DisableTelemetry`, the optional features behind `EnableWindowsSandbox` and `EnableWindowsSubsystemForLinux`, the start menu replacement (`ClearStart`, `ReplaceStart` and the all-users variants), and Microsoft Store search suggestions. A failed step is listed in the console summary, marked `Error` in the run summary (`FeaturesApplied`/`FeaturesUndone` and `ErrorCount`), counted in the GUI completion panel, and makes the run exit 1. It does not trigger rollback, the same as an app removal failure. A start menu file or Store database that could not be resolved for the user is now also a failure rather than a silent skip.
- A scheduled task lookup that failed for any reason (access denied, the ScheduledTasks module not loading) was reported as "task not found" and treated as fine. Only a genuinely missing task counts as done now.
- The start menu replacement and the Store search suggestion lock-down printed an error from a failed copy or ACL change and then reported success anyway.

## [4.4.0] - 2026-10-17

### Added

- "Disable AI features in Google Chrome" (`-DisableChromeAI`, category AI) sets Chrome's enterprise policies to block Gemini, AI Mode and its content and tab sharing, third-party AI chat in AI Mode, Help Me Write, AI history search, Tab Compare, Create Themes, DevTools AI, Talk to type, generative Autofill (including Find and Fill with Gemini), Chrome suggestions, and on-device AI model downloads. Each value was checked against Chromium's policy definitions: the policy that controls Find and Fill with Gemini is `AutofillGenAiSettings`, not the `FindAndFillWithGeminiSettings` name the upstream version uses (no such policy exists). Some policies only take effect from Chrome 150 or 151. Undo removes the policies.

### Fixed

- WinGet apps installed for a single user were never removed and were reported as failed. WinGet refuses to uninstall a user-scope package from an elevated context (`0x8A15007D`), and Winnow always runs elevated; the exit code was discarded, so the post-removal check just found the app still installed. Winnow now detects the refusal and schedules the uninstall to run at the next sign-in, in the user's own context: for the named or current user, or, for the default All users target, every existing profile plus the Default profile for accounts created later. Such apps are listed as deferred in the console summary, the run summary (`AppRemoval.DeferredToNextSignIn`) and the GUI completion panel instead of as failures. If scheduling fails for any profile the app is still reported as failed.
- "Disable AI features in Microsoft Edge" left the Copilot icon in the Edge toolbar on current Edge. It relied on `HubsSidebarEnabled`, but since Edge 141 the toolbar icon is controlled only by `Microsoft365CopilotChatIconEnabled`. The feature now also sets that policy to 0 (and its undo removes it). Like most of the feature's policies, it applies to work or school (Entra ID) Edge profiles.
- The download launcher (`Get.ps1`) rejected 19 parameters that `Winnow.ps1` accepts, including `-Preset`, `-DryRun`, `-Undo`, `-NoAutoRollback`, `-VerifyWatchdog`, `-EnableUpdateWatchdog`, the extended modules (`-EnablePerformanceTweaks`, `-EnableCompetitiveGaming` and the rest) and the software/unattend options. The launcher only forwards what its own param block declares, and these were added to `Winnow.ps1` without being mirrored. All are now forwarded, and a unit guard fails the build if the two param blocks ever disagree in name or type, or if a `Winnow.ps1` parameter is neither a feature, a control parameter, nor a switch `Winnow.ps1` handles itself (such a switch would be accepted and silently ignored).
- `-Undo` and `-SoftwareList` now accept a comma-separated list when Winnow is started with `powershell.exe -File`. Under `-File`, PowerShell binds `-Undo DisableTelemetry,DisableCopilot` to a `[string[]]` parameter as the single value `DisableTelemetry,DisableCopilot`, so `-Undo` rejected it as one unknown feature and exited, and `-SoftwareList` passed the joined text to winget as one package id. The README's own `-Undo` example failed this way. Both lists are now split on commas, trimmed, and empty entries dropped; separate values passed under `-Command` work as before.
- Applied-state reads compared binary (REG_BINARY) and multi-string (REG_MULTI_SZ) registry values as unordered sets, so a value holding the right elements in the wrong order counted as applied, and the GUI checkmark followed it. They now compare position by position.

## [4.3.1] - 2026-09-24

### Fixed

- Undoing "Disable Store search suggestions" failed with access denied. The undo removes the Everyone deny rule the feature puts on each user's `store.db` and then deletes the file, but the rule check was a `try` statement inside plain parentheses, which Windows PowerShell parses as a call to a command named `try`. It failed on every undo, the deny rule stayed, and deleting the file was then refused, so the feature could not be reverted through Winnow. Covered by `Test-StoreSearchSuggestions.ps1`, which runs the disable and undo against a real file.
- Two new build checks scan every script Winnow loads: one fails if a PowerShell keyword is being invoked as a command, the other if any call resolves to neither a Winnow function, a cmdlet, nor one of the external programs Winnow deliberately runs. The second is what found the bug above; the codebase has no other call to a missing command.

## [4.3.0] - 2026-09-23

### Added

- Extended AI purge now covers the AI features Microsoft added across the 24H2/25H2 cycle: Click to Do (`DisableClickToDo`), the agentic Settings search (`DisableSettingsAgent`), and the Paint AI features Cocreator, generative fill, and Image Creator (`DisableCocreator`, `DisableGenerativeFill`, `DisableImageCreator` under the Paint policy key). `DisableAIDataAnalysis` and `DisableClickToDo` are written in both HKLM and HKCU, matching their machine-and-user policy scope. The update watchdog re-asserts the two new machine-wide WindowsAI policies after an update. Registry paths and scopes are from the WindowsAI policy CSP. Not yet verified against a real 24H2/25H2 Copilot+ device; the values and rollback coverage are unit-tested.

### Fixed

- Block feature version upgrades now pins to the release the device is actually on. The `DisableFeatureUpdates` reg file hard-coded `TargetReleaseVersionInfo` to `24H2`, so on a 25H2 machine the pin named an older release than the one installed. The applied value is now written from the running `DisplayVersion` at apply time, and verification (and the GUI applied-state read) compare the pin against the current release instead of a fixed literal. Quality and security updates are unaffected, so this does not interfere with Known Issue Rollback, which rides on quality updates.
- `DisableTelemetryServices` failed on every apply. Its apply and undo functions live in `TelemetryServices.ps1`, which `Winnow.ps1` never loaded, so selecting the feature (it is part of the `privacy-max` preset) ended in "command not found" and an automatic rollback, and `-Undo DisableTelemetryServices` failed the same way. The file is now loaded, and a unit test fails the build if any script under `Scripts` is not dot-sourced by `Winnow.ps1` (the download launcher and the watchdog payload are excluded by design).
- The run summary was never written. `ExportRunSummary.ps1` was not loaded either, so the `Winnow_RunSummary_*.json` report in `%TEMP%` never appeared. It is now written at the end of every real apply and not for a dry run. After a rollback it reports the requested features as `RolledBack` (or `Unknown` if the rollback itself failed) instead of `Applied`, and it now counts registry import failures.
- `-VerifyWatchdog` reported a healthy watchdog as not installed. The watchdog's scheduled task folder was written as `\Winnow`, but `Get-ScheduledTask -TaskPath` only matches the stored form `\Winnow\`, so the health check never found the task and always exited `2`, and re-installing the watchdog never found the old task to replace. The task identity is now defined once, with the trailing backslash. The unit tests had mocked `Get-ScheduledTask` without a path filter, which is how this went unnoticed.
- The PowerShell registry writer no longer prints "The operation completed successfully" after it skipped writes that access restrictions blocked. It says how many settings were skipped and that they are not in effect. Skipping is unchanged: one protected key still does not fail the whole feature.

### Testing

- The Windows Sandbox integration suite now runs end to end and passes, including the mutating rollback and watchdog tests that had never been run. Running it found the four fixes above. The suite's runner no longer overwrites the per-test results with a generic bootstrap error when a test fails, and the summary now lists failed setup blocks. The rollback contract tests inject a failure the backup phase can read but the apply cannot write (a key that denies subkey creation), restore the registry after each test so one test cannot skew the next, and match the product's current messages. New live tests cover re-installing the watchdog and the apply/undo round trip of a feature implemented in code.

## [4.2.3] - 2026-09-18

### Added

- `-RemoveDefenderGamingExclusions` reverses `-AddDefenderGamingExclusions`. The gaming exclusions could be added but not removed through Winnow, which was out of step with the tool's reversibility. Both operations now share one path list (`Get-DefenderGamingExclusionPaths`) so they cannot drift, and the remove clears every path even if the game directory no longer exists.

### Security

- Pass the winget package id to the software installer as a discrete argument instead of interpolating it into one command line. A crafted id containing a double quote could otherwise have injected extra winget flags. No caller feeds an untrusted id today (the list is the curated default or the user's own selection), so this is defense-in-depth that removes the injection surface. Covered by `Test-SoftwareInstaller.ps1`.

## [4.2.2] - 2026-09-18

### Fixed

- Escape the embedded Winnow config path in the generated `autounattend.xml`. `ComputerName` and the local admin name were XML-escaped, but the config path was interpolated raw, so a legal path containing `&`, `<`, or `>` produced a malformed unattend file that Windows Setup silently rejects. All three user-supplied values are now escaped.

## [4.2.1] - 2026-09-18

### Fixed

- The PowerShell registry writer (used to apply reg files into a mounted user hive under `-Sysprep`/`-User`, and as the fallback when `reg import` fails) now applies `qword`, `hex(2)` (REG_EXPAND_SZ), and `hex(7)` (REG_MULTI_SZ) values instead of throwing "Unsupported value type". The reg-file parser and the applied-state verifier already handled all three; only the writer was out of step, so a future reg file using one of those types would have failed to apply through that path.
- Unload the target user's registry hive reliably. When a `-Sysprep` or per-user run (apply, verification, or restore-to-another-user) read or wrote the mounted hive through the registry provider, lingering .NET `RegistryKey` handles kept the hive open, so `reg unload` failed and the code only warned while the hive stayed mounted, which can lock the profile. The unload now forces a garbage collection to release those handles and retries once, and only warns if it still cannot unload.

### Added

- Mutating integration tests (Windows Sandbox only) for the two paths that were previously only unit-tested with mocks: Scope B module registry rollback (`ModuleRegistryRollback.Tests.ps1`, capture and restore against the real registry with type preservation) and the update watchdog (`WatchdogEnforcement.Tests.ps1`, real install, directory lockdown, integrity check, live policy re-assertion, and tamper detection). They run under `-Mutating` and are excluded from CI.

## [4.2.0] - 2026-09-17

### Added

- Full-module rollback Scope B: a failed apply now also reverts the imperative registry writes the SecurityHardening, ExtendedAIPurge, and GamingMode modules make (RDP policy, TLS 1.0/1.1, AutoRun, Windows Script Host, the AI and Copilot policies, the gaming tweaks, and the per-interface Nagle values), not just the non-registry state. Each module declares its write targets as data (`Get-<Module>RegistryTargets`), the pre-apply value and type of every target is snapshotted, and rollback writes the original back or removes a value the module created. One-way operations (Recall component removal) and the powercfg power-plan change remain reported as not restored. A drift-guard test asserts every `Set-ItemProperty` name in each module is declared by its target provider.
- Wired `Test-ModuleRollback.ps1` and `Test-ConfigConsistency.ps1` into the CI unit-test workflow; both existed but were not being run.

- The update watchdog now mirrors its security-relevant lines to the Windows event log (source `Winnow`, `Application` log, registered at install): an integrity failure as an Error (event ID `2000`) and a corrected drift as a Warning (event ID `1000`). A tamper attempt against a SYSTEM control is now auditable and SIEM-collectable, not only in a local text file the same attacker could edit. Falls back to the text log if the source cannot be registered.
- `-VerifyWatchdog` prints a read-only health report for the update watchdog: whether the task is registered, whether the payload still matches the hash recorded at install, whether the payload directory is still locked down, and when it last ran. Exits `0` when healthy and `2` when degraded or not installed, so a fail-closed watchdog that quietly refused to run is now visible to a scheduled check or monitoring script.

### Changed

- Made the telemetry block durable against CDN IP rotation. It previously created firewall rules from each domain's resolved IPs and only wrote a HOSTS `0.0.0.0` entry when DNS failed, so once the telemetry endpoints rotated to new addresses the IP rules stopped matching. Now every domain is sinkholed in HOSTS (IP-independent) as the primary layer, with the firewall rules kept as an additive second layer for hardcoded-IP traffic. Extracted `New-WinnowTelemetryHostsContent` as a pure, unit-tested composer so re-applying stays idempotent and never stacks duplicate blocks.
- Reworked the update watchdog so it re-asserts the whole privacy policy floor instead of only the `AllowTelemetry` policy and the `DiagTrack` service. It now also re-applies the Copilot, Recall, Windows AI, generative fill, cross-device clipboard, ink workspace, and OneDrive sync policies, the `dmwappushservice` service, and the CEIP telemetry scheduled tasks, touching only the ones that have drifted. The floor is limited to machine-wide `HKLM` policy keys because a SYSTEM task has no user context.

### Security

- Closed a local privilege-escalation path in the standalone build. It extracted its payload to a per-user `%TEMP%` directory and ran Winnow from there before Winnow self-elevated, so the elevated run read its roughly hundred dot-sourced scripts from a directory the standard user could still overwrite between extraction and execution. The standalone now elevates first and extracts to a fresh directory locked to Administrators and SYSTEM (inheritance off, named with a full GUID). `Tests/Unit/Test-StandaloneWrapper.ps1` builds the artifact and asserts the elevate-before-extract ordering and the locked-directory ACL.
- Hardened the watchdog against tampering, since its scheduled task runs the payload as SYSTEM. `%ProgramData%\Winnow` now gets a protected ACL (SYSTEM and Administrators Full Control, standard users read and execute, inheritance off), re-applied on every run, which closes the local privilege-escalation path where a non-admin could replace a script a SYSTEM task executes. The payload's SHA256 is recorded under an admin-only `HKLM` key at install and re-checked before each run; a payload that does not match refuses to enforce and logs a warning, and missing or unreadable state fails closed. The payload ships as `Scripts/Watchdog/WatchdogPayload.ps1` with unit coverage for the ACL, the integrity check, and the drift-only enforcement. The end-to-end path against a real Windows update is still only exercisable in a live environment.

## [4.1.0] - 2026-09-13

### Added

- Full-module rollback (Scope A). Automatic rollback now also reverts the reversible non-registry state that module features change - service start types, Winnow's telemetry firewall rules and HOSTS block, disabled scheduled tasks, and the SMB1 optional feature - captured before the apply and restored on failure alongside the registry backup. One-way operations (Recall component removal, app removal, Edge removal) and the modules' imperative registry writes are reported as not restored rather than silently left in place.
- Reject structurally inconsistent import configurations before applying them (`Test-ConfigConsistency`), wired into both the CLI and GUI import paths.

## [4.0.1] - 2026-09-13

### Fixed

- Read the three app-list JSON loaders (`LoadAppPresetsFromJson`, `LoadAppsDetailsFromJson`, `LoadAppsFromFile`) as UTF-8 instead of the OS ANSI codepage, matching the main JSON loader. Latent today because `Apps.json` is ASCII, but it prevents an accented app name from being corrupted later.

### Changed

- Replaced the generic hero image with an SVG wordmark banner and refreshed the README header (tests and Windows 11 badges, differentiators-first intro, no marketing filler). Documentation and branding only.

This patch brings the released artifact in line with `master`; 4.0.0 was tagged before these two changes merged. No behaviour change from 4.0.0 beyond the encoding fix above.

## [4.0.0] - 2026-09-11

### Changed

- Renamed the project from WinSwift to Winnow. The repository, the entry script (`Winnow.ps1`), the standalone build (`Winnow-Standalone.ps1`), the `WINNOW_VERSION` constant, the GUI title bar and About dialog, the installer one-liner, and all documentation now use the new name. The old `BiosSystem/WinSwift` repository URL redirects to `BiosSystem/Winnow`, and the release assets are now `Winnow-Standalone.ps1` and `Winnow-v4.0.0.zip`.
- Rebrand only. No feature behaviour changed; the 3.5.0 functionality carries over unchanged. The major version reflects that the repository, entry-point, and asset names moved, which is a breaking change for anything referencing the old paths.

## [3.5.0] - 2026-09-09

### Added

- Localization framework. Feature text, categories, and the GUI chrome are read from per-language catalogues under `Config/Languages`, with per-key fallback to en-US and then to `Features.json`.
- Spanish (es-ES) translation, including the window chrome, with correct accents.
- Preset library under `Config/Presets`. A preset names a set of switches and is validated before the run starts: an unknown switch, a duplicate, or two values from one mutually exclusive group is rejected rather than silently applying nothing.
- `DisableSearchHistory` and `DisableSearchHighlights` are now wired to real registry changes; both switches previously did nothing.
- The extended AI purge removes the Recall optional component where present, instead of only setting the disable policies.

### Changed

- The Update Watchdog (`-EnableUpdateWatchdog`) now triggers on the Windows Update install events and re-applies the telemetry settings an update most often resets, instead of running a daily check that only warned. It re-asserts the `AllowTelemetry` policy and the `DiagTrack` service.
- Copilot is removed through the Appx/DISM path rather than WinGet, so the app-list removal works when WinGet is broken or absent.
- The extended gaming, ads, software-install, and watchdog modules run only after a clean apply, and a restore point is forced before the competitive-gaming module.
- Registry backups are read as UTF-8 so accented profile paths round-trip.

### Fixed

- A run reported success when app removals or features failed. App-removal failures are now counted and surfaced in the CLI, the GUI completion screen, the run summary, and the exit code; unverifiable removals are flagged rather than assumed to have worked. A skipped rollback or any surviving failure now exits non-zero.
- `-WhatIf` made real changes for the watchdog and Defender-exclusion steps, which were gated on `-DryRun` only.
- `-ForceRemoveEdge` was declared but never invoked; the switch now runs the force-remove.
- The Edge force-remove treated the 24H2/25H2 uninstaller block (exit code 532) as a generic warning and could report success while Edge stayed installed. It now reports the block explicitly and verifies Edge is gone before claiming success.
- The app-removal scope selection and the Ctrl+F shortcut were dropped under a translated UI because they matched on English text that localization rewrites.
- Eight features threw in `-Sysprep`/`-User` mode, and every undo file failed there, because the resolver only looked under `Regfiles\Sysprep`. It now falls back to the root file, and the four HKCU tweaks that were missing a Sysprep variant now ship one.
- Corrected stale documentation: undo counts, the watchdog description, and the upstream-parity claims in `UPSTREAM.md`.

### Known limitations

- The hardware-dependent paths have not been executed on a real 24H2/25H2 machine: automatic rollback, the Edge exit-532 handling, Recall component removal, the watchdog event trigger, and a Sysprep pass against an offline hive. They are covered by source-level assertions, unit tests, and the resolver checks in CI.
- The es-ES layout has not had a visual pass; Spanish strings run longer than English, so some controls may need width adjustment.

## [3.4.0] - 2026-09-06

### Added

- Roll back registry changes automatically when the apply phase fails, restoring the backup taken before the run.
- Add `-NoAutoRollback` to keep a failed run in place for inspection.
- Add `-Undo` to select features for undo from the command line. Undo was previously reachable only from the GUI, so unattended deployments could apply changes but never revert them.
- Return exit code `3` when an apply failed and was rolled back, and `4` when the rollback itself failed.
- Record rollback outcome, reason, and backup path in the run summary.
- Add the `AppxAbsence`, `StartLayout`, and `EdgeRemoved` verification adapters, giving all 114 features a verification story.
- Add the `NotApplicable` verification status for entries that carry no persistent desired state.
- Add an integration test suite that runs WinSwift as a real process, tagged by what it can change on the host.
- Add a Windows Sandbox harness for the mutating tests that writes results back to the host.

### Changed

- Route verification through the adapter declared in `Features.json` instead of a hardcoded feature list.
- Skip undo work after a failed apply.
- Pass exact provisioned package names to the 24H2 DISM fallback.
- Advance the upstream reconciliation baseline to `6012b02`.

### Fixed

- Stop a non-elevated run from continuing past the administrator guard. `exit` inside a dot-sourced script does not terminate the caller, so every exit in the guard was inert and the run proceeded into the apply pipeline.
- Catch apply-phase exceptions so rollback is reachable. A missing `.reg` file threw and escaped the run entirely.
- Write the run summary at all. Its export was guarded on `$script:RunStartTime`, which nothing ever assigned.
- Accept empty collections in `Export-RunSummary`, which rejected apply-only and undo-only runs.
- Remove a duplicate 24H2 DISM fallback that re-ran the same removal without error handling.
- Harden `ForceRemoveEdge` with a `WhatIf` guard, exit-code checking, and per-path cleanup reporting.

## [3.3.0] - 2026-08-23

### Added

- Add desired-state verification with registry read-back and installed plus provisioned Appx checks.
- Add `-Verify` and `-VerifyProfile` for unattended compliance checks.
- Return exit code `2` for noncompliant, unsupported, or failed verification.
- Add metadata-driven verification adapters for gaming mode, extended AI purge, security hardening, and telemetry firewall state.
- Add static PowerShell parsing, duplicate-function detection, JSON validation, and PSScriptAnalyzer enforcement.
- Add Pester coverage for verification, custom feature routing, and startup safety contracts.
- Add `UPSTREAM.md` and `CREDITS.md` for upstream reconciliation and attribution.

### Changed

- Require Windows PowerShell 5.1 before loading Appx and system restore code.
- Quote UAC elevation arguments with Win32-safe escaping.
- Limit Mark-of-the-Web handling to marked PowerShell source files when Group Policy overrides execution policy.
- Warn on domain-joined systems and return nonzero exit codes for missing runtime files.
- Route verified custom modules through the unified feature execution engine.
- Expose every configured feature through a direct command-line parameter.
- Require a system restore point before gaming, extended AI purge, security hardening, or telemetry firewall changes.
- Direct single-file quick-start installations to the standalone release asset.
- Propagate the modular process exit code through the standalone wrapper.
- Quote bootstrap launcher arguments safely and propagate the child process exit code.
- Run unit and static validation on pushes to `master` and `dev`.

### Fixed

- Remove an undefined extended AI purge expression.
- Initialize runtime parameters before the update check.
- Repair the malformed WPF fallback warning.
- Replace a Windows PowerShell 5.1-incompatible update banner.
- Keep registry backup progress counts consistent when `-SkipRegistryBackup` is used.
- Correct malformed application JSON and invalid software-installer interpolation found during release stabilization.
- Remove duplicate feature function declarations that bypassed parser-only validation.

## [3.2.0] - 2026-08-14

### Added

- Add system restore enforcement before bulk app removal.
- Add Component-Based Servicing registry backup support.
- Add a DISM fallback for resistant Appx packages.
- Add explicit system-wide Copilot policy blocks.
- Add Windows 11 architecture discovery documentation.

### Changed

- Validate 144 application records and the complete standalone payload before publication.
- Remove 460 lines of duplicated function declarations from `Scripts/Features/InvokeChanges.ps1`.

### Fixed

- Correct the malformed Copilot `AppId` array in `Config/Apps.json`.
- Fix invalid variable interpolation in `Scripts/Features/SoftwareInstaller.ps1`.

## [3.1.0] - 2026-07-25

### Added

- Add Windows 11 24H2 and 25H2 AI controls for Photos, Clipboard, Microsoft 365, Outlook, and Narrator.
- Add telemetry service and scheduled-task controls.
- Add Advertising ID and voice activation controls.
- Add Windows Update driver and feature-update policies.
- Add Pester tests for feature metadata, applications, and registry files.
- Add JSON run summaries and unattended Windows setup generation.

### Changed

- Expand telemetry firewall and HOSTS fallback coverage.
- Modernize the modular feature architecture and release validation workflow.

## [3.0.0] - 2026-07-16

### Added

- Add the Windows Update watchdog scheduled task.
- Add telemetry firewall and HOSTS endpoint blocking.
- Add Defender gaming exclusions for common game libraries.

## [2.4.0] - 2026-07-11

### Added

- Add `autounattend.xml` generation with configurable output paths.

## [2.3.0] - 2026-07-11

### Added

- Add Winget software installation for a curated application list.
- Add reusable JSON preset profiles.
- Add dry-run execution through `-DryRun`.

## [2.2.0] - 2026-07-11

### Added

- Add competitive gaming mode with power, timer, scheduler, and optional Memory Integrity controls.
- Add Settings advertising suppression.
- Add deep Widgets removal and policy enforcement.
- Add automatic release update checks.

## [2.1.0] - 2026-07-11

### Added

- Add gaming and performance profiles.
- Add security hardening and extended AI purge modules.
- Add Windows advertising suppression.

### Fixed

- Replace the incompatible pipeline quick-run command with file-based execution.

## [2.0.0] - 2026-07-11

### Added

- Add the standalone source bundler.
- Add the AI and Copilot purge module.
- Add the WinSwift version constant and branch release model.
- Add project documentation, security policy, and contribution guidelines.

### Changed

- Rebrand the Win11Debloat fork as WinSwift while preserving upstream attribution.
- Modularize administrator checks and environment initialization.
- Redesign the WPF interface around a responsive two-column layout.

## [1.0.0] - 2026-07-04

### Added

- Create the WinSwift fork from [Raphire/Win11Debloat](https://github.com/Raphire/Win11Debloat).

[3.3.0]: https://github.com/BiosSystem/WinSwift/compare/v3.2.0...v3.3.0
[3.2.0]: https://github.com/BiosSystem/WinSwift/compare/v3.1.0...v3.2.0
[3.1.0]: https://github.com/BiosSystem/WinSwift/compare/v3.0.0...v3.1.0
[3.0.0]: https://github.com/BiosSystem/WinSwift/compare/v2.4.0...v3.0.0
[2.4.0]: https://github.com/BiosSystem/WinSwift/compare/v2.3.0...v2.4.0
[2.3.0]: https://github.com/BiosSystem/WinSwift/compare/v2.2.0...v2.3.0
[2.2.0]: https://github.com/BiosSystem/WinSwift/compare/v2.1.0...v2.2.0
[2.1.0]: https://github.com/BiosSystem/WinSwift/compare/v2.0.0...v2.1.0
[2.0.0]: https://github.com/BiosSystem/WinSwift/compare/v1.0.0...v2.0.0
[1.0.0]: https://github.com/BiosSystem/WinSwift/releases/tag/v1.0.0
