# Changelog

All notable changes to **Darts Pro – PDC Edition** (`radek-kafka/sipky`) are documented in this file.

## [v16 - v18] - 2026-12-01

### Added

* **Data-Saver / Zero-Background-Data Architecture (`Cache-First`):** Updated `sw.js` and `index.html` to serve all cached assets directly from device storage without background polling or automatic network checks—ideal for prepaid mobile data plans (`0 kB` used during offline/cached play).
* **Cache-Busted Manual Updates:** Updated `"Aktualizovat aplikaci (v18)"` under the `DARTS PRO ▾` menu to check online connectivity first, clear Service Worker caches, and reload with a unique timestamp query (`?update=...`) to reliably bypass mobile browser HTTP caches on demand.

### Fixed

* **Early Match Finish Persistence:** Fixed `finishCurrentMatchEarly()` so ending an ongoing match early properly awards the match victory to the current leader, saves the completed record to Match History and Statistics, and displays the final match summary modal.
* **Clean Source Files:** Removed stray markdown code fences from `index.html` and `sw.js`.

## [v15] - 2026-12-01

### Added

* **End & Save Match Early (`Ukončit a uložit zápas`):** Added a menu option under `DARTS PRO ▾` allowing players to finish an in-progress match early while saving all accumulated averages, stats, and leg standings to Match History and the Leaderboard.

## [v14] - 2026-12-01

### Added

* **Data Management Modal (`Data: Export, Sdílet, Smazat`):** Added a dedicated data management hub under the main `DARTS PRO ▾` dropdown menu.
* **Overall Stats Sharing:** Share a formatted summary of all players' averages, checkout percentages, 180s, and training progress via native mobile share or clipboard.
* **Full JSON Backup & Restore:** Export the entire app state (match history, training logs, and active game state) to a `.json` file and import it back to easily transfer data between a phone and a tablet.
* **Granular Data Reset:** Added two-step confirmed deletion options to clear match history, training records, or perform a full factory reset.

## [v13] - 2026-12-01

### Fixed

* **HTML & Script Sanitization:** Cleaned up stray markdown code fences in `index.html` and `sw.js` to guarantee valid HTML5 and error-free JavaScript execution.

## [v11 - v12] - 2026-12-01

### Added

* **Iconic 180 Voice Callout:** Updated the English voice caller to announce `"One hundred and eighteeeeee!"` whenever a player scores a maximum 180.

### Fixed

* **Checkout Calculator Syntax:** Fixed a missing closing block in `getCheckoutSuggestions()`.

## [v9 - v10] - 2026-12-01

### Added

* **Solo Practice Mode (1-Player Support):** Streamlined single-player 301/501 practice so turns advance smoothly without multi-player warnings, dynamically renaming the 3-dart confirm button to `"Potvrdit kolo"`.

### Fixed

* **Forced English Voice Selection:** Improved Web Speech API voice resolution to strictly select an `en-GB` or `en-US` voice on Android devices instead of falling back to the system's default Czech voice.

## [v5 - v8] - 2026-12-01

### Added

* **Visible App Version in Menu:** Added live version indicator (`Aktualizovat aplikaci (vX)`) inside the `DARTS PRO ▾` dropdown menu for easy verification on mobile devices.

### Fixed

* **Player Turn Switching & Keypad Stability:** Fixed null reference errors in `updateVoiceButtonUI()` and syntax issues in `renderAll()` that previously blocked switching to the next player after submitting a score.

## [v2 - v4] - 2026-12-01

### Added

* **Collapsible Brand Menu (`DARTS PRO ▾`):** Moved secondary navigation items (New Game, Statistics & Training, Match History, Caller toggle, Display Wake Lock, and Force Reload) into a compact dropdown menu to prevent button clipping on narrow mobile screens.
* **Force Cache Refresh:** Added a one-tap `"Aktualizovat aplikaci"` action to clear Service Worker caches and reload the latest version from GitHub Pages.

## [v1] - 2026-12-01

### Added

* **Core Darts Scorer Application (`index.html`):**
  * Game modes for 1–4 players: **X01** (`301`, `501`, `701`, custom score with `Double Out`, `Single Out`, `Master Out`), **Cricket** (`Standard` & `Cut-Throat`), and **Around the Clock** (`1–20 + Bull`).
  * Dual input modes: **Turn Total (`0–180`)** keypad with quick-score presets and **3 Individual Darts** (`Single / Double / Triple`) board entry.
  * Dynamic checkout route calculator, English voice caller, Screen Wake Lock (`Display ON`), and Fullscreen Focus Mode.
  * **PDC Analytics & Training Academy:** Tracks 3-Dart AVG, First-9 AVG, Checkout %, score distribution, Beginner Academy with motivational badges, and structured training drills (*Bob's 27*, *100 Darts at 20*, *Finishing 61–100*, *JDC Routine*).
  * **Match History & Leaderboard:** Persistent browser storage (`localStorage`), match sharing, and CSV export.
* **PWA Support (`manifest.json` & `sw.js`):** Added Progressive Web App manifest and offline-capable Service Worker for home-screen installation on Android and iOS.