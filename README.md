# Event Horizon HUD — Rainmeter Pack

A minimal, dark-space Rainmeter desktop HUD featuring a greeting & clock, quick power controls, and a Spotify / NowPlaying track widget — packaged as a **one-click `.rmskin` installer** with bundled fonts and an auto-loaded layout.

![Event Horizon Rainmeter HUD Preview](assets/preview.jpg)

---

## Features

- **Single-Step Setup:** Installing the `.rmskin` automatically installs the skin, loads the custom `Jarene` font (via `@Resources\Fonts`), and applies the aligned layout immediately — no manual font installation or positioning required.
- **Unified All-in-One HUD (`HUD.ini`):** Clock, power buttons, and music player are combined into a single draggable skin so the layout stays aligned across 1080p, 1440p, 4K, and ultrawide monitors.
- **Modular Skins Included:** Prefer individual widgets or a 12-hour clock? Standalone `.ini` configs (`Clock 24H`, `Clock 12H`, `Power Buttons`, `Music Player`) are included too.
- **Zero External Plugins:** Uses Rainmeter's built-in `NowPlaying.dll` plugin.
- **One-File Customization:** Change scale, colors, 12H/24H clock format, or media player in one place (`@Resources\Settings.inc`).

<p align="center">
  <img src="assets/hud-closeup.png" alt="Event Horizon HUD Close-up" width="320" />
</p>

---

## One-Click Installation (Recommended)

1. Make sure [Rainmeter](https://www.rainmeter.net/) (`4.5` or newer) is installed.
2. Download **`EventHorizonHUD_1.0.0.rmskin`** from the [Releases](../../releases) page (or from [`dist/EventHorizonHUD_1.0.0.rmskin`](dist/EventHorizonHUD_1.0.0.rmskin)).
3. Double-click the `.rmskin` file and click **Install**.

That's it — Rainmeter automatically loads the `Jarene` font and places the HUD on your desktop.

> **Tip:** Right-click the HUD to drag it anywhere on your screen, or middle-click to unload it.

---

## Customization

Open `Documents\Rainmeter\Skins\EventHorizonHUD\@Resources\Settings.inc` (or right-click the skin → **Edit skin** / open `@Resources\Settings.inc`) to adjust everything at once:

| Variable | Default | Description |
| --- | --- | --- |
| `Scale` | `1` | Overall HUD scale (`1` for 1080p, `1.35` for 1440p, `1.75` for 4K) |
| `Color` | `255,255,255,255` | Primary text & divider line color (`R,G,B,A`) |
| `ColorSub` | `255,255,255,200` | Secondary artist & hover label color (`R,G,B,A`) |
| `ClockFormat` | `%H:%M` | `%H:%M` for 24-hour clock, `%I:%M` for 12-hour clock |
| `PlayerName` | `Spotify` | Media player passed to `NowPlaying.dll` (`Spotify`, `WebNowPlaying`, `AIMP`, `iTunes`, etc.) |

Save `Settings.inc` and click **Refresh skin** in Rainmeter to apply changes.

---

## Included Skins

| Skin | Description |
| --- | --- |
| `EventHorizonHUD\HUD` | **Default** unified HUD (greeting, day, date, clock, power buttons, Spotify/NowPlaying) |
| `EventHorizonHUD\Clock 24H` | Standalone 24-hour greeting, day, date & clock |
| `EventHorizonHUD\Clock 12H` | Standalone 12-hour greeting, day, date & clock |
| `EventHorizonHUD\Power Buttons` | Standalone Sleep / Shutdown / Restart icon strip with hover labels |
| `EventHorizonHUD\Music Player` | Standalone Spotify icon + live track title & artist display |

---

## Manual Installation (From Source)

If you cloned the repository instead of using the `.rmskin` installer:

1. Copy `Skins\EventHorizonHUD` into your Rainmeter `Skins` folder (typically `Documents\Rainmeter\Skins\`).
2. *(Optional)* Copy `Layouts\EventHorizonHUD` into `%APPDATA%\Rainmeter\Layouts\`.
3. Refresh Rainmeter (`Refresh all`) and load **`EventHorizonHUD\HUD\HUD.ini`** (or load the **`EventHorizonHUD`** layout).

---

## Wallpaper Pairing

The preview screenshot pairs this HUD with the **Event Horizon** animated black hole WebGL wallpaper for Wallpaper Engine.

---

## Credits & License

- **Clock & Music Info:** Based on original Rainmeter skins by **Cybernetvork** ([CC BY-NC-SA 3.0](LICENSE))
- **Power Buttons:** Based on *Mii Power Buttons Black* by **abu46**
- **Font:** `Jarene.otf` (auto-loaded via `@Resources\Fonts\`)
- **Pack & Unified HUD:** Assembled by **Castiel**

Licensed under [Creative Commons Attribution-NonCommercial-ShareAlike 3.0 (CC BY-NC-SA 3.0)](LICENSE).
