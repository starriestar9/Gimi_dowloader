# GIMI Manager

A small desktop app to **browse and install Genshin Impact mods from GameBanana
without opening gamebanana.com**.

Built with Tauri 2 + React + TypeScript. The Rust side talks to the public
GameBanana `apiv11` API, downloads the mod archive, extracts it, and drops the
mod folder into your 3DMigoto `Mods` directory.

## Features

- **Category tabs across the top**, matching GameBanana's own mod categories for
  Genshin: All, Skins, Other/Misc, UI, Objects, Gadget, Waverider and Cutscenes,
  each with its live item count
- **Character rail**: on All and Skins, every Genshin character that has a
  GameBanana category, with icon and mod count — click one to see only their
  mods. Categories with children (Skins, UI, Objects, Other/Misc) also list them
  (Weapons, Entities/NPCs, Loading Screen, MouseCursor, TCG Cards, …)
- **Daily catalog**: the category list and character list are cached for 24 h and
  refreshed automatically, with a manual refresh button and an “updated x ago”
  label. Counts stay current without refetching 130+ categories on every launch
- Browse the latest Genshin mods, or search by character/outfit
- Mod details with screenshots, description, author and file list
- One-click install: download → extract → copy into `Mods/`
- Smart archive handling: strips a single wrapper folder, and splits packs that
  contain several mod folders into separate, individually toggleable mods
- Installed list with enable/disable (uses the `DISABLED ` folder prefix that
  3DMigoto understands), delete, and folder size
- Auto-detection of common 3DMigoto install locations
- No account, no API key, no telemetry

## Requirements

- **GIMI / 3DMigoto** installed for Genshin Impact (the app only manages the
  `Mods` folder, it does not set up GIMI or bypass anything)
- Node.js 20+ and Rust 1.77+ to build from source
- Windows 10/11 with WebView2 (preinstalled on current builds)

## Development

```bash
npm install
npm run tauri dev
```

### Browser preview (no Rust needed)

`npm run build && npm run preview` serves the UI without Tauri. Outside the
Tauri runtime the app uses `src/mock.ts`, which reads the **live** GameBanana
catalog (their API allows cross-origin requests) and only simulates installing,
the installed list and settings. That means every character shows their real
mods while you work on the interface; the mock is code-split and never loaded
in the packaged app.

## Build a release

```bash
npm run tauri build
```

The installer and `.exe` end up in `src-tauri/target/release/bundle/`.

## How installation works

1. `install_mod` downloads `https://gamebanana.com/dl/<fileId>` to your downloads
   folder, streaming progress to the UI.
2. The archive is extracted to a staging folder (`.zip`, `.7z`, `.rar`).
3. The payload is chosen:
   - one top-level folder → that folder becomes the mod;
   - a bare set of files → installed as a folder named after the mod;
   - several sibling folders each containing an `.ini` → each is installed as
     its own mod (can be turned off in Settings).
4. The result is copied to `Mods/<Name>` (or `Mods/<Name> (2)` if it exists).

Close Genshin before installing or deleting mods — 3DMigoto keeps files open
while the game is running.

## Notes and limitations

- Only cosmetic/client-side 3DMigoto mods can be installed this way. Mods that
  ship a `d3dx.ini` patch or require manual edits still need manual steps.
- GameBanana sometimes serves external links; those files are not supported.
- Modding may conflict with the game's terms of service. Use at your own risk.
- The app is unaffiliated with GameBanana, HoYoverse, 
