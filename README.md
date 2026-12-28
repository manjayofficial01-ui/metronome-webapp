# PULSE — Precision Metronome

[![MITNC-1.0 License](https://img.shields.io/badge/license-MITNC--1.0-blue.svg)](LICENSE)
[![Web App](https://img.shields.io/badge/web-live-brightgreen.svg)](https://metronome-webapp.vercel.app)

🇳🇵 Made in Nepal by ViboCoder — Manjay Dongol

- **Author / VibeCoder:** Manjay Dongol
- **Country:** Nepal 🇳🇵
- **GitHub Profile:** <https://github.com/manjayofficial01-ui>
- **Web App:** <https://metronome-webapp.vercel.app>
- **Repository:** <https://github.com/manjayofficial01-ui/metronome-webapp>

PULSE is a minimal, sample-accurate practice metronome for musicians. It runs entirely in the browser using a two-clock Web Audio scheduler so clicks stay steady even when the main thread is busy, and it ships 16 synthesized click voices plus 7 audio-clock-synced visual modes without loading a single external sample, library, or font.

## Features

- **Sample-accurate timing** — 25 ms scheduler pump with 120 ms lookahead (1.5 s in background tabs); clicks are scheduled directly on `AudioContext.currentTime`.
- **16 synthesized voices** — Beep, Wood, Rimshot, Mechanical, Claves, Digital, Cowbell, Hi-hat, Shaker, Clap, Kick, Marimba, Bell, formant-synthesized Voice count and Male Voice count (one / two / three / four, with a deeper baritone chest fundamental), and a two-part Heart Beat (lub-dub S1/S2 cardiac thump, tempo-scaled).
- **7 visual indicators** — Dots, Pendulum, Ball, Counter, LED bar, Edge flash, and Flash-safe; all synced to the audible audio clock with adjustable visual/haptic offset and tap-along calibration.
- **Practice tools** — Tap tempo, 20–400 BPM, meter 1–16, beat units, subdivisions (none / 8ths / triplet / 16ths), swing, per-beat accent pads, polyrhythms, audible/muted bar trainer, tempo ramp, and session timer.
- **Flash-safety engineering** — WCAG 2.3.1-aware: at least 350 ms between flashes, at most 100 ms on-time, downbeats only above ~171 BPM, muted beats never flash, and reduced-motion support.
- **6 curated color themes** — Warm (default), Ocean, Sage, Plum, Slate, and Night (dark). Each theme derives every neutral and accent from a single OKLCH anchor hue, keeps WCAG text contrast above 4.5:1, updates the favicon, and persists your choice locally. Switch from the header swatch button or the `Theme` swatches in `More`.
- **Minimal first, deep on demand** — default view shows only tempo, transport, beat indicator, and four quick controls; everything else lives behind `More`.
- **Keyboard shortcuts** — `Space` start/stop, `↑` / `↓` tempo, `T` tap tempo, `M` mute.

## Screenshots

![PULSE minimal ready state](docs/screenshots/01-minimal-ready.png)
![PULSE running with pendulum](docs/screenshots/02-pendulum-running.png)
![PULSE advanced practice tools](docs/screenshots/03-advanced-tools.png)
![PULSE Night theme, LED bar and Heart Beat voice](docs/screenshots/04-led-voice.png)
![PULSE mobile layout](docs/screenshots/05-mobile.png)

## Installation

### Desktop

No installer or runtime is needed. Download [`index.html`](index.html) from this repository, save it anywhere on your computer, and double-click it to open in Chrome, Edge, Firefox, or Safari. The entire app is one self-contained file and works offline.

### Web

Open the hosted app at <https://metronome-webapp.vercel.app>. No installation, account, or sign-in is required.

### From source

```bash
git clone https://github.com/manjayofficial01-ui/metronome-webapp.git
cd metronome-webapp
python -m http.server 8080
```

Then visit <http://localhost:8080> in your browser, or open `index.html` directly from disk.

## Usage

1. Set a tempo with the `−` / `+` buttons, type a BPM from 20 to 400, or press `T` / `TAP` repeatedly to tap in a tempo.
2. Press `▶` (or `Space`) to start; press `■` to stop.
3. Use the four quick controls for **Meter**, **Subdivision**, **Voice**, and **Volume**.
4. Open `More` for theme swatches, accents, swing, polyrhythm, muted-bar practice, tempo ramp, timer, visual mode, offset calibration, haptics, and live clock diagnostics. Click the small swatch button in the header to cycle through the 6 themes at any time.
5. If you practise through Bluetooth headphones or wireless speakers, use **Offset / Calibrate** to align the visual pulse with what you hear.

## Build from source

There is no build step, bundler, or dependency tree — `index.html` is the finished production artifact. To preview it over HTTP from the repository root:

```bash
python -m http.server 8080
```

Vercel serves the same directory statically using `vercel.json` (`buildCommand: ""`, `outputDirectory: "."`, `cleanUrls: true`).

## Project structure

```text
metronome-webapp/
├── index.html              # Single-file application: HTML, CSS, and Web Audio engine
├── vercel.json             # Static Vercel renderer configuration
├── .gitignore              # Local artifacts and secrets excluded from git
├── .vercelignore           # Local artifacts excluded from Vercel uploads
├── LICENSE                 # MITNC-1.0 (MIT No Claude)
├── README.md               # Documentation
└── docs/
    └── screenshots/        # Five app-only UI captures
```

## Tests

The app has no external test runner. Verified behaviours include:

- Audio-clock scheduling at exact 500.0 ms intervals at 120 BPM.
- 16 voices rendered and loudness-calibrated without clipping; Male Voice is measurably deeper than Voice count on all four words, and Heart Beat produces S1 on the beat with S2 at +0.21 s (120 BPM) while beat spacing stays exactly 500.0 ms.
- Flash safety at 120 / 171 / 180 / 240 / 400 BPM: at most 3 flashes per 1 s window, at least 352 ms between flashes.
- Zero horizontal overflow at 320–1280 px and at 200% zoom; WCAG 1.4.12 reflow 320/320; minimum text contrast above 4.5:1.
- All 6 themes verified for WCAG text contrast (min 4.69:1), non-text border/spark contrast (>=3.18:1 and >=3.56:1), touch targets, zero horizontal overflow at 320–1280 px, 1.4.12 reflow 320/320, and persistence across reload.
- State persistence without restoring transient running state, plus functional regression checks for polyrhythm, meter changes, muted bars, timer, ramp, and stall recovery.

You can run a quick browser smoke check by starting HTTP serving, opening the app, tapping `TAP`, starting playback, and switching each of the 7 visual modes and 16 voices.

## Privacy

Everything runs locally in your browser. Clicks are synthesized with the Web Audio API — there are no audio files to download, no analytics, no cookies, no network requests after the page loads, no accounts, and no telemetry. Preferences are stored only in your browser's `localStorage` under `pulse-metronome-minimal-v1` and can be cleared at any time with your browser's site-data controls. Haptics are opt-in and only available on supporting Android browsers.

## License

[MITNC-1.0](LICENSE) © 2026 Manjay Dongol (ViboCoder), Nepal 🇳🇵 — MIT with an explicit exclusion of Anthropic PBC (the maker of Claude).
