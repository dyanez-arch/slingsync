# Desktop app and Premiere Pro plug-in

SlingSync comes in two forms. They do the same job (line up cameras and recorders by sound) and aim to give identical results, but they're built differently because they live in different places.

| | **SlingSync desktop app** | **SlingSync plug-in for Premiere Pro** |
|---|---|---|
| What it is | A standalone Mac app (also a command-line tool) | A plug-in inside Premiere Pro (**Window → UXP Plugins → SlingSync**) |
| Who it's for | Anyone: Premiere editors, other NLEs that read FCP7 XML, podcasters and audio editors (audio-only export) | Premiere Pro 2027+ editors who want to sync without leaving Premiere |
| Needs Premiere? | No | Yes, Premiere Pro 2027 (27.0) or later |
| Result | `…_synced.xml` you import, a report, optional aligned WAVs | The synced sequence appears directly in the open project |
| Status | **Released** (v1.2.2), tested on real shoots | **Working prototype** (0.14): syncs inside Premiere on its own; installs from a `.ccx` |
| Code | [`slingsync/`](../slingsync) (Python) | [`premiere-plugin/`](../premiere-plugin) (JavaScript + WebAssembly) |
| Download | [Releases](https://github.com/dyanez-arch/slingsync/releases) page (`.dmg`) | `.ccx` file next to the DMG in builds and releases: double-click to install |

## Why two different builds?

**The desktop app** is written in Python and uses FFmpeg (through PyAV) to read any video or audio file. That makes it fast to develop and lets it open almost every camera and recorder format. It's packaged as a normal Mac app.

**Premiere Pro plug-ins can't run that app's code.** Premiere 2027 plugins use Adobe's UXP system, which only runs **JavaScript** (plus WebAssembly) inside Premiere. Plug-ins can also include native compiled code, but on macOS that has to be signed and notarised with a paid Apple Developer ID ($99/year). To keep SlingSync free, the plug-in doesn't use native code. Instead:

- The sync engine (silence detection, fingerprints, matching, placement, XML, report, audio files) has been **rewritten in JavaScript** ([`premiere-plugin/engine/`](../premiere-plugin/engine)). It's checked against the Python engine on the same real shoots: the XML files come out byte-for-byte identical.
- File reading uses **the same FFmpeg version as the app (7.1.1)**, audio parts only, compiled to WebAssembly ([`premiere-plugin/wasm/`](../premiere-plugin/wasm/README.md)). The plug-in opens the same formats as the app and reads the same timecode and dates.


## The engine in a web browser

The plug-in's JavaScript engine has no Premiere code in it: all file access goes through a small `platform` object (see the top of [`premiere-plugin/engine/run.js`](../premiere-plugin/engine/run.js)). Besides Premiere and Node (the tests), it also runs **in a web browser**, inside a Web Worker, with a platform built on the browser's File System Access API (Chrome and Edge: the editor picks the shoot folder, and the browser reads it in place, nothing is uploaded).

Project Slingshot's media manager (Sling) uses it this way for its **Sync** button: same engine files, same WebAssembly decoder, same XML. Checked on test shoots: byte-identical XML to the plug-in engine in Node, and the same result in Chrome. Two browser differences:

- The browser doesn't know where the folder is on disk, so the editor pastes the folder's path once (Finder: right-click, hold Option, *Copy as Pathname*); the XML needs real paths for Premiere.
- The browser gives no file creation date. It only matters for clips with no date in the file itself (no recorder clock, timecode or container date); those fall back to "modified time minus duration".

Sling also offers *Ripple Sync* (`premiere-plugin/game.js`, the same file in both) and links to the desktop app download.

**Ripple Sync differences.** Both have points, floating "+30" scores, the logo, and level-up / game-over screens (plug-in 0.20.0). Sling's web version also has:
- sounds and a mute button,
- glow, pop and spark effects (CSS animations),
- a scoreboard shared by everyone at Project Slingshot.

The plug-in has none of these: UXP has no Web Audio, may not draw CSS animations, and has no Sling sign-in. It shows the best score on that computer instead.

Since 2026-12-08 Sling also syncs **straight from Google Drive**. The engine reads the files with byte ranges through a Drive platform (`drive_platform.js` in Sling), and the editor picks the clips and names each camera and mic. When a clip has a proxy, Sling reads the proxy but writes the full-res file name into the XML. This uses two engine options in Sling's copy of `run.js`:
- `devices` given by the caller (already in the plug-in, for Premiere bins),
- `xmlFiles`: the file read → the file named in the XML (Sling only for now).

## How they relate

- **One engine design, two implementations.** The Python engine in `slingsync/engine.py` is the reference. The JavaScript engine in the plug-in is a port of it. When the sync logic changes, both are updated, and the plug-in is re-checked against the app.
- **Same output.** Both write the same FCP7 XML, `SlingSync_report.txt` and aligned WAVs into the shoot folder. A folder synced by either can be imported with either.
- **Independent.** The plug-in doesn't need the app installed, and the app never needs Premiere.
- **Shared analysis folder.** Both keep their saved analysis in the shoot's hidden `.slingsync_cache` folder, with separate file names, so they never get in each other's way.

### What each one can do

| | Desktop app | Premiere Pro plug-in |
|---|---|---|
| Sync a shoot folder by sound → XML + report | ✅ | ✅ and imports the sequence into the open project |
| Export aligned audio files (WAV per microphone) | ✅ | ✅ |
| Compact timeline (cut out every stretch where nothing records) | ✅ as a second XML (`…_compact.xml`) | ✅ on **any open sequence**: makes a "(compact)" copy |
| Sync clips already in a Premiere project (from a bin) | No | ✅ *Sync Selected Bin*, built from your own clips (0.17.0) |
| Sync the clips in an open sequence, or only the selected ones | No | ✅ *Sync Timeline* (0.17.0; sorts clips onto their own tracks since 0.18.0) |
| Import a folder that was synced before | (File → Import in Premiere) | ✅ *Import a synced folder* |
| Clips sorted into a bin per device in the Project panel | No (Premiere puts them in one bin) | ✅ (0.15.0) |
| Per-device "Sync using" channel, frame-rate choice, silent-channel options | ✅ | ✅ (0.13.0: device list and Options before syncing) |
| Analyses several files at once | ✅ (faster on fast drives) | One at a time |

### Checked so far (see the [testing log](testing.md))

- Kishorn (111 clips, 5 devices, proxies), Mark Borthwick (loose files, 2 cameras + recorder), synthetic project: XML **byte-identical** to the app's, reports identical apart from the version line.
- The plug-in synced Kishorn and Borthwick inside Premiere Pro 2027, and compacted Devon Night 2 (181 clips, 135 → 60 min).
- Decoding: identical to the app on 21 files covering MXF, MP4/MOV, WAV, AIFF, MP3, AAC/M4A, FLAC, Opus, AC-3.

## Which should I use?

- **Edit in Premiere Pro 2027 or later?** The plug-in (install the `.ccx`). The desktop app is still there for anything the plug-in doesn't do yet.
- **Older Premiere, another editor, or audio only?** Use the desktop app.
