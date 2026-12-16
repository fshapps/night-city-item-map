# Night City Iconic Weapons Map & Tracker

A single-file, client-side interactive map companion and collection tracker for **Cyberpunk 2077** Iconic Weapons (audited through **Patch 2.51**, including *Phantom Liberty*).

## Features

- **117 Iconic Weapons Checklist** — Covers Base Game and *Phantom Liberty* weapons across all districts (Watson, Westbrook, City Center, Heywood, Santo Domingo, Pacifica, Badlands, Dogtown, and Special/Rewards).
- **Client-Side `sav.dat` Save Scanner** — Drag and drop your Cyberpunk 2077 `sav.dat` file directly onto the page (or click **Import sav.dat**) to automatically detect collected weapons:
  - 100% offline, read-only, and runs entirely in your browser (your save file never leaves your machine).
  - Pure-JS `CSAV` / `FZLC` parser with built-in LZ4 block decompression and CRC32 TweakDBID matching for both owned weapons (`Items.Preset_`) and crafting specs (`Items.Recipe_`).
  - Supports **Replace** and **Merge** import modes, a built-in **Demo / Test Scan**, and a collapsible **Parser Debug Readout**.
- **Embedded Interactive Map** — Side-by-side MapGenie Night City map with support for saving a custom pre-filtered MapGenie URL (`?catIds=...`), plus quick links to MapGenie and the Piggyback official map.
- **Search & Filtering** — Instant search across weapon names, quests, districts, and notes, along with filters for district, weapon type (12 categories), **Missable Only**, **Hide Collected**, and **In Save Only**.
- **Local Progress Persistence** — Checklist progress and custom map URL are stored automatically in browser `localStorage`.

## Usage

No build step or server is required:

1. Clone the repository or download `night_city_iconic_map.html`.
2. Open `night_city_iconic_map.html` in any modern web browser.
3. *(Optional)* Click **Import sav.dat** or drag and drop your `sav.dat` file anywhere on the page to sync your collection.
4. *(Optional)* Click **Set Map URL** to save a custom filtered MapGenie URL showing only Iconic Weapons.

> **Note:** An internet connection is used to load Tailwind CSS, the Inter font, and the embedded MapGenie iframe. Save file parsing itself runs completely offline in-browser.

## Where to Find `sav.dat`

- **Windows:** `%UserProfile%\Saved Games\CD Projekt Red\Cyberpunk 2077\ManualSave-X\sav.dat`
- **Linux / Steam Deck (Proton):** `~/.local/share/Steam/steamapps/compatdata/1091500/pfx/drive_c/users/steamuser/Saved Games/CD Projekt Red/Cyberpunk 2077/`
- **Steam Cloud / GeForce NOW:** Download from `https://store.steampowered.com/account/remotestorage`
- **GOG Galaxy:** Open *Cyberpunk 2077* → **Extras** → **Saves backup**

## Notes on Save Scanning

Raw-buffer TweakDBID scanning can occasionally match quest or loot-table references before an item has been picked up, and newly added Patch 2.51 items without confirmed community TweakDB IDs can always be checked off manually.

## License

This project is licensed under the [MIT License](LICENSE).

