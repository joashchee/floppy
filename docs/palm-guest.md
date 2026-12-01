# The Palm OS guest: scope

Status: **scoped 2026-12-02, nothing built.** Effort ratings are
`ROADMAP.md`'s (S, M, L, XL). Palm OS means the 1996-2004 handhelds
(Palm Pilot, Palm III/V/m, Handspring Visor, Sony CLIE, Garnet), **not
webOS**.

## Why

Floppy opens old files in the app that made them. Palm apps (`.prc`) and
databases (`.pdb`, `.pqa`: memos, address books, PalmDOC and Mobipocket
e-books, game saves) have no other home on a modern desktop. A fourth
guest also costs the least of any: apps are small, there is no installer.

## Candidate emulators (searched 2026-12-02; verify each before relying on it)

| Option | Licence | ROM | Notes |
|---|---|---|---|
| **PumpkinOS** (github.com/migueletto/PumpkinOS) | GPL-3.0 (read 2026-12-02), plus bundled parts: see the spike results | None: a reimplementation of Palm OS that also runs 68k apps | Best fit for rules 3 and 9, like AROS (free, open source, so not "guest software"). Pre-1.0. Reports say a `.prc` is installed by copying it into a `vfs/app_install` folder. macOS build, display layer and what it writes outside its folder are unverified. |
| **CloudpilotEmu** (cloudpilot-emu.github.io) | GPL-3.0 (fine: rule 1's "or later") | User-supplied Palm ROM | Descends from POSE, Palm OS up to 4.1. Web first; no documented command-line `.prc` install. May need its embedded web build. |
| **POSE** | GPL-2.0 | User-supplied | No maintained macOS build; Palm OS 4 and earlier only. |
| **Mu** | CC BY-NC | User-supplied | **Not used:** non-commercial terms don't sit with rule 1. |

Palm ROMs are copyrighted: never bundled or downloaded (rule 3). With
PumpkinOS none is needed, so there are no new `cd::SLOTS` entries; with
CloudpilotEmu there would be one per ROM, with legal sources in
`docs/legal-setupfiles.md`.

## Spike results (2026-12-02, commit 63799b5 of 2026-12-01, read and build only)

- **Licence:** the project is **GPL-3.0** (its `LICENSE`). As a separate
  executable beside Floppy (GPL-2.0-or-later) that is aggregation, fine.
  Its `licenses/` folder lists Musashi (68k), Unicorn (ARM), uARM, Lua,
  duktape, SDL2, softfloat and stb.
- **Blocker to settle: Palm SDK headers.** `licenses/PalmOS_SDK.txt` is
  PalmSource's SDK agreement, which says the Software may not be
  distributed and grants no rights in its source. 206 files under
  `src/` carry PalmSource or Palm notices, among them `src/PalmOS/*.h`.
  Floppy's releases must carry the emulators' exact source (rule 8), so
  shipping that tree would redistribute those headers. Options: ask the
  author what their position is, check whether a build can leave those
  files out (rewritten headers), or drop PumpkinOS. Not decided.
- **No macOS target upstream.** `common.mak` knows GNU/Linux, filc, Msys,
  Haiku and Serenity; it calls `uname -o`, which macOS lacks. Forcing
  `OSNAME=GNU/Linux` on a Mac stops at `sys/vfs.h` and `-lrt`, so a macOS
  port is real work (an `OSNAME` branch, `statfs`, no `librt`, a dylib
  extension, SDL2 window module). Linux builds as documented (SDL2 or
  SDL3, X11 or Wayland).
- **Install and run, from the README:** a dropped `.prc` is installed,
  and `vfs/app_install/` is scanned at startup, each `.prc` removed and
  expanded into `vfs/app_storage/`. The launcher starts first. Debug
  builds write `pumpkin.log`. Floppy can script the folder.
- **Not checked:** whether it runs (no display, no Linux here), what it
  writes outside its folder, network use, and 68k app quality.

## Design (if the spike passes)

- `GuestOs::Palm`, `palm.rs`, `library/palm/<name>/` per app, and a
  reserved `Documents` folder sorted by creator ID (the Palm equivalent
  of the Finder type), like the other guests.
- **Recognising files:** a `.prc`/`.pdb`/`.pqa` has no magic number. Its
  78-byte big-endian header (32-byte NUL-terminated name, attributes,
  dates in 1904-based seconds, type at offset 60, creator at 64, entry
  count at 76, then the entry list) must make sense (entries fit the
  file, offsets increase and stay inside it, dates plausible), and the
  extension must match. A `drops.rs` judgement: contents 3 only when the
  header checks out. Hostile input: add a Safeguards row and a test with
  a malformed header (CLAUDE.md's standing rule).
- **Launch:** a per-launch folder under `library/run/palm/` with the
  app copied into the emulator's install folder, network off, never the
  user's own emulator settings (as DOSBox's `--noprimaryconf`).
- **Documents** open in the app whose creator ID matches (a PalmDOC
  `REAd`, a Mobipocket `MOBI`), the same matching `documents.rs` does.
- `floppy open --os palm <file>` and `floppy import --os palm <path>`
  (`cli.rs`): the interface other programs use (rule 2).
- Handler data in `docs/app-handlers.md` (a "Palm OS" section) and
  `HANDLERS`, with a Floppy AI version bump.

## Phases

1. [M] Spike PumpkinOS (licence, macOS build, headless install, offline,
   writes outside its folder).
2. [L] Core. 3. [M] UI in both themes. 4. [XL] macOS packaging (a
   pinned-commit CI build like `basilisk.yml`, signing, source, licences).
5. [L] Linux, then Windows, with parity rows. 6. [M] Handler data.
7. [XL] Fallback only if the spike fails: CloudpilotEmu with a ROM slot.

## Open questions

- PumpkinOS's licence and whether its 68k emulation is good enough for
  the games and e-book readers people want.
- Whether Palm OS 5 (ARM) apps run at all (PumpkinOS: probably only
  recompiled ones).
- A Palm Desktop / HotSync backup folder as an import source: layout
  unverified; recognise by folder shape only.
