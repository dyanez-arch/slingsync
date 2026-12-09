# Changelog

Every build that reaches anyone gets its own version number and section here. Test builds are `1.2.1b1`, `1.2.1b2`… and the release is `1.2.1`. The Premiere Pro plug-in has its own version (in `premiere-plugin/manifest.json`), listed under each app version it ships with. See [versioning](docs/development.md#versioning). The app's **About** box and every report show the exact version and build.

What was tested with each build is in the [testing log](docs/testing.md).

## 1.2.3 (next)

### Desktop app
- Test builds (made by hand, not on the Releases page): **1.2.3b1** has the tick boxes; **1.2.3b2** also has the proxy fix below.
- **Proxies in their own folder are skipped when the originals are in the shoot.** A layout like `HiRes/Cam A`, `HiRes/Cam C` with `CAM A - Proxies`, `Cam C - Proxies` (files `…_proxy.mp4`) listed the proxy folders as two extra cameras and synced originals and proxies together: proxies were only skipped when they sat in the same folder as their originals. Now a proxy is skipped when its original is anywhere in the shoot folder, and a proxy folder with nothing left disappears from the list. Same in the Premiere Pro plug-in (0.19.3: folder sync, Sync Selected Bin, Sync Timeline). Tested: the device list of a real shoot with this layout (file names only) now shows Audio, HiRes - Cam A, HiRes - Cam C; on a test shoot with the same layout, the app and plug-in engines give identical XML, no proxies in it, and the same positions as the plain layout; the automatic checks and plug-in simulations still pass.
- **Leave folders out of a sync**: every device in the list has a tick box; untick a folder (a proxies folder next to the originals, exports, anything you don't want on the timeline) and it isn't read or synced. The status line says how many are left out; with none ticked, Sync is off. Command line: `--exclude NAME`. Tested on a test shoot with a separate `Proxies` folder: with it unticked (in the app, run hidden, and on the command line) the XML is identical to a sync of the same shoot without that folder.

### Premiere Pro plug-in 0.15.0 – 0.20.0
- 0.20.0 (not yet packaged): **the decoder now skips the picture of a video instead of reading it.** For MOV/MP4 with sound and picture interleaved, the WebAssembly FFmpeg treated our file reads as a network stream, grew its buffer to 16 MB and read every byte to get the sound: a 2 GB camera clip was read in full. It now skips like FFmpeg does for local files (`ssdec.c`; the build script also needs the FFmpeg source headers). Sound is identical (same samples, byte for byte, on a ProRes MOV, an H.264 MP4 and a WAV). Mostly matters for Sling, which reads from Google Drive: on a test MP4 the read went from 589 MB in 33 s to the same bytes in parallel in 10 s (simulated 120 ms / 15 MB/s per request), and clips whose sound sits several MB apart now download only the sound. Not yet tried inside Premiere.
- 0.20.0 (same version, not yet packaged): `game.js` sync events also say which colours synced (`kinds`). Sling's web version uses this to give each colour its own instrument and note, so combos build chords. No change in how the plug-in plays.
- 0.20.0: **Ripple Sync gets points, a logo and level-up / game-over cards.**
  - Every sync scores 10 points per clip, times the combo chain. The score is shown next to the moves.
  - A "+30" floats up from the clips that synced, bigger and yellow for combos ("+60 ×2").
  - Clearing a level shows a *Level N synced!* card with the next goal and a *Level N+1 →* button. Running out of moves shows *Out of sync* with *Play again*.
  - Both cards show the best score on this computer ("New best on this computer!" when beaten).
  - The SlingSync logo sits next to the title.
  - Everything moves with timers (left/top/opacity), not CSS animations or transforms, which UXP may not draw. The layer that holds the points is zero-size, so it never blocks clicks on the clips.
  - Sounds and the shared scoreboard are only in Sling's web version: UXP has no Web Audio, and the plug-in has no Sling sign-in.
  - `game.js` is the same file as Sling's (`public/slingsync/game.js`). New options: `logo`, `banners`, `hideTitle`, `onEvent(type, data)`. `open()` returns `{ newGame, next, score }`.
  - Tested in headless Chrome with the plug-in's own styles: 12 moves played automatically, level 1 cleared (980 points), the card appeared, and its button started level 2. Floating points checked on a screenshot. Not yet tested inside Premiere.
- 0.19.4: **About** has a direct *Download the desktop app* link (latest release) and a *Play Ripple Sync* link, so the waiting game can be played any time, not only while a sync runs. Not yet tested inside Premiere.
- 0.19.3: proxies in their own folder or bin are skipped when the originals are in the shoot (see Desktop app above).
- 0.19.2: Ripple Sync: the clip **follows the pointer** while you drag and the neighbour slides the other way; let go past a third of the way to swap, earlier to slide back. Swaps (dragged or clicked) slide into place, and a swap that matches nothing slides over and back. Tested in Chrome with simulated mouse events; not yet inside Premiere.
- 0.19.1: Ripple Sync: **drag** a clip toward a neighbour to swap them (clicking still works). Tested in Chrome with simulated mouse drags; not yet inside Premiere.
- 0.19.0: **Something to do while you wait.** While a sync runs, a quiet link under the progress bar opens *Ripple Sync*, a small match-3 game on a timeline: swap neighbouring audio clips to line up 3 with the same sound (colour and waveform) along a track or across tracks; they sync and are ripple-deleted. Level 1: 50 clips in 12 moves, then 10 more per level. The sync keeps running. Rules tested in Node (4,800 random moves: the board always settles with no leftover matches and always has a move; reshuffles when stuck); look checked in a browser; not yet inside Premiere.
- 0.18.2: **Sync Timeline asks when cameras or recorders share a track**, naming the tracks: *Put each camera and recorder on its own tracks* (a new sequence from your clips, whole clips) or *Keep my tracks* (a copy with the clips moved into sync, trims and cuts kept). *Keep my tracks* is offered only when no clips would land on top of each other, and the panel says which would. Cancel leaves everything as it was. Tested against a simulated Premiere with every answer.
- 0.18.1: **Cancel works in Sync Timeline after the analysis** (it stayed on "Stopping…" while the sequence was being built or clips moved) and in Compact Timeline. Cancel is also reset at the start, so a cancelled sync can't stop the next one.
- 0.18.1: **Building the synced sequence is much faster**: it no longer re-reads the whole project and timeline for every clip it adds (that grew with the square of the number of clips). Progress shows each clip.
- 0.18.1: **Fixed: linked camera clips could move twice.** To learn whether Premiere moves a camera clip's video and audio together, it moved one clip first; if that clip was a recorder file (nothing linked), every camera clip was then moved twice and ended in the wrong place (the final check would have reported it). Now each round moves one part per clip and re-reads, so linked or not, nothing moves twice. Found with a new simulation of linked clips.
- 0.18.0: **Sync Timeline sorts clips onto their own tracks.** It now works out which camera or recorder each clip came from by its file (folders and file names, the same rules as a folder sync), not by which track it's on. If every track holds one device, the clips are moved into sync in a copy as before (trims and cuts kept). If cameras or recorders share a track, it builds a new sequence "… (synced)" from your own clips with each device on its own tracks (whole clips; trims aren't carried over), instead of refusing. Tested against a simulated Premiere (mixed tracks, clean tracks, selected clips, bin build) and on six folder layouts (Devon-style recorders and B-roll, camera cards, one folder of mixed files, loose files next to device folders, two drives, one device). Not yet tested inside Premiere.
- 0.17.0: **Sync Timeline**: syncs the clips in the open sequence, in a copy ("… (synced)"); each camera or recorder on its own track(s), clips can be trimmed. **If clips are selected in the timeline, only those are synced**, around the earliest selected clip, and every other clip stays put. Before changing anything it checks that no two clips would land on top of each other on one track; if they would, it says which and changes nothing. Clips are moved in two steps (parked after the end, then into place) so nothing is ever overwritten.
- 0.17.0: **Sync Selected Bin builds the sequence from the project's own clips** (no XML import, so no duplicate clip entries): a sequence from the first camera clip, every other clip added on its device's own tracks, then everything moved into sync like Sync Timeline. If Premiere won't cooperate, it cleans up and falls back to importing the XML.
- Both tested against a simulated Premiere (whole timeline, selected clips, overlapping clips refused; bin build): every clip at its known position. Not yet tested inside Premiere.
- 0.16.0: **Sync Selected Bin**: sync clips that are already in the Premiere project. Select the shoot's bin in the Project panel (one sub-bin per camera or recorder; clips in nested bins count for that device; a bin with only clips gets devices guessed from file names), click *Sync Selected Bin*, check the device list, Sync. The XML, report and saved analysis go to a `SlingSync` folder next to the project file; the result is imported into "<bin> (synced)" with a bin per device, and the original bin is left alone. Tested against a simulated Premiere project: results identical to a folder sync of the same files. Not yet tested inside Premiere. The main button is now *Sync a Shoot Folder…*.
- **Clips sorted into bins by device** after *Sync a Shoot* and *Import a synced folder*: one bin per shoot (named after the shoot folder) with the sequence and a bin per device inside (`Audio - Boom`, `Cam A`…), so several imports don't end up mixed in one bin. Clips that were already in the project are never moved. If sorting fails, the import still completes. Tested against a simulated Premiere project (both ways Premiere may import an XML: into its own bin or loose); not yet tested inside Premiere.
- The import also takes a fresh project handle at every step (an older one can stop working, as seen with Compact Timeline).

## 1.2.2 (2026-11-18)

With the **Premiere Pro plug-in 0.14.0** (`SlingSync-PremierePro-plugin-0.14.0.ccx`). Built by GitHub Actions run [44396337153](https://github.com/dyanez-arch/slingsync/actions/runs/44396337153) from tag `v1.2.2`; [release page](https://github.com/dyanez-arch/slingsync/releases/tag/v1.2.2).

### Improved
- **Tiny silent recordings are left out** (app and plug-in): audio-only files shorter than 10 s with no usable sound (a recorder started and stopped by accident) are no longer put on the timeline, where they could only be placed by date, sometimes a day away (Devon 2nd Run: a 2-second file from a recorder whose clock was never set made the sequence 24.5 hours long). They're listed in the report under *Left out of the timeline*.

### Premiere Pro plug-in 0.13.3 – 0.14.0
- 0.13.3: menus built as markup with a placeholder label (safeguard). 0.13.4: "1 file" instead of "1 files", wider menus. 0.14.0: tiny silent recordings left out, like the app.
- Tested in Premiere 2027 (0.13.2): full sync of Devon 2nd Run, identical to the app (67 synced, 72 placed by date, 151 matches); Devon 23 Oct device list correct.

### Repository
- **Automatic checks on GitHub** (`.github/workflows/tests.yml`): every push syncs four synthetic projects (plain with known positions, a camera clock off by an hour, proxies, a tiny silent recording) with both the app's and the plug-in's engine and fails if the XML differs or a clip is misplaced.

## 1.2.1 (2026-11-18)

Everything in 1.2.1b1 below, with the **Premiere Pro plug-in 0.13.2** (`SlingSync-PremierePro-plugin-0.13.2.ccx`) next to the DMG. Built by GitHub Actions run [44380187347](https://github.com/dyanez-arch/slingsync/actions/runs/44380187347) from tag `v1.2.1` (the first attempt was cancelled by GitHub after 15 minutes waiting for a build machine; rerun); [release page](https://github.com/dyanez-arch/slingsync/releases/tag/v1.2.1).

**Highlights**
- **Better results when one folder holds several recorders** (`Audio/Boom`, `Audio/Ed Lav`…): each becomes its own device. On a real shoot: 59 → 67 clips synced by sound, timeline 72 h → 24.5 h.
- **More exact placement** in the app (the last step could stop early and leave clips a few ms off).
- **Plug-in settings like the app:** after picking a shoot folder, the plug-in lists the devices found, with a *Sync using* choice per device and Options (frame rate, silent channels, re-analyse, audio export).
- "Panel" is now called the **Premiere Pro plug-in**; GitHub has *Report a problem* and *Suggest a feature* forms.

Tested on Dani's Mac before release: the plug-in sync in 0.13.1. Not yet tried on Dani's Mac: the 1.2.1 app build and the plug-in 0.13.2 menus (tested against a simulated Premiere). See the [testing log](docs/testing.md).

## 1.2.1b1 (test build)

Built by GitHub Actions run [44377084732](https://github.com/dyanez-arch/slingsync/actions/runs/44377084732) from commit `a2c2f8d`: `SlingSync-1.2.1b1-macOS-AppleSilicon.dmg` plus the **Premiere Pro plug-in 0.12.0** (`SlingSync-PremierePro-plugin-0.12.0.ccx`), with the same device split as the app.

### Improved
- **A folder that groups several recorders or cameras is split into one device each** (app and plug-in): `Audio/Boom`, `Audio/Ed Lav`, `Audio/Matthew Lav` become three devices instead of one "Audio" device with three mixed-up clocks. Only when the subfolders' files are named differently, so cards of one camera stay together; `B-roll/Cam A` joins `Cam A` when its files are named the same way. Devon 2nd Run: 59 → 67 clips synced by sound, timeline 72 h → 24.5 h (compact 11 h 34 → 6 h 05). Checked on 14 shoots: only the 3 with grouped folders change. See the [user guide](docs/user-guide.md#a-folder-that-groups-several-devices).

### Fixed
- **Placement accuracy (app):** the final least-squares step used scipy's iterative `lsqr`, which on Devon 2nd Run stopped at its iteration limit and left clips up to 6.8 ms off (under a frame). Now solved exactly, as the plug-in already did; app and plug-in are byte-identical again on Devon, Kishorn, Borthwick and the synthetic project.

### Changed
- **"Panel" is now called the Premiere Pro plug-in** everywhere (docs, app About, the plug-in itself, GitHub): it's what editors call it. Repository folder `premiere-panel/` → `premiere-plugin/`, scripts `build_plugin_wasm.sh` and `package_plugin.sh`, package `SlingSync-PremierePro-plugin-<version>.ccx`, docs page [Desktop app and Premiere Pro plug-in](docs/desktop-app-and-premiere-plugin.md). The plug-in's internal id stays `io.github.slingsync.panel`, so an installed copy updates instead of appearing twice.

### Removed
- The app's `slingsync://` link and `.slingsync_status.json` progress file: they let early plug-in versions ask the app to sync, and the plug-in has synced on its own since 0.6. (A leftover `.slingsync_status.json` in a shoot folder can be deleted.)

### Premiere Pro plug-in 0.11.0 – 0.12.0
- 0.11.0: the developer tests are out of the plug-in (kept in `premiere-plugin/tests/lab_feasibility.js`). About shows only what users need.
- 0.12.0: grouped device folders are split, like the app (see Improved).
- 0.13.0: **settings like the desktop app.** *Sync a Shoot…* now shows the devices found (files, channels, proxies) with a **Sync using** choice per device, and an **Options** section: frame rate, leave out channels silent in every file / in individual clips, re-analyse everything (clears the plug-in's own saved analysis), also export audio files. Leaving everything as it is gives the recommended defaults. Tested against a fake Premiere: channel choice, frame rate (30 fps sequence) and audio export reach the engine; not yet tested inside Premiere.
- 0.13.1: errors are never silent (message + details). 0.13.2: menus are Spectrum pickers (`sp-picker`): Premiere's plug-in system showed `<select>` menus blank and ignored the choice; **All live channels (recommended)** is now preselected on every device. 0.13.1 sync confirmed working in Premiere (2026-11-18).

### Repository
- Issue templates: *Report a problem* asks for the tool, version, Mac, the shoot, `SlingSync_report.txt` and the details log; *Suggest a feature*; links to the guides and Ko-fi.

## 1.2.0 (2026-11-18)

Everything in the 1.2.0b1 and 1.2.0b2 test builds below, plus the **Premiere Pro 2027 plug-in** as a `.ccx` next to the DMG. Built by GitHub Actions run [44359091126](https://github.com/dyanez-arch/slingsync/actions/runs/44359091126) from tag `v1.2.0`; [release page](https://github.com/dyanez-arch/slingsync/releases/tag/v1.2.0) with `SlingSync-1.2.0-macOS-AppleSilicon.dmg` and `SlingSync-panel-0.10.3.ccx`.

**Highlights**
- **Premiere Pro plug-in (Premiere 2027+):** syncs a shoot inside Premiere with no other app, using a JavaScript copy of the engine whose results are byte-identical to the app's, and adds the sequence to your project. Also **Compact Timeline** on any open sequence, audio-file export and import of a synced folder. Installs by double-clicking `SlingSync-panel-0.10.3.ccx`. Working prototype: tested on three shoots in Premiere 2027.
- **Compact timeline:** a second sequence with every stretch where nothing was recording cut out, so the day plays as one block for review or a transcript (app checkbox, `--compact`, plug-in button).
- **Audio only:** one aligned WAV per microphone for any audio editor, no Premiere or video needed.
- **Fixed:** a loose-files shoot synced again after an audio export lost its video.
- About credits the creator and links to GitHub issues and Ko-fi; docs explain the desktop app and the plug-in side by side.

Tested on 1.2.0b2 (same code apart from the version number): installs and shows its version, Borthwick fix, compact timeline, plug-in `.ccx` install. See the [testing log](docs/testing.md).

## 1.2.0b2 (test build)

Built by GitHub Actions run [44355109228](https://github.com/dyanez-arch/slingsync/actions/runs/44355109228) from commit `df9fe7f`: `SlingSync-1.2.0b2-macOS-AppleSilicon.dmg` plus the **Premiere Pro plug-in package** `SlingSync-panel-0.10.3.ccx`, in one download (*SlingSync-macos-15*). (The first attempt, run 44354634877, failed making the DMG: hdiutil "Resource busy"; the build now retries that step.)

### Fixed
- **Loose-files shoots synced again after an audio export lost their video** (found on Mark Borthwick, 2026-11-18): the `<name>_audio` folder that *Also export audio files* creates was taken for a device subfolder, so only the exported WAVs were synced and the cameras and recorder were ignored (0 video tracks). SlingSync's own audio-export folders are now never treated as devices (app and plug-in). Borthwick now: 3 of 3 clips synced, 2 video + 9 audio tracks, identical in both engines.

### Added
- **Compact timeline** (app checkbox, `--compact`, plug-in button **Compact Timeline…**): a second XML, `…_compact.xml`, with every stretch where nothing was recording cut out, so the day plays as one block for review or a transcript. Overlapping clips move together; blocks are joined frame-exactly (no black frames). Kishorn: 5 h 03 min → 1 h 27 min, 52 recording blocks, sync kept in every block, 0-frame gaps; app and plug-in engines write byte-identical files. Checked in Premiere on 1.2.0b2.
- **Premiere Pro plug-in step 2 (plug-in 0.2):** **Sync Shoot Folder…** in the plug-in opens the SlingSync app with that folder (via a `slingsync://` link that the app now registers). The app syncs it, reports progress to the plug-in through a small `.slingsync_status.json` file in the folder, and the plug-in imports the synced sequence. Option to also export audio files. Tested with the app driven offscreen, including a folder name with a space and an accent; not yet tested in Premiere.
- App **About** now credits the creator (link to GitHub profile) and links to Issues. Plus a link to support development on [Ko-fi](https://ko-fi.com/pisdronio) (app, plug-in, README, and GitHub's **Sponsor** button via `.github/FUNDING.yml`). Tested offscreen.
- **Docs:** new [Desktop app and Premiere Pro plug-in](docs/desktop-app-and-premiere-plugin.md) page explaining the two tools, why they're built differently and how they relate; README, docs index, code layout and plug-in README reorganised around it.

### Premiere Pro plug-in 0.5 – 0.8 (development, not packaged)
- 0.5: FFmpeg WebAssembly decoder runs inside Premiere (Test 6): a 4K Canon MXF's 8 audio tracks and timecode read correctly, same speed as the app on the same USB drive.
- 0.6: **the plug-in's own engine**: **Sync Shoot Folder…** runs a JavaScript port of the sync engine inside Premiere, no app needed (the `slingsync://` bridge to the app is no longer used). Checked against the app: Kishorn (111 clips) and the synthetic project give byte-identical XML and identical reports. Synced Kishorn inside Premiere 2027 successfully (2026-11-18). 0.6.1: clipboard copy via UXP `setContent`, Copy details.
- 0.7: simpler layout: one main button; progress, result and details only when needed; import and About as small links; developer tests moved into About.
- 0.8: **Compact Timeline…** button.
- 0.10.3: **packaged as `.ccx`** (`scripts/package_plugin.sh`, about 1 MB: plug-in, engine, decoder, MIT license and FFmpeg LGPL notice; tests and C source left out). GitHub builds now package it and attach it to releases.
- 0.9 – 0.10.2: **Compact Timeline** works on the open sequence: Premiere copies it ("… (compact)"), the plug-in closes every gap where no track has a clip, checks every clip landed where planned, and opens the copy; the original is unchanged. Premiere 2027 needs actions created inside `lockedAccess` + `executeTransaction` and fresh objects after each edit (otherwise "The script object is no longer valid"). Tested in Premiere 2027 on Devon Night 2 (2026-11-18): 181 clips, 47 blocks, 135.1 → 59.6 min, all clips where planned; clips move individually (linked clips don't follow). 0.10 also adds the audio-file export to the plug-in (WAVs match the app's to within 1 least-significant bit).

### Premiere Pro plug-in 0.3 – 0.4 (development, not packaged)
- 0.3: temporary **Developer tests** to check a plug-in-only engine is feasible. Run in Premiere Pro 2027 on 2026-11-18: direct WAV reading ✅ fast, Media Encoder ✅ slow (fallback only), JavaScript speed ✅, built-in audio decoder ❌ none, WebAssembly ✅.
- 0.4: **About** section (version, creator, GitHub, report a problem, Ko-fi). Opening web links needs the `https` scheme in the manifest. Not yet tested in Premiere.
- **Plug-in decoder:** FFmpeg 7.1.1 (same as the app), audio only, built to WebAssembly (`premiere-plugin/wasm/`, `scripts/build_plugin_wasm.sh`). Builds; not yet wired in or tested.

## 1.2.0b1 (test build, 2026-11-17)

Built by GitHub Actions run [44219903752](https://github.com/dyanez-arch/slingsync/actions/runs/44219903752) from commit `0e4f9b3`.

### Added
- **Audio only / podcasts:** *Also export audio files* (app) or `--audio` (command line) writes one aligned 24-bit WAV per device channel to `<project>_audio`. Drop them all at 0:00 in any audio editor and they're in sync to the sample. No Premiere or video needed. Tested on a 5-hour, 111-clip shoot: 7 files, about 3 minutes, under 1 GB of memory. Placement is identical to the XML but not rounded to frames.
- **Premiere Pro 2027 plug-in, prototype step 1** (`premiere-plugin/`): imports a SlingSync XML into the open project from a shoot folder or file, and checks that the sequence appeared. Not yet tested in Premiere.
- App: **Show Audio Files** button in the results; the quick guide explains audio-only use.

## 1.1.0 (2026-11-17)

The first release tested on real documentary footage and checked in Premiere Pro: four shoots, from a 79-minute interview to a 131-clip day with five devices (see the [testing log](docs/testing.md)). It includes everything in the test builds below.

**Highlights**
- Syncs real shoots: proxies or originals, folders or loose files, cameras with only scratch/ambient audio, multichannel recorders with dead channels.
- Places clips that share no sound using recorder clocks, camera timecode or dates, checked against the clips that did sync, including clocks that were changed mid-shoot.
- Measures and reports clock drift on long takes.
- Simpler colours: synced / orange (placed by date) / red (not placed), and a clearer report.
- App: logo, New Sync / Sync Another Folder, Help with a quick guide, About, faster Cancel, version and build shown in About and every report.

**Not yet tested by hand in the installed app:** the faster Cancel and the version display, both new in 1.1.0b3 and tested from source. Intel Macs and NAS/read-only drives are not supported yet.

## 1.1.0b3 (test build, 2026-11-17)

Built by GitHub Actions run [44216414950](https://github.com/dyanez-arch/slingsync/actions/runs/44216414950) from commit `6a56c0f`.

### Added
- **Version tracking.** Every build has its own version. **About** and the report header show the version plus the exact code revision and build date (e.g. `1.1.0b3 (build cae50f3, 2026-11-18)`), so any report can be traced to the build that made it. Running from source shows `(from source)`.

### Fixed
- **Cancel** stops within about a second, even in the middle of a long recording. It used to wait for every file being read to finish (a minute or more on long recordings in 1.1.0b2).

### Changed
- Saved analysis (`.slingsync_cache`) is no longer tied to the app version, so updating the app doesn't force every project to be re-analysed. **One-time exception:** projects synced with earlier builds are re-analysed once with this build.

## 1.1.0b2 (test build, 2026-11-17)

Built by GitHub Actions run [44211278040](https://github.com/dyanez-arch/slingsync/actions/runs/44211278040) from commit `48fe159`. The app still showed "1.0.0".

### Added
- **App:** logo in the window header, About box and window icon.
- **New Sync** (⌘N) and **Sync Another Folder** to clear the window for the next shooting day.
- **Help** button and menu: an in-app quick guide, plus links to the online user guide, troubleshooting and issue reporting.
- **About SlingSync**, in the SlingSync menu.

### Changed
- Report: silent channels are summarised per device instead of listed per file.
- First-launch instructions updated for current macOS: **Done**, then **Privacy & Security → Open Anyway**. Written from the first real install.
- The logo moved to `slingsync/resources/icon.png`, so it is bundled with the package and the app.

## 1.1.0b1 (test build, 2026-11-17)

Built by GitHub Actions run [44207696385](https://github.com/dyanez-arch/slingsync/actions/runs/44207696385) from commit `e965613`. The app still showed "1.0.0". This was the first fixes from testing on real footage: three shoots verified in Premiere.

### Added
- **Loose files.** A project folder with no device subfolders works. Files are grouped into devices by name (`A005C002…` → Cam A, `INTVW1T01/02.wav` → INTVW1T). The app warns when devices were guessed from file names.
- **Smart proxy handling.** Premiere `_Proxy` files are skipped when the original is present and used when it isn't. The app's device list shows when proxies are used.
- **Camera timecode** is used to place clips. Record-run timecode is detected and ignored, while GoPro-style chapters are kept back to back.
- **Clocks that change mid-shoot** (e.g. cameras re-jammed at lunch) are handled: clips with no shared sound use the nearest sound-verified clip from the same device. A new **Device clocks** report section shows, for each device, whether its clock was steady, changed, or is a guess.
- **Clock drift.** Long takes are lined up at the middle of the overlap, and the drift between devices is measured and listed in the report with a verdict (fine / check the ends / out of sync).
- **Weak false matches** that contradict well-established device clocks are dropped.
- **`--verbose`** on the CLI (and a `log` callback in `engine.run`) prints every file's channels, levels and date, every match with its offset, votes and drift, and the final placement.
- A clear error if the drive disconnects during a sync.
- `scripts/make_test_project.py`: a synthetic project with known answers for regression testing.

### Changed
- **Simpler colours:** *synced* (no colour) covers every clip lined up by sound with another device, including whole scenes positioned by clock. *Placed by date* (orange) is only for clips with no sound partner, with a note on how reliable their clock is. The yellow "block placed by date" status is gone.
- **Steady ambience is no longer thrown away.** A channel with little level variation is only treated as dead when the same file has a livelier channel. Camera mics recording steady wind or night ambience were previously discarded, leaving nothing to sync.
- **Devices that share no sound are placed by their own dates** instead of all being parked at the end as NOT PLACED. If a device's clock is clearly wrong (e.g. set to the wrong year), its clips start at the beginning of the timeline with their spacing kept, and the report flags "its clock is a guess".
- **Proxy dates:** a proxy's own file date is never used, but a creation date carried over from the original is.
- **Dates are compared as wall-clock time.** Cameras that label local time as UTC no longer shift by hours.
- Back-to-back recordings that overlap by a fraction of a second (date rounding, GoPro chapters) no longer open an extra track.
- Premiere auto-save and preview folders are ignored, and folders with no media no longer appear as devices.
- README: clearer about what "no timecode needed" means (sound sync needs none; timecode and dates help place clips that share no sound), plus a status section linking to the testing log.
- CI builds on `macos-15` (the `macos-14` runner is retired).

### Fixed
- Analysis crashed with `'NoneType' object is not subscriptable` when a file couldn't be reopened.
- Spurious "divide by zero / overflow in matmul" warnings from numpy 2.0 on Apple Silicon.

## 1.0.0 (2026-11-17)

Initial release. Built and tested on synthetic audio only.
