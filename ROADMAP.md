# Floppy roadmap

Progress and next phases, in the order to do them. Each open item has an
effort rating: **S** an hour or less, **M** a few hours to a day, **L**
several days, **XL** a week or more (hands-on work once nothing blocks it;
blockers are named beside the item). Detail lives in `CLAUDE.md`'s "Not
built yet" and in the docs linked per item. Started 2026-11-25 from those
lists.

## Windows 9x guest (new)

- [ ] [M] Spike rust-dos (https://github.com/dividebysandwich/rust-dos,
  GPL-2.0, built-in Windows 3.1/95/98 via `--win32`) as the emulator for
  Win9x-only handlers. Winamp 2.95 ran (below); what is left needs more
  Win9x programs the maintainer owns and a Mac with a display.
  **Upstream is at v1.11.0** (2026-12-22; read in its source and release
  notes 2026-12-28, not run): `GetPrivateProfileStructA` is still missing
  (only the `W` form is there, as a stub), so Winamp's plugins would still
  fail; the ActiveMovie control is still not registered (upstream #4546),
  so Media Player 6.4 would still quit; `RICHED20.DLL` now comes with its
  Windows 98; `run_lock=off` or a folder settles the run-lock problem
  below without redirecting `HOME`; the `win32*` settings are now
  `builtin_windows` and `windows_*` (old names still read); macOS builds
  still need Homebrew's SDL3. Do the rest of the spike on it. Spike of
  2026-11-25 (v1.9.3, macOS arm64, headless) found DOS batch runs, and
  `--no-config`, `-d`, `--log` and `--exit-with-parent` suit Floppy, but:
  the binary links Homebrew's SDL3 (bundle SDL3 or build our own), macOS
  zips are thin arm64/x86_64 and ad hoc signed (needs `lipo` merge plus
  hardened-runtime signing, as FS-UAE), and it writes
  `~/Library/Application Support/rust-dos/run-lock/` even with
  `--no-config` (redirect `HOME` to stay within rule 6). Rule 4: even with
  `--no-config` it asks rust-dos.com for a newer version at startup; a
  config with `version_check=never` stops it (set up in the gitignored
  `win9x/`). Targeted source audit of v1.9.3 (2026-11-25): no malicious code or
  telemetry found; network calls are fixed-URL and opt-in except the
  update check; `cargo audit` clean on a 2 Oct advisory DB; emulation
  core, `unsafe` blocks and binary-vs-source match NOT audited.
  Built-in Windows results (2026-11-25, logs in the gitignored `win9x/`):
  Windows Media Player 6.4 opens its windows, then quits by itself when
  `CoCreateInstance` for its ActiveMovie control returns 0x80040154 (class
  not registered): COM-based apps are out of reach for now. Winamp 2.95's
  installer runs and installs; `winamp.exe` starts, then ends with exit
  code FF because a plugin calls `KERNEL32.GetPrivateProfileStructA`,
  which the built-in Windows lacks (also missing: `wmaudsdk.dll`,
  `RichEd20.dll`). With only `IN_MP3`, `IN_WAVE` and `OUT_WAVE` left in
  `PLUGINS`, `winamp.exe` runs (confirmed by the maintainer, 2026-11-25):
  plain Win32 apps are viable, and `DEMO.MP3` plays through the Mac's
  speakers (confirmed by the maintainer, 2026-11-25). Next: put the
  parked plugins back one at a time to
  name the one that needs `GetPrivateProfileStructA`, then try FruityLoops
  or Buzz and a Win9x app that opens an obsolete format (Word Pro,
  Publisher); an upstream issue is drafted, not posted (the maintainer
  decides). Fallbacks if it
  fails: 86Box or DOSBox-X with a user-supplied Win9x image (a new
  `cd::SLOTS` entry). Detail: `docs/emulators.md`.
- [x] Decisions made 2026-11-25 (`docs/windows-guest.md`): the guest is
  called Windows, macOS packaging is a pinned-commit CI build, it ships
  experimental, installer and portable folders both in the first release.
- [ ] [S] Post the upstream Winamp issue (drafted; the maintainer's call).
  Still worth posting: v1.11.0 has the same gap, and a search of upstream's
  issues for it found none (2026-12-28). Name v1.11.0 in it after a rerun.
- [ ] [XL] Windows guest, macOS packaging: a `rust-dos.yml` CI workflow
  building a universal app with SDL3 from a pinned commit (as
  `basilisk.yml`), `fetch-rust-dos.sh`, signing, sources, licences. Detail:
  `docs/windows-guest.md`.
- [ ] [L] Windows guest, core: `GuestOs::Windows`, `windows.rs`, launch config
  that always turns the network settings off (with a test), CLI, drops.
- [ ] [M] Windows guest, UI in both themes.
- [ ] [L] Windows guest, installer flow (run, diff `C:\PROGRAM FILES`, add).
- [ ] [M] Windows guest, documents auto-open with Winamp 2.95 as the first
  verified handler.
- [ ] [L] Windows guest on Linux (SDL3), then [M] Windows, with parity rows.
- [ ] [M] Win9x handler data, Floppy AI version and Safeguards row, docs.
- [ ] [XL] Optional: real Win98 image mode (user-supplied VHD slot).

## Palm OS guest (new)

**Parked 2026-12-02 by the maintainer.** Scope and candidates:
`docs/palm-guest.md` (nothing built). Picks up at a CloudpilotEmu run,
which needs a Palm ROM and a display, and the SDK-header decision for
PumpkinOS.

- [ ] [M] Spike PumpkinOS, rest of it. Read and built 2026-12-02
  (`docs/palm-guest.md`, "Spike results"): GPL-3.0, no ROM needed, `.prc`
  install by folder or drop. Found two blockers: (1) the repo carries
  PalmSource SDK headers whose licence forbids redistribution, and every
  release must ship the emulator's source, so ask the author or find a
  build that leaves them out (the maintainer's call); (2) no macOS
  target, a port is needed. Left: run it on a Linux machine with a
  display, check what it writes outside its folder and any network use.
- [ ] [S] Decide on the SDK-header question (above): contact upstream,
  or drop PumpkinOS for the CloudpilotEmu fallback. Blocks the Palm items
  below.
- [ ] [L] Palm guest, core: `GuestOs::Palm`, `palm.rs` (header sanity
  check, no magic number), `library/palm/`, Documents sorted by creator
  ID, CLI `--os palm`, `drops.rs`, Safeguards row and a malformed-header
  test.
- [ ] [M] Palm guest, UI in both themes.
- [ ] [XL] Palm guest, macOS packaging: CI build from a pinned commit,
  signing, source and licences (after the spike).
- [ ] [L] Palm guest on Linux, then [M] Windows, with parity rows.
- [ ] [M] Palm handler data (`docs/app-handlers.md`, `HANDLERS`), Floppy
  AI version.
- [ ] [M] Spike CloudpilotEmu (`docs/palm-guest.md`, "CloudpilotEmu
  results"): GPL-3.0-or-later, native `cloudpilot-emu`/`cp-uarm` with an
  `install` command, no SDK-header problem; builds on macOS (2026-12-02: both
  binaries, `--script` runs `install`/`launch`). Left: run it with a ROM
  (needs one from the maintainer) and a display, check `launch` and how it
  quits, check what it writes outside its folder, (the rePalm ROM's licence is not stated and it likely holds Palm OS 5
  code, so it counts as a user-supplied ROM, not a free fallback).
- [ ] [XL] If PumpkinOS is dropped: the CloudpilotEmu guest, with a
  user-supplied ROM slot in `cd::SLOTS` (Palm OS up to 5).

## Releases and signing

- [x] First signed and notarized run of `scripts/sign-macos.sh` with a real
  Developer ID: Floppy 0.6.1, published as `Floppy_0.6.1_universal.app.zip`.
  The installed copy carries a stapled ticket, and it and all three
  emulators have the hardened runtime (read 2026-12-28).
- [ ] [S] Check that DOSBox, FS-UAE and Basilisk II launch from the signed
  0.6.1 under the hardened runtime, on Apple Silicon and Intel (Basilisk
  II's entitlements are a guess); no result is recorded. Needs the
  maintainer, a Mac ROM for Basilisk II, and an Intel Mac for that half.
- [x] Release builds in their own folder (2026-12-28): `build-release.sh`
  builds into the gitignored `target-release/`, whatever Cargo's
  `target-dir` setting says, and stops on a missing, leftover or
  wrong-version app; the signing, publishing and sources scripts look there
  too. CI keeps `src-tauri/target`. Not yet run with the Developer ID: the
  next Mac release does.
- [ ] [S] The same for `build-windows.ps1`, which still looks in
  `src-tauri/target`: only matters on a Windows machine with a Cargo
  `target-dir` setting. Goes with the next Windows change, since pushing
  it runs the Windows build, which publishes.
- [ ] [M] Windows installer signing (Authenticode) to stop SmartScreen's
  warning. Blocked on a certificate.

## Core features

- [ ] [M] Single-instance handling: a second `floppy import …` while
  Floppy runs opens a second window; forward it instead.
- [ ] [M] Per-app DOSBox settings (cycles, machine type, sound).
- [ ] [L] Auto-open a Mac app (alias in the startup disk's Startup Items)
  or an Amiga folder app (`user-startup`), so the guest opens it itself.
- [ ] [XL] SheepShaver for PowerPC-only Mac apps (Mac OS 8.5 to 9.0.4).
- [ ] [S] More known-good hashes as users report copies not listed (the
  IIci's single-file ROM dump, for one): edit
  `scripts/update-known-hashes.py`, never `known_files.rs`. Ongoing.

## Platform parity (`docs/platform-parity.md`)

- [ ] [L] Linux: old-media watcher (udev and a polkit prompt).
- [ ] [M] Linux: files opened from the desktop (`.desktop` MIME types plus
  single-instance forwarding; after single-instance handling).
- [ ] [M] Linux: the Diskette handoff.
- [ ] [S] Linux: check udisks disc mounting on a real desktop.
- [ ] [XL] Windows beyond the beta: Basilisk II for Windows (a job in
  `basilisk.yml`), old-media pickup, the Diskette handoff,
  single-instance forwarding.
- [ ] [S] Check the Windows beta on a real Windows desktop (CI only builds
  and unit-tests it).

## Shared UI

- [ ] [M] Adopt the ansiapps family's shared UI kit: committed copies of its
  `errors`, `progress`, `startup` and `theme` modules (`theme` brings
  `glyphs`) in place of Floppy's own, the ANSIapps Mono font in place of
  the IBM VGA files and their credit, and `docs/ansiapps-theme.md` and
  `docs/ansiapps-color-contrast.md` cut down to where Floppy's theme
  differs (phosphor green `--accent`, its own classes). Floppy is public,
  so it keeps copies, never pointers to the kit. Blocked on the
  maintainer granting Floppy the kit's MIT copies (checked 2026-12-28: still
  no Floppy entry in the packages repo's `grants.toml`; once granted, run
  its `tools/sync.mjs` and follow the kit's `ADOPTING.md`).
