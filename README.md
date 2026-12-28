# PULSE — Precision Metronome

[![MITNC-1.0 License](https://img.shields.io/badge/license-MITNC--1.0-blue.svg)](LICENSE)
[![Web App](https://img.shields.io/badge/web-live-brightgreen.svg)](https://metronome-webapp.vercel.app)

🇳🇵 Made in Nepal by ViboCoder — Manjay Dongol

- **Author / VibeCoder:** Manjay Dongol
- **Country:** Nepal 🇳🇵
- **GitHub Profile:** <https://github.com/manjayofficial01-ui>
- **Web App:** <https://metronome-webapp.vercel.app>
- **Repository:** <https://github.com/manjayofficial01-ui/metronome-webapp>

PULSE is a minimal, sample-accurate practice metronome for musicians. It runs entirely in the browser using a two-clock Web Audio scheduler so clicks stay steady even when the main thread is busy, and it ships 16 synthesized click voices plus 8 audio-clock-synced visual modes — including a classic mechanical metronome — without loading a single external sample, library, or font. It is an installable PWA that works fully offline, with no account and no tracking.

## What's new in v1.2.0

- **Classic metronome visual** — a trapezoid mechanical metronome with a scale, swinging rod and sliding weight that rides higher at slower tempi. Driven by the same audio-clock phase as the pendulum.
- **Installable PWA** — web app manifest, palette PNG icons, and a cache-first service worker, so the hosted app opens and runs with the network disabled.
- **Named presets, export/import, share links** — three starter presets (6/8 Ballad, 16ths Groove, Ramp 60→120), save/delete your own, export and import JSON, and copy a `#p=…` link that restores your setup on any device.
- **Count-in** — off, 1 bar, or 2 bars on the same scheduler grid, so beat spacing stays exact through the lead-in.
- **Local-only practice log** — minutes today, a 7-day bar strip, and a consecutive-day streak, stored in `localStorage` and never uploaded.
- **Shortcut control (WCAG 2.1.4)** — single-key shortcuts can be turned off entirely, and `Tap` / `Mute` keys can be remapped. `Space` and arrow keys always work.
- **Settings search** — press `/` to open `More` and filter every setting by name.
- **Reset to defaults, audio-blocked error with Retry, Screen Wake Lock, Media Session** — plus discoverability metadata (description, canonical, Open Graph image, JSON-LD, real `h1`).

## Features

- **Sample-accurate timing** — 25 ms scheduler pump with 120 ms lookahead (1.5 s in background tabs); clicks are scheduled directly on `AudioContext.currentTime`.
- **16 synthesized voices** — Beep, Wood, Rimshot, Mechanical, Claves, Digital, Cowbell, Hi-hat, Shaker, Clap, Kick, Marimba, Bell, formant-synthesized Voice count and Male Voice count (one / two / three / four, with a deeper baritone chest fundamental), and a two-part Heart Beat (lub-dub S1/S2 cardiac thump, tempo-scaled).
- **8 visual indicators** — Dots, Pendulum, **Classic**, Ball, Counter, LED bar, Edge flash, and Flash-safe; all synced to the audible audio clock with adjustable visual/haptic offset and tap-along calibration.
- **Practice tools** — Tap tempo, 20–400 BPM, meter 1–16, beat units, subdivisions (none / 8ths / triplet / 16ths), swing, per-beat accent pads, polyrhythms, audible/muted bar trainer, tempo ramp, count-in, and session timer.
- **Presets & sharing** — named presets in `More → Presets`, JSON export/import, and share links that encode your setup in the URL fragment.
- **Practice log** — today's minutes, 7-day total with a bar strip, and a streak of consecutive days with at least one minute of practice. Local only.
- **Flash-safety engineering** — WCAG 2.3.1-aware: at least 350 ms between flashes, at most 100 ms on-time, downbeats only above ~171 BPM, muted beats never flash, and reduced-motion support.
- **6 curated color themes** — Warm (default), Ocean, Sage, Plum, Slate, and Night (dark). Each theme derives every neutral and accent from a single OKLCH anchor hue, keeps WCAG text contrast above 4.5:1, updates the favicon and `theme-color`, and persists your choice locally. Switch from the header swatch button or the `Theme` swatches in `More`.
- **Keyboard with a gate** — `Space` start/stop, `↑` / `↓` tempo, `T` tap, `M` mute, `/` settings search. The single-character shortcuts can be switched off (`More → Shortcuts`) and `Tap` / `Mute` remapped to any letter or digit.
- **Offline & installable** — service worker precaches the app shell; install it from the browser's address bar or menu and it launches standalone without a network.
- **Minimal first, deep on demand** — default view shows only tempo, transport, beat indicator, and four quick controls; everything else lives behind `More`.

## Screenshots

![PULSE minimal ready state with Classic metronome](docs/screenshots/01-minimal-ready.png)
![PULSE running with the Classic mechanical metronome visual](docs/screenshots/02-classic-running.png)
![PULSE advanced practice tools, presets and data controls](docs/screenshots/03-advanced-tools.png)
![PULSE Night theme, LED bar and Heart Beat voice](docs/screenshots/04-led-voice.png)
![PULSE mobile layout with the Classic metronome](docs/screenshots/05-mobile.png)

## Installation

### Desktop

No installer or runtime is needed. Download [`index.html`](index.html) from this repository, save it anywhere on your computer, and double-click it to open in Chrome, Edge, Firefox, or Safari. The app is one self-contained file and works offline. (Service-worker install requires the hosted or locally served version.)

### Web / install as an app

Open the hosted app at <https://metronome-webapp.vercel.app>. No installation, account, or sign-in is required. In Chrome or Edge, use the install icon in the address bar (or menu → *Install PULSE*) to add it as a standalone app; it then works with no connection.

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
4. Open `More` for settings search, presets, theme swatches, practice log, accents, swing, polyrhythm, muted-bar practice, tempo ramp, timer, count-in, visual mode, offset calibration, haptics, shortcuts, and export/import/share/reset. Click the small swatch button in the header to cycle through the 6 themes at any time.
5. Pick **Visual → Classic** for the mechanical metronome; the weight slides down the rod as you raise the tempo.
6. If you practise through Bluetooth headphones or wireless speakers, use **Offset / Calibrate** to align the visual pulse with what you hear.
7. To save a setup, open `More → Presets → Save…`; to move it, use `Export` / `Import` or `Share link`. To find a setting fast, press `/` and type (e.g. `ramp`, `count`, `shortcut`).

## Build from source

There is no build step, bundler, or dependency tree — `index.html`, `manifest.webmanifest`, `sw.js`, and the icons are the finished production artifacts. To preview over HTTP from the repository root:

```bash
python -m http.server 8080
```

Vercel serves the same directory statically using `vercel.json` (`buildCommand: ""`, `outputDirectory: "."`, `cleanUrls: true`).

## Project structure

```text
metronome-webapp/
├── index.html              # Single-file application: HTML, CSS, Web Audio engine, presets, log, shortcuts
├── manifest.webmanifest    # PWA manifest (standalone, icons, theme colours)
├── sw.js                   # Service worker: precache app shell, cache-first with background refresh
├── icon-192.png            # Palette PNG app icon
├── icon-512.png            # Palette PNG app icon (any maskable)
├── og.png                  # 1200×630 Open Graph / Twitter preview image
├── robots.txt              # Allow all crawlers
├── vercel.json             # Static Vercel renderer configuration
├── .gitignore              # Local artifacts and secrets excluded from git
├── .vercelignore           # Local artifacts excluded from Vercel uploads
├── LICENSE                 # MITNC-1.0 (MIT No Claude)
├── README.md               # Documentation
├── gap-analysis-2026-12-28.md  # Competitive gap analysis and prioritized roadmap
└── docs/
    └── screenshots/        # Five app-only UI captures
```

## Tests

The app has no external test runner. Verified behaviours include:

- **Classic visual** — weight rides higher at 60 BPM than at 240 BPM; arm swings within ±17° around the bottom pivot while running.
- **Count-in** — 2 bars at 120 BPM produce 8 count-in beats and a downbeat exactly 4.000 s after the first; every beat gap is 0.500 s.
- **WCAG 2.1.4 shortcut gate** — with the toggle off, `t` and `m` change nothing (before and after reload); with it on, `t` taps and `m` mutes; Tab still reaches TAP and MUTE; remapping persists and swaps colliding keys.
- **Presets and data** — three starter presets load; a custom preset survives reload; export → reset → import round-trips every setting; hostile imports are clamped/sanitised; a share link restores state in a fresh profile and clears the hash.
- **Practice log** — a 2-second run records locally, the 7-day bars render, streaks count consecutive days, and zero third-party requests are made.
- **Audio error state** — a blocked `AudioContext` shows the alert and `AUDIO BLOCKED` status; Retry recovers; a throwing constructor is handled.
- **PWA** — service worker activates and controls the page; manifest lists 192 and 512 icons; reload with the network disabled serves and runs the app.
- **Accessibility** — axe-core reports 0 violations in default, `More` open, and Classic-running states; `aria-prohibited-attr` incomplete cleared; text contrast ≥ 4.69:1 in all six themes; no control under 24 px; no horizontal overflow at 320–1280 px.
- **Strengths regression** — flash gap ≥ 0.35 s at 120 and 400 BPM with ≤ 3 flashes per second; 400 BPM + 16ths + 5:4 polyrhythm reports `stalls 0`.
- **Lighthouse (live, 2 runs per form factor)** — Performance 100 / Accessibility 100 / Best Practices 100 / SEO 100 on desktop and mobile; 26.4 KB transferred across 3 requests on first load (document, manifest, icon), 0 network requests once the service worker is installed; LCP 1.12 s mobile / 0.30 s desktop.
- Audio-clock scheduling at exact 500.0 ms intervals at 120 BPM.
- 16 voices rendered and loudness-calibrated without clipping; Male Voice is measurably deeper than Voice count on all four words, and Heart Beat produces S1 on the beat with S2 at +0.21 s (120 BPM) while beat spacing stays exactly 500.0 ms.
- Flash safety at 120 / 171 / 180 / 240 / 400 BPM: at most 3 flashes per 1 s window, at least 352 ms between flashes.
- Zero horizontal overflow at 320–1280 px and at 200% zoom; WCAG 1.4.12 reflow 320/320; minimum text contrast above 4.5:1.
- All 6 themes verified for WCAG text contrast (min 4.69:1), non-text border/spark contrast (>=3.18:1 and >=3.56:1), touch targets, and persistence across reload.
- State persistence without restoring transient running state, plus functional regression checks for polyrhythm, meter changes, muted bars, timer, ramp, and stall recovery.

## Privacy

Everything runs locally in your browser. Clicks are synthesized with the Web Audio API — there are no audio files to download, no analytics, no cookies, no accounts, and no telemetry. Preferences are stored only in your browser's `localStorage` under `pulse-metronome-minimal-v1` (settings and presets) and `pulse-log-v1` (practice minutes); both can be cleared at any time with your browser's site-data controls or `More → Data → Reset`. The only network requests are same-origin files for the app itself: `index.html`, `manifest.webmanifest`, one icon on first load, and `sw.js` after load to enable offline use; there are no third-party origins. Haptics are opt-in and only available on supporting Android browsers.

## License

[MITNC-1.0](LICENSE) © 2026 Manjay Dongol (ViboCoder), Nepal 🇳🇵 — MIT with an explicit exclusion of Anthropic PBC (the maker of Claude).
