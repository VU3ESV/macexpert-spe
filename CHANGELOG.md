# Changelog

All notable changes to **MacExpert** — a native macOS controller for SPE Expert amplifiers
(serial / WebSocket RCU) that also ships as an
[Amateur Radio Suite](https://github.com/VU3ESV/AmateurRadioSuite) plugin. Format follows
[Keep a Changelog](https://keepachangelog.com/). Upstream releases are cut locally with `release.sh`
(tags `vX.Y.Z`). The VU3ESV fork releases the same version numbers as
upstream: CI cuts a signed, notarized release with the same script, tagged with upstream's latest version, once per upstream sync. v2.0.4 – v2.0.9 are not itemised here; see the
[GitHub releases](https://github.com/vu2cpl/macexpert-spe/releases).

## [Unreleased] — VU3ESV fork only

### Changed
- **Releases (VU3ESV fork) follow upstream's version numbers.** `.github/workflows/release.yml`
  tags the release with the newest upstream `vX.Y.Z` tag already in the fork's history (v2.0.13 after
  this sync; the fork's own `v0.1.x` line ends at v0.1.8). It releases once per upstream version: the
  first merged, non-docs-only PR after a sync releases it, and PRs merged while the fork already has that
  tag don't. It runs `./release.sh --tag … --push --notarize` with the repo's Developer ID + notary
  secrets in a temporary keychain, so CI artifacts are signed, notarized and stapled like a local
  release. *Run workflow* releases a given version on demand.
- The update check looks at **VU3ESV/macexpert-spe** releases (the fork's own line).
- `release.sh`: notarytool honours `NOTARY_KEYCHAIN`.

## [2.0.13] — 2026-11-19
Released 2026-11-19 as [v2.0.13](https://github.com/vu2cpl/macexpert-spe/releases/tag/v2.0.13):
`MacExpert-2.0.13-macOS.{zip,dmg}` (universal, notarized + stapled), `MacExpert-2.0.13.radioplugin`
and `SHA256SUMS`. All three PRs below (#10, #14, #15) are by Vinod VU3ESV.

### Added
- **Connect through an authenticating TLS proxy** (#10, Vinod VU3ESV; this and the next four entries). A **Use TLS (wss)** checkbox next to the
  WebSocket host/port (persisted, default off) switches the URL to `wss://host:port/ws`, for
  spe-remote behind Caddy with TLS from a private CA and HTTP Basic auth. TLS relies on normal
  macOS trust (trust the CA in the login keychain) — no pinning, custom trust code or ATS
  exceptions.
- **Proxy login in the Keychain.** A **Proxy login** section (username, default `operator`;
  password; **Save to Keychain** / **Remove**; stored / not-stored indicator) keeps the login as a
  generic password, service `ShackProxy`, account = username. It is read at connect time, cached in
  memory for reconnects, and checked for without decrypting first. The stored password is never
  shown.
- `Authorization: Basic …` is attached to the WebSocket upgrade **only over `wss`/`https`** —
  never over plain `ws`/`http`, even when a login is stored. No `Origin` header is sent.
- A refused upgrade stops auto-reconnect and shows why in the Connection panel: **Proxy login
  required** (401, no login stored), **Proxy login rejected** (401, login sent), a 401 over plain
  `ws://`, **HTTP 403**, an untrusted TLS certificate, or a TLS handshake that fails with **Use TLS**
  on (`-1200`, usually a port that speaks plain HTTP; only when this connection never worked, so a
  proxy restart mid-session still reconnects). The panel re-opens to show the error.
- The Proxy login section says the login is **shared**: the LP-100A / LP-700 apps on the same Mac
  read the same `ShackProxy` item, so **Save** and **Remove** change it for them too.

### Fixed
- **No flashing while a WebSocket connect fails** (#14, Vinod VU3ESV; this and the next entry). Each attempt reported "connected" right after
  `resume()`, before the handshake, and retried every second because `connect()` reset the
  backoff on every attempt. Now:
  - an attempt counts as connected only on the server's first message;
  - a failed attempt no longer reports "disconnected", so the status doesn't flip once a second;
  - retries back off 1 → 2 → 4 → 8 → 16 s, and the backoff resets only on Connect or a successful
    connection;
  - a plain `ws://` request answered with HTTP 400 (a TLS port, e.g. a proxy) stops with "The server
    expects TLS … turn on Use TLS (wss)" instead of retrying.
- Reconnect attempts reuse the connection's `URLSession` instead of creating a new one each time
  and never invalidating it; Disconnect still invalidates it.

Follow-ups to the radio picker (#9), from the review (#15, Vinod VU3ESV):
- **Apply waits for the Pi's settings.** In the RADIO sheet, Apply stays disabled until the `get_config` reply
  has arrived, so a quick Apply can no longer save the placeholder `{"kind":"none"}`. It also stays disabled while
  a field is invalid.
- **No silent defaults.** Fields are checked with spe-remote's own rules: whole numbers in range for port, slice,
  tune W, TRX and tune %; a hostname without spaces; a mode name. Problems are listed in the sheet. A non-numeric
  field is no longer replaced by a default.
- **Edits survive a config broadcast.** A `config_event` from another client no longer overwrites what's being
  typed. The sheet says the settings changed on the Pi and offers **Reload**.
- **"Not saved" is shown.** When the Pi applies a change live but can't write `config.yaml` (`persisted:false`),
  the RADIO sheet and the Sweep panel say it reverts on restart.
- **The Sweep headline names the actual RADIO_ERROR.** For example "No radio configured", "Radio settings refused",
  "Radio change refused — tune running", "Radio change not saved"; "Radio not reachable" only for connect
  failures. spe-remote broadcasts RADIO_ERROR to every client, so during a sweep an error no longer replaces the
  sweep headline. A real rig failure ends the cycle with FAIL and its own message.
- A new WebSocket connection starts with no radio config, so a previous server's config never stands in.

## [2.0.12] — 2026-10-31
Released 2026-10-31 as [v2.0.12](https://github.com/vu2cpl/macexpert-spe/releases/tag/v2.0.12):
`MacExpert-2.0.12-macOS.{zip,dmg}` (universal, notarized + stapled), `MacExpert-2.0.12.radioplugin`
and `SHA256SUMS`. All four PRs below are by Vinod VU3ESV.

### Added
- **Radio picker** (#9, Vinod VU3ESV): a **RADIO** button next to SWEEP chooses the rig that drives the
  tune (None / FlexRadio / SunSDR over TCI) and edits its settings. They apply live on the Pi through
  `get_config` / `set_radio_config` and persist to its `config.yaml`. The Sweep sheet now sends
  `radio_connect` / `radio_disconnect`, and `RADIO_*` lifecycle phases are handled like `FLEX_*`.
  Needs spe-remote v3.0.1 or later (v3.0.0 has no `radio_connect`).

### Changed
- The `.radioplugin` reports the app's release version in `plugin.json` and the extension's
  `Info.plist` (was always 1.0.0 / 1.0), so the Amateur Radio Suite can tell a new plugin from an old one.
  `release.sh` stops if either isn't stamped (#13, Vinod VU3ESV).
- `release.sh` retries `stapler staple` up to four times, 20 s apart, when Apple's CloudKit drops the
  ticket fetch (exit 68) or hasn't published it yet (exit 65) (#12, Vinod VU3ESV).
- CI runs on `macos-15`; GitHub retires the `macos-14` runner on 2026-11-02 (#11, Vinod VU3ESV).
- RCU captures are now written to `~/Documents/Tech/MacExpert-captures/` (was `~/Documents/MacExpert-captures/`),
  following the Documents folder reorganisation of 2026-10-30. Existing captures were moved there; the tools and
  the fixture / reverse-engineering docs use the new path.

## [2.0.11] — 2026-10-09
Released 2026-10-09 as [v2.0.11](https://github.com/vu2cpl/macexpert-spe/releases/tag/v2.0.11):
`MacExpert-2.0.11-macOS.{zip,dmg}` (universal, notarized + stapled, `sdk 27.0`),
`MacExpert-2.0.11.radioplugin` and `SHA256SUMS`.

### Fixed
- **v2.0.10 shipped a stale binary** — the June 2026 build, without the update check its
  notes describe. `build-app.sh` lipo'd `.build/{arm64,x86_64}-apple-macosx/release/MacExpert`,
  which Swift 6.4's build system no longer writes (it writes `.build/out/Products/Release`), so
  the June binaries still lying there were packaged. 2.0.11 is the first release that really
  contains the update check. `build-app.sh` now builds both architectures in one SwiftPM
  invocation, asks SwiftPM for the product path (`--show-bin-path`) after deleting the old
  product, passes the real macOS SDK to the linker (Swift 6.4 otherwise records the deployment
  target, 14.0, as the SDK), and stops unless the fresh binary has both architectures,
  `minos 14.0`, `sdk` = the build SDK, no `@rpath` dylibs, the update checker, and is copied
  byte-identically into a freshly assembled `.app` with the right `Info.plist` version. The test
  target's resource bundle is no longer copied into the app. `release.sh` also checks the
  published zip has no AppleDouble entries.

### Changed
- **Update dialog: no focus, no default button for the automatic check** (Manoj, 2026-10-09).
  The window an automatic check puts up (at launch or from the hourly timer) appears in front
  without activating MacExpert or taking the keyboard, and none of its buttons is the default:
  Return never opens the browser, **Download** needs a click, Esc / the close box is **Remind
  Me Later**. **Check for Updates…** still brings it forward with the keyboard, also with no
  default button. It was an app-modal `NSAlert` that became the key window mid-typing, where
  Return pressed Download; it is now a non-modal panel (shared `UpdateChecker.swift`, still
  byte-identical across VU2CPL's Swift apps).

## [2.0.10] — 2026-10-09
*Its release files contain a stale binary (the June 2026 build, without the update check) —
use 2.0.11.*

### Added
- **Update check against GitHub releases** (standalone app only — the Suite plugin excludes
  it): about 10 s after launch, at most once a day, one anonymous `GET` of
  `api.github.com/repos/vu2cpl/macexpert-spe/releases/latest`; if the tag is newer than
  `CFBundleShortVersionString`, a dialog with the release notes and **Download** (opens the
  release page) / **Skip This Version** / **Remind Me Later**. **MacExpert → Check for
  Updates…** always reports; **Check for updates automatically** (default on) sits beside it.
  `MacExpert/UpdateChecker.swift` is byte-identical across VU2CPL's Swift apps. Nothing is
  downloaded or installed automatically. Refined 2026-10-09: only a successful check (HTTP 200
  with a `tag_name`) stores the time — a failed one (offline, timeout, any HTTP error including
  the 403 rate limit, bad JSON) stores nothing and is retried at the next launch, or after 1 h
  while running; an hourly timer repeats the daily check for as long as the app runs (never
  while one of its dialogs is open); and a development build (version containing "dev", e.g.
  `build-app.sh`'s `0.0.0-dev`) never checks on its own — Check for Updates… still works.

### Changed
- **Releases are cut locally** with `release.sh` (build, embed + sign the ExtensionKit plugin,
  notarize + staple the `.app` and `.dmg`, package the `.radioplugin`, `SHA256SUMS`); the CI
  auto-release workflow was deleted 2026-06-28, so a push to `main` only runs CI (build + test
  + extension smoke build). `release.sh` now stamps the tag's version into `Info.plist` (it
  used to run after `build-app.sh`, which left `0.0.0-dev` in some 2.0.x bundles) and zips the
  app with `ditto --norsrc`, so the `.zip` carries no AppleDouble `._*` entries.

## [2.0.3] — 2026-06-03
### Added
- **CI + Release pipelines** (previously none): CI builds + tests the app and the plugin
  `.appex` on every PR and push to `main`. *(At the time a GitHub Release was also cut
  automatically on every merge to `main`; that was removed 2026-06-28 — see 2.0.10.)*
- **Out-of-process plugin** ([CONVERTING-A-PLUGIN.md](https://github.com/VU3ESV/AmateurRadioSuite/blob/main/docs/CONVERTING-A-PLUGIN.md)):
  an ExtensionKit `.appex` (`Xcode/`) + `scripts/make-radioplugin.sh` packaging
  `MacExpert.radioplugin`, so the suite can browse/install MacExpert and host it sandboxed via
  `EXHostViewController`. To avoid restructuring the package, the `.appex` recompiles the app's
  own sources (excluding the standalone `@main` + resources); **the standalone app and
  `Package.swift` are unchanged**.
  - *Deferred:* an in-process `RadioPlugin` adapter (would need a library/exe package split);
    the shipping suite hosts plugins out-of-process, so it isn't needed yet.

## [2.0.1] — 2026-04-30
### Changed
- Move all serial I/O off the main thread to a dedicated `ioQueue`.
### Added
- "Amp Powered Off" banner with a traffic watchdog; allow RCU capture in WebSocket mode.

## [2.0.0] — 2026-04-26
### Added
- Live two-way mirroring of the amplifier display via RCU LCD-frame parsing (serial +
  WebSocket parity), info screens, and a standby banner.
- Fixture-based regression tests for the RCU frame parser (7 screens, 18 tests) and a
  reverse-engineering write-up (`docs/REVERSE_ENGINEERING.md`).
- Universal (arm64 + x86_64) build via `lipo`; full-area alert banner, UI toggles, MID power
  scale; refreshed README.
