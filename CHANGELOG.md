# Changelog

## 1.5.5 — unreleased

### Fix
- A multi-line string ending in a newline lost it. It is kept now.

## 1.5.4 — 2026-12-17

### Fix
- A multi-line string changed past its first line emitted nothing; one whose first line ended in `"` was cut there. Both are written whole now.
- An element added to a list whose name holds a space or a `'` gave a PlistBuddy `Add` that failed. The name is escaped now.
- An empty binary value emitted nothing. It is `-data ""` now.
- Deleting a key literally named `:name:N` gave a PlistBuddy `Delete :name:Nname`. Fixed.
- A tab or newline in a nested key or value, or in a default-app entry, could put text of its choosing after `-array` or `utiluti` on an emitted line. Such keys and values are skipped now.
- A value that changed type between two reads could be pasted bare after `-int`, `-float`, `-bool` or `-date`. It must have the shape of its type now.
- Run as root with a log path that was a symbolic link, the link's target was emptied and given to the console user. A link is no longer followed; the log goes to `/tmp`.
- A key whose name holds a space was lost when a dict or list of the same domain changed in the same write.
- A deleted key was not reported while a nested key of the same name remained.
- A list that lost one element and gained another in one write came out as two identical `-array` lines. One now.
- Run as root with `--log` in a folder another user can write, the log could be swapped for a link mid-session and the link's target written. The log is opened once now.
- Run as root, an `id`, `stat` or `defaults` placed first in the caller's `PATH` ran instead of the system one. `PATH` is fixed now.
- In ALL mode, a change made right after `You can now make your changes` was missed by the watchers (default apps, Bluetooth, time zone…). That line now waits until each has read its starting state.

### UX
- A nested key or value skipped for a tab or newline in it is now named in a NOTE, so the change is not lost without a word.

## 1.5.3 — 2026-11-12

### Feature
- `--exclude` (Jamf `$8`) starting with `+` adds to the built-in list: `+com.foo.*,com.bar`. Without the `+` it still replaces it.
- `--version` prints the version and exits.
- `--duration <seconds>` stops the watch by itself and exits 0, for a run nobody is there to stop. CLI only.

### Fix
- A date, a binary value (1 KB at most) or a multi-line string came out as nothing on macOS 27, and on any macOS with a dot in the key name. They are `-date`, `-data`, `-string` now.
- `'`, `"`, `\` or `$` in a key or value: PlistBuddy stopped on "Unclosed Quotes", a `Delete` hit the wrong key, a key was skipped, a list entry stayed. All escaped for their target now.
- A number rewritten as a string an instant later was pasted bare after `-int`/`-float`; an apostrophe in an app name broke the `# dockutil` lines. Both fixed.
- ALL mode could stop during its starting snapshot on a busy Mac, let an excluded domain reach the log, and print `Diff`/`Key:` twice under `--verbose`. Fixed.
- ALL mode announced a domain's first `-currentHost` write as "a new domain" (and the reverse). The NOTE names the new scope now.
- A `/` in the domain name made the log path a tree; without root the startup line named `/var/log`, not the real `/tmp` log. Both fixed.
- A root run no longer falls back to a fixed `/tmp` name for its abort trace or temp directory, which another user could pre-create.
- The ARD access line quotes the user name and drops a non-numeric bitmask; a `$UUID` in a real path stays literal outside `--mdm`.
- A plist path followed by two options (`/x.plist -v --log f`) was taken for a Jamf launch. It is read as a command line now.
- Deleting an entry from a list of dicts in a ByHost file now comes with the NOTE saying the path holds this Mac's UUID.

### Performance
- ALL mode at rest takes a fifth less CPU, for about 0.3 s more before a change shows: the hot domains are flushed every other cycle.

### Note
- README: `--exclude` without `+` replaces the built-in list, ALL mode needs no `sudo`, the log falls back to `/tmp`, `AssetCacheManagerUtil` and the menu bar NOTE are listed.
- CONTRIBUTING lists `### Note` among the CHANGELOG sections.

## 1.5.2 — 2026-10-26

### Fix
- Watching a single domain that exists only in ByHost (per-hardware) emitted nothing: the ByHost file was never found. It is watched now, with `-currentHost` commands.
- A list entry that reads as plist syntax, `(x)`, `{x}`, `<x>`, `$(x)`, was refused by `defaults -array` or written as a sub-list. It is quoted now; one with `"` or `\` no longer needs python3.
- An edit to a string list one level into a dict (any toolbar) came out as PlistBuddy lines by index: on a Mac whose list differs, neither list resulted. One `-dict-add` now, whole list.
- Any default app change asks the user to confirm, not only the browser's, and `utiluti` waits for that answer. The NOTE said browser only; it now comes with every change.
- Moving a menu bar icon on macOS 27 gave nothing, not even the layout NOTE: 27.0.1 keeps positions in a group container. It is watched now, for the NOTE.
- Stopping prefwatch just as it printed "You can now make your changes" could leave its watchers running (1 run in 6). The teardown is armed before the first watcher starts.

### Noise
- Electron's first-launch keys `AppleTextDirection`, `NSForceRightToLeftWritingDirection`, `NSTreatUnknownArgumentsAsOpen` (FortiClient, Slack, VS Code) are filtered; the global domain keeps them.
- FortiClient `<gateway>/certWarn` (an untrusted certificate accepted, pinned to its hash) is filtered: replayed, it would pre-trust that certificate on every Mac.

### Note
- `--fs-usage` (Jamf `$12`) is removed: the flag is accepted, ignored, and a NOTE says so. Polling sees the same writes at the same latency.
- CONTRIBUTING matches the script again: its 14 sections, a watcher added by one `_WATCHERS` line, Jamf `$11`, testing on macOS 15, 26 and 27.

## 1.5.1 — 2026-09-23

### Feature
- A list of strings that appears, gains or swaps an entry (a Spotlight category disabled) is emitted whole, `defaults write … -array …`, as its removal already was. No positional index.
- Bluetooth on/off emits `blueutil -p 0|1` first (runs on any Mac), then the `python3` line for targets that have the Command Line Tools.

### UX
- A NOTE is never folded mid-sentence: one sentence per line, and the seven sentences that used to fold are split into short ones.
- Every `-array` line on Spotlight's `EnabledPreferenceRules` says what it does: which categories it disables, or that an empty list shows every category again. The list reads backwards.

### Fix
- Swapping one entry of a list for another (a Spotlight category re-enabled, another disabled, in one pass) emitted a command that kept the old entry on the target. The whole list is emitted now.
- Removing a printer emptied its preset plist: a positional `Delete` of its `customPresetsInfo` entry came out, and the print-preset NOTE with it, as if a preset had changed. Neither now.
- A new key tree of two values (two Spotlight categories disabled by hand) carried the "first opening a settings pane" hedge. Four values or more now.
- Printer Sharing on a Mac with no `/etc/cups/cupsd.conf` at launch emitted nothing: the toggle creates the file, and the watcher was gated on it. Absent now reads as off.
- A deleted key came out as PlistBuddy, which running apps never see (a Control Center item stayed hidden). It is `defaults [-currentHost] delete` now, with no hardware UUID.
- Removing two entries of a list at once emitted one `-array` line per entry, each keeping the other: the target ended with the wrong list. One line now, the list as it stands.

### Noise
- `org.cups.PrintingPrefs LastUsedPrinters` (queue + network IP, rewritten on every job) is filtered; the filter named its sub-keys and never matched. `UseLastPrinter` stays.
- Music `LastPlaybackSessionIdentifier`, `videoWindow*`, `playbackIsFullscreen` and the `com.apple.mobileipod` now-playing restoration cache are filtered.
- `com.apple.GamePolicyAgent` (Game Mode's per-app metadata cache with access dates, installed-games blob) is filtered.
- `com.apple.commerce.knownclients` (App Store client blobs) is excluded, `com.apple.gms.*` availability keys mirrored into the global domain are filtered, `*.lastUpdated` is a timestamp.
- Siri's ChatGPT extension: `selectedLLMId` and `isEnabled` are kept; the enablement counter, provider blobs, metrics snapshot and `com.apple.anvil.*` rate-limit flags are filtered.
- AVKit's duration/remaining counter flag, written into every host app (Messages, QuickTime, QuickLook), is filtered.
- `com.apple.smb.server DOSCodePage` (locale-derived, not a setting) is filtered. `ServerDescription` stays.

### Note
- The script is laid out for reading: a table of contents in the header, titled sections, and each watcher (Touch ID, TCC, Bluetooth, …) as its own function in a WATCHERS section. No code changed.
- `--fs-usage` (Jamf `$12`) is deprecated: it still runs, says so at startup, and is removed in the next release. Three measurements saw nothing polling did not.
- The script's comments are down from 32 % to 14 % of its lines: each block keeps the measured fact, the rule and the trap, and drops the story of how it was found. No code changed.

## 1.5.0 — 2026-09-17

### Feature
- Network service order, DNS, search domains, proxies, TCP/IP method, service on/off → `networksetup`, by service name. The order keeps only the services `networksetup` lists, and names the rest.
- Wi-Fi on/off → `networksetup -setairportpower`; the raw `PowerEnabled` write is filtered.
- Network location → `scselect`; the raw `CurrentSet` UUID write is filtered, whether it comes as PlistBuddy or as a top-level `defaults write`.
- Shared folders → `sharing -a`/`-e`/`-r`.
- Time Machine "Back up automatically" and exclusions → `tmutil`; the raw writes are filtered, `AutoBackupInterval` too when it just follows the toggle.
- Touch ID → `bioutil`, both scopes; the user-scope line says it prompts for a password.
- Default printer → `lpoptions -d`, read from `~/.cups/lpoptions` (`lpstat -d` is localised).
- Startup sound → `sudo nvram StartupMute=…` (NVRAM, not a plist).
- Bluetooth on/off → a `python3` line, under a NOTE saying which way it went and that the target needs `python3`. No plist, no CLI.
- Colour behind the wallpaper → `desktoppr color <hex>`.
- Spotlight indexing is read on every volume, not just `/`.
- The exec watcher also reports `scselect`, `tmutil`, `nvram` and `AssetCacheManagerUtil` run by hand; read verbs and Time Machine exclusions on temp paths are dropped.
- Privacy permissions are watched, named where the TCC database is readable; the NOTE points at a PPPC profile (`tccutil` can only reset).
- On macOS 27 the per-user TCC database is unreadable even with Full Disk Access: a change there is reported, not named.
- The `nvram prev-lang:kbd` line macOS writes on an input-source change carries a NOTE saying what it is: the login window keyboard.
- Beta program joined or left → a NOTE naming the program; the raw `CatalogURL`/`NSShowFeedbackMenu` writes are filtered, and `seedutil` no longer enrolls on 27.
- `--fs-usage` (Jamf `$12`): the real-time detector is opt-in. Measured three times, it added nothing polling did not, at the same latency, and it holds the single ktrace slot.
- With it on, `fs_usage` runs in `pathname` mode (6× less memory than `filesys`, which reached 8 GB under load) and is killed past 1 GB resident; polling continues.

### Fix
- A system-level `defaults write` was emitted without `sudo`.
- A system plist in a subdirectory (`SystemConfiguration/`) was emitted as `/Library/Preferences/<name>`, a file that does not exist. The real path now.
- `--mdm` left `utiluti`, `desktoppr` and `dockutil` unwrapped; they carry `runAsUser`.
- Gatekeeper on → `spctl --global-enable` (`--master-enable` is undocumented since 26); the disable side keeps its verb under a NOTE.
- Removing one array element emitted a `python3` line. `defaults write … -array` now, where faithful; emptying the list gives a bare `-array`.
- The two commands that need `python3` on the target say so.
- Re-enabling a Spotlight category emitted a positional `Delete`; it targets the value now.
- A wallpaper change emitted desktoppr's own record or a placeholder path. The real path now.
- A Space created or a display plugged in re-emitted `desktoppr` for the wallpaper already in place.
- A print preset dropped colour model, resolution, paper size and its own name as noise.
- Its NOTE never fired (keyed on a key no machine has). It now says a logout is needed and what does not travel.
- A `pmset` display label (`Sleep On Power Button`) was emitted as a setting name.
- An unreadable plist emitted a `defaults delete` for every key. Guarded.
- Long NOTEs wrapped in Console with no `#` on the second line, which reads as a command. One sentence per line now, every line prefixed.
- A Dock removal carried seven lines of preamble for one command. The dockutil note is one line and the app label is the dockutil line itself.
- A "new domain" NOTE, or a positional-array NOTE, printed over nothing when every key was filtered. Both wait for the first line they introduce.
- The "opening Desktop & Dock settings writes every default" note fired on three ordinary writes.
- Startup walked `~/Library/Group Containers` recursively (35s on a large sync). A bounded glob now, 0.007s.
- `kill -9` on the main process left the watcher tree running, `fs_usage` included. It notices and stops.
- An internal error in the main process or the watcher root left the whole tree running. It is torn down now.
- A clean stop logged a spurious `# ABORT` line from a watcher.
- Printer add/remove detection stopped for the session after the first printer `lpstat` could not describe.
- An invalid byte in the exclusion list ended the run.
- The diff could block on a flush it had itself started; it no longer does.
- On macOS 27, with `--fs-usage`, every rewritten plist came out as a "new domain" with a full dump.
- With `--fs-usage`, a container plist no longer comes out as a false full dump; `--debug` says it was skipped.
- A non-UTF-8 byte in any file name ended real-time detection.

### Security
- Startup read every file name under Group Containers. The user's synced documents. It looks only where a plist can be.
- The exec watcher matched tools by basename: a user's own `sharing` reached a root-replayed log as `sudo <their path>`. Path checked.
- Firewall and printer commands put a path or queue name into a `sudo` line unescaped. Escaped.
- An argument carrying a newline was re-emitted as two lines. Rejected.
- The log is `0600`, owned by the console user. It carries the TCC table.
- The `/tmp` log fallback truncated whatever sat at a predictable path, symlink included. Plain owned files only.

### Noise
- Un-excluded, filtered per key: `com.apple.Music`/`TV`, `AddressBook`, `sharingd` (AirDrop discoverability).
- `WindowLeft`/`WindowTop` and `*WindowLocation` (Finder's copy-progress window) join the window-geometry filter.
- Game controllers: the paired-hardware inventory (`controllers`, `devices`) and pane state are filtered; the scrolling settings and remaps stay.
- Activity Monitor: column widths and the last tab shown are filtered; the process filter, refresh period and column choices stay.
- Excluded: `com.apple.dt.xctest.tool`, where `UserDefaults.standard` lands during a test run; every `swift test` writes and deletes the suite's keys.
- Excluded, daemon state only: `com.apple.SafariBookmarksSyncAgent`, `com.apple.voicetrigger.notbackedup`, `com.apple.powerlogHelperd`, `com.apple.gms.availability`.
- Setapp's Core Data save marker (`ManagedObjectContext_*_dieInfo`, a write and a Delete per save) is filtered per key.
- `com.apple.MenuBarAgent` telemetry (`MenuBarAnalytics.*`, macOS 27) is filtered; it flipped all day on an idle Mac.
- `com.apple.campo` (macOS 27) shares the Spotlight usage-counter filter: engagement counts and dates, launch time, first-run reset.
- `sharingd` ByHost session tokens (`AirDropID`, `StreamID`, `AppleIDAgentMetaInfo`) are filtered: the daemon writes and deletes them on its own.
- Messages' app-browser "seen" dictionary (`kCKBrowserSelectionControllerSeenDictionaryKey`) is filtered, scalar and PlistBuddy paths.
- System Settings' Spotlight stamps (`com.apple.systemsettingsagent lastIndexed_*`, one per pane) are filtered per key.
- Time Machine's `StableLocalSnapshotDate` and `RESULT` (the last backup's result code) join the destination-record metrics filter.
- Microsoft apps: the crash-reporting SDK switch (`UseMERPCrashReportingSdk`), App Center bookkeeping, session record and OS stamp are filtered per key.
- Bonjour's `genCount` (`com.apple.network.ServiceDiscovery`), bumped when advertised services change, is filtered per key.
- Messages nickname sync counters (`*Version`, `Nickname*`, `IMDNickname*`) are filtered per key; `MeCardSharingEnabled` and its audience stay.
- Shortcuts' indexing markers (`WFSpotlightIndexed*`, `Spotlight*Version*`, `WFLastSyncedFlagsHash`) are filtered per key; the tool database UUID changed on its own.

### Note
- A domain living only in a group container is explained, not watched: `defaults` cannot address it.
- Media Sharing is reported but not reproducible: its keys mirror state the daemon never reads back.
- AirDrop discoverability says to run `killall sharingd`: the write alone is inert.
- SIP is read alongside FileVault, Gatekeeper and the firewall; only Recovery changes it.
- The new-domain NOTE says the commands below are the domain's full configuration.
- The menu-bar reorder NOTE is a macOS 26 one: on 27 the reorder writes no preference at all (measured; the position keys exist but never move).
- Spotlight category changes say the pane must be reopened, and that `EnabledPreferenceRules` lists the DISABLED categories.

## 1.4.3 — 2026-09-05

### Fix
- `.GlobalPreferences` was a declared hot domain that never got its flush: the marker directory was globbed without `(D)`, so its one dot-prefixed name stayed invisible. Latency only.
- Emitted commands left the domain unquoted, so a domain containing a space wrote the wrong key into the wrong domain. 15 such domains on one ordinary Mac.
- The watcher teardown blocked forever: it waited on watchers that are pipelines, which do not die with their shell. Subtrees are now killed leaves-first, with a bounded wait.
- `--verbose` printed every command twice in ALL mode: the redundant DOMAIN pass was only suppressed when it was NOT verbose, so the debugging mode disagreed with the one everyone runs.
- A domain born after startup lost its first write: an app's initial configuration went unreported. It is now emitted, with a `# NOTE:` marking it as such.
- Naming an excluded domain explicitly emitted no `defaults write`, while a `# NOTE:` promised it was being watched. The exclusion list now applies in ALL mode only.
- A change whose only output is a `# NOTE:` was dropped: the comment buffer was flushed alongside a real command or never, so an unaddressable empty-string key left the log blank.
- The ktrace NOTE named whoever configured tracing last. A routine Apple daemon on a healthy Mac. It now resolves the process actually holding the slot, and says so when it cannot.

### Security
- A crafted plist filename could slip a command substitution into a line an admin replays in a root shell. Domains, paths, array keys and watcher-supplied fields are escaped now.

### Noise
- Exclude the Squirrel updater helpers (`<bundle-id>.ShipIt`): an install attempt recorded then deleted, so every Electron update surfaced as a write and two deletes.

### Performance
- Console is followed by PID rather than by name: `pgrep -x Console` ran every second all session, 14ms a call. Some 50 seconds of CPU an hour.

## 1.4.2 — 2026-09-01

### Fix
- The `fs_usage` watcher had never run, and nobody noticed. Measured against plain polling it changes neither output nor latency, so whether it earns its cost is an open question.
- `poll_watch` advanced its scan marker AFTER processing, so any plist written during the scan (whose retry loop sleeps up to 1.8s) was never `-newer` next cycle and was lost for good.
- The `[init]` startup lines never reached the log file in verbose mode: `cat; cat >> file` drains the pipe instead of duplicating it, so the second `cat` got nothing. `tee -a` does.
- Watching a domain with no plist yet killed prefwatch at startup. The path lookup's legitimate `return 1` tripped `set -e`, so nothing was monitored. It now falls back to full-domain polling.
- A float whose value is integral was emitted as `integer` inside arrays and dicts. The JSON dump ran through `plutil`, which cannot represent it. plistlib now leads, plutil is the fallback.
- Stopping on Console.app close orphaned every watcher's pipeline children. A root `eslogger` survived each run, unkillable by the user. That exit path now reuses the traps' tree-walking teardown.
- The teardown aborted mid-tree under `set -e`: `pgrep` exits 1 at each leaf of the recursion. 17 aborts on a single shutdown, now none.
- ByHost scalar writes were typed from the value shape: an integer `0`/`1` came out as `-bool`. Affects `screensaver idleTime`, `controlcenter BatteryShowPercentage`, trackpad toggles.
- ByHost deletions targeted the any-host plist: the host flag was dropped when converting to PlistBuddy, so the command hit the wrong file. Or none, on a ByHost-only domain.
- Emitted keys are escaped like values. A key holding `"`, `$` or a backtick broke the command, or ran a substitution when pasted.
- A stale plist lock is reclaimed even without `zsh/stat`; an orphaned lock used to silence that plist for the rest of the run.

### Performance
- Domain derivation is fork-free: the ALL-mode startup snapshot went from 1460 forks to 0 (4.7s → 76ms over 730 plists).
- Fewer forks elsewhere: one `touch` for all hot-domain markers (was 20 every 0.5s), no per-domain JSON dump in ALL mode, and zsh builtins for mtime and diff-line parsing.

### Noise
- Filter Extensis `last_sent_*` telemetry stamps (Suitcase Fusion / Connect Fonts). Snake_case with no time word, so the global CamelCase patterns missed them. Its real prefs stay.
- Filter Setapp's short-lived job markers (`*ActiveRefreshSession*`, `UpdatingSearchIndexItem-*`). Deleted as soon as the job ends, so each surfaced as a spurious Delete. Its real prefs stay.
- Opening/closing the Character Viewer no longer emits a half-built array element and its delete. Scoped to the active-sources array, so enabling it in Settings > Keyboard still emits.
- The array add/delete caveats are half as long.
- Filter Finder `PreviewPane*Width`. The default pane width the Finder writes when the pane appears, emitted alongside a real view-style change. `ShowPreviewPane` and `PreviewPaneSettings` stay.

### Note
- The display-UUID `# NOTE:` no longer explains what `--mdm` cannot do when you are not using `--mdm`; outside that mode it says what matters instead. The command names one monitor.
- The `# NOTE:`s cautioning that a change may not be yours now appear only when a flood arrives, and say when the caveat applies.
- README: running without `sudo` was described as "still functional, but slower". Measured false. It now names what root actually adds (system prefs, sharing commands, launchd state, `fs_usage`).
- The log header now records the prefwatch and macOS versions (`prefwatch 1.4.2 on macOS 26.6.2 (25G83)`). The two facts a bug report needs and no one thinks to include.
- The `--mdm` resolver block now says where it goes: "put these 4 lines at the top of your deployment script".

## 1.4.1 — 2026-07-31

### Fix
- `--mdm` output now deploys from a root Jamf policy: every user-domain `defaults`/PlistBuddy command is emitted prefixed with a `runAsUser` helper, so it lands in the logged-in user's prefs, not root's. System-level (`/Library/Preferences`) commands stay plain root.

### Noise
- Filter the whole `SystemConfiguration/preferences.plist` network tree (`NetworkServices:<UUID>:…`, `Sets:<UUID>:Network:`). Per-Mac UUID paths that transplant nowhere and churn on VPN reconnect; a `# NOTE:` names the real reproducers (`networksetup`, or a VPN profile).
- Filter Trend Micro `com.trendmicro.ztnasase` `UserName` (the signed-in account's e-mail. Per-user PII) and `swgConnectStatus` (live connection state); real prefs stay.
- Filter Office `UAE*` crash-detection markers (`com.microsoft.*`, rewritten on every launch/quit) and the Monotype Fonts agent's `MFEPProcessId` (live PID) / `MFEPExecutablePath` (self-written install path).

## 1.4.0 — 2026-07-23

### Feature
- New `--no-console` flag: don't open Console.app or stop when it closes (run until Ctrl+C). For interactive/VM testing.
- New `--debug` flag (Jamf `$11`) logs `# FILTERED: <domain> <key> (reason)` for suppressed changes. Off by default; also gates the startup `# Watchers active:` line.
- Spotlight indexing → `sudo mdutil -i on/off /` (state lives in the metadata store, not a plist).
- Dock add/remove also prints a `# dockutil --add`/`--remove` line (folders carry `--view`/`--display`/`--sort`), preceded by a `# NOTE:` that it's an alternative to the PlistBuddy commands (run one, not both).
- Dock-reorder `# NOTE:` now points at [dockutil](https://github.com/kcrawford/dockutil) (`dockutil --move <app> --position <N>`).
- Per-app firewall rules (Firewall ▸ Options. The per-app allow/block list, e.g. `smbd`) → `socketfilterfw --add`/`--blockapp`/`--unblockapp`/`--remove`, polled via `--listapps` (modern macOS dropped the diffable `com.apple.alf.plist`). Complements the global firewall below.
- Security posture (FileVault / Gatekeeper / firewall. State, stealth, block-all, allow-signed) → `fdesetup`/`spctl`/`socketfilterfw`; FileVault emits a `# NOTE:` (enabling needs a recovery key). Gatekeeper also detects the App Store-only vs +identified-developers sub-mode (`spctl --status --verbose`) → `# NOTE:` (GUI/MDM-profile setting).
- Time zone → `sudo systemsetup -settimezone "<Zone>"` (read from the `/etc/localtime` symlink); NTP server → `-setnetworktimeserver`. A `# NOTE:` flags automatic time zone.
- Wallpaper change → `# NOTE:` pointing at [desktoppr](https://github.com/scriptingosx/desktoppr) (it lives in the `com.apple.wallpaper` Store, not reproducible via `defaults`).
- Default-app changes (any URL scheme / file type) → `utiluti url set`/`type set`; http/https/public.html collapse to one `url set http`. Thanks to Armin Briegel (scriptingosx) for [utiluti](https://github.com/scriptingosx/utiluti) and desktoppr.
- Hostname (LocalHostName / ComputerName / HostName) → `sudo scutil --set` (the unreliable raw configd-plist write is now filtered).

### Fix
- Integer keys valued `0`/`1` in a user domain were emitted as `-bool` instead of `-int` in ALL mode. The type probe ran `defaults read-type` as root, which can't see the console user's domain ("Domain not found"), so it fell back to guessing from the value shape (proven on `com.apple.dock wvous-tr-modifier`, a modifier bitmask). The probe now runs as the console user; system `/Library/Preferences` prefs stay root-read.
- Privileged emissions that were missing it now carry `sudo` (`pmset`, system-domain `launchctl` incl. bootstrap/bootout, `lpadmin`, the re-emitted sharing CLIs). A non-root copy-paste of those used to fail, while `scutil`/`spctl`/`systemsetup`/`socketfilterfw`/`mdutil`/`dscl`/`cupsctl` already had it.
- Empty-string key (`''`) made a `::` PlistBuddy path that collapses. Those subtrees are now skipped with a `# NOTE:`.
- ColorSync display-profile change dropped the redundant ByHost "re-run with --mdm" NOTE (it contradicted the device-UUID NOTE).
- User-domain launchd toggles now wrap in `launchctl asuser <uid> …`. A root replay couldn't run the bare `gui/<uid>` form.
- `com.apple.assistant.support` un-excluded to surface real Siri prefs (`Assistant Enabled`, dictation); narrowed `com.apple.assistant*` to exact names.
- Watchers no longer abort under `set -e -o pipefail` when a `var=$(… | grep | head)` finds no match (`mdutil`, `fdesetup`/`spctl`/`socketfilterfw`, NTP, `pmset`/`cups`). `|| true` inside each pipe.
- Console-close detection now needs 5 consecutive `pgrep -x Console` misses (a single transient miss under load no longer stops monitoring) and guards the sleep (`|| true`).
- Battery charge limit no longer emits a bogus `defaults write …batteryui.charging.mac …prior.limit` (UI state, daemon-reverted. Not the SMC control); filtered, with a `# NOTE:` pointing at System Settings ▸ Battery.

### Noise
- Filter `com.apple.siri.setup` `lastShownCoordinatorVersion*`. The Siri setup wizard's record of which onboarding panes it displayed (macOS 27); the real opt-ins it produces stay in `com.apple.assistant.support`.
- Filter `*recency*`/`*Recency*` alongside the existing recent-items patterns, e.g. `com.apple.EmojiPreferences` `com.apple.stickers.recency.order`, the most-recently-used emoji ordering (usage history, rewritten on every emoji picked).
- Restore `FK_SidebarWidth*` coverage. The global pattern had narrowed to an exact `SidebarWidth`, so the save-panel's `FK_SidebarWidth2` (UI geometry) leaked again.
- The menu-bar reorder `# NOTE:` now also fires on macOS 27's central `com.apple.MenuBarAgent` store (it only knew the old per-app `NSStatusItem Preferred Position`), so a reorder isn't silent there; adding/removing an item still emits its real command instead.
- Filter `*ItemPreferredPositions` (`com.apple.MenuBarAgent`). MacOS 27 moved menu-bar item offsets here: per-machine pixel values, and the key embeds a `:` so the emitted PlistBuddy path isn't even addressable. Same class as the already-filtered `NSStatusItem Preferred Position`.
- The `NSToolbar Configuration …` NOTE now warns that `TB Is Shown` can be rewritten by the app itself on window open/close. The flag stays unfiltered, so a deliberate ⌥⌘T still surfaces.
- Exclude `com.apple.SpotlightKnowledge`. The exclusion existed only in lowercase and zsh globs are case-sensitive, so the real CamelCase domain (`hdbCutover.*.evaluationCount` counters) still leaked. `com.apple.Spotlight` (real search settings) is untouched.
- Exclude `com.apple.analyticsagent` (Apple's analytics agent. Sync timestamps and usage counters, e.g. `AppUsageSyncTime`).
- Filter `com.apple.campo` `engagementCount*`/`engagementDate*`. Per-target usage tallies (telemetry), not settings.
- Exclude `com.apple.DirectoryUtility` (Directory Utility app UI state. Toolbar layout, last-browsed `perHost` node; real AD/LDAP bindings live in OpenDirectory / config profiles, not this plist).
- Filter `com.apple.iPod` per-device sync churn nested under `Devices:<id>:`. The `Connected` timestamp and `Use Count` counter, rewritten on every connect (the existing top-level filter missed the nested form).
- Filter Date & Time picker breadcrumbs (`com.apple.TimeZonePref.*` city coords, `com.apple.preferences.timezone.*` `AppleMapID`, `com.apple.AppleModemSettingTool.LastCountryCode`). None set the zone (the timezone watcher does) and they're not portable.
- Siri enable/disable churn: exclude `com.apple.voiceservices`, drop `com.apple.Siri` `SiriPrefStashedStatusMenuVisible`.
- Filter `com.apple.voicetrigger` internal state written when Siri is enabled. `Remote Darwin VoiceTrigger Enabled` (inter-device routing, no UI toggle) and `Accessory <Alarm|Media|Timer> Playback Status` (accessory runtime state); the real toggles (`VoiceTrigger Enabled` = Listen for "Hey Siri", `UserPreferredVoiceTriggerPhraseType`) stay.
- Filter `com.apple.assistant.support` `Offline Dictation Status`. Per-locale offline-dictation model-download flags (`Installed`/`High Quality`/`Continuous Listening`/…), daemon-written, not settings; the real prefs (`Assistant Enabled`, `Dictation Auto Punctuation Enabled`) stay.
- Finder `axTextSize`. Accessibility Text Size writes a reproducible `universalaccess FontSizeCategory`; the ~18 derived per-view `axTextSize` writes are churn (real Cmd+J `iconSize`/`textSize`/`FontSize` stay).
- Exclude `com.apple.security.sosaccount` (iCloud Keychain sync-circle state, not settable via `defaults`).
- Exclude `com.apple.filevault` (ByHost daemon state written after enabling. No reproducible pref; the security watcher's FileVault NOTE is the signal).
- Filter `NSToolbar Configuration <UUID>` (per-instance, non-portable); named configs stay.
- Filter Trend Micro `com.trendmicro.ztnasase` agent state (`*Version`, `DeviceId`, `*IsInvalid`); real prefs stay.
- Filter `com.apple.FolderActionsDispatcher` launchd flap (system auto-toggles it).

### Refactor
- Watcher subsystem restructured, no behavior change: a PID registry replaces the teardown trap that listed every PID twice, a declarative `_WATCHERS` table drives launch + the `# Watchers active:` summary from one source (adding a watcher is one line), and the nine state-polling watchers share one generic `_snapshot_watch` loop instead of near-identical copies. Every emitted command is unchanged.

## 1.3.3 — 2026-07-19

### Feature
- Local user account add/remove emits a `# NOTE:`. The account lives in OpenDirectory, not a plist, so it isn't reproducible via `defaults`.
- A pure Dock reorder emits a `# NOTE:`. The order would need a full `persistent-apps` rewrite, so it previously produced no output at all.
- Adding an element to an existing array carries a `# NOTE:`. PlistBuddy addresses arrays by position, so the `:N` index may land wrong on a target whose array differs.
- Menu bar position changes emit a `# NOTE:`. Pixel offsets, filtered as churn, so a Cmd+drag reorder emitted nothing; a display change recomputes them too, so the NOTE claims neither.
- `NSToolbar Configuration` (any app) carries a `# NOTE:`. The first window open dumps the whole toolbar layout; only later changes are real customizations. Kept visible, not filtered.
- A ColorSync display-profile change emits a `# NOTE:`. Its `Device.mntr.<UUID>` is the monitor's own UUID (differs per physical display, not the Mac's), so `--mdm` can't templatize it; resolve it per target with `defaults -currentHost read`.

### Fix
- `--mdm` left the capture machine's literal hardware UUID in the ByHost path, so PlistBuddy seeded a stray plist on every target. Now `.$UUID.plist`.
- `--mdm` emits the `$loggedInUser`/`$UUID` resolvers as executable lines once at startup, so the whole block deploys as pasted.
- `--mdm` left the capture user's home literal in emitted VALUES (dock `_CFURLString`, path prefs). Now templatized to `/Users/$loggedInUser`.
- A `kill`/`SIGHUP` on the main pid orphaned the watcher and leaked its `/tmp` dir. The cleanup trap lived only in the child. The main shell now tears down the whole tree and clears the tmpdir.
- The sharing-exec `ssh.plist` label matched as a substring, so jamf's `startssh.plist` task load leaked as a Remote Login change. Anchored to `/ssh.plist` (the real ssh LaunchDaemon).

### Noise
- Drop the `com.apple.preferences.accounts` `deletedUsers` churn. Replaying it created a phantom deleted-user record; the account NOTE reports the real removal instead.
- Filter geometry/telemetry churn: `screencapture` `last-selection*`, OmniGroup `OSURunTimeStatistics`/`OSULastRun*`, SketchUp `WebDialog.*` window positions.
- Filter `com.apple.Passwords` system state: `WBSPrivacyProxyAvailability*` (Private Relay availability, which flips with the network) and content-refresh stamps. The real toggles stay.
- Extend the `com.apple.SoftwareUpdate` daemon-result filter to `AvailableUpdatesNotification*`. The policy toggles stay.
- Exclude `com.apple.AMPLibraryAgent` (media-library daemon: migration flags, persistent IDs, store capability flags. No user prefs).
- Filter FortiClient launchd churn (`com.fortinet.*` re-bootstraps its daemons on wake) and NetworkExtension VPN internal markers (`__NEVPN*`, re-registered on wake).

## 1.3.2 — 2026-07-06

### Feature
- Contextual NOTEs for Finder view settings (first "Use as Defaults" writes the full structure) and menu-bar extras (run `killall SystemUIServer` to apply).

### Fix
- ByHost `defaults write` commands now place `-currentHost` before the verb. They were malformed and did nothing, affecting every ByHost pref (Control Center menu-bar modules, trackpad/mouse, screensaver, ColorSync).
- System-level pref changes (`/Library/Preferences`, seen when running as root) now emit commands targeting the system file by full path plus a root NOTE. A bare domain replayed into the console user's `~/Library` copy instead.
- Emitted commands reproduce values faithfully: escape `$`/backticks/`$VAR` in `-string` values, single quotes in all `PlistBuddy` commands, and leading/trailing whitespace in PlistBuddy values.
- Array deletions: emitted highest-index-first so a batch runs safely in order, a nested-list element now emits its items, and the deletion WARNING is no longer dropped from `ONLY_CMDS`/Jamf output.
- `NSTableViewDefaultSizeMode` (sidebar icon size) is no longer dropped as noise.
- `show_domain_diff` no longer emits a spurious full-domain storm when `defaults export` transiently returns empty.
- `launchd_state_watch` no longer leaks plutil errors into the log (Sonoma).
- `sharing_exec_watch` drops read-only `networksetup`/`systemsetup` queries invoked without the leading dash.
- Jamf `$7` (ONLY_CMDS) is no longer overridden by a stray environment variable.
- `poll_watch` flush watchdog: `set -e` no longer aborts the kill escalation on an already-reaped pid, so the straggler freeze-cap holds.
- Contextual NOTEs and the array-deletion WARNING dedup per burst. Shown once for a rapid run of changes and re-shown after a quiet gap (`_NOTE_BURST_GAP`, default 15s), instead of once per session or on every single change.

### Noise
- Excluded daemon / non-reproducible domains: `MobileMeAccounts`, `com.apple.ShazamKit`, `com.apple.mobiletimerd`, `com.apple.parsecd`.
- Filtered internal keys: `VisibleNetworkSRLocaleIdentifiers` (speech), `version` (Spotlight), `hudNotifiedConstrast` (universalaccess).

## 1.3.1 — 2026-06-18

### Feature
- `ard_privs_watch`: capture per-user Remote Management (ARD) privileges (the `naprivs` bitmask, set via XPC outside any plist). Emits the `dscl -create/-delete` + `kickstart -restart -agent` to apply.

### Fix
- `sharing_exec_watch`: capture `kickstart` (a Perl script, so its exec reports `perl`. Now resolved from args for interpreters, not launchers like `sudo`).
- `launchd_state_watch`: pair `enable`/`disable` with `bootstrap`/`bootout` so socket-activated sharing toggles (SMB/SSH/Screen Sharing) replay; plist resolved by label (`com.openssh.sshd`→`ssh.plist`).

### Noise
- Global key filter `BIT*Time` (HockeyApp / App Center session timestamps).
- `sharing_exec_watch`: whitelist `launchctl` to Apple sharing labels (smbd/screensharing/sshd/ARD). Drops third-party LaunchAgent churn (Zoom/MS/Adobe/VM updaters).

## 1.3.0 — 2026-06-05

### Feature
- Sharing-panel capture (ALL/root): captures toggles stored outside plists and emits the matching command. Remote Login / Screen Sharing / Remote Management (`launchctl`/`kickstart`/`systemsetup`/`sharing`/`networksetup`) and Printer Sharing (`cupsctl`), via `eslogger`, launchd `disabled.plist`, and `cupsd.conf`.
- Faster detection: a default "hot" set of the common System Settings panels is flushed every 0.5s so changes surface in ~1-2s instead of ~10s. Override via `--hot-domains` (Jamf `$10`); `NONE` disables.

### Fix
- `com.apple.loginwindow` un-excluded to surface admin policies (`GuestEnabled`, `LoginwindowText`, `autoLoginUser`, …); per-session churn filtered key-by-key instead.
- Guard `set -e` pipeline assignments (`dscl` home, version header) with `|| true` so a non-zero exit can't abort startup under Jamf/root.
- Guaranteed tmpdir cleanup on exit + reclaim of orphan tmpdirs/locks from crashed prior runs.

### Noise
- Newly excluded domains: `com.apple.facetime.bag`, `com.apple.gridDataServices`, `com.adobe.AdobeGenuineService`, `com.apple.weather*`, `com.apple.inputAnalytics*`, `com.apple.appstored`, `com.apple.security.cloudkeychainproxy3*`.
- New global key filters: `CKPerBootTasks`, `DDMPersisted*`, `*-analytics-stamp`, `*FlushThumbnailCache`, `*_frame`/`SidebarWidth` (window geometry), `*last*Date` (timestamps), `recentlyPlayed*`/`NSOSPLastRootDirectory`.
- New per-domain filters: SoftwareUpdate daemon results, smb.server `NetBIOSName`, HIToolbox `AppleInputSourceHistory`, Bartender `TerminationReasons`, AudioMIDISetup `audioDevice.selected`, iStat menubar `Updates`/`Status`, cloud.quota `_ICQ*`, AssetCache cache-size, ARDAgent/RemoteDesktop daemon-init values.
- Sharing watchers: drop read-only `networksetup`/`systemsetup` queries, VM/container launchd helpers, and auto-flapping `bootpd`/`dhcp6d`.

## 1.2.1 — 2026-05-14

### Feature
- Pre-flight confirmation now shown only when Python3/CLT is missing. `prompt_yn` gains an `osascript` GUI fallback via `launchctl asuser` for Jamf Self Service / launchd sessions (5-min timeout → auto-continue so policies never hang).

### Fix
- `poll_watch` could freeze when `cfprefsd` hung on a domain (unbounded `wait` on the parallel flush); added a 3s watchdog that SIGTERM/SIGKILLs stragglers so the loop always advances.

### Noise
- Global: add `*TimeStamp*` (zsh glob case-sensitivity missed camelCase like `SuspendHelperActivityTimeStamp`).
- Per-domain: CharacterPicker `State`, quicklook.ThumbnailsAgent `QLMTCacheSize*LastCheck*`, istatmenus.menubar `License`, wifi.WiFiAgent `UserDismissedLimitedNetworkFirstJoins`.
- Exclude `com.apple.CloudSubscriptionFeatures*` (UUID-keyed binary cache causing multi-second `show_plist_diff` pauses).

### CI
- `validate.yml`: drop `bash -n prefwatch.sh` (script is zsh, uses zsh-only constructs); keep zsh check on `prefwatch.sh` + bash check on `release.sh`.

## 1.2.0 — 2026-04-17

### Feature
- New `--hot-domains <list>` CLI flag / Jamf `$10`: domains kept permanently "active" so their first change is detected without the fs_usage→poll round-trip. Defaults: `com.apple.finder`, `.GlobalPreferences`; `NONE` disables.
- Contextual `# NOTE:` for Finder `PreviewPaneSettings` (first-open writes the full attribute list; only later toggles are real changes).
- README: new **Security** section flagging that `/var/log/prefwatch-v*.log` may contain user-specific data.

### Fix
- `start_watch` single-domain mode missed same-second changes (`stat -f %m` is 1s-granular); now forces a full `show_domain_diff` every ~2s via `defaults export`, which reads `cfprefsd` directly.
- Detect Finder column view settings (`StandardViewOptions:ColumnViewOptions`), previously filtered out.

### Performance
- Active-domains registry: `fs_watch`/`poll_watch` pre-flush `cfprefsd` for recently-touched domains in parallel (non-destructive alternative to `killall cfprefsd`); HOT_DOMAINS seeded at startup and auto-refreshed so first change is near-instant.
- Tighter retry/poll cadence (poll 1s→0.5s), per-plist 300ms `fs_usage` debounce, line-buffered fs_watch pipeline, parallel plist dumps + parallel Python diff workers, fork reduction in `_log`/`get_timestamp` (`zsh/datetime`).

### Noise
- Exclude `com.apple.metrickitd`, `com.apple.imessage.bag`.
- Global: `*lastAppUpdateCheck*`, `*lastProcessed*`, `*LastBackup*`, `CloudKitAccountInfoCache`/`*CloudKitAccountInfo*`.
- Per-domain: iChat `LastIMDNotificationPostedDate`, Finder `PreviewOptionsWindow.Location`, TimeMachine `Destinations:N:` daemon sub-keys (keeps `ID`/`Kind`/`QuotaGB`/`Name`).

### Prevent masking real preferences
- Narrowed overly-broad `is_noisy_key()` patterns that could hide real prefs: `*History*`, `*Cache*`, `*Temp*`, `*ViewOptions*`, `*Analytics*`/`*Telemetry*`, `SUSendProfileInfo`, `flags`, `state|status`, `*ConnectionState*`, `*Date` suffix, `last-selection`, ALL_CAPS regex.
- Un-excluded domains holding real prefs: `com.apple.SoftwareUpdate` (`AutomaticDownload`, …), `com.apple.TimeMachine` → `.helper`/`.agent` (keeps `AutoBackup`, `ExcludedPaths`), `com.apple.security*` → known daemon sub-domains.

## 1.1.6 — 2026-04-11

### Fix
- Stop filtering Finder view settings (`FK_StandardViewSettings`). `showIconPreview`, `iconSize`, `gridSpacing`, column/list settings are real preferences.

### Noise
- Fix `*ScrollPosition` to also match `scrollPositionX/Y`; filter `scrollPosition` and Finder column `:width` sub-keys in PlistBuddy commands.

## 1.1.5 — 2026-03-30

### Noise
- Exclude domains: `TokenBucketRateLimiter`, `com.apple.bird*`, `com.apple.EmojiCache`, `Avatar Cache*`, `com.apple.diagnosticd*`, `com.apple.textunderstanding*`.
- Per-domain: GameController `tombstones`/`*:modifiedDate`, MobileSMS `Scrutiny`/`CKBackgroundSettingsLastReportHour`, HIToolbox `CharacterPaletteIM`, loopbackd `lastFireDate`, native-instruments `uret-init`, PersonalAudio `shouldUpdateAccessory`, zoom `ZMJoinMeetingFlowAnchor`, finder `FXConnectToLastURL`, Spotlight `mailShortcuts`/`reloadShortcuts`.
- Filter `WindowBounds`/`WindowState` sub-keys in PlistBuddy commands.

## 1.1.4 — 2026-03-12

### Noise
- Exclude domains: `com.apple.universalaccessAuthWarning`, `com.apple.remindd*`.
- Global: `NSDisabledCharacterPaletteMenuItem`/`NSFullScreenMenuItemEverywhere` (app-controlled menu overrides), `SessionDuration`, `FirstLaunch*`, `preferredLocalizations`, `SystemInfoDynamic.*`.
- Per-domain: crashreporter `CRDialogShown_*`/`lastCrash_*`/`SuppressCrash_*`, Photoshop `butler.*`/`VMMemoryUsagePercent*`/`paletteEnhancedFontTypeKey*`, bridge `DNSA*`/`StartupScriptsLoadedSuccessfully`/`FeatureMapExpiryTime`, Premiere `RecoveryOpenProjectInfos`, finder `RecentMoveAndCopyDestinations`.

### Fix
- Python3 warning now written to the log file and visible in Jamf ONLY_CMDS mode; prompt unified for CLI and Jamf (auto-continues when no TTY).

### Note
- `com.apple.prodisplaylibrary`: `defaults write` alone does not apply display presets. Third-party tools required.

## 1.1.3 — 2026-02-26

### Noise
- Exclude domains: `com.apple.AudioAccessory`, `com.apple.systemsettings.extensions*`, `com.apple.networkserviceproxy`, `journal`.
- Global: `SCRC*`/`SCRDisplay*` (VoiceOver Braille), `SessionId`/`SessionVersion`/`SessionLongBuildNumber`/`CampaignManagerVersionKey`, `SUUpdateRelaunchingMarker`.
- Per-domain: zoom `kIM_LastOpenedSession`, screencapture `last-selection`, ComfortSounds `timerEndInterval`/`comfortSoundsEnabled_UpdateInfo`, PersonalAudio `currentEnrollmentProgress`, speech-recognition `DictationIMTargetApplications`/`CACPersistentSleepState`, AssistiveControl.virtualKeyboard `PanelFrame`/`SCLaunchedAsSlave`.

### Fix
- Stop filtering `feature.*` in `com.apple.universalaccess` and `closeViewZoomFocusFollowModeKey`. Real accessibility settings; filter `displaysLastCursorLocation` instead.

## 1.1.2 — 2026-02-24

### Fix
- Apply `--mdm` path substitution to PlistBuddy `Delete` commands.

### Noise
- Global: `*SKPurchaseIntent*`. Exclude `com.apple.appleaccount`, `com.apple.shazamd`, `com.apple.wallpaper.aerial`, `com.apple.osprey`.

## 1.1.1 — 2026-02-24

### Feature
- New `--mdm` CLI option (Jamf `$9 = MDM_OUTPUT`): replace user home path with `$loggedInUser` in PlistBuddy commands for MDM deployment scripts.

### Fix
- Detect sub-key add/delete in nested dicts (Finder `NSToolbar Configuration`) and value changes in top-level arrays (Spotlight `orderedItems`); prevent false `Set` on array shift (Dock reorder); retry plist read on `cfprefsd` async writes; dedup commands for new top-level arrays; un-filter `NSWindowTabbingShoudShowTabBarKey` (real preference).

### Refactor
- New `is_noisy_pbcmd()` unifies PBCMD filtering with `is_noisy_key()`. Key filters now apply to both `defaults` and PlistBuddy output; strip volatile plist metadata (`*-mod-date`, `GUID`, `book`, …) before array matching to prevent phantom add/delete on reorder.

### Noise
- Exclude domains: `com.apple.protectedcloudstorage*`, `com.apple.DataDeliveryServices`, `com.apple.ReportCrash`, `com.apple.homeenergyd`, `com.apple.seserviced`, `codes.rambo.VirtualBuddy`, `com.apple.spotlightknowledged.pipeline`, `com.apple.amp.mediasharingd`, `com.apple.remindd.babysitter`.
- Filter: `WebKitUseSystemAppearance`, `*WindowOriginFrame*`, `*DataSequenceKey*`, universalaccess `History`/`com.apple.custommenu.apps`, `.GlobalPreferences` `KB_SpellingLanguage*`, iPod `Connected`/`Use Count`, zoom `*@xmpp.zoom.us*`.

### UX
- Contextual notes: Finder (`killall Finder`, `.DS_Store` overrides), symbolic-hotkeys parameter rewrite, WindowManager/universalaccess first-open writes all defaults, generic first-create note.

## 1.1.0 — 2026-02-17

### Feature
- Detect keyboard shortcuts (`AppleSymbolicHotKeys`) in ALL mode via `emit_nested_dict_changes`; contextual `# NOTE:` for print presets and shortcuts; Dock add/remove emits `# Dock: AppName (bundle-id)` for readability.

### Performance
- Parallel initial snapshot (up to 16 concurrent text+JSON dumps), parallel `dump_plist`/`dump_plist_json` on change, cached `hash_path()` results, polling 2s→1s, pre-initialized poll markers (no double-scan after snapshot).

### Fix
- Dock icon add/remove: `bundle-identifier`/`_CFURLString`/`file-label` now visible in PlistBuddy output; print presets emit full `Add` tree for new dict/array; PlistBuddy bools emit `true/false`.

### Noise
- Exclude `com.apple.homed`, `com.apple.classroom`, `com.apple.mediaanalysisd`, `com.apple.financed`, `com.apple.biomesyncd`, `com.apple.madrid`.
- Dock: filter `recent-apps` + tile internals (`GUID`, `dock-extra`, `is-beta`, `file-type`, `tile-type`, `*-mod-date`); print presets: filter Fiery/PPD driver defaults (keep PageSize, Duplex, ColorMode, etc.).

## 1.0.4 — 2026-02-16

### Fix
- Suppress false `defaults write` for nested dict keys (ColorSync ICC profiles). Only top-level keys produce valid commands; PlistBuddy string values no longer single-quoted (fixes values with spaces).

### Feature
- Contextual `# NOTE:` for ColorSync ICC profile changes (logout/login required) and simple key changes.

### Noise
- Exclude domains: `com.apple.SafariCloudHistoryPushAgent`, `NetworkInterfaces`, `com.apple.dhcp6d`, `com.teamviewer*`, `com.apple.QuickLookDaemon`, `com.microsoft.OneDriveUpdater`, `com.apple.itunescloudd`, `com.apple.commcenter*`, `com.apple.AdPlatforms`.
- Key filters: `*HeartbeatDate*`, Finder `FXConnectToBounds`/`SearchRecentsSavedViewStyle`.

## 1.0.3 — 2026-02-15

### Fix
- Detect print preset deletion (`customPresetsInfo` array); CUPS printer monitoring with 5s debounce (filters DNS-SD/Bonjour false positives).

### Noise
- Exclude domains: `com.apple.networkd`, `com.apple.AutoWake`, `com.apple.siri.DialogEngine`/`com.apple.siri.sirisuggestions`/`com.apple.siriknowledged`, `com.bjango.istatmenus.status`, `app.monitorcontrol.MonitorControl`, `com.apple.settings.Storage`, `com.apple.iCal`, `com.apple.icloud.searchpartyuseragent`, `com.apple.rapport`, `com.apple.IMCoreSpotlight`, `com.apple.identityservicesd`, `com.apple.imagent`.
- Filter: `com.apple.finder.SyncExtensions` (PlistBuddy), UUID-formatted key names, `feature.*` flags, `closeViewZoom*FocusFollowMode*`, Terminal `TTAppPreferences Selected Tab`.

### UX
- All temp files consolidated under `/tmp/prefwatch.PID/` with cleanup on exit.

## 1.0.2 — 2026-02-14

### Fix
- Suppress `plutil -convert json` errors visible on Sonoma during snapshot; escape spaces in PlistBuddy key names (e.g. `KeyboardLayout\ Name`); Dock reorder no longer emits false tile-metadata writes.

### Noise
- Exclude domains: `com.apple.MobileSMSPreview`, `com.apple.ncprefs`, `com.apple.accounts.exists`, `com.apple.icloud.fmfd`, `com.apple.TelephonyUtilities`, `com.apple.TV`, `com.apple.Music`, `com.apple.itunescloud`, `com.apple.findmy*`, `com.apple.bookdatastored`.
- Key filters: `*WindowFrame*`, `*DidMigrate*`.

## 1.0.1 — 2026-02-13

### Fix
- Suppress redundant PlistBuddy `Delete` when a `defaults write` follows for the same key (checks the snapshot file directly, works under sudo); un-filter `NSToolbar Configuration` (real preference); add `*PreferencesWindow*` to noise; filter `FXRecentFolders` array deletions; suppress reorder false-positives (Dock `persistent-apps` on launch).

### UX
- Warn when ALL mode runs without sudo (fs_usage unavailable, polling only); skip `fs_watch` when not root.

### Noise
- Exclude domains: `com.apple.wifi.known-networks`, `com.apple.TimeMachine`/`com.apple.timemachine*`, `com.apple.powerlogd`, `com.apple.calculateframework`, `com.apple.SoftwareUpdate`, `com.apple.apsd`, `com.apple.biometrickitd`, `com.apple.appleaccountd`, `com.apple.CacheDelete`, `com.apple.inputAnalytics*`, `com.apple.vmnet`, `com.apple.audio.SystemSettings`, `com.apple.coreservices.useractivityd*`, `com.apple.AccessibilityHearingNearby`, `com.apple.AppStore`, `com.apple.gamed`, `com.apple.gamecenter`, `com.apple.appleintelligencereporting`, `com.apple.GenerativeFunctions*`, `com.apple.SpeakSelection`, `com.microsoft.office`, `com.apple.ServicesMenu.Services`, `com.apple.AddressBook`.
- PlistBuddy filters: `FXRecentFolders`, `NSWindowTabbingShoudShowTabBarKey`, `ViewSettings`, `FXSync*`, `MRSActivityScheduler`.
- Key filters: `FK_SidebarWidth*`, `trash-full` (Dock), `*Analytics*`/`*Telemetry*`, `*lastBootstrap*`, `*LastLoadedOn*`, `NSLinguisticDataAssets*`, `*.column.*.width`, Sparkle `SU*`, `uses`, `launchCount`, `*reminder.date`, `*donate*`.

### Doc
- README scope: Safari and other Apple apps may not use plist-based preferences.

## 1.0.0 — 2026-02-12

### Release
- First official release as **PrefWatch** (renamed from Watch Preferences; script, README, LICENSE, CI, GitHub templates and repo `Gill0o/PrefWatch` all updated).

### Feature
- Contextual `# NOTE:` comments for keyboard layouts (logout/login) and Dock changes (`killall Dock`).
- Energy/battery monitoring via `pmset_watch()`. Polls `pmset -g custom`, emits `pmset -b`/`-c` commands (ALL mode, beta).

### UX
- Snapshot progress (spinner + counter in terminal, clear Console.app messages).
- Python3 preflight in ALL mode: warns about limited detection if Xcode CLT/Python3 is missing, offers continue/abort, no CLT popup on fresh macOS (`xcode-select -p` checked first).

### Fix
- PlistBuddy paths with spaces escaped via `pb_escape()`; string values no longer single-quoted; PBCMD `Add` commands no longer filtered by `is_noisy_key`.

### Noise
- 40+ domain exclusions and global key patterns; PlistBuddy filters (`FXRecentFolders`, `NSWindowTabbingShoudShowTabBarKey`, `ViewSettings`, `NSToolbar Configuration`, `NSWindow Frame`, …).

### Note
- CUPS printer monitoring and print-preset filtering are **experimental (beta)**.

## 0.x. 2025-09 to 2026-02
- Internal development under the name **Watch Preferences** (v0.1.0 through v3.2-beta), renamed to PrefWatch in v1.0.0.
- No git history prior to v2.5.0 (local development without GitHub); Claude AI assisted since v2.0.0.
