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
| **CloudpilotEmu** (cloudpilot-emu.github.io) | GPL-3.0-or-later (read 2026-12-02) | User-supplied Palm ROM | Web app first, but it also builds natively for macOS and Linux with an SDL window: `cloudpilot-emu` (OS 1-4, from POSE) and `cp-uarm` (OS 5, Tungsten E2/E3, rePalm). See the CloudpilotEmu results. |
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

## CloudpilotEmu results (2026-12-02, commit e798160 of 2026-11-30, read and build only)

- **Licence:** GPL-3.0-or-later (README, source headers "any later
  version"), so it is compatible with Floppy as a separate executable and
  even if combined. The Palm SDK question that hit PumpkinOS does not
  show up: no PalmSource notice in `src/` headers or `.cpp` files
  (searched). Its credits list Mu (SDCTL code), zip, NanoPB, argparse,
  FatFs and dosfstools; each licence still needs checking for
  `scripts/third-party-licenses.py` if bundled. The `src/skins` artwork
  is not used by the native build.
- **Native app exists:** `make bin` builds `cloudpilot-emu` (Dragonball,
  OS 1-4) and `cp-uarm` (OS 5), "for developers": an SDL window with no
  skin or audio, driven by a readline CLI. A session image or a ROM is
  the command-line argument; `--help` lists the options (not read yet).
  The CLI has `install <file> [file...]` ("Install databases"), which
  answers success, "device requires reset", out of memory and the like.
  So a launch can be scripted: ROM, install the `.prc`, run.
- **Built on macOS (this Mac, arm64, after the maintainer ran `brew
  install sdl2_image`):** both binaries link, 4.7 MB and 3.5 MB, against
  SDL2, SDL2_image, GNU readline and libcurl (Homebrew paths, so a release
  build bundles or statically builds them; SDL2_image needs PNG only, not
  Homebrew's jpeg-xl/openexr stack). Before that, two files failed on the
  missing **SDL2_image**. macOS's own readline (libedit) fails on `rl_done` and
  friends, so it needs Homebrew's GNU readline: add its include and `-L`
  to `Makefile.local` (done in the scratch copy, which then got past
  that). Submodule: `network-backend`. Expect a universal build to need
  both libraries built from source for a release (SDL2 is already
  bundled by Basilisk's build).
- **ROMs:** user-supplied, as with the Mac and Amiga guests. Palm ROMs
  are not free; the README points at PalmDB's collection and
  CloudpilotEmu's own site, which offers a rePalm paravirtualized ROM
  (Dmitry Grinberg's; its licence is not read yet, so whether it could
  count as free is open). A new `cd::SLOTS` entry, recognised by content
  (ROM header and size), with sources in `docs/legal-setupfiles.md`.
- **Limits it states:** OS 5 keyboard, clipboard and network are
  unavailable; Palm OS 5 apps need a fast host; some installs can crash
  the emulator while the launcher menu is open.
- **Command line (read from `--help`, 2026-12-02):** `cloudpilot-emu
  [-d device-id] [--net-native | --net-proxy URI] [--mount card.img]
  [--script file] [--small-window] <image or ROM>`; `cp-uarm [--nand f]
  [--sd f] [--ram-size 16|32] [--no-sound] [--display WxH] [--script f]
  <NOR ROM or session>`. Networking is off unless asked. `--script` runs
  CLI commands at startup: `install`, `launch`, `reset-soft/hard`,
  `mount`, `save-image`, so a launch config is a ROM plus a script file
  (rule: per-launch files under `library/run/palm/`). Readline history is
  kept in memory only (no file written).
- **Not checked:** an actual run (no display, no ROM): how `launch` names
  an app, how the emulator quits and whether it can exit when the script
  ends, what it writes outside a given folder, and the rePalm ROM's
  licence (see next point).
- **rePalm ROM licence (searched and read 2026-12-02): not free as far as
  anyone can show.** CloudpilotEmu's page and the author's rePalm page
  (dmitry.gr) state no licence or redistribution terms for the
  paravirtualized ROM. rePalm's own write-up works with Palm OS 5 system
  files (PACE.prc, Boot.prc from device ROMs), so the ROM very likely
  contains PalmSource/ACCESS code. A third-party repo carrying rePalm says
  no licence is granted unless the author grants it. Under rule 3, treat
  it as a user-supplied ROM, never bundled or offered like AROS, unless
  the author says otherwise in writing. Source LICENSE files in the
  rePalm release were not read.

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
