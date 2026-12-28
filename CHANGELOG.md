# Changelog

All notable changes to Floppy are recorded here. Format loosely follows
[Keep a Changelog](https://keepachangelog.com/), newest first.

Update this file whenever a change lands. A short bullet is enough, dated
against the day the change was made.

## Unreleased

- **Roadmap** (2026-12-13): a Shared UI item, adopting the family's shared
  UI kit, blocked on the maintainer's grant.
- **Roadmap** (2026-12-17): hub refresh. The shared UI kit grant is still
  missing from the packages repo's `grants.toml`; no other item moved.
- **Roadmap** (2026-12-28): stale items refreshed. Mac signing and
  notarization is done (0.6.1), leaving a launch check of the emulators;
  rust-dos is at v1.11.0 with the Winamp gap still there
  (`docs/windows-guest.md`); new item: release scripts look in the wrong
  folder when Cargo's `target-dir` is set.
- **Release builds** (2026-12-28): `build-release.sh` builds into its own
  `target-release/` folder, so a Cargo `target-dir` setting can't send the
  build where the signing and publishing scripts don't look. It clears the
  last build's bundles first, and fails when the binary or app is missing
  or has the wrong version (before, the path check passed on a build that
  wasn't there).

## 0.6.2 (2026-12-02)

A checkpoint: documentation and roadmap only, no app changes.

- **Palm OS guest scoped** (2026-12-02): `docs/palm-guest.md`: emulator
  candidates and licences (PumpkinOS first, CloudpilotEmu as fallback),
  design, phases; `ROADMAP.md` gains a Palm OS section. Nothing built.
- **PumpkinOS spike, first half** (2026-12-02): licence read (GPL-3.0, but
  it carries PalmSource SDK headers that forbid redistribution), no macOS
  target (build fails at `sys/vfs.h`). Findings in `docs/palm-guest.md`.
- **CloudpilotEmu spike, first half** (2026-12-02): GPL-3.0-or-later,
  a native build with an `install` command, no SDK-header problem;
  builds on macOS, scriptable with `--script`. Findings in
  `docs/palm-guest.md`.
- **Windows 9x guest scoped** (2026-11-25): `docs/windows-guest.md`:
  rust-dos's built-in Windows, no setup files, phases and open questions.
  Nothing built yet.
- **Windows 9x research** (2026-11-25): `docs/app-handlers.md` gains a
  "Windows 9x" section: candidate apps and legacy players still
  downloadable. Research only, not read by Floppy.
- **Roadmap started** (2026-11-25): `ROADMAP.md` lists the unfinished work
  from `CLAUDE.md`'s "Not built yet", plus a rust-dos spike for running
  Windows 9x-only handlers.

- **Music players as app handlers** (2026-10-15): EaglePlayer,
  DeliTracker, HippoPlayer and mdxplay (Amiga) and NerdTracker II (DOS)
  join the handlers list, for old music formats that today's players
  mostly can't play. They reach the library through the wanted-apps list
  and Import Apps Disc; opening Amiga music by its name prefix isn't
  built yet.

## 0.6.1 (2026-10-12)

- **Linux packages build on GitHub Actions** (2026-10-12): the release
  build's `$HOME` leak check now skips the bundled emulators. DOSBox
  Staging's and Basilisk II's Linux builds carry their own CI's
  `/home/runner`, which is the build machine's `$HOME` on a GitHub
  runner, so 0.6.0 shipped for Windows only. A failed Linux build now
  shows its last lines as annotations, readable without signing in.

## 0.6.0 (2026-10-12)

- **Public betas for macOS, Windows and Linux** (2026-10-12), published
  the way Coupler is: each version is a release of Floppy's GitHub
  repository, which ansiapps.com's download buttons link to (rule 8
  changed from the never-built R2 plan).
  - **Windows and Linux on GitHub Actions**: `windows.yml` (renamed from
    `windows-build.yml`) builds the NSIS installer and MSI and
    `linux.yml` the `.deb` and `.rpm` (Ubuntu 22.04; no AppImage), each
    after the unit tests and type check, on free standard runners only.
    Every successful run on `main` or a `v*` tag is published by
    `scripts/publish-release.sh` (rewritten): to the version's release,
    titled "(public beta)" with a beta notice and the CHANGELOG section,
    or to a `dev` prerelease between versions. The emulators' GPL source
    and the AROS notice go on every release.
  - **The Mac download is universal** (Apple Silicon and Intel):
    `fetch-fs-uae.sh` merges FS-UAE's two builds into one app with
    `lipo`, and `build-release.sh` builds `universal-apple-darwin`,
    finds the Developer ID by itself, checks the notarytool profile up
    front, fails unless Gatekeeper accepts the result, and zips it as
    `Floppy_<version>_universal.app.zip` for `publish-release.sh` to
    upload. `FLOPPY_UNSIGNED=1` tries a build without an Apple account.
  - On Windows, the Mac tab's missing-emulator strip now says plainly
    that classic Mac apps don't run on Windows yet.

- **Windows build groundwork** (2026-10-05): added a native Windows build
  script and CI build, hash-verified DOSBox Staging and FS-UAE fetches,
  Windows emulator discovery and quit handling, read-only ISO mounting,
  Windows-specific file-manager and emulator-picker labels, and Windows
  build/runtime checks in App Testing. Windows support remains
  experimental: Basilisk II is not bundled, and old-media pickup,
  Diskette handoff, single-instance forwarding, and signed publishing
  still need implementation and Windows-host verification.
- **Windows Actions runtime** (2026-10-05): upgraded checkout, Node.js and
  Python setup actions to Node 24-compatible releases.
- **Windows test compatibility** (2026-10-05): findings tests now use and
  scrub `USERPROFILE` when `HOME` isn't set, and Amiga import tests use a
  portable invalid filename character.
- **Windows installer build** (2026-10-05): decode Cargo metadata as UTF-8
  when generating bundled third-party licenses, independent of the Windows
  console code page.
- **Windows build privacy check** (2026-10-05): pass Rust path remapping
  flags through Cargo's encoded-flags interface so Windows paths are
  preserved exactly.

## 0.5.0 (2026-10-03)

- **Matched the rest of the ansiapps conventions** (2026-10-03):
  - **The ANSIapps theme is on the grid**, the family's rule since
    2026-09-30: every character in a cell of the 8×16 grid from the
    window's top left. The page is no longer centered by the browser
    (whole-cell padding, a width rounded to whole cells, at most 160
    columns), rows line up along their tops, vertical spacing is in
    whole rows, dialogs sit at a fixed place three rows down rather than
    centered on the window's height, the drop targets start at the top
    left, guest tiles are 24 cells wide, and the launch screen and frame
    titles are centered by whole cells. Scrolling comes to rest on a
    whole row (`lib/grid.ts`).
  - **Dev builds' gear menu has App Testing** (the family's checklist
    overlay, `testChecklist.ts`, exported through
    `export_app_testing_report`) and **Check the Grid** (Ctrl+Cmd+G),
    which outlines anything off the grid. Neither reaches a release build.
  - `docs/ansiapps-theme.md` gains "The grid" and drops the retired
    `▄`/`▀` button shadow from "How Floppy draws it".
- **Dependencies updated** (2026-10-03): Tauri 2.12 (crates and
  `@tauri-apps/*` packages, dialog 2.8, opener 2.7), Vite 8.3.2 and the
  other crates within their semver ranges. Licenses re-checked (no new
  Apache-2.0-only crates) and `third-party-licenses.txt` regenerated.
  TypeScript stays on 6.0 (7.0 is a major upgrade).
- **Caught up with the other ansiapps apps** (2026-10-03):
  - **In-development warning on first run.** Before any window, a native
    dialog says Floppy is still in development, use at your own risk.
    **OK** opens Floppy and is remembered; **I'll Be Back.** quits having
    created nothing (`first_run.rs`; the window is now built only after
    OK, and a command-line import or the old-media watcher waits for it).
  - The gear menu's theme toggle reads just **ANSIapps theme**.
  - **Every license text ships in the app** (as in the other ansiapps
    apps): `scripts/third-party-licenses.py` writes
    `src-tauri/resources/licenses/third-party-licenses.txt` (each linked
    crate's and npm package's license, plus the font's) and `GPL-2.0.txt`,
    bundled as resources. About has **Show Licenses**. `build-release.sh`
    regenerates it per platform and remaps a custom `CARGO_HOME` too.
  - **ANSIapps buttons are just clickable:** flat green bars with no
    `▄`/`▀` shadow that never move when pressed (a moving button could
    lose the click). Pressed shows black on cyan.

- **`--bundles app` builds no longer fail on a stale DMG folder**
  (2026-09-29): `sign-macos.sh` rebuilt the DMG whenever `bundle/dmg/`
  existed, so a folder left by an earlier DMG build sent an app-only
  build to `hdiutil` and stopped it before the sources and the install.
  It now rebuilds only a DMG Tauri made in this build (newer than the
  app).

- **ANSIapps theme: contrast fixes and the coming theme pack**
  (2026-09-29), from the family's new rules: every text/background pair
  now comes from `docs/ansiapps-color-contrast.md` (Floppy's copy of the
  ranking, with its audit). Warnings are light red on their own black
  cell instead of light red on blue or red on cyan and gray (all too
  faint); a select's `▼` is black on green; the drop target is black on
  cyan instead of white; muted text on a highlighted menu item turns
  black. `docs/ansiapps-theme.md` adds the ANSI art theme pack to be
  drawn in Stylus, and allows frame-by-frame animation (3 Hz at most, a
  still frame under reduced motion). CLAUDE.md: "build the macOS app"
  means the `.app` only.

- **Getting releases to ansiapps.com** (2026-09-29):
  `scripts/sign-macos.sh` restores the emulators' symlinks in the built
  app, and with a Developer ID signs the three emulators and Floppy,
  then notarizes and staples the app and DMG (run by
  `build-release.sh`). `scripts/publish-release.sh` uploads a release to
  `downloads.ansiapps.com` without ever replacing a file, writes its
  checksums, puts the GPL sources on the GitHub release, and prints the
  site's download links.

## 0.4.0 (2026-09-29)

- **Feedback for everything you do, and a loading screen** (2026-09-29),
  the ansiapps apps' shared conventions (Diskette is the reference):
  - Every action shows a labeled progress bar while it runs and ends
    with a message or an error. Actions that used to finish silently now
    say what they did: Launch and Start ("Starting…" on the button),
    Quit, renaming an app, Runs/Opens, Is and Version, Also opens,
    Errors and Share, the Amiga model, Ignore on an old disk, Not Now on
    the backup offer, and Ask Later.
  - Importing an app counts the bytes copied or unpacked (the new
    `import-progress` event), so a folder or zip import has a real bar,
    and a batch of drops counts its items. Copying an old disk counts
    bytes too. Every counting bar says when it should be done ("About 4
    min left, done around 14:32").
  - The window opens on a Floppy splash instead of a blank page, with a
    bar over the launch-time loading, in both themes.
  - The app being removed grays out, and its buttons wait until it's gone.

- **Start DOS, Start Classic Mac, Start Amiga** (2026-09-28): once a
  guest has every setup file, a Start button boots it with no app. For
  DOS it's at the top of the Library panel (a `C:\` prompt with the
  whole library as C:), and for the Mac and Amiga just under the setup
  files (the startup disk or Workbench, with the library as a drive). A
  Mac or Amiga document's Start button no longer needs an app in the
  library. A guest started this way gets the same Quit strip as an app.

- The maintainers' first Floppy AI pack key is listed in
  `docs/floppy-ai.md` (2026-09-28): packs signed with it are official.

- **Floppy AI hardened against abuse** (2026-09-28), with a standing
  rule to review every change to it (`docs/floppy-ai.md`, "Safeguards"):
  - knowledge packs count only when signed with the maintainers' Ed25519
    key (`ed25519-dalek`, BSD-3-Clause; `examples/ai-pack-key.rs`,
    `make-ai-pack.py --sign`), so a forged pack can't raise the AI
    version or point setup links at pirated ROMs or malware on a shared
    host; materials carry SHA-256s the signature covers;
  - other people's test results only break ties in "Open with", never
    bury the user's own working app; learned identities say so
    (`learned`) and are never exported as the user's own;
  - program extensions are never learned as document types; program
    names must be plain file names;
  - floods are capped (5,000 entries of a kind per file, 50,000 kept,
    1,000 files, 32 materials), counts saturate, IDs are plain, and
    bidi-override and zero-width characters are refused;
  - a dropped file is no longer read whole to see whether it's
    MacBinary (at most 64 MiB), and a folder's setup-file check stops
    walking early;
  - `merge-findings.py` strips table markers, HTML, backticks and pipes
    from every cell, checks every field's shape, and drops unknown guests
    and slots.

- **Floppy AI versions and knowledge packs** (2026-09-28): what Floppy
  knows about old files, apps and setup now has its own version
  (`docs/floppy-ai.md`, `ai.rs`), shown next to the app version
  ("v0.3.0 · AI 1") and in About Floppy. `merge-findings.py` raises it
  whenever a merge changes what Floppy knows, and
  `scripts/make-ai-pack.py --site` builds that version's knowledge pack
  for ansiapps.com: a findings zip whose materials are the living
  documents. Dropped on Floppy, a pack teaches it everything in them
  with the same parsers the build uses, raises its AI version when
  newer, and updates where to get setup files (links to known sites
  only). Any findings zip can carry plain-text materials with their
  licence, kept to read under About Floppy → Show Materials.

- **Drops that could go more than one way ask you** (2026-09-27): each
  dropped file, folder or zip is judged by its contents, then its name,
  then the tab it was dropped on (`drops.rs`). A clear winner is used
  straight away, even when it belongs to another guest (an `.adf`
  dropped on the DOS tab becomes an Amiga app). Otherwise a "Where does
  this go?" dialog lists every option with why, best first, and your
  answer is remembered for that kind of item (unless you untick it) and
  shared by the next Export Findings as a drop choice. Kinds of item are
  described by extension and contents, never by name.
- **Findings teach other Floppys** (2026-09-27): drop an Export Findings
  zip on Floppy's window, or use Learn from Findings… in the gear menu,
  and Floppy learns what's in it at once (`learned.rs`): app versions by
  fingerprint, file types known apps open, test results for "Open with",
  setup files others used, and drop choices. Floppy's own knowledge is
  never overruled (conflicts are listed), each file is learned once, its
  own exports not at all, and Forget What Was Learned… undoes it.
  `scripts/merge-findings.py` merges drop choices into the new living
  document `docs/file-handling.md`, which Floppy reads when it's built.

- **A Docs panel for every guest, sorted by file type** (2026-09-27):
  each guest's library panel lists only its apps now, and a Docs panel
  below it lists its documents folder (`C:\DOCS`, the Mac's
  `Unix:Documents`, the Amiga's `Floppy:Documents`), grouped by type.
  Floppy sorts that folder into a folder per type, named the way the
  guest names things: the extension for DOS (`C:\DOCS\WP5`, `OTHER` for
  none), the Finder type code on the Mac (`TEXT`), the IFF type on the
  Amiga (`ILBM`), else the extension. Whatever an app saved there, or
  the user put there, is sorted and listed when the emulator quits and
  whenever the list loads; files deleted in the guest leave the list.
  Mac and Amiga documents can now be added (Add Documents…, drops,
  `floppy open --os`), and MacBinary documents come in decoded. Only
  DOS documents open in their app by themselves so far; for the others,
  Start Mac OS or Start Workbench and open them there.
- **Quitting Basilisk II (and any emulator) from Floppy** (2026-09-27):
  closing Basilisk II's window or pressing Cmd-Q only presses the
  emulated Mac's power key, so a Mac that couldn't answer (stuck, or at
  the question-mark disk) kept Basilisk II open, and Floppy stayed
  behind whatever came next. A strip now shows each running app with
  **Quit**, which asks the emulator to quit, then **Force Quit**, and
  says how to quit the Mac itself (Shut Down, or Ctrl-Esc in its
  window). When an emulator quits, Floppy comes back to the front.
- ANSIapps theme: rows in lists were drawn in black on blue; columns
  now snap to whole cells (a half-pixel edge filled in WebKitGTK's `║`).

- **ANSIapps theme redrawn in text** (2026-09-27): everything in the
  theme is now characters from the IBM VGA font on an 8x16 grid. Panels
  and dialogs get double box-drawing frames with their titles in the top
  border, the gear menu and setup boxes single frames with `├─┤`
  separators, windows and menus Turbo Vision's shadow cells
  (`src/lib/textmode.ts`, `aria-hidden` over the real HTML). Buttons are
  Turbo Vision's green bars with `▄`/`▀` shadows, icons CP437 glyphs,
  selects get a `▼` cell, progress bars are `█` over `░`, status pills
  `[text]`, and rows are exactly 16px so box characters join. No CSS
  borders, box-shadows or SVG remain in the theme; the modern theme is
  unchanged.
- **ANSIapps theme: text only, as a standing convention** (2026-09-27):
  in the ANSIapps theme everything is to be drawn with characters from
  the one monospaced font, as DOS text mode did (CLAUDE.md, Dev
  conventions; `docs/ansiapps-theme.md`, "Text only").
  `docs/ansiapps-textmode.md` is the expert reference from deep research:
  CP437 glyphs and what the shipped VGA font actually covers (measured),
  the exact 16-color palette, Turbo Vision's component recipes (read
  from its source), ANSI/ASCII art craft, and faithful, accessible
  rendering on the web. It lists what today's theme still does in CSS
  (20px rows, CSS borders and shadows, SVG icons) to migrate.
- **Standing rule: friction as close to zero as the law allows**
  (2026-09-27): CLAUDE.md rule 9 has every new or touched feature
  checked for what still stands between the user and a working result,
  and that removed, within the legal and open-source licence rules (1, 3,
  4, 8), with a checklist drawn from the setup work.
- **Free forever, from ansiapps.com only** (2026-09-27): Floppy is
  ansiapps' hero app and always free (CLAUDE.md rule 8). It's published
  only on ansiapps.com, no longer planned for itch.io or as GitHub
  release downloads; GitHub keeps the source and the emulator sources
  each release offers. Diskette and Crunchy are paid extensions to it,
  separate apps Floppy never needs. README, the release scripts'
  instructions and CLAUDE.md say so.
- **Back up Floppy's system: Burn A CD** (2026-09-27): once the system
  is fully working (every guest has every setup file: the Mac its ROM
  and startup disk, the Amiga its Kickstart and Workbench, and any guest
  added later its own), a strip offers to Burn A CD:
  one compressed disc image (.iso) of the setup files and their
  settings, for restoring after a reinstall or on a new computer. **Not
  Now** holds until the files change. **Backup Floppy System…** in the
  gear menu does the same whenever you like. Floppy writes the ISO
  itself (no tools needed, same on macOS and Linux). To restore, open or
  drop the disc (or leave it in Downloads): Floppy reads it without
  mounting, checks each file's SHA-256, and fills only what isn't set
  up, keeping the rest. A 25 MB Mac setup made a 72 KB disc in testing.
- **AROS source notice in every release** (2026-09-27): the release
  script's source step (`scripts/fetch-sources.sh`) also writes
  `AROS-SOURCE.txt`, naming the AROS build inside the bundled FS-UAE (read
  from its `fs-uae.dat`), its licence (AROS Public License) and where its
  source is, to attach to the release with the emulator sources. It fails
  if FS-UAE stops carrying an AROS ROM it can identify.
- **Start the Amiga now with the free AROS Kickstart** (2026-09-27): with
  no Kickstart ROM, the Amiga setup offers **Use AROS for Now**, the
  open-source replacement already inside FS-UAE, with its caveats (some
  games and demos run, many programs don't, no Commodore Workbench). The
  Kickstart stays on every "still needed" list, and as soon as Floppy
  finds a real one (dropped, in Downloads, on a files disc, or chosen) it
  switches to it and says so. **Stop Using AROS** turns it off. A
  "didn't work" setup report on the Kickstart notes that AROS was
  running. CLAUDE.md's rule 3 names AROS as its one exception.
- **Less friction getting setup files** (2026-09-27):
  - Each missing ROM or startup disk lists where to get it: free, paid,
    or how to copy it from hardware you own, with plain notes (System
    7.5.3 is a free Apple release, but the Internet Archive copy is a
    mirror). The list is `docs/legal-setupfiles.md`'s new "Where Floppy
    points you" table, read when Floppy is built. **Open Page** opens it
    in the browser.
  - After that, Floppy checks the Downloads folder whenever its window
    comes back to the front and adds what it recognizes by content, so
    a downloaded System 7.5.3 image is set up without any dragging.
    **Look in Downloads** checks on demand.
  - **Report a Setup Problem…** keeps a note (source broken, file didn't
    work, better source) for the next **Export Findings…**, and
    `merge-findings.py` adds it to the new "Reported setup notes" table.
  - A missing emulator gets its own strip with **Locate…**, for DOSBox
    Staging and FS-UAE as well as Basilisk II, and the message no longer
    tells release users to run a build script.
  - Dropdowns are drawn by Floppy, so they follow the theme on Linux,
    where WebKitGTK's native ones came out pale and hard to read.
  - `docs/legal-setupfiles.md` re-checked: Amiga Forever Essentials'
    own page and E-Maculation's Mac ROM capture guide added.
- **Basilisk II for Linux** (2026-09-27): the Basilisk II workflow also
  builds a Linux x86-64 binary (the Unix build with SDL2 linked
  statically, so it needs only libc and libstdc++). A `platforms` input
  picks the builds, and publishing to an existing release only adds what
  it lacks. `fetch-basilisk.sh` fetches it on Linux, and Floppy bundles
  it there like on macOS.
- **Linux support, first pass** (2026-09-27):
  - Policy: macOS and Linux are supported, Windows comes later
    (`CLAUDE.md` rule 7, `docs/platform-parity.md`).
  - Builds on Linux: `flate2`'s pure-Rust backend is now a direct
    dependency. Only a macOS-only Tauri dependency had been switching it
    on, so zip imports failed to compile elsewhere.
  - `fetch-dosbox.sh` and `fetch-fs-uae.sh` fetch the pinned Linux x86-64
    releases, which Floppy bundles in its `.deb`/AppImage. Without them,
    `dosbox-staging` (or a `dosbox` that is Staging), `fs-uae` and
    `BasiliskII` on `PATH` are used. The DOSBox end-to-end tests pass on
    Linux.
  - Classic Mac imports work on Linux: resource forks and Finder info go
    in the `.rsrc/` and `.finf/` folders Basilisk II reads there.
  - Disc images (Import Files Disc, dropped setup files) mount read-only
    through udisks, with no root needed.
  - `build-release.sh` checks the Linux bundles for home-folder paths.
    "Show in Finder" reads "Show in Folder", and Locate Basilisk II… takes
    any program.
- **Errors field, names that follow Is and Version, exports that don't
  repeat** (2026-09-27):
  - Each app's details panel has an **Errors** field: what goes wrong
    running it. For a known app, Export Findings carries it (the user's
    home folder reads `~`), and `merge-findings.py` adds it to a new
    "Reported problems" table in `docs/app-handlers.md`. Another app's
    errors stay on the Mac unless you tick **Share in Export Findings**,
    which sends them with the app's name and program fingerprint.
  - Saying what an app is (Is and Version, "Which app was this?", or a
    known fingerprint on import) names it for that: "WordPerfect 5.1".
    An app you renamed keeps your name.
  - Export Findings holds only what's new since the last export
    (`library/findings.json`, and each test result is marked exported),
    because merging adds counts up. The gear menu counts new findings
    and says when you last exported.
- **Export Findings** (2026-09-27): the gear menu's Export Test Report is
  now **Export Findings…**, a zip of everything Floppy has learned that
  could help every Floppy: test results, apps and versions you
  identified (by program fingerprint), file types you added to a known
  app, and ROMs or Workbench floppies it didn't know. No documents,
  files or file names. `scripts/merge-findings.py` (was
  `merge-handler-tests.py`, still reads old reports) merges it into the
  living documents, which Floppy reads when it's built:
  - new "Reported file types" table (`docs/app-handlers.md`): users'
    extensions, offered in "Open with";
  - new "Reported by users" table (`docs/legal-setupfiles.md`): setup
    files the missing-files list now asks for by content;
  - program names in "Known versions" count as clues for "Which app
    was this?".
- **Setup files per tab** (2026-09-27): the "Setup files needed" strip,
  Import Files Disc and the drop overlay's setup target show only on the
  tab of the guest that needs them, listing just its files. The DOS tab,
  which needs none, no longer shows them.
- **App versions** (2026-09-27): Floppy tells DOS app versions, and
  different apps with the same program name (`WORD.EXE`), apart.
  - Each DOS app's programs are fingerprinted (size and SHA-256). One
    that matches a row of the new "Known versions" table in
    `docs/app-handlers.md` is recognized as that app and version.
  - After a session with an app Floppy only knows by its program's
    name, it asks "Which app was this?". The app's details have the
    same choice (**Is** and **Version**), and the library list shows
    each app's identity.
  - Keep several versions side by side, and mark one the **favorite**:
    "Open with" puts it first, even for a document last opened in
    another version. Import Apps Disc brings each version in once.
  - Test results record the confirmed app, version and fingerprint, so
    two `WORD.EXE`s keep separate records. Test reports are version 2,
    and `merge-handler-tests.py` adds confirmed versions to Known
    versions, reporting any fingerprint already listed as something else.

## 0.3.0 (2026-09-27)

- **Basilisk II is bundled** (2026-09-27): the classic Mac works out of
  the box, like DOS and Amiga. `scripts/fetch-basilisk.sh` pins Floppy's
  own universal build of macemu `892eeb7` (made by
  `.github/workflows/basilisk.yml`), and every release now ships its
  source plus the GMP and MPFR it links. A Basilisk II you pick with
  Locate Basilisk II… still takes precedence.
- **Locate Basilisk II…** (2026-09-26): a gear-menu item to point Floppy
  at a Basilisk II that isn't in `/Applications` or `~/Applications`
  (say, still in Downloads). Pick the `.app` (or its executable); Floppy
  remembers it in `library/emulators.json` and the status pill shows
  "(located)". If it moves, Floppy falls back to the usual places.
- **Ask Diskette** (2026-09-26): while Diskette is running and Floppy
  still needs setup files or old apps, a strip (and a gear-menu item)
  offers to ask it (`request.rs`). Floppy sends one list of everything
  missing, Diskette offers to Burn A CD, and the disc it makes comes
  straight back to Floppy, which imports its setup files and apps.
  - Dropping a Burn A CD disc anywhere on the window now imports both
    its setup files and its apps, even once setup is done.
  - List directives (`#gather:`, `#forks:`) now apply to the lines after
    them, so one list can ask for system files and apps.
  - Apps on a disc never go on the ignore list: only files that matched
    a missing-files line can.
- **Quieter log** (2026-09-26): logging starts at Info, so `tauri dev`
  no longer prints a flood of `[TRACE]` windowing events.
- **ANSIapps theme** (2026-09-26): the ansiapps apps' alternative
  old-school DOS look, switched on from the gear menu and remembered
  across launches (`docs/ansiapps-theme.md`). Blue double-framed
  panels, gray Turbo Vision dialogs, 16 text-mode colors, and the
  IBM VGA 8x16 font by VileR (CC BY-SA 4.0, shipped unmodified,
  credited in About Floppy). Floppy's green stays its accent.
- **Gears button** (2026-09-26): a gear at the header's top right opens
  the app-level menu. Save Wanted-Apps List…, Import Apps Disc…,
  Import Apps Folder… and Export Test Report… moved there from the
  library panel, and a new **About Floppy** shows the version, each
  guest's emulator and the license.
- **Release builds install themselves** (2026-09-26):
  `scripts/build-release.sh` now finishes by copying `Floppy.app` into
  `~/Applications/`, replacing any older copy.
- **Handler verification** (2026-09-26): a running record of which apps
  really open which file types.
  - After each document session, Floppy asks whether the app opened it
    correctly (Worked / Didn't Work, optional note). Answers stay
    local, in `library/verifications.json`, with no document names.
  - "Open with" shows each app's record for the file type (worked 3×,
    failed 1×) and ranks by it. An app that fails more than it works
    goes last.
  - **Export Test Report…** writes the totals as JSON.
    `scripts/merge-handler-tests.py` merges reports into the new "Tested
    in Floppy" table in `docs/app-handlers.md`, never counting a report
    twice, and suggests *believed* entries to mark verified.
    `verify.rs`.

- **Find the old apps you own** (2026-09-26).
  - The new living document `docs/app-handlers.md` lists old apps that
    open old formats: 13 DOS, 29 classic Mac and 15 Amiga apps. Each
    entry gives its program names, extensions, Mac type/creator codes or
    Amiga IFF types, and a confidence and source. Its code copy is
    `handlers.rs`, and document matching now uses it.
  - **Save Wanted-Apps List…** writes the missing-files list format for
    apps not in the library, with `#gather: folder` and
    `#forks: appledouble` directives for disc makers.
  - **Import Apps Disc…** imports each app found, with its folder.

- **Open an old DOS file in the app that made it** (2026-09-26): the DOS
  slice of "Open This Old File".
  - Drop a document (a .WP5, .WK1, .DBF…) on the DOS tab, use **Import
    Document…**, or run `floppy open <file>`. It's copied to `C:\DOCS`
    under an 8.3 name, and its original name is kept.
  - Floppy offers the library's apps that open it: a table of
    well-known DOS programs (WordPerfect, Word, WordStar, Works, 1-2-3,
    Quattro Pro, dBASE, Paradox, Harvard Graphics, Deluxe Paint, PC
    Paintbrush, AutoCAD, Turbo Pascal), plus each app's **Also opens**.
  - **Open** runs the program with the document's DOS path.
  - When DOSBox quits, a panel lists the new or changed files, with
    **Show in Finder** and **Export…**.
  - A headless end-to-end test runs a real document through DOSBox.
    `documents.rs`.

- **Files discs that don't bring the same bad copy twice** (2026-09-26),
  matching Diskette's Burn A CD contract (`discs.rs`).
  - Floppy recognizes a Burn A CD disc by its ISO Application ID, or by
    the `diskette-burn.json` manifest, which is never mistaken for a
    system file. It remembers each disc's ID, so a re-import says so.
  - Every copy on such a disc that Floppy couldn't use (not a system
    file, refused by its checks, or damaged beside a good copy) goes on
    an ignore list. The next missing-files list carries
    `#ignore: sha256 <hash> <reason>` lines, so the disc leaves that
    content out under any name.
  - The disc also says, line by line, what the user's drives had. A
    slot whose every line found nothing usable is left off later lists.
    The setup panel shows "Not on your drives" with **Ask Again**.
  - **Forget N Ignored Copies** clears the ignore list. State is in
    `library/files-discs.json`. A small SHA-1 (`sha1.rs`) matches a disc
    to the list it answers.

- **Every setup file is found by content** (2026-09-26). The
  missing-files list now has size and SHA-1 lines for Mac startup disks
  and Workbench disks as well as ROMs: 179 known-good copies in all.
  - 20 Mac ROMs from MAME.
  - 4 Mac startup disks from Internet Archive metadata: installed System
    7.0.1 and 7.5.3, and Mac OS 7.6's bootable Utilities floppies.
  - 74 Kickstarts from FS-UAE and TOSEC, including Amiga Forever's
    encrypted ROMs.
  - 81 Workbench boot disks from TOSEC and the FS-UAE launcher.
  - The table (`known_files.rs`, replacing `known_roms.rs`) is generated
    by the new `scripts/update-known-hashes.py`. `docs/legal-setupfiles.md`
    lists the sources and what's left out, and why.

- **Old disks macOS can't open** (2026-09-26): HFS floppies, CDs and
  drives, and Amiga drives.
  - When one is attached and nothing on it mounts, a notice offers
    **Copy and Open**. Floppy reads the disk through macOS's password
    prompt (`authopen`, read-only) into a library image, then opens it
    in Basilisk II or FS-UAE when that guest is set up and free.
  - The first 64 KB decide the guest, and anything else is abandoned.
  - **Ignore** hides a disk until it's detached. `media.rs`.

- **Releases ship the bundled emulators' source** (2026-09-26).
  `scripts/build-release.sh` now ends by running the new
  `scripts/fetch-sources.sh`. It downloads the DOSBox Staging and FS-UAE
  source matching the pinned binaries into
  `src-tauri/target/release/bundle/source/`, checking each against a
  SHA-256 pinned beside the binary's version (`SRC_URL`/`SRC_SHA256` in
  the fetch scripts). The GPL requires releasing those alongside the DMG.

## 0.2.0 (2026-09-26)

- **Drop setup files onto the window** (2026-09-26).
  - While a Mac or Amiga system file is missing, a strip under the
    toolbar says which ones are still needed, with a **Choose Files…**
    button.
  - Dragging onto the window splits the overlay into "import into
    <guest>" and "add setup files". The drop goes to the target under
    the cursor.
  - Setup files can be the files themselves (under any name), folders
    (any depth), zips, or disc images. Each is recognized by its
    contents, and a dropped encrypted Amiga Forever ROM brings its
    `rom.key`.
  - Once nothing is missing, the strip, the setup target and **Import
    Files Disc…** disappear, and drops import apps as before.
    `cd::import_dropped`, `import_setup_files`.

- **The missing-files list finds ROMs by content** (2026-09-26). It now
  starts with a `#columns: name size sha1` header.
  - Name lines are unchanged.
  - Each known-good ROM gets a nameless tab-separated line with its size
    and SHA-1, so a tool can find the ROM stored under any name. There
    are 20 Basilisk II-usable Mac ROMs from MAME and 49 Kickstarts from
    FS-UAE's ROM table (`known_roms.rs`).
  - Readers that only know plain name lists see the header as a comment
    and still match the names.

- **`docs/legal-setupfiles.md`** (2026-09-26): a living list of free,
  legal sources for the files setup asks for. Only Mac startup disks
  (System 7.0.1 and 7.5.3, which Apple released free) and Basilisk II
  itself qualify. There's no free legal source for Mac ROMs, Kickstarts
  or Workbench.

## 0.1.0 (2026-09-26)

- **New app icon: a classic 5¼" floppy disk** (2026-09-26), replacing
  the 3½" one. It's a dark grey jacket with a light rim on the dark tile,
  and a cream label striped in Floppy's green. It has the large hub
  opening with the disk's hub ring, an index hole, a long head window
  with stress-relief notches on either side, and a write-protect notch.
  The header's brand mark (`AppMarkIcon`) is redrawn to match.
  `src-tauri/build.rs` now reruns when `icons/` changes: the dev Dock
  icon is compiled in, and cargo didn't treat the icons as inputs, so
  `tauri dev` kept showing the old one.
  `src-tauri/icons/source-icon.svg` is the source (also
  `public/favicon.svg`). Every size is generated from it with `npx tauri
  icon`, keeping only the desktop icons.

- **Basilisk II build workflow** (2026-09-26), a first step towards
  bundling it. `.github/workflows/basilisk.yml` (run by hand) builds a
  universal `BasiliskII.app` from a pinned kanjitalk755/macemu commit
  with pinned SDL2, GMP and MPFR (each checked by SHA-256). It then
  publishes the app as a GitHub release, next to the exact source and the
  GMP/MPFR tarballs. Floppy doesn't bundle it yet: that still needs
  `scripts/fetch-basilisk.sh` and the resource wiring.

- **Release builds no longer contain the builder's home path**
  (2026-09-26). A test build found 272 `/Users/<name>/.cargo/registry/…`
  paths that dependencies compile into their panic messages.
  `scripts/build-release.sh` wraps `tauri build` with
  `--remap-path-prefix` (`$HOME` becomes `~`, the project folder becomes
  `.`), then fails if `$HOME` is still anywhere in the built app.

- **Public repo tidy-up** (2026-09-26). Floppy no longer points at a
  closed-source sister app's internals. The files-disc handoff is
  described as Floppy's own plain-file contract that any tool can
  produce (Diskette's Burn A CD is one). Buttons renamed "Save
  Missing-Files List…", "Import Files Disc…" and the new "Import Folder
  of Files…", and the `import_diskette_cd` command became
  `import_files_disc`. Design-system comments no longer cite other apps'
  source files. Private context moved to a gitignored `CLAUDE.local.md`.

- **Find missing system files** (2026-09-26): the missing-files list and
  files disc (`cd.rs`).
  - "Save Missing-Files List…" in the Mac and Amiga setup saves a `.txt` of the
    system files still missing (Mac ROM, Mac startup disk, Kickstart,
    Workbench), under the names those files commonly go by: emulator and
    Amiga Forever conventions, checksum-named Mac ROM dumps, TOSEC names.
  - "Import Files Disc…" mounts a disc image of gathered files (read-only,
    `hdiutil`) and recognizes files by content, not name: Basilisk II ROMs
    by their 32-bit clean version word, Kickstarts by header, bootable Mac
    disk images by a blessed System Folder (raw, Disk Copy 4.2,
    partitioned, HFS+), and Workbench floppies by volume name. Copies with
    a passing checksum win over damaged ones, and a Workbench matching the
    Kickstart wins. Only empty slots are filled, and a copy the library
    refuses is skipped for the next one.
  - Fixes for real-world disc layouts: the disc is searched at any depth
    (duplicates can keep deep volume-relative paths, e.g. 8 folders
    down), and an encrypted Amiga Forever ROM is paired with any
    `rom.key` on the disc that actually decrypts it, since a tool may
    place the two in different folders.
    `set_system_file` now takes the key path explicitly, and also reads
    the model from an encrypted ROM.
  - Fix: Mac ROMs are now checked the way Basilisk II checks them (32-bit
    clean, version `0x067C`, 512 KB or 1 MB). Before, a 256 KB Mac II ROM
    was accepted and then refused by Basilisk II.

- **Classic Mac and Amiga guests** (2026-09-26). Emulator choices, with
  their licensing and reliability checks, are in `docs/emulators.md`.
  - Amiga: bundled FS-UAE v3.2.35 (`scripts/fetch-fs-uae.sh`, pinned per
    arch by SHA-256). Imports `.adf`/`.adz`/`.dms`/`.hdf` disk images,
    AmigaDOS programs, folders and zips. A disk app boots from its disk
    (other disks in FS-UAE's swap list), and a folder app boots the
    user's Workbench. The library is the `Floppy:` drive.
  - Classic Mac: Basilisk II, found as an install in `/Applications` or
    `~/Applications` (it has no pinnable binary release). Boots the
    user's startup disk as a Quadra 900, with the library as the Unix
    volume and an app's disk image mounted. Imports keep resource forks
    and Finder info: fork-preserving folder copies, AppleDouble
    (`__MACOSX`, `._name`) merged back from zips, and MacBinary decoding.
    StuffIt, BinHex and Compact Pro archives are tagged for expanding in
    the Mac.
  - Guest setup: the user adds their own Mac ROM and startup disk, or
    Kickstart and Workbench. Floppy checks them (ROM size, Kickstart
    header and version, Amiga Forever `rom.key`) and copies them into
    `library/system/<os>/`. The Amiga model follows the Kickstart version
    and can be changed.
  - Only one Mac and one Amiga run at a time, since each guest's apps
    share one writable startup disk. DOS still allows several.
  - `floppy import --os mac-classic|amiga <path>`.
  - UI: guest OS tiles, per-guest import and setup, and "Start Mac OS" /
    "Start Workbench" next to Launch.
  - `dosbox.rs` became `emulator.rs`, which covers all three emulators.

- **Project started: DOS mode** (2026-09-26). Tauri + React/TS app,
  `com.ansiapps.floppy`, GPL-2.0-or-later.
  - DOS library: import a folder, a zip, or a single `.exe`/`.com`/`.bat`
    (dialog or drag and drop). Imports are staged first and renamed to 8.3,
    and macOS clutter (`.DS_Store`, `__MACOSX`, `._*`) is dropped.
    Zip-slip entries are skipped, and a zip that unpacks to more than 4 GB
    is refused.
  - Launch picks the most likely program (installers rank low), with a
    picker to override it, plus DOS Prompt, Show in Finder, rename, and
    Remove (with confirmation).
  - Bundled DOSBox Staging v0.83.0 (`scripts/fetch-dosbox.sh`, pinned by
    SHA-256), started with `--noprimaryconf` and a per-launch config. The
    whole DOS library is mounted as C:.
  - `floppy import [--os dos] <path>` command-line handoff for other apps
    (such as Diskette).
  - Unit tests for 8.3 naming, program ranking, config generation, import
    (zip, folder, single program, zip-slip, name collisions), and CLI
    parsing. There's also an ignored end-to-end test that runs a real
    `.COM` in the bundled DOSBox headlessly.
