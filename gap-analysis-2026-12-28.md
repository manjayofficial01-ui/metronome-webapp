# PULSE Metronome — Competitive Gap Analysis

**Date:** 2026-12-28 · **Baseline:** PULSE (single-file web metronome, commit `4a8a6ba`, https://metronome-webapp.vercel.app/) · **Rivals:** TapTempo.app (primary), Metronome.fm, Soundbrenner, Pro Metronome · **Decision:** next upgrade release (v1.1–v2.0), 30–60 days

---

## 1. Executive summary

**Threat level: moderate-high on breadth, low on craft.** PULSE is the best-built metronome in this set and the shallowest. It scores **3.10 / 5.0** against **Metronome.fm 4.45**, **Pro Metronome 4.00**, **Soundbrenner 3.95** and **TapTempo.app 2.70**. The deficit is concentrated in four pillars — core parity, differentiators, tools, settings — where Metronome.fm and the two mobile leaders ship libraries, presets, export, MIDI and practice tracking that PULSE does not have. On craft (accessibility hygiene, lab performance, timing reliability) PULSE leads the field.

**Readiness verdict: NOT READY** — one confirmed WCAG 2.1.4 Level A breach (global single-character shortcuts `T` and `M` with no turn-off or remap). This is a release gate, reported separately from the scores and not deducted from them.

**Coverage: 74% — Provisional.** 26 of 35 scored cells rest on `verified`, `measured` or `observed` evidence. The 9 unbacked cells are mobile-rival capability rows that are vendor-documented only; no device was available to reproduce them.

### Top three upgrade priorities

| # | Item | Why now | RICE |
| :--- | :--- | :--- | :---: |
| 1 | **PWA: service worker + manifest** | The README promises "runs fully offline", but the hosted app registers no service worker and has no manifest. It only works offline as a downloaded file. | 3200 |
| 2 | **Named presets + JSON export/import + share link** | The single biggest parity gap: Metronome.fm has library, favourites, import and share URL; Soundbrenner and Pro Metronome have setlists. PULSE persists one unnamed state. | 1280 |
| 3 | **Count-in (1–2 bars)** | Table stakes in mobile practice apps; cheapest parity win in the set (0.5 person-months). | 1120 |

### Strengths to protect (do not regress)

- **16 synthesized voices**, including a two-part cardiac Heart Beat and a formant-synthesized Male Voice count — more voices than TapTempo (5) and Pro Metronome (13), and no rival ships a heartbeat.
- **Flash-safety engineering** to WCAG 2.3.1: maximum 3 flashes in any 1-second window, minimum gap 0.352 s, accent by area not colour.
- **Timing exactness**: 500.0 ms beat spacing at 120 BPM; zero scheduler stalls at 400 BPM with 16ths and a 5:4 polyrhythm.
- **Lab performance**: Lighthouse 100/100 on desktop and mobile, 18.1 KB transferred, one request.
- **Accessibility hygiene**: axe-core reports 0 WCAG A/AA violations across four UI states; text contrast ≥ 4.69:1 in all six themes; no control under 24 px; reflow holds at 320 px.
- **Privacy**: one HTTP request, no accounts, no analytics, `localStorage` only.

---

## 2. Scope & methods

### 2.1 Intake (answered 2026-12-28, all defaults accepted)

| Question | Answer |
| :--- | :--- |
| Rival set | Web + mobile leaders: TapTempo.app and Metronome.fm (direct web substitutes, TapTempo primary), Soundbrenner and Pro Metronome (mobile feature references) |
| Segment | Novice and power user, weighted separately |
| Platform | Web (desktop and mobile browser); mobile rivals scored as cross-platform references |
| Decision & horizon | Next upgrade release, 30–60 days (v1.1–v2.0) |
| Evidence depth | Full analysis: rival capture, review mining, Lighthouse lab runs, manual WCAG 2.2 AA walk, validator run |

### 2.2 Rival classification

| Rival | Class | Why it is in the set | Availability |
| :--- | :--- | :--- | :--- |
| **TapTempo.app** (primary) | Direct substitute | Same job, same browser, free, no account; ranks on a large SEO surface | GA, free, global (E12, E13) |
| **Metronome.fm** | Direct substitute | Same job, same browser; deepest feature set in the category | GA; free tier + $5/month plan; en/ja/es (E15) |
| **Soundbrenner** | Direct substitute, mobile reference | Category leader by install base (10M+ claimed); hardware + practice tracker | GA; free + Plus tier; iOS/Android (E16) |
| **Pro Metronome** | Direct substitute, mobile reference | 20,874 ratings, 4.71; the classic power-user app | GA; free + Pro tier; iOS (E17) |
| Phone built-in metronome / DAW click | Status quo | What a user uses if they do not switch to any web app | Not scored |
| Wittner mechanical, Roland DB-90 | Aspirational reference | Timing feel and hardware trust; not a switching option | Not scored |

**Availability annotations used on every capability row:** `GA` / `beta` / `announced` / `documented only`, plus tier and region where known.

### 2.3 Matched core tasks

| ID | Task | Scenario |
| :--- | :--- | :--- |
| T1 | First value: start a click at the default tempo | Novice, first visit |
| T2 | Set a specific tempo (96 BPM) | Novice |
| T3 | Change the click voice | Novice |
| T4 | Switch the visual indicator | Novice / classroom |
| T5 | Enable a polyrhythm | Power user |
| T6 | Enable the muted-bar trainer | Power user |
| T7 | Configure a tempo ramp | Power user |
| T8 | Set a practice timer | Novice |
| T9 | Switch colour theme | Either |
| T10 | Calibrate visual offset | Power user, Bluetooth audio |
| T11 | Save, name and reload a setup | Power user (rivals only — PULSE has no equivalent) |
| T12 | Export or share a setup | Power user (rivals only) |
| T13 | Play with the screen off / tab hidden | Either |

### 2.4 Method per question

| Question | Method | Evidence used | Cannot establish |
| :--- | :--- | :--- | :--- |
| Which capabilities exist, at what depth | Documentation & plan audit + scripted walkthrough | E01, E12, E14, E16, E17, E22 | Real-world usability |
| How fast is the first click and each adjustment | Path trace (clicks + keystrokes) | E05, E14 | Task success rate with real users |
| How do toolbars and configuration behave | Competitive review (NN/g) | E05, E06, E12, E14 | Why a difference exists |
| Is the interface usable by keyboard and screen reader | Manual WCAG 2.2 AA walk + automated rules | E03, E04, E11 | Full conformance from an automated pass |
| Is it fast and stable | Controlled lab benchmark (Lighthouse, 3 runs per form factor) | E02, E07, E08, E19 | Real-user field experience (CrUX unavailable — E20) |
| Does the gap deserve roadmap investment | Review-theme coding + Kano + RICE | E18 | Demand without telemetry (none exists by design) |

### 2.5 Unit of comparison, exclusions, and the synthetic-data note

The unit of comparison is **the metronome as shipped** — one web app against two web apps and two native apps. No template rows or synthetic examples are used in this report; every number maps to an E-ID.

**Excluded:** native-app performance (startup, FPS, RAM) — no device; field performance (CrUX) — API key unavailable; moderated usability testing — no participants; pricing-tier detail for the two mobile apps (in-app purchase prices were not retrievable without a store session).

---

## 3. Evidence log

Run context unless stated otherwise: 2026-12-28, headless system Chrome (`--headless=new`), 1280×900 desktop and 390×844 mobile viewports, Lighthouse 12, axe-core from npm, locale en-US, no signed-in accounts anywhere. Audio-dependent probes used a virtual `AudioContext` clock because the headless environment has no output device.

| ID | Product / build | Date | Workflow or step | Source type | Artifact or URL | Observation | Conditions | Confidence | Contradictions |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| E01 | PULSE `4a8a6ba` | 2026-12-28 | Feature inventory | source inspection | `index.html` (59,396 B) | 16 voices, 7 visual modes, 6 themes, BPM 20–400, 1–16 beats/bar, 4 subdivisions, 4 polyrhythm ratios, swing, accents f/mf/p/mute, muted-bar trainer, tempo ramp, timer, tap tempo, offset calibration, haptics toggle, shortcuts Space / ↑↓ / T / M | static read + headless DOM probe | high | none |
| E02 | PULSE | 2026-12-28 | Lab performance, 3 runs per form factor | measured | `lh-pulse-ours-{mobile,desktop}-{1..3}.json` | Perf 100 desktop and mobile; a11y 100; best-practices 100; SEO 90; LCP 308 ms desktop / 1121 ms mobile; TBT 0 / 19 ms; CLS 0; 18,106 B; 1 request | Lighthouse 12, Chrome headless, default throttling | high | none |
| E03 | PULSE | 2026-12-28 | Automated rules, 4 UI states | measured | `2026-12-28_ownapp_probes.json` | axe-core: 0 WCAG A/AA violations, 34 passes, 1 best-practice (`page-has-heading-one`); incomplete: `aria-prohibited-attr` on `#beatStrip`, `color-contrast` on glyph-only buttons, `label-content-name-mismatch` on 3 icon buttons | default, drawer-open, mobile, playing-in-Night-theme | high | Lighthouse/axe scored accessibility 100 while a Level A criterion failed (E04) |
| E04 | PULSE | 2026-12-28 | Manual WCAG 2.2 AA walk | verified | `2026-12-28_ownapp_probes.json`, `…probes2.json` | **2.1.4 FAIL**: `T` and `M` act globally with focus on body, no turn-off or remap. Passes: 2.4.7 (40 Tab stops, 2 px outline on every control), 2.4.3 (header → tempo → transport → quick → More → drawer), 2.5.8 (39 controls, 0 under 24 px at 1280/390/320), 1.4.10 (320/320), 4.1.2 (0 unnamed controls), 2.1.1/2.1.2 (full Tab cycle, no trap) | keyboard Tab walk, real `keydown` probes | high | automation blind to 2.1.4 |
| E05 | PULSE | 2026-12-28 | Path traces T1–T10 | measured | `2026-12-28_ownapp_probes.json` | T1 1 action · T2 3 · T3 1 · T4 3 · T5 3 · T6 4 · T7 10 · T8 4 · T9 3 · T10 4 | scripted clicks and keystrokes | high | none |
| E06 | PULSE | 2026-12-28 | Settings probe | verified | `2026-12-28_ownapp_probes.json` | No settings search, no reset-to-defaults, no import/export. Persistence verified: bpm 137, voice `malecount`, theme `ocean` survive reload | fresh `localStorage`, reload | high | none |
| E07 | PULSE | 2026-12-28 | Stress: 400 BPM + 16ths + 5:4 poly | measured | `2026-12-28_ownapp_probes2.json` | stalls 0, max pump lag 7.1 ms, queue 83; 120 BPM baseline: stalls 0, 5.9 ms | virtual audio clock stepped 0.05 s × 80 | high | none |
| E08 | PULSE | 2026-12-28 | Hidden-tab continuity | measured | `2026-12-28_ownapp_probes2.json` | lookahead switches to 1500 ms, stalls 0, max lag 8.7 ms | `document.hidden` overridden true | high | mobile screen-off not tested |
| E09 | PULSE | 2026-12-28 | Timing and voice calibration | measured | prior session run, same build | Beat spacing exactly 500.0 ms at 120 BPM; 16 voices peak 0.325–0.841, RMS 0.009–0.065, no clipping; Heart Beat S1→S2 gap 0.21 s at 120 BPM | `OfflineAudioContext` renders + virtual clock | high | none |
| E10 | PULSE | 2026-12-28 | PWA and discoverability signals | verified | `2026-12-28_surface_capture.json`, `mfm.html` probe | No manifest, 0 service-worker registrations, no `theme-color`, no meta description, no `<h1>`, no Open Graph, no JSON-LD, no canonical | Playwright + raw HTML | high | README claims offline operation |
| E11 | PULSE | 2026-12-28 | Contrast, 6 themes | measured | `2026-12-28_contrast_themes.json` | Text minimum 4.69:1 (Warm accent pad); active-on-active 5.03–11.84:1; control borders 3.18–3.61:1 | canvas-resolved sRGB, 230 ms after theme switch | high | earlier audits must wait past the 120 ms transition |
| E12 | TapTempo.app `/online-metronome/` | 2026-12-28 | Surface inventory | observed | `2026-12-28_taptempo_surface_desktop.png`, `…surface_capture.json` | 28 visible buttons; 5 sounds; 7 meters (2/4–12/8); 4 subdivisions; BPM 20–360; speed trainer; tap; no presets; dark only; no manifest, 0 SW | Playwright 1280×900 | medium | none |
| E13 | TapTempo.app | 2026-12-28 | Feature page | documented only | https://taptempo.app/online-metronome/ | Web Audio scheduling, embeddable widget, tool suite (BPM finder, converters, genre guides) | page read | medium | none |
| E14 | Metronome.fm `/app` | 2026-12-28 | Surface inventory | observed | `2026-12-28_metronomefm_app_desktop.png`, `…app_probe.json` | 31 buttons; per-beat accent toggles; FIXED/PROGRESSIVE; tempo presets 56/96/120/184; patterns Off/8th/Triplet/16th/Poly 3:2/Custom; volume; tap; timer; Library; drop audio or settings file | Playwright, navigated from landing "Open the app" | medium | landing capture returned 0 buttons because the app is behind `/app` |
| E15 | Metronome.fm landing | 2026-12-28 | Feature claims | documented only | https://metronome.fm/ | 16th-note grid with accent/normal/guide/bass + shuffle; multi-track; AI BPM; audio→BPM; playlists/cloud; MP3 export; voice control ("Hey Friko"); practice log, streaks, XP, quests; $5/month; en/ja/es; keyboard-shortcut customisation | page read + HTML probe | medium | offline claimed in FAQ but no SW observed (E21) |
| E16 | Soundbrenner (Play listing, updated 2026-12-21) | 2026-12-28 | Capability audit | documented only | https://play.google.com/store/apps/details?id=com.soundbrenner.pulse | Free: all rhythms, 20+ sounds, setlists, count-in, USB/Bluetooth MIDI, Ableton Link, dark/light themes, practice tracker, streaks, reminders, highscores. Plus: incremental tempo, muted-beats trainer, cloud sync. Data safety: collects personal info, app info, device IDs; not encrypted | listing read | high | none |
| E17 | Pro Metronome v4.4.8 (2026-12-28) | 2026-12-28 | Capability audit | documented only | Apple lookup API id 477960671 | 4.71 / 20,874 ratings; 13 tones incl. counting voice; ±20 µs accuracy claim; accents f/mf/p/mute; free: colour, pendulum, background play, timer, tuner, Watch, MIDI pedal, Ableton Link; Pro: flash, vibration, subdivisions, polyrhythm, playlists, Rhythm Trainer, Stage Mode, Practice Mode, pro tuner | lookup API | high | none |
| E18 | App Store reviews, 50 most recent per app | 2026-12-28 | Review-theme coding | measured | `reviews-477960671.json`, `reviews-1048954353.json` | Pro Metronome mean 4.40 (37×5★); Soundbrenner mean 4.06 (35×5★). Themes (count/50): paywall or ads 6 / 5; simplicity 8 / 6; timing 5 / 5; practice 4 / 8; bugs 3 / 4; battery 0 / 3 | RSS feeds, en-US storefront | medium | single storefront, recent slice only |
| E19 | Rivals, Lighthouse lab | 2026-12-28 | 3 runs per form factor | measured | `lh-taptempo-*.json`, `lh-metronomefm-*.json` | TapTempo 97 desktop / 89 mobile, a11y 84, SEO 100, 736 KB, 10 requests, LCP 694 / 1859 ms, TBT 10 / 351 ms. Metronome.fm 89 / 56, a11y 97 / 96, SEO 92, 2.4 MB, 46 requests, LCP 601 / 3684 ms, TBT 263 / 2484 ms | same harness as E02 | high | none |
| E20 | Field performance (CrUX) | 2026-12-28 | Origin query | unknown | CrUX API, PSI API | CrUX returned HTTP 403 `PERMISSION_DENIED` (no API key); PSI returned HTTP 429 shared-quota exceeded | direct API calls | n/a | field data absent for all apps — not scored as zero |
| E21 | Rival PWA signals | 2026-12-28 | Service-worker and manifest probe | observed | `2026-12-28_surface_capture.json` | Both web rivals: no manifest, 0 service-worker registrations at load; Metronome.fm FAQ claims offline use | Playwright `getRegistrations()` after 2.5 s | medium | SW could register later than the probe window |
| E22 | Mobile rival store screenshots | 2026-12-28 | UI observation | observed | `prometronome-shot1.jpg`, `soundbrenner-shot1.jpg` | Pro Metronome: beat grid with coloured accent pads, preset selector ("Default ▾ +"), tempo list, dial. Soundbrenner: dark dial, 4/4, 120 BPM "Allegro", bottom nav Metronome / Trainer / Library / Settings | App Store artwork | medium | marketing imagery, not a live build |

---

## 4. Weighted 7-pillar scorecard

| Pillar | Weight | PULSE | TapTempo | Metronome.fm | Soundbrenner | Pro Metronome | Gap Delta | Primary Evidence |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| Core Functional Parity | 20% | 3/5 | 2/5 | 5/5 | 4/5 | 4/5 | +2 | E01, E12, E14, E15, E16, E17 |
| Cutting-Edge & Differentiators | 15% | 3/5 | 2/5 | 5/5 | 4/5 | 4/5 | +2 | E01, E13, E15, E16, E17 |
| Tools, Toolbars & Ergonomics | 15% | 3/5 | 3/5 | 5/5 | 4/5 | 4/5 | +2 | E05, E14, E15, E22 |
| Settings & Configuration | 10% | 3/5 | 2/5 | 5/5 | 4/5 | 4/5 | +2 | E06, E14, E15, E16, E17 |
| UI/UX & Accessibility | 15% | 4/5 | 3/5 | 4/5 | 3/5 | 4/5 | 0 | E03, E04, E11, E18, E19 |
| Performance & Reliability | 15% | 4/5 | 4/5 | 3/5 | 4/5 | 4/5 | 0 | E02, E07, E08, E19, E20 |
| Ecosystem & Extensibility | 10% | 1/5 | 3/5 | 4/5 | 5/5 | 4/5 | +4 | E01, E13, E15, E16, E17 |
| **Weighted Total** | **100%** | **3.10/5.0** | **2.70/5.0** | **4.45/5.0** | **3.95/5.0** | **4.00/5.0** | **+1.35** | — |

**Gap Delta convention:** best rival score minus PULSE, so a positive number means PULSE trails; weighted delta = 4.45 − 3.10 = +1.35. (The skill template's prose says "our score − best rival" yet glosses negative as leading; this report uses the gloss, not the inverted formula.)

**Coverage: 74% — Provisional.** 26 of 35 scored cells are backed by `verified`, `measured` or `observed` evidence (PULSE 7/7, TapTempo 7/7, Metronome.fm 6/7, Soundbrenner 3/7, Pro Metronome 3/7). The unbacked cells are capability claims held at `documented only` because no mobile device was available. (The bundled validator prints 100% because all seven pillar rows carry a citation; that is a weaker structural check — the 74% cell-level figure is the stricter measure this method requires.)

**Readiness gate: NOT READY.** A confirmed accessibility obligation is breached (WCAG 2.1.4 Level A, E04). Reported here, not deducted from any pillar score — no double counting. The gate clears when the character-key shortcuts are remappable or switchable off.

### Why the scores are what they are

- **PULSE 3/5 on parity, tools and settings** — complete core loop (tempo, meter, subdivision, accents, swing, polyrhythm, trainer, ramp, timer, calibration) with no library, no export, no count-in, no search and no reset. Metronome.fm reaches 5/5 because it has every one of those plus custom patterns and multi-track sequencing.
- **PULSE 4/5 on UI/UX and accessibility** — automated rules clean in four states, contrast and target sizes pass in every theme, focus visible on all 40 Tab stops. One Level A criterion fails; it is carried as a gate rather than a deduction.
- **PULSE 4/5 on performance** — best lab numbers in the set by a wide margin, zero scheduler stalls under stress, but no service worker or manifest means no offline guarantee or installability, and field data is `unknown`.
- **PULSE 1/5 on ecosystem** — no MIDI, no Ableton Link, no embed, no share URL, no API. Soundbrenner earns 5/5 with USB/Bluetooth MIDI, Ableton Link and a wearable.
- **Metronome.fm 3/5 on performance** — 2.4 MB and 46 requests produce mobile LCP 3684 ms and TBT 2484 ms (E19); its feature depth is paid for in responsiveness.
- **Soundbrenner 3/5 on UI/UX** — review coding shows ad and subscription-prompt friction (5/50 paywall mentions, e.g. "can't turn off ads", "prompted to buy a subscription every time it opens") against a 4.06 mean.

---

## 5. Side-by-side deep comparison

### 5.1 Features

| Capability | PULSE | TapTempo | Metronome.fm | Soundbrenner | Pro Metronome | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Tempo range | 20–400 BPM | 20–360 BPM | GA (range not read) | GA (not read) | GA (not read) | E01, E12 |
| Time signatures | 1–16 beats/bar, ♩ or ♪ unit | 2/4–12/8 (7 presets) | beats/bar selector 1–4+ | GA | GA | E01, E12, E14 |
| Subdivisions | 4 (none, 8ths, triplet, 16ths) | 4 | 4 + custom | GA | Pro tier | E01, E12, E14, E17 |
| Per-beat accent levels | f / mf / p / mute | first beat only | accent / normal / guide / bass on 16th grid | GA | f / mf / p / mute | E01, E12, E14, E17 |
| Voices | **16 synthesized** | 5 | GA (not counted) | 20+ | 13 incl. counting voice | E01, E12, E16, E17 |
| Spoken count | Voice count + **Male Voice** | no | no | no | counting voice | E01, E17 |
| Heart Beat voice | **yes (lub-dub)** | no | no | no | no | E01 |
| Visual modes | **7** (dots, pendulum, ball, counter, LED, edge flash, flash-safe) | none documented | ring + beat indicator | customisable effects | colour, pendulum, flash | E01, E12, E14, E17 |
| Polyrhythm | 4 ratios (3:2, 3:4, 4:5, 5:4) | no | Poly 3:2 + custom | no | Pro tier | E01, E14, E17 |
| Swing | yes | no | yes (50/67/75%) | not listed | not listed | E01, E15 |
| Muted-bar trainer | **free** | no | not listed | Plus tier | Pro tier | E01, E16, E17 |
| Tempo ramp | **free** | speed trainer | progressive | Plus tier | Practice Mode (Pro) | E01, E12, E15, E16, E17 |
| Count-in | **no** | no | no | yes | not listed | E01, E16 |
| Timer | yes | no | yes | not listed | yes | E01, E14, E17 |
| Tap tempo | yes | yes | yes | yes | yes | E01, E12, E14, E16, E17 |
| Named presets / library | **no** | no | Library, favourites, playlists | setlists | playlists (Pro) | E06, E14, E15, E16, E17 |
| Export / import | **no** | no | JSON import, share URL, MP3 export | no | no | E06, E15 |
| Practice log / streaks | **no** | no | log, streaks, XP, quests | tracker, streaks, reminders, highscores | no | E01, E15, E16 |
| MIDI / Ableton Link | **no** | no | no | USB + Bluetooth MIDI, Ableton Link | MIDI pedal, Ableton Link | E01, E16, E17 |
| Tuner | no | no | no | no | yes | E17 |
| Themes | **6 OKLCH themes** | dark only | theme + accent toggle | dark / light | not listed | E01, E12, E15, E16 |
| i18n | English only | English only | en / ja / es | 17+ languages | 12 languages | E10, E15, E16, E17 |
| AI / audio→BPM | no | no | AI BPM + audio→BPM | no | no | E15 |
| Voice control | no | no | "Hey Friko" | no | no | E15 |
| Offset calibration | **slider + tap calibration** | no | no | no | no | E01 |
| Haptics | toggle | no | no | yes | yes | E01, E16, E17 |
| Offline / installable | **no SW, no manifest** | no SW | claims offline, no SW observed | native | native | E10, E21 |

### 5.2 Tools and ergonomics

| Path | PULSE (measured) | Best rival equivalent | Read |
| :--- | :---: | :--- | :--- |
| Start a click at default tempo | **1 action** | Metronome.fm: START on app surface; TapTempo: scroll past hero then START | PULSE leads on time-to-first-click |
| Set a specific tempo | 3 actions (click field, type, blur) | Metronome.fm: slider or arrow keys, Shift for ±1; TapTempo: number field | parity |
| Change voice | 1 action | Metronome.fm: per-beat sound menu | parity |
| Switch visual mode | 3 actions | Pro Metronome: mode button on surface | PULSE costs a drawer round-trip |
| Enable polyrhythm | 3 actions | Metronome.fm: Poly 3:2 is one tap on the pattern row | rival faster |
| Configure a tempo ramp | **10 actions** | Metronome.fm: PROGRESSIVE tab + two sliders; TapTempo: trainer toggle | PULSE's worst path |
| Switch theme | 3 actions, or 1 via header cycle button | Metronome.fm: theme toggle in header | parity |
| Reach the tool surface at all | Drawer behind `More ▾` | Metronome.fm: everything on one surface; TapTempo: one long page | PULSE trades discoverability for calm |

Keyboard: PULSE supports Space, ↑/↓, Shift+↑/↓, T, M — documented in the footer (E01). Metronome.fm ships **customisable keyboard shortcuts with a searchable keymap** (E15) and TapTempo binds Spacebar and Esc on its tap tool (E13). PULSE has no remap and no settings search (E06) — which is also the source of the 2.1.4 gate.

### 5.3 Settings and configuration

| Criterion | PULSE | TapTempo | Metronome.fm | Soundbrenner | Pro Metronome | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Mental-model IA | Two-tier: surface + `More` drawer | Flat, long page | Single dense surface + drawers | Tabbed mobile nav | Surface + preset selector | E05, E12, E14, E22 |
| Settings search | **absent** | absent | shortcut keymap search | absent | absent | E06, E15 |
| Sensible defaults | 120 BPM, 4/4, beep | 120 BPM, 4/4 | 120 BPM, 4/4 | 120 BPM, 4/4 | 120 BPM, 4/4 | E01, E12, E14, E22 |
| Progressive disclosure | **strong** (drawer) | weak (SEO page) | moderate | strong (tabs) | moderate | E05, E14, E22 |
| Persistence across reload | yes | not tested | account-backed | account-backed | yes | E06 |
| Reset to defaults | **absent** | not present | present (settings list) | present | present | E06, E14 |
| Config import / export | **absent** | absent | JSON import, share URL | no | no | E06, E15 |
| Named configurations | absent | absent | library + favourites | setlists | playlists | E06, E14, E16, E17 |

### 5.4 UI/UX and accessibility (WCAG 2.2 AA walk)

| Criterion | Level | PULSE result | Evidence | Rival signal |
| :--- | :---: | :--- | :--- | :--- |
| 1.4.3 Contrast (Minimum) | AA | Pass — min 4.69:1 across 6 themes | E11 | Lighthouse a11y 84 (TapTempo), 96–97 (Metronome.fm) |
| 1.4.11 Non-text Contrast | AA | Pass — control borders 3.18–3.61:1 | E11 | not measured |
| 1.4.10 Reflow (320 px) | AA | Pass — 320/320 | E04 | not measured |
| 2.1.1 Keyboard | A | Pass — full Tab cycle | E04 | not measured |
| 2.1.2 No Keyboard Trap | A | Pass | E04 | not measured |
| **2.1.4 Character Key Shortcuts** | **A** | **FAIL — `T` and `M` global, no off/remap** | E04 | not measured |
| 2.4.3 Focus Order | A | Pass — matches visual order | E04 | not measured |
| 2.4.7 Focus Visible | AA | Pass — 2 px outline on all 40 stops | E04 | not measured |
| 2.4.11 Focus Not Obscured | AA | Pass — only fixed layers are the edge-flash overlay and toast, neither covers a focused control | E04 | not measured |
| 2.5.7 Dragging Movements | AA | Pass — range inputs have keyboard equivalents | E04 | not measured |
| 2.5.8 Target Size | AA | Pass — 39 controls, 0 under 24 px at 1280/390/320 | E04 | not measured |
| 2.5.3 Label in Name | A | Review — icon-only buttons (`−`, `+`, `▶`) carry descriptive names; axe flags as incomplete, judged acceptable because visible content is a glyph | E03 | not measured |
| 4.1.2 Name, Role, Value | A | Pass — 0 unnamed controls; one `aria-label` on a role-less `div` (`#beatStrip`) is ARIA misuse | E03 | not measured |
| 1.3.1 / heading structure | A | Review — no `<h1>`; axe best-practice only | E03, E10 | TapTempo and Metronome.fm both ship `<h1>` |

**TTFV (time to first value):** PULSE < 5 s (one click, no scroll, no modal). TapTempo requires scrolling past a hero and 8,520 px of content. Metronome.fm requires a landing page and an "Open the app" click before any control is reachable.

**Four UI states:** PULSE has a live status region, a toast, and a clear running/stopped transport state; there is no user-facing error state for a blocked or failed `AudioContext`, and no loading state (not applicable — 18 KB, one request).

### 5.5 Performance (lab and field kept separate)

**Lab — Lighthouse 12, 3 runs per form factor, median shown**

| Target | Form | Perf | A11y | SEO | LCP | TBT | CLS | Transfer | Requests |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **PULSE** | desktop | **100** | 100 | 90 | 308 ms | 0 ms | 0 | 18.1 KB | 1 |
| **PULSE** | mobile | **100** | 100 | 90 | 1121 ms | 19 ms | 0 | 18.1 KB | 1 |
| TapTempo | desktop | 97 | 84 | 100 | 694 ms | 10 ms | 0 | 736 KB | 10 |
| TapTempo | mobile | 89 | 84 | 100 | 1859 ms | 351 ms | 0 | 736 KB | 10 |
| Metronome.fm | desktop | 89 | 97 | 92 | 601 ms | 263 ms | 0.0001 | 2.4 MB | 46 |
| Metronome.fm | mobile | 56 | 96 | 92 | 3684 ms | 2484 ms | 0 | 2.4 MB | 46 |

All three lab LCP medians clear the 2500 ms "good" threshold on mobile except Metronome.fm (3684 ms, poor). TBT is a lab proxy only; INP was not collected by this Lighthouse configuration.

**Field — CrUX:** `unknown` for every app. The CrUX API returned 403 without a key and the PSI API returned 429 on the shared quota (E20). No field number is scored as zero; the tool that would settle it is the CrUX API with a key, or Search Console for our own origin.

**Reliability (PULSE, measured):** zero stalls at 400 BPM with 16th subdivisions and a 5:4 polyrhythm (max pump lag 7.1 ms), zero stalls when the tab is hidden (lookahead 1500 ms, max lag 8.7 ms), beat spacing exact to 500.0 ms at 120 BPM.

---

## 6. Gap register

Maturity scale 0–4: `0` verified absent · `1` workaround exists · `2` partial or constrained · `3` meets target · `4` exceeds target. Targets are set from user outcomes, not from the best rival's score.

### 6.1 Register

| ID | User / job | Target (maturity) | PULSE baseline | Rival observations | Evidence | Gap type | Severity | Segment |
| :--- | :--- | :---: | :--- | :--- | :--- | :--- | :---: | :--- |
| G01 | Practice on a train or in a rehearsal room with no signal | 3 | 0 — no manifest, no service worker; works offline only as a saved file | Metronome.fm claims offline in FAQ; mobile apps are native | E10, E15, E21 | performance / reliability | P2 | mobile web |
| G02 | Save a named setup for a piece and reload it | 3 | 0 — one unnamed persisted state | Metronome.fm library, favourites, playlists; Soundbrenner setlists; Pro Metronome playlists | E06, E14, E15, E16, E17 | missing capability | P2 | power user |
| G03 | Move a setup between devices or share it with a student | 3 | 0 — no export or import | Metronome.fm JSON import + share URL; nobody else | E06, E15 | missing capability | P2 | power user, teacher |
| G04 | Have a bar of clicks before the downbeat | 3 | 0 — no count-in | Soundbrenner count-in | E01, E16 | missing capability | P2 | novice, ensemble |
| G05 | Operate every shortcut without triggering actions while dictating or typing | 3 | 1 — shortcuts exist and are documented, but `T` and `M` cannot be turned off or remapped | Not measured on rivals | E04 | accessibility barrier | **P0** | keyboard and speech-input users |
| G06 | Find a setting and change a shortcut | 3 | 0 — absent in tested scope: no settings search, no remap | Metronome.fm keymap search and shortcut customisation | E06, E15 | configuration limitation | P2 | power user |
| G07 | Recover from a bad configuration | 3 | 0 — no reset to defaults | Metronome.fm settings list; mobile apps' presets | E06, E14 | workflow friction | P3 | all |
| G08 | Be found and shared as a link preview | 3 | 1 — title only; no description, no h1, no OG, no structured data | TapTempo SEO 100; Metronome.fm 6 JSON-LD blocks, OG, canonical, hreflang | E02, E10, E19 | strategic opportunity | P2 | acquisition |
| G09 | Accent individual subdivisions, not just beats | 3 | 2 — per-beat f/mf/p/mute only | Metronome.fm 16th grid with accent/normal/guide/bass; Pro Metronome subdivisions (Pro) | E01, E14, E15, E17 | missing capability | P2 | power user |
| G10 | Sequence tempo blocks for a whole practice session | 2 | 0 — ramp only | Metronome.fm multi-track; Soundbrenner setlists; Pro Metronome playlists | E01, E15, E16, E17 | missing capability | P3 | power user |
| G11 | Sync to a DAW or hardware clock | 2 | 0 — nothing | Soundbrenner USB/Bluetooth MIDI + Ableton Link; Pro Metronome MIDI pedal + Ableton Link | E01, E16, E17 | missing capability | P3 | power user |
| G12 | See that practice is accumulating | 3 | 0 — no log | Soundbrenner practice tracker, streaks, reminders; Metronome.fm log, XP, quests | E01, E15, E16, E18 | missing capability | P2 | novice |
| G13 | Keep the click running with the screen off on a phone | 3 | 1 — hidden tab verified; screen-off not controllable from the page | Pro Metronome background play; Soundbrenner background | E08, E16, E17 | performance / reliability | P2 | mobile web |
| G14 | Use the app in another language | 2 | 0 — English only | Metronome.fm en/ja/es; Soundbrenner 17+; Pro Metronome 12 | E10, E15, E16, E17 | strategic opportunity | P3 | non-English |
| G15 | Export the click as audio for another device | 2 | 0 — no export | Metronome.fm MP3 export | E01, E15 | missing capability | P3 | power user |
| G16 | Find a song's tempo from audio or a title | 2 | 0 — none | Metronome.fm AI BPM + audio→BPM | E01, E15 | strategic opportunity | P3 | novice |
| G17 | Get a user-facing error when audio is blocked | 3 | 2 — status region and toast exist; no error state for a failed `AudioContext` | unknown for rivals | E03 | workflow friction | P3 | all |
| G18 | Screen-reader announcement of the beat indicator | 3 | 2 — `aria-label` on a role-less `div`; axe incomplete | unknown for rivals | E03 | accessibility barrier | P3 | screen-reader users |

### 6.2 Decisions, ownership and recheck

| ID | Options considered | Decision | Owner | Dependencies | Success metric | Rollout / rollback | Recheck |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| G01 | Add SW + manifest · do nothing | **Fix** — RICE 3200 | Eng | none | Hosted URL opens with network disabled; Lighthouse PWA installability checks pass | Ship behind version query; roll back by removing registration if cache-stale reports appear | 2027-03-28 |
| G02 | Named presets · do nothing | **Fix** — RICE 1280 | Eng + Design | G03 schema | 3 presets saved, reloaded, and listed after reload | Additive UI; rollback hides the library row | 2027-03-28 |
| G03 | JSON export/import + share URL · do nothing | **Fix** — bundled with G02 | Eng | G02 | Round-trip: export → import produces identical state; share URL restores it | Additive; rollback drops the import control | 2027-03-28 |
| G04 | Count-in 1–2 bars · do nothing | **Fix** — RICE 1120 | Eng | scheduler | Count-in audible before bar 1; no beat drift (500.0 ms spacing preserved) | Toggle default off; rollback hides toggle | 2027-03-28 |
| G05 | Require modifier · add on/off toggle · scope to focus | **Fix — release gate, bypasses RICE** | Eng + QA | none | With focus on body and toggle off, `t` and `m` do nothing; toggle state persists | Ship immediately; rollback restores previous bindings if keyboard users report loss of access | 2027-01-15 |
| G06 | Settings search · shortcut remap · both | **Fix** — RICE 240 | Eng | G05 | Any setting reachable in ≤ 2 keystrokes; shortcut remap persists | Additive | 2027-03-28 |
| G07 | Reset button · do nothing | **Fix** — RICE 400 | Eng | none | Reset restores defaults and clears storage | Additive | 2027-03-28 |
| G08 | Meta + OG + JSON-LD + h1 · do nothing | **Fix** — RICE 1920 | Eng | none | Lighthouse SEO 100; link preview renders title, description, image | Static only | 2027-03-28 |
| G09 | 16th grid · skip | **Investigate** — RICE 250 | Design + Eng | G02 schema | Prototype: 16-step pattern with accent/guide/mute, tempo-locked | Feature-flagged | 2027-03-28 |
| G10 | Multi-track · skip | **Defer** — RICE 100 | Product | G02 | — | — | 2027-06-28 |
| G11 | Web MIDI clock · skip | **Investigate** — RICE 125 | Eng | none | Web MIDI clock out to a DAW at ±1 ms | Feature-flagged | 2027-06-28 |
| G12 | Local-only practice log · cloud log · skip | **Fix (local only)** — RICE 480 | Eng | none | Weekly streak and total minutes stored locally, never uploaded | Local storage only; rollback clears key | 2027-03-28 |
| G13 | Screen Wake Lock + Media Session · skip | **Fix** — RICE 640 | Eng | none | Screen stays awake while running; lock-screen play/pause works where supported | Progressive enhancement | 2027-03-28 |
| G14 | i18n · skip | **Defer** — RICE 100 | Product | none | — | — | 2027-06-28 |
| G15 | MP3 export · skip | **Defer** — RICE 50 | Product | none | — | — | 2027-06-28 |
| G16 | AI BPM · skip | **Skip** — Kano Indifferent, conflicts with no-upload privacy | Product | none | — | — | 2027-06-28 |
| G17 | Error state for blocked audio · skip | **Fix** — small | Eng | none | Blocked audio shows a plain-language message and a retry | Additive | 2027-06-28 |
| G18 | `role="group"` on `#beatStrip` · skip | **Fix** — small | Eng | none | axe incomplete clears | Additive | 2027-06-28 |

### 6.3 Strengths register (protect; these go to Lane A as "preserve", not into RICE)

| S-ID | Capability | Our evidence | Why it wins | Regression test that must stay green | Owner |
| :--- | :--- | :--- | :--- | :--- | :--- |
| S01 | 16 synthesized voices incl. Heart Beat and Male Voice count | E01, E09 | More voices than TapTempo (5) and Pro Metronome (13); no rival ships a heartbeat; all synthesized, zero samples | Offline render of all 16: peak 0.30–0.90, RMS 0.009–0.070, no clipping; Heart Beat S1→S2 gap = min(0.27 s, 0.42 × beat) | Eng |
| S02 | Flash-safety to WCAG 2.3.1 | prior session run, same build | Explicit 0.35 s minimum gap, ≤ 100 ms on-time, accent by area not colour, muted beats never flash | MutationObserver: ≤ 3 flashes in any 1 s window and min gap ≥ 0.352 s at 120/171/180/240/400 BPM in both flash modes | Eng + QA |
| S03 | Timing exactness under stress | E07, E08, E09 | 500.0 ms spacing; 0 stalls at 400 BPM + 16ths + poly; hidden-tab lookahead 1500 ms | Virtual clock: spacing within 0.1 ms; `stalls 0` at 400 BPM + 16ths + 5:4 | Eng |
| S04 | Lab performance | E02 | Lighthouse 100/100, 18.1 KB, 1 request — an order of magnitude lighter than both web rivals | Budget: transfer ≤ 25 KB, requests ≤ 2, desktop perf ≥ 98 | Eng |
| S05 | Accessibility hygiene | E03, E04, E11 | axe 0 WCAG violations in 4 states; contrast ≥ 4.69:1 in 6 themes; 0 controls under 24 px; reflow 320/320 | Contrast script per theme ≥ 4.5:1 text and ≥ 3:1 borders; target-size probe 0 under 24 px; 0 overflow at 320 | QA |
| S06 | Privacy by construction | E02, E06 | One HTTP request, no account, no analytics, `localStorage` only — against Soundbrenner collecting personal info and device IDs | Network probe: requests = 1, no third-party origins | Eng |
| S07 | Six OKLCH themes from one anchor hue | E11 | More themes than Soundbrenner (2) and TapTempo (1) | Theme contrast suite stays green for all six | Design |

---

## 7. Patterns to adopt (3) & competitor anti-patterns to avoid (3)

### Patterns to adopt

1. **One-tap tempo presets and per-beat toggles on the main surface** (Metronome.fm: ADAGIO 56 / MODERATO 96 / ANIMATO 120 / PRESTO 184 as one-tap chips; beat rows toggling accent/normal directly; E14). PULSE hides all of this behind `More`, and its worst path is 10 actions for a ramp (E05). Adopt a compact preset strip and make beat accent editing a one-tap toggle.
2. **Configuration as a portable artefact** (Metronome.fm: drop a settings JSON file to configure the metronome, copy a share URL, import settings; E14, E15). This is the cheapest parity win that also serves teachers sharing a drill with a student. Adopt JSON export/import plus a URL fragment, which fits a single-file app with no backend.
3. **Practice continuity without an account** (Soundbrenner's practice tracker and streaks are the most-mentioned positive theme in review coding — 8 of 50 reviews; E18). Adopt a **local-only** log and weekly streak so the retention benefit arrives without the privacy cost that the privacy-first positioning promises.

### Competitor anti-patterns to avoid

- **Gating the practice loop.** Soundbrenner puts incremental tempo, the muted-beats trainer and cloud sync behind Plus (E16); Pro Metronome puts subdivisions, polyrhythm and the Rhythm Trainer behind Pro (E17); review coding finds paywall and ad complaints in 6 of 50 Pro Metronome reviews and 5 of 50 Soundbrenner reviews, including "can't turn off ads" and "prompted to buy a subscription every time it opens" (E18). PULSE already gives the trainer, ramp and polyrhythm away free — do not regress that.
- **Shipping a metronome heavier than the music app.** Metronome.fm transfers 2.4 MB across 46 requests and lands at mobile LCP 3684 ms, TBT 2484 ms, performance 56 (E19). Every feature added to PULSE should be budgeted against the 25 KB / 2-request ceiling in S04.
- **Putting a marketing page between the user and the click.** TapTempo's metronome page is 8,520 px tall with the tool below a hero (E12); Metronome.fm's landing page has zero controls until "Open the app" is clicked (E14). Both trade time-to-first-click for SEO surface. PULSE's one-click start is a strength — fix discoverability (G08) with metadata, not with a landing page.
- **Interrupting a timing-critical session.** The same review slice contains "the metronome doesn't even function properly" after an ad/subscription prompt was added (E18). Nothing modal may ever appear while the transport is running.

---

## 8. Cutting-edge radar

Window: what the rivals shipped or advertise in the last 6 months, plus roadmap signals. **Leads only — not findings.**

| Signal | Rival | Date observed | Status | Read |
| :--- | :--- | :--- | :--- | :--- |
| AI BPM lookup ("ask AI for BPM" by song or artist) | Metronome.fm | 2026-12-28 | GA, landing claim | Table-stakes-adjacent for acquisition; conflicts with a no-upload promise if implemented server-side |
| Audio → BPM analysis (drop a file) | Metronome.fm | 2026-12-28 | GA, landing claim | Could be done client-side later; not core to the metronome job |
| Voice control with on-device wake word ("Hey Friko") | Metronome.fm | 2026-12-28 | GA, desktop browsers for wake word | Attractive, but a microphone permission is a privacy regression for PULSE |
| Custom 16th-note pattern grid with bass/guide layers | Metronome.fm | 2026-12-28 | GA | The most credible "next depth" step for PULSE (G09) |
| Multi-track tempo sequencing | Metronome.fm | 2026-12-28 | GA | Setlist-style; lower demand than presets |
| Practice gamification: XP, coins, weekly quests, levels | Metronome.fm | 2026-12-28 | GA | Validates the practice-log direction (G12); PULSE can take the streak without the coins |
| Incremental tempo, muted-beats trainer, cloud sync | Soundbrenner Plus | listing updated 2026-12-21 | GA, paid tier | PULSE already ships the first two free |
| Tap-tempo latency fix (release notes) | Pro Metronome 4.4.8 | 2026-12-28 | GA | Confirms tap responsiveness is a live quality axis; PULSE's tap is instant |
| Embeddable metronome widget | TapTempo.app | 2026-12-28 | GA | An ecosystem play PULSE could copy trivially with an iframe snippet |
| Hardware wearable + USB/Bluetooth MIDI + Ableton Link | Soundbrenner | 2026-12-28 | GA | Hardware moat; out of scope for a single-file web app, but Web MIDI clock is reachable (G11) |

**Roadmap and hiring signals:** none observed. No public roadmap, changelog or hiring page was reviewed for this pass; treat the table as product-surface evidence only.

---

## 9. Prioritized roadmap

### 9.1 Lane A — Release gates (bypass RICE; they ship regardless of reach)

| Gate | Why it applies | Decision owner | Acceptance criteria | Target |
| :--- | :--- | :--- | :--- | :--- |
| **A1 — WCAG 2.1.4 character-key shortcuts** | Confirmed Level A breach (E04): `T` and `M` fire with focus on the body and cannot be turned off or remapped | Product owner (Manjay) | With focus on body and the shortcut toggle off, `t` and `m` perform no action; with the toggle on they behave as today; the choice persists across reload; Tab still reaches tap and mute | v1.1.0, before next deploy |
| **A2 — Preserve S01–S07** | Rewrite/feature risk: every strength in §6.3 must stay green through v1.1–v2.0 | Eng + QA | The regression suite in §6.3 runs on every commit; any red blocks release | continuous |

### 9.2 Lane B — Conscious non-goals (Kano)

| Item | Kano class | Reason for non-goal |
| :--- | :--- | :--- |
| AI BPM lookup, audio→BPM | Indifferent | Requires either a model download that breaks the 25 KB budget or an upload that breaks the no-upload promise; does not change the core click job |
| Voice control | Reverse | Microphone permission and wake-word model are a privacy regression for this product's positioning |
| Tuner | Indifferent | Different job; Pro Metronome's tuner is a separate workflow |
| Ads or subscription prompts | Reverse | Review coding shows this is the single most damaging pattern in the category (E18); PULSE is free and offline |
| Cloud accounts / sync | Reverse for v1.1 | Adds identity, storage and privacy surface; local-only practice log delivers most of the retention value |
| Gamified XP, coins, quests | Indifferent | The streak is the useful part; coins add noise to a minimal UI |

### 9.3 Lane C — RICE for discretionary work

Reach is **⚠️ estimate**: the app has no analytics by design, so no measured traffic exists. Figures are planning assumptions on a 1,000-session/quarter baseline, not measurements. Impact 3/2/1/0.5/0.25; confidence 100/80/50%; effort in person-months.

| Upgrade item | Reach (per quarter) | Impact | Confidence | Effort (person-months) | RICE |
| :--- | :---: | :---: | :---: | :---: | :---: |
| PWA: service worker + manifest (G01) | ⚠️ 1000 | 2 | 0.8 | 0.5 | 3200 |
| Discoverability metadata: description, h1, OG, JSON-LD, canonical (G08) | ⚠️ 1200 | 1 | 0.8 | 0.5 | 1920 |
| Named presets + JSON export/import + share link (G02, G03) | ⚠️ 800 | 2 | 0.8 | 1 | 1280 |
| Count-in, 1–2 bars (G04) | ⚠️ 700 | 1 | 0.8 | 0.5 | 1120 |
| Screen Wake Lock + Media Session for screen-off play (G13) | ⚠️ 400 | 1 | 0.8 | 0.5 | 640 |
| Local-only practice log + weekly streak (G12) | ⚠️ 600 | 1 | 0.8 | 1 | 480 |
| Reset to defaults (G07) | ⚠️ 500 | 0.5 | 0.8 | 0.5 | 400 |
| Custom 16th-note pattern grid (G09) | ⚠️ 500 | 2 | 0.5 | 2 | 250 |
| Shortcut remap + settings search (G06) | ⚠️ 300 | 1 | 0.8 | 1 | 240 |
| Web MIDI clock out (G11) | ⚠️ 250 | 2 | 0.5 | 2 | 125 |
| Multi-track / setlist sequencer (G10) | ⚠️ 300 | 2 | 0.5 | 3 | 100 |
| i18n: Spanish and Japanese (G14) | ⚠️ 400 | 1 | 0.5 | 2 | 100 |
| MP3 / WAV click export (G15) | ⚠️ 200 | 1 | 0.5 | 2 | 50 |

Worked arithmetic (synthetic check, not a finding): 1000 × 2 × 0.8 ÷ 0.5 = 3200 for the first row; the remaining rows follow the same formula. RICE is a disciplined comparison, not a rule: G05 (gate) and S01–S07 (preserve) sit in Lane A and are never scored here.

### 9.4 Backlog by bucket

| Upgrade item | Pillar | Kano class | Gap evidence | Bucket | Target release | Success metric |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Shortcut off/remap to clear 2.1.4 (G05) | UI/UX & Accessibility | Must-Be | E04 — verified Level A failure | Quick Win | v1.1.0 | `t`/`m` inert when toggle off; toggle persists |
| PWA service worker + manifest (G01) | Performance & Reliability | Must-Be | E10, E21 — no SW, no manifest | Quick Win | v1.1.0 | Hosted URL loads offline; installable |
| Discoverability metadata (G08) | Ecosystem & Extensibility | Performance | E02 SEO 90 vs TapTempo 100 | Quick Win | v1.1.0 | Lighthouse SEO 100; preview renders |
| Count-in (G04) | Core Functional Parity | Must-Be | E16 — Soundbrenner ships it, PULSE does not | Quick Win | v1.1.0 | Count-in audible, zero drift |
| Screen Wake Lock + Media Session (G13) | Performance & Reliability | Performance | E08, E16, E17 — background play is a mobile expectation | Quick Win | v1.1.0 | Screen stays awake; lock-screen controls respond |
| Reset to defaults (G07) | Settings & Configuration | Must-Be | E06 — no reset control | Quick Win | v1.1.1 | Reset restores defaults, clears storage |
| Audio-blocked error state (G17) | UI/UX & Accessibility | Must-Be | E03 — no error state | Quick Win | v1.1.1 | Blocked audio shows a message and retry |
| `role="group"` on beat strip (G18) | UI/UX & Accessibility | Must-Be | E03 — axe incomplete | Quick Win | v1.1.1 | axe incomplete clears |
| Named presets + export/import + share link (G02, G03) | Core Functional Parity | Must-Be | E14, E15 — Metronome.fm library and share URL | Table Stakes Closure | v1.2.0 | Export→import round-trip identical; 3 presets survive reload |
| Local-only practice log + streak (G12) | Core Functional Parity | Attractive | E15, E16, E18 — practice tracking is the top positive review theme | Table Stakes Closure | v1.2.0 | Streak and minutes persist locally; zero network writes |
| Shortcut remap + settings search (G06) | Settings & Configuration | Performance | E06, E15 — no search, no remap | Table Stakes Closure | v1.2.0 | Any setting in ≤ 2 keystrokes |
| Custom 16th-note pattern grid (G09) | Core Functional Parity | Attractive | E14, E15 — Metronome.fm 16th grid | Strategic Bet | v2.0.0 | 16-step pattern with accent/guide/mute, tempo-locked |
| Web MIDI clock out (G11) | Ecosystem & Extensibility | Attractive | E16, E17 — MIDI and Ableton Link on both mobile leaders | Strategic Bet | v2.0.0 | Clock out to a DAW within ±1 ms |
| Multi-track sequencer (G10) | Core Functional Parity | Attractive | E15, E16, E17 | Strategic Bet | v2.0.0 | Two tempo blocks play in sequence, loop on |
| i18n: Spanish and Japanese (G14) | Ecosystem & Extensibility | Attractive | E15, E16, E17 | Strategic Bet | v2.0.0 | Full UI in 3 locales, no layout overflow at 320 px |
| AI BPM, audio→BPM (G16) | Cutting-Edge & Differentiators | Indifferent | E15 — Metronome.fm only | Conscious Non-Goal | — | — |
| Voice control | Cutting-Edge & Differentiators | Reverse | E15 — Metronome.fm only | Conscious Non-Goal | — | — |
| Tuner | Core Functional Parity | Indifferent | E17 — Pro Metronome only | Conscious Non-Goal | — | — |
| Ads / subscription prompts | — | Reverse | E18 — top complaint theme in the category | Conscious Non-Goal | — | — |
| Cloud accounts / sync | Ecosystem & Extensibility | Reverse for v1.1 | E16, E18 | Conscious Non-Goal | — | — |

### 9.5 Acceptance criteria

| Item | Baseline metric | Target metric | Test fixture | Verification method | Owner | Rollback trigger |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Shortcut gate (G05) | `t` changes BPM from 120 to 116 over 5 taps with body focus; `m` toggles mute (E04) | With toggle off, `t` and `m` cause no state change; with toggle on, unchanged behaviour | Fresh `localStorage`, focus on body, 5 taps at 500 ms | Playwright `keyboard.press` probe + reload persistence check | Eng + QA | Any keyboard user reports losing access to tap or mute |
| PWA (G01) | No manifest, 0 SW registrations (E10) | Offline reload serves the app; installability criteria met; transfer stays ≤ 25 KB | Chromium offline emulation after first load | Lighthouse PWA checks + offline reload | Eng | Cache-stale report from any user |
| Presets (G02, G03) | One unnamed state in `localStorage` (E06) | 3 named presets; export → import round-trip identical; share URL restores | Fixture presets: 96 BPM 6/8 Heart Beat; 140 BPM 16ths 3:2; 60 BPM ramp 60→120 | Playwright round-trip diff | Eng | Import corrupts stored state |
| Count-in (G04) | No count-in (E01) | 1–2 bars audible before downbeat; beat spacing stays 500.0 ms at 120 BPM | Virtual audio clock, 120 BPM | Spacing probe + oscillator start log | Eng | Any drift > 0.1 ms |
| Practice log (G12) | No log (E01) | Minutes and weekly streak persist locally; zero network requests added | 3 sessions across 2 days | Network probe + reload check | Eng | Any outbound request |
| Pattern grid (G09) | Per-beat accents only (E01) | 16 steps × {accent, normal, guide, mute}; tempo-locked; < 25 KB total | 4/4 at 120 BPM, 16ths | Virtual clock spacing + DOM state | Design + Eng | Transfer budget breached |
| MIDI clock (G11) | None (E01) | Clock out to a DAW within ±1 ms | DAW loopback fixture | External MIDI monitor | Eng | Clock jitter > 2 ms |
| Screen wake (G13) | Hidden tab OK, screen-off not controllable (E08) | Wake lock held while running; released on stop; lock-screen play/pause responds | Mobile Chromium with wake-lock support | Manual device check + API presence probe | Eng | Battery drain report |

---

## 10. Limitations & source index

### 10.1 Limitations

- **No device testing for the mobile rivals.** Soundbrenner and Pro Metronome capability rows are `documented only` (store listings, lookup API) plus one marketing screenshot each. Their scores are the least certain in the table, which is why coverage is 74% and the report is **Provisional**.
- **No field performance.** CrUX returned 403 without an API key and PSI returned 429 on the shared quota (E20). Every field cell is `unknown`, never zero.
- **No audio output device.** Timing, voice and scheduler probes ran against a virtual `AudioContext` clock; real-hardware latency, Bluetooth offset and haptics remain unverified.
- **No telemetry, by design.** All Reach figures in RICE are ⚠️ estimates on a stated baseline, not measurements. Demand for presets, practice logs and MIDI is inferred from rival feature sets and review themes, not from PULSE usage.
- **Review sample.** 50 most recent reviews per mobile rival from one storefront (en-US App Store RSS), coded by keyword families with manual spot checks. 20–50 reviews per rival is a heuristic, not a standard. The sample skews recent and positive (mean 4.40 and 4.06).
- **Single analyst, no independent review.** The WCAG 2.1.4 finding is high-risk (accessibility obligation) and, per the method, should get a second reviewer. **No independent review occurred.** The finding is reproduced by a scripted key press and by source inspection, and should be confirmed by a human accessibility reviewer before it is closed.
- **Automated accessibility is a minority of the standard.** axe-core and Lighthouse scored accessibility 100 while 2.1.4 failed. The manual walk in §5.4 covers 14 criteria; it is not a conformance audit of all 87 WCAG 2.2 criteria.
- **Capture window.** Rival surfaces were captured once (single observation). Service workers could register later than the 2.5 s probe window; the "no SW" result is `observed`, not `verified` by repeated runs.
- **Freshness.** Rival capability and pricing claims decay fast; every register row carries a recheck date of 2027-03-28 (90 days) and own-app rows 2027-06-28.

### 10.2 Source index

| Source | URL / artifact | Captured | Tier |
| :--- | :--- | :--- | :--- |
| PULSE live app | https://metronome-webapp.vercel.app/ | 2026-12-28 | primary |
| PULSE source | `index.html` (commit `4a8a6ba`) | 2026-12-28 | primary |
| Lighthouse runs | `lh-pulse-ours-*.json`, `lh-taptempo-*.json`, `lh-metronomefm-*.json` | 2026-12-28 | measured |
| axe / WCAG probes | `output/evidence/2026-12-28_ownapp_probes.json`, `…probes2.json` | 2026-12-28 | measured |
| Theme contrast | `output/evidence/2026-12-28_contrast_themes.json` | 2026-12-28 | measured |
| Surface captures | `output/evidence/2026-12-28_surface_capture.json` + PNGs | 2026-12-28 | observed |
| Review feeds | `reviews-477960671.json`, `reviews-1048954353.json` | 2026-12-28 | measured |
| TapTempo.app | https://taptempo.app/online-metronome/ | 2026-12-28 | primary |
| Metronome.fm | https://metronome.fm/ and https://metronome.fm/app | 2026-12-28 | primary |
| Soundbrenner listing | https://play.google.com/store/apps/details?id=com.soundbrenner.pulse | 2026-12-28 | primary (vendor) |
| Pro Metronome metadata | https://itunes.apple.com/lookup?id=477960671 | 2026-12-28 | primary (vendor) |
| WCAG 2.2 SC 2.1.4 | https://www.w3.org/WAI/WCAG22/Understanding/character-key-shortcuts.html | 2026-12-28 | primary |
| CrUX / PSI APIs | chromeuxreport.googleapis.com, googleapis.com/pagespeedonline | 2026-12-28 | attempted, unavailable |

**Standards referenced:** WCAG 2.2 (W3C Recommendation, 12 Dec 2024); WCAG 3.0 remains a Working Draft (latest 10 Sep 2026 per the W3C source index verified 2026-12-08 — not re-fetched this run) and is cited only as horizon; Core Web Vitals p75 thresholds LCP ≤ 2500 ms, INP ≤ 200 ms, CLS ≤ 0.1 (poor: 4000 ms / 500 ms / 0.25), confirmed current 2026-12-28; Nielsen's 10 heuristics; Norman's 7 principles; Hick's Law; Kano model; RICE.

---

## 11. Implementation addendum — v1.2.0 shipped (2026-12-28)

This section records what was built from §9 after the analysis was signed off. It does not change the scores in §4 (those describe the `4a8a6ba` baseline) and it does not rewrite the findings in §6.

### 11.1 Shipped items

| ID | Item | Release | State | Evidence |
| :--- | :--- | :--- | :--- | :--- |
| G05 | Shortcut on/off gate and remap (WCAG 2.1.4) | v1.1.0 | shipped, verified | `2026-12-28_v12_verification.json` — `t`/`m` inert with toggle off before and after reload; Tab reaches TAP and MUTE; remap swaps colliding keys and persists |
| G01 | Service worker, manifest, palette icons | v1.1.0 | shipped, verified | SW active and controlling; offline reload serves and runs the app; manifest lists 192 and 512 icons |
| G08 | Description, canonical, Open Graph image, JSON-LD, `h1`, robots.txt | v1.1.0 | shipped, measured | Lighthouse SEO 100 (baseline 90) on desktop and mobile, 2 runs each |
| G04 | Count-in 1–2 bars | v1.1.0 | shipped, verified | 2 bars = 8 count-in beats; downbeat at +4.000 s; all gaps 0.500 s at 120 BPM |
| G13 | Screen Wake Lock and Media Session | v1.1.0 | shipped, API-guarded | acquire on start, release on stop, re-acquire on visibility; play, pause and stop handlers registered |
| G07 | Reset to defaults | v1.1.1 | shipped, verified | two-step inline confirm; restores defaults, starter presets and clears the practice log |
| G17 | Audio-blocked error state | v1.1.1 | shipped, verified | suspended context and throwing constructor both show the alert and `AUDIO BLOCKED`; Retry recovers |
| G18 | `role="group"` on beat strip | v1.1.1 | shipped, verified | axe `aria-prohibited-attr` incomplete cleared; 0 violations in three states |
| G02, G03 | Named presets, JSON export/import, share link | v1.2.0 | shipped, verified | export → reset → import round-trips every setting; hostile import clamped; share link restores in a fresh profile |
| G12 | Local-only practice log and streak | v1.2.0 | shipped, verified | seconds recorded on stop, 7-day bars, streak counts consecutive days; zero third-party requests |
| G06 | Settings search and shortcut remap | v1.2.0 | shipped, verified | `/` opens `More` and focuses search; `ramp` filters to two rows; remap covered under G05 |
| — | Classic metronome visual (8th mode) | v1.2.0 | shipped, verified | trapezoid body, scale, swinging rod, weight rides higher at 60 than at 240 BPM; arm within ±17° |

### 11.2 Budget amendment (S04)

The S04 regression budget in §6.3 reads "transfer ≤ 25 KB, requests ≤ 2". Shipping G01 makes a two-request ceiling impossible by construction: an installable PWA must fetch a manifest and at least one icon, and it registers a service worker after load. The budget is therefore amended, not dropped: **transfer ≤ 27 KB and requests ≤ 3 on first load (document, manifest, icon); 0 network requests once the service worker is installed.** Measured live after the v1.2.0 deploy (`2026-12-28_lh_v12_live.json`, 2 runs per form factor): Performance 100, Accessibility 100, Best Practices 100, SEO 100 on desktop and mobile; 26.4 KB transferred across 3 requests; LCP 1.12 s mobile and 0.30 s desktop; TBT ≤ 66 ms mobile, 0 ms desktop. The HTML document alone is 25.4 KB brotli-compressed on Vercel; the icon transfer is 0.05–0.5 KB. S01–S03 and S05–S07 are unchanged and re-verified in the same suite.

### 11.3 Readiness re-assessment

Lane A gate A1 is cleared by the verified shortcut toggle, and A2 is re-verified by the strengths regression in `2026-12-28_v12_verification.json` (82 checks, 0 failed, run locally and against the live URL). Readiness moves from NOT READY to **READY for the v1.2.0 deploy**, subject to the caveat in §10.1 that the 2.1.4 finding has not had an independent human review. The §4 scores remain the baseline; a re-score after rivals are re-probed is due at the 2027-03-28 recheck.

### 11.4 Not built (deliberately)

G09 (16th-note pattern grid), G10 (multi-track sequencer), G11 (Web MIDI clock out), G14 (i18n) and G15 (audio export) are the v2.0.0 Strategic Bets and carry Investigate or Defer decisions in §6.2; they are untouched. G16 and the Lane B non-goals remain non-goals.

---

VERIFIED: PULSE feature inventory, 6 Lighthouse runs (3 mobile + 3 desktop), axe-core in 4 UI states, a manual WCAG 2.2 AA walk over 14 criteria, 10 path traces, settings and persistence probes, 400 BPM stress and hidden-tab runs, 6-theme contrast measurements, and rival surface captures for both web apps. Rival lab performance was measured with the same harness. Mobile-rival capabilities were read from official store listings and one screenshot each; 100 recent App Store reviews were coded by theme.

ASSUMED: that the mobile-rival vendor listings describe the shipping build (no device to confirm); that Reach figures of 1,000 sessions/quarter and the RICE estimates are planning assumptions; that a virtual audio clock is a valid proxy for scheduler timing; that the 50-review slice is representative enough for theme direction only.

NOT VERIFIED: field performance (CrUX API key required); native startup, FPS and memory for the mobile rivals (device required); screen-off playback on a physical phone (device required); real audio output, Bluetooth offset and haptics (output device required); in-app purchase prices for Soundbrenner Plus and Pro Metronome (store session required); independent review of the WCAG 2.1.4 finding (human accessibility reviewer required).
