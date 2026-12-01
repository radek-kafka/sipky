# 🎯 Darts Pro – PDC Edition

A modern, single-file HTML Progressive Web App (PWA) for darts scoring, designed for effortless one-handed use on mobile phones, tablets, and desktops. It features a forced-English voice referee (*English Caller*), a dynamic checkout calculator, advanced PDC statistics, full data backup/restore, and a training academy for both beginners and advanced players.

👉 **Launch Live App:** <https://radek-kafka.github.io/sipky/>

---

## ✨ Key Features

### 🎮 Game Modes & Solo Practice (1–4 Players)
* **Solo Practice Mode (1 Player):** Smooth single-player 301/501 practice with streamlined turn progression (*"Confirm Round"*) and live average tracking.
* **X01 (301, 501, 701, or Custom Score):**
  * Checkout rule selection: **Double Out** (classic PDC rules), **Single Out** (ideal for beginners), and **Master Out** (Double / Triple).
  * Dynamic checkout route calculator (including alternative finish routes) and automatic *BUST* detection.
* **Cricket (Standard & Cut-Throat):**
  * Clear matrix of closed targets (`15–20` and `BULL`) marked with `/`, `X`, and `⊗`.
  * Live **MPR** (*Marks Per Round*) calculation.
* **Around the Clock (1–20 + Bull):**
  * Sequential target progression from `1` to `20`, finishing on the `Bull`.

### ⌨️ Two Fast Input Methods
1. **Turn Total (0–180):** Fast numeric keypad, 1-tap presets for common scores (`0`, `26`, `41`, `45`, `60`, `100`, `140`, `180`), a quick *CHECKOUT* shortcut button, and physical keyboard support (`0–9`, `Enter`, `Backspace`, `Ctrl+Z`).
2. **3 Individual Darts:** `Single / Double / Triple` multiplier toggles + dartboard buttons `1–20` and `Bull` with automatic turn advancement.

### 🔊 English Caller & Mobile Ergonomics
* **Forced-English Voice Referee (Web Speech API):** Automatically selects an authentic `en-GB` / `en-US` voice on mobile devices, announcing scores, checkout requirements, `"Game shot and the match!"`, and an iconic `"One hundred and eighteeeeee!"` for maximum 180s.
* **Collapsible Brand Menu (`DARTS PRO ▾`):** Compact top navigation keeping **New Game**, **Statistics & Training**, **History & Leaderboard**, **Voice Referee**, **Display Wake Lock**, **Data Management**, and **Force App Update** easily accessible on narrow phone screens without clipping.
* **Screen Wake Lock (`Display ON`):** Keeps your phone screen awake throughout the entire match.
* **Fullscreen / Focus Mode:** Hides secondary panels to maximize screen space for the scoreboard and keypad.

### 📊 Statistics, Training Academy & Data Management
* **Match History & Leaderboard (`localStorage`):** Automatically saves completed matches in your browser, supports sharing results (WhatsApp / native share / clipboard), and tracks all-time player rankings.
* **Advanced PDC Analytics:** Tracks **3-Dart AVG**, **First-9 AVG**, **Checkout %**, highest checkout, score distribution (`60+ / 100+ / 140+ / 180`), and a form progression chart.
* **Beginner Academy & Training Plans:** Interactive training log featuring structured plans for complete beginners as well as seasoned players (*Bob's 27*, *100 Darts at 20*, *Finishing 61–100*, *JDC Routine*) with motivational badges.
* **Backup, Export, Share & Reset (`Data: Export, Sdílet, Smazat`):**
  * **Share Overall Stats or Last Match** via native mobile share or clipboard.
  * **Export CSV** for Excel spreadsheets.
  * **Full JSON Backup & Restore** to easily transfer all matches, training logs, and settings between a phone and a tablet.
  * **Granular Data Reset** with two-step confirmation to clear matches, training logs, or reset all app data.

---

## 📱 Mobile Installation & Updates (PWA)

1. Open [**https://radek-kafka.github.io/sipky/**](https://radek-kafka.github.io/sipky/) in your mobile browser (Chrome / Safari).
2. In your browser menu, tap **"Install App"** or **"Add to Home Screen"** – the app installs as a standalone PWA icon and works offline.
3. **Updating on Mobile:** Open the **`DARTS PRO ▾`** menu in the top-left corner and tap **"Aktualizovat aplikaci (v14)"** to clear cached files and pull the latest release immediately.
4. For the best English voice announcements on Android, ensure English Text-to-Speech data is installed (*Settings → Text-to-speech output → Google TTS → English (United Kingdom)*).

---

## 🚀 Repository Structure & Git Workflow

* `index.html` – Complete single-file application (UI, game logic, analytics, offline storage).
* `manifest.json` – PWA manifest for home-screen installation.
* `sw.js` – Service Worker handling offline caching and automatic version updates.
* `CHANGELOG.md` – Detailed version history.
* `README.md` – Project documentation.

To deploy updates to GitHub Pages:

```bash
git add .
git commit -m "Update application and documentation"
git push
```