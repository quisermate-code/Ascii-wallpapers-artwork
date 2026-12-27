# Ascii Wallpapers Artwork

A curated desktop customization multi-pack combining **three interactive live HTML/WebGL & ASCII wallpapers** for Wallpaper Engine and a **one-click Rainmeter HUD pack** with bundled fonts and an auto-loaded layout.

---

## Included in This Pack

### 1. Event Horizon — Black Hole Wallpaper + Rainmeter HUD

A lightweight WebGL gravitational-lensing black hole wallpaper paired with a minimal greeting, clock, power button, and Spotify / NowPlaying HUD.

![Event Horizon Wallpaper + Rainmeter HUD Preview](assets/preview.jpg)

<p align="center">
  <img src="assets/hud-closeup.png" alt="Event Horizon HUD Close-up" width="300" />
</p>

### 2. Night Tide — Interactive ASCII Ocean Wallpaper (Standalone, No Widget)

A GPU-accelerated WebGL ASCII art moonlit ocean wallpaper. Moving or clicking the cursor sends ripples across the water and opens a bright daytime sky hidden beneath it. Included as a pure standalone wallpaper without any Rainmeter widget overlay.

- **Steam Workshop:** [Night Tide on Wallpaper Engine](https://steamcommunity.com/sharedfiles/filedetails/?id=3864202618)
- **Source:** [`Wallpapers/night-tide/index.html`](Wallpapers/night-tide/index.html)

![Night Tide ASCII Ocean Wallpaper Preview](assets/night-tide-preview.jpg)

### 3. Cold Signal — Helmet in Snow ASCII Wallpaper (Standalone, No Widget)

A live ASCII art wallpaper of a scratched white helmet half-buried in snow at night with a pulsing warm visor lamp. Moving the cursor illuminates nearby ASCII cells, stirs the falling snow across depth layers, and kicks up powder on drag or click. Included as a standalone wallpaper without any Rainmeter widget overlay.

- **Source:** [`Wallpapers/cold-signal/index.html`](Wallpapers/cold-signal/index.html)

![Cold Signal ASCII Helmet Wallpaper Preview](assets/cold-signal-preview.jpg)

---

## Setup Guide

### A. Live Wallpapers (Wallpaper Engine)

All three wallpapers are self-contained single-file HTML pages (zero external dependencies) inside [`Wallpapers/`](Wallpapers/):

- **Option 1 — Steam Workshop (Night Tide):** Subscribe directly on [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3864202618).
- **Option 2 — Import Locally into Wallpaper Engine:**
  1. Open **Wallpaper Engine** → **Wallpaper Editor** → **Create Wallpaper**.
  2. Drag and drop [`Wallpapers/event-horizon/index.html`](Wallpapers/event-horizon/index.html), [`Wallpapers/night-tide/index.html`](Wallpapers/night-tide/index.html), or [`Wallpapers/cold-signal/index.html`](Wallpapers/cold-signal/index.html) onto the importer (or copy any folder from [`Wallpapers/`](Wallpapers/) into `wallpaper_engine\projects\myprojects\`).
  3. Apply as your desktop wallpaper (with mouse interaction enabled).
- **Option 3 — Browser Preview:** Open any `index.html` directly in Chrome/Edge/Firefox.

### B. Rainmeter HUD — One-Click Setup (Event Horizon)

1. Make sure [Rainmeter](https://www.rainmeter.net/) (`4.5` or newer) is installed.
2. Download **`EventHorizonHUD_1.0.0.rmskin`** from the [Releases](../../releases) page (or from [`dist/EventHorizonHUD_1.0.0.rmskin`](dist/EventHorizonHUD_1.0.0.rmskin)).
3. Double-click the `.rmskin` file and click **Install**.

Rainmeter automatically loads the bundled `Jarene` font (`@Resources\Fonts\`) and places the unified HUD in position — no manual font installation or alignment needed.

> **Tip:** Drag the HUD anywhere on your screen, or middle-click to unload it.

---

## Rainmeter HUD Customization

Edit `Documents\Rainmeter\Skins\EventHorizonHUD\@Resources\Settings.inc` (all skins in the pack share this file):

| Variable | Default | Description |
| --- | --- | --- |
| `Scale` | `1` | Overall HUD scale (`1` for 1080p, `1.35` for 1440p, `1.75` for 4K) |
| `Color` | `255,255,255,255` | Primary text & divider line color (`R,G,B,A`) |
| `ColorSub` | `255,255,255,200` | Secondary artist & hover label color (`R,G,B,A`) |
| `ClockFormat` | `%H:%M` | `%H:%M` for 24-hour clock, `%I:%M` for 12-hour clock |
| `PlayerName` | `Spotify` | Media player passed to `NowPlaying.dll` (`Spotify`, `WebNowPlaying`, `AIMP`, `iTunes`, etc.) |

Save `Settings.inc` and click **Refresh skin** in Rainmeter to apply.

---

## Repository Structure

```text
├── Wallpapers/
│   ├── event-horizon/          # WebGL black hole live wallpaper (index.html, project.json, preview.jpg)
│   ├── night-tide/             # WebGL ASCII ocean live wallpaper — standalone, no widget
│   └── cold-signal/            # ASCII helmet in falling snow live wallpaper — standalone, no widget
├── Skins/EventHorizonHUD/
│   ├── HUD/                    # Unified all-in-one Rainmeter HUD (default)
│   ├── Clock 24H/              # Standalone 24-hour clock
│   ├── Clock 12H/              # Standalone 12-hour clock
│   ├── Power Buttons/          # Standalone Sleep / Shutdown / Restart buttons
│   ├── Music Player/           # Standalone Spotify / NowPlaying track display
│   └── @Resources/             # Auto-loaded Jarene.otf font & shared Settings.inc
├── Layouts/EventHorizonHUD/    # Pre-aligned Rainmeter layout
├── dist/                       # Pre-built EventHorizonHUD_1.0.0.rmskin installer
└── assets/                     # README preview screenshots
```

---

## Credits & License

- **Wallpapers (`Event Horizon`, `Night Tide`, & `Cold Signal`):** Single-file WebGL & ASCII wallpapers (`Night Tide` GPU-accelerated 2-pass WebGL build)
- **Clock & Music Info:** Based on original Rainmeter skins by **Cybernetvork** ([CC BY-NC-SA 3.0](LICENSE))
- **Power Buttons:** Based on *Mii Power Buttons Black* by **abu46**
- **Font:** `Jarene.otf` (auto-loaded via `@Resources\Fonts\`)
- **Multi-Pack & Unified HUD:** Assembled by **Castiel**

Licensed under [Creative Commons Attribution-NonCommercial-ShareAlike 3.0 (CC BY-NC-SA 3.0)](LICENSE).
