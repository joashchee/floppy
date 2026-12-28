# The Windows guest (Win 3.1, 95, 98): scope

Status: **scoped 2026-11-25, nothing built.** Decisions made 2026-11-25 are
at the end; one question is still open. Effort ratings are `ROADMAP.md`'s (S, M, L, XL).

## Why, and with what

Floppy opens old files in the app that made them. Its guests (DOS, classic
Mac, Amiga) don't run Win95/98-era Win32 apps, which are the only apps
for many late-90s formats (Word Pro `.LWP`, Publisher `.PUB`, Paint Shop
Pro, FruityLoops `.FLP`, and the players in `docs/app-handlers.md`'s
"Windows 9x" section).

**Emulator: rust-dos** (https://github.com/dividebysandwich/rust-dos,
GPL-2.0-or-later, v1.9.3), using its *built-in Windows* (`win32=true`,
`win32_version=98se`): system DLLs written into the emulator, so **no
Windows copy is needed** (rule 3, and rule 9's friction goal). The
alternative, a real Win98 image on 86Box or DOSBox-X, needs the user's own
Windows plus BIOS ROMs; it stays a later option (phase 9).

### What the spike showed (2026-11-25, macOS arm64)

| Test | Result |
|---|---|
| DOS batch files | Run, output on stdout |
| Winamp 2.95 installer | Runs and installs to `C:\PROGRAM FILES\WINAMP` |
| `winamp.exe` | Runs, draws its windows, plays an MP3 through the Mac's speakers, once plugins that call the missing `KERNEL32.GetPrivateProfileStructA` are parked |
| Windows Media Player 6.4 | Opens windows, then quits: its ActiveMovie COM control isn't registered (`CoCreateInstance` = `0x80040154`) |
| Winamp from winamp.com (2024) | Not a Win9x program (needs Windows 6.0); not a valid test |

So: **plain Win32 apps work; COM-heavy apps don't yet.** The built-in
Windows is "experimental" upstream, and the project is a single
maintainer's, created Dec 2025, with hundreds of open issues. The guest
must be labelled experimental and its handlers verified one by one.

A targeted source audit found no malicious code or telemetry (see the
roadmap); the emulation core and `unsafe` blocks are unaudited.

**Since the spike: v1.11.0** (2026-12-22; its source and release notes read
2026-12-28, not run, and the audit above not repeated):

- Still missing: `GetPrivateProfileStructA` (the `W` form is a stub) and the
  ActiveMovie control (upstream #4546). `RICHED20.DLL` now comes with its
  Windows 98 and 98 SE.
- Settings renamed: `win32` is `builtin_windows` (default `auto`),
  `win32_version` is `windows_version`, `win32_desktop` is
  `windows_resolution`. Old names still work, but rust-dos rewrites a
  writable config with the new ones, so Floppy should write the new names.
- `run_lock` (`on`, `off` or a folder) may replace the `HOME` redirect
  below. `version_check=never` is what upstream documents for copies
  shipped with a program; `almanac_auto` is still off by default.
- Windows 98 now starts at 800x600 unless `windows_resolution` is set.
- macOS builds still link Homebrew's SDL3, so the CI build stands.

## Design

### The guest
- `GuestOs::Windows` (`"windows"`), library folder `library/windows/`, **shared
  into rust-dos whole as drive C:**, as DOS is (`-d`). One machine, one
  registry (`C:\REGISTRY.REG`, a text file the emulator keeps in drive C:),
  so installs persist in the library like everything else.
- `windows.rs`: writes a per-launch config under `library/run/rust-dos/<id>.conf`
  and runs `rust-dos --config <it> -d library/windows --log <it>.log
  --exit-with-parent`, with `HOME` pointed at `library/run/rust-dos/home`
  (rust-dos writes run-lock files under `~/Library/Application Support`,
  which would break rule 6). The config **always** has
  `version_check=never` and `almanac_auto=false` (rule 4: rust-dos asks
  rust-dos.com for its version at startup otherwise, even with
  `--no-config`; verified in the spike), `win32=true`,
  `win32_version=98se`, and an `[autoexec]` that does `C:`, `CD <app dir>`,
  `<program> [<document>]`. Quote and reject bad characters as `dos.rs`
  does. Never start the debug server, `--relay`, or the settings pages
  that download ROMs.
- Many apps at once are fine (shared drive, like DOS), unless two write
  the registry at the same time: `single_instance` true for the first
  version, relaxed once checked.
- `Start Windows` (a guest with no app): the DOS prompt with C: set; the
  user types a program's name. Same `start_guest` stand-in as the others.

### Apps: install, don't just copy
Win9x apps usually need their installer run to write files and registry
keys. So importing differs from the other guests:
1. A dropped installer (`SETUP.EXE`, NSIS, InstallShield, Inno, a zip or
   disc image of one) is judged by contents in `drops.rs` (new kind:
   *Windows installer*).
2. Floppy runs it in the guest (config as above, installer as the
   program), watches drive C:, and when it ends, diffs `C:\PROGRAM FILES`
   (and `C:\WINDOWS` for shared DLLs, noted but not tracked) against a
   snapshot (as `session-ended` already does for DOS).
3. New folders become apps, programs ranked as `dos.rs` does, the
   installer's own `SETUP.EXE` excluded.
4. A portable app (already a folder with an `.exe`) imports like a DOS
   folder.
Removing an app deletes its folder only; the registry keys stay (said in
the confirm dialog). The 8.3 names the built-in DOS shows (`PROGRA~1`)
are handled by launching through short names generated the way `dos.rs`
does.

### Documents
`library/windows/DOCS/<TYPE>/` as the others (`documents::docs_dir`,
`type_folder` = the extension). **Auto-open is possible from day one**
(unlike Mac and Amiga): `PROGRAM.EXE C:\DOCS\TYPE\FILE`, through
`open_document` and the `session-ended` snapshot. Needs a real test with
an app that takes a path on the command line (Winamp does).

### Setup files
**None.** The built-in Windows needs no user-supplied system files, so
`cd::SLOTS` is unchanged and the guest is "complete" at once (rule 9).
`GuestStatus.complete` is always true; nothing in backup, Files Disc or
Downloads pickup changes. A real-Windows-image mode would add a slot
(phase 9).

### UI and data
- A fourth guest tile and tab, labelled "Windows (experimental)";
  `src/lib/types.ts`, `App.tsx` (about 58 places mention a guest),
  `icons.tsx` (a glyph and its CP437 twin), ANSIapps frames
  (`textmode.ts`), `testChecklist.ts`. Checked in both themes and with
  Check the Grid.
- `floppy import|open --os windows` (`cli.rs`).
- Handlers: `HANDLERS` rows for `windows` and the existing "Windows 9x"
  tables in `docs/app-handlers.md` promoted to real rows, program names
  and extensions per guest; "Known versions" fingerprints by size and
  SHA-256 of the program. Winamp 2.95 is the first *verified* row.
- Floppy AI: bump the version (`docs/floppy-ai.md`) when handlers land,
  add a **Safeguards** row for the new ways in (installers dropped from
  other people, an installer's file flood into `C:\`, a guest that writes
  `REGISTRY.REG`), and a test that tries each.

## Packaging

rust-dos is bundled the way the other emulators are (separate executable,
aggregation), under `src-tauri/resources/rust-dos/`, a pinned version with
SHA-256 per platform in `scripts/fetch-rust-dos.sh`, and its source
(`SRC_URL`/`SRC_SHA256`) fetched by `fetch-sources.sh` into every release,
plus its `THIRD-PARTY-NOTICES` and `LICENSE` in `licenses/`. Nothing
rust-dos downloads at run time is ever reachable from Floppy.

| Platform | Plan | Problems found |
|---|---|---|
| macOS | Fetch upstream's `macos-aarch64` and `macos-x86_64` zips; merge with `lipo` into one universal `rust-dos.app`, as FS-UAE. **Replace the link to `/opt/homebrew/opt/sdl3/lib/libSDL3.0.dylib`** with a bundled universal SDL3 (zlib licence; from SDL's releases) via `install_name_tool`; re-sign inside-out with the hardened runtime (no JIT found, so likely no entitlements). | Upstream's binaries are ad hoc signed and need Homebrew's SDL3. Alternative: Floppy's own build workflow from a pinned commit, as `basilisk.yml` (cleaner, slower to set up). |
| Linux | Upstream's `linux-x86_64` `tar.gz` (a `-compat` build also exists). | SDL3 isn't in Ubuntu 22.04; check what the tarball bundles, else bundle SDL3. The `.deb`/`.rpm` stay AppImage-free (rule in CLAUDE.md). |
| Windows | Upstream's Windows zip, pinned in `fetch-windows-emulators.ps1`. | Not yet looked at; parity row says so. |

`build-release.sh` / `sign-macos.sh` / `third-party-licenses.py` /
`tauri.conf.json` each get a rust-dos entry; the `$HOME` leak check skips
it like the other emulators (its binary embeds build paths).

## Rules check

| Rule | How it holds |
|---|---|
| 1 GPL | rust-dos is GPL-2.0-or-later; run as a separate process; its notices and source ship in every release |
| 2 separate programs | Same: a config file and a process, nothing linked |
| 3 no guest software | The built-in Windows is rust-dos's own code; apps and installers are the user's. Never bundle or download one, however free (Winamp, WMP included) |
| 4 no network | `version_check=never`, no almanac, no downloads, no relay, no debug server, in a config Floppy writes every launch; **a test must assert it**. Guest networking (`ne2000`) stays off |
| 5, 6 identifier, data dir | Unchanged; `HOME` redirected into `library/run` |
| 7 parity | macOS and Linux together, a parity row for Windows |
| 9 friction | No setup files; installer dropped, app appears; documents open in their app |

## Phases (in order)

1. [S] Decide the open questions below.
2. [L] macOS packaging: `fetch-rust-dos.sh`, universal merge, bundled SDL3, signing, sources, licences, leak check.
3. [L] Core guest: `GuestOs::Windows` through `library.rs`, `emulator.rs`, `windows.rs`, `commands.rs`, `cli.rs`, `documents.rs`, `drops.rs`, with config-generation unit tests (including "never writes a network setting on").
4. [M] UI: tile, tab, icons, both themes, Check the Grid.
5. [L] Install flow: installer detection, run, snapshot diff, remove.
6. [M] Documents auto-open, with a verified handler (Winamp 2.95) and the Verify flow.
7. [L] Linux packaging and parity (SDL3).
8. [M] Windows packaging, then a real-desktop check.
9. [M] Handler data: promote the researched rows, Floppy AI version and Safeguards row, `docs/emulators.md`, `docs/platform-parity.md`, CHANGELOG.
10. [XL, optional] Real Win98 image mode (a `cd::SLOTS` entry for the user's VHD) for apps the built-in Windows can't run, on rust-dos or 86Box.

Total: several weeks of hands-on work for 2 to 9. Upstream fixes (the
missing `GetPrivateProfileStructA`, `wmaudsdk.dll`, COM) arrive on
their schedule; a pinned version means Floppy only gets them when bumped.

## Decisions (2026-11-25)

1. **Name:** the guest is **Windows** (`GuestOs::Windows`, `--os windows`,
   `library/windows/`, tab "Windows (experimental)"), since the built-in
   Windows also runs Windows 3.1 programs. Handler rows may say which
   versions they were tested on.
2. **macOS packaging: build from a pinned commit in CI**, like
   `basilisk.yml`: a workflow builds a universal `rust-dos.app` with SDL3
   included, publishes a `rust-dos-<date>-<commit>` release of this repo
   with the exact source, and `fetch-rust-dos.sh` pins its hashes. This
   replaces the lipo-merge plan in the table above for macOS (the SDL3
   link problem then goes away at build time); Linux and Windows can use
   the same workflow. It makes phase 2 larger (L to XL).
3. **Ship as experimental in the default build,** labelled so in the tab,
   the tile and About.
4. **Both flows in the first release:** running an installer, and
   importing a portable app folder.

## Still open

- **Upstream issue:** the Winamp issue is drafted but unposted. The
  maintainer decides when, and agrees how to track upstream fixes (a
  pinned commit means Floppy only gets them when bumped).
