# 🛡️ Crimson Defense (Repository: NeonDefense)

> **Stack:** HTML5, CSS3, Vanilla JS (No Frameworks)

**Crimson Defense** is a rhythmic, high-speed typing defense game inspired by 80s arcade aesthetics. It puts the player in the role of a system guardian protecting the mainframe against a viral intrusion.

[Play in the browser](https://voyeger12.github.io/NeonDefense/)

Type the word above an approaching target and press Enter to fire. Consecutive hits build a score multiplier.
---

## ✨ Key Features

### 🕹️ The Experience
* **Typing and scoring:** Word matching, a hit combo and a countdown.
* **Procedural audio:** The soundtrack and sound effects are generated in real time using the **Web Audio API**.
* **Juicy Visuals:** CRT scanlines, chromatic aberration, screen shake, and neon particle explosions.
* **Story intro:** A skippable terminal-style sequence.

### ⚙️ Under the Hood
* [`game.js`](game.js) handles the game loop, keyboard input, scoring and audio.
* [`story.js`](story.js) handles the intro sequence.
* [`settings.js`](settings.js) manages audio and visual preferences and stores them in `localStorage`.
* [`index.html`](index.html) declares a Content Security Policy in a meta tag. The page loads its typeface from Google Fonts.

---

## 🛠️ Installation & Setup

Serve the static files locally with Python 3. No build step is required.

```bash
git clone https://github.com/Voyeger12/NeonDefense.git
cd NeonDefense
python -m http.server 8000 --bind 127.0.0.1
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000).

---

## Verification

The repository has no automated test suite. For a manual smoke test, start a run, skip the intro, type a target word and press Enter. Pause and resume with Escape, then change a setting and reload to check that it persists.

## Development

Duncan Lohmann designed the game mechanics, visual direction and separation of the game, story and settings code. AI assisted with prototyping and code suggestions.

---

Voyeger12 · 2025
