> **Language:** **English** | [Deutsch](Home-de)

# Gaggiuino Local Profiler — Documentation

Local shot profiling dashboard for [Gaggiuino](https://gaggiuino.github.io/)-based espresso machines. Syncs shots automatically, visualizes extraction profiles, and provides a real-time live view — all from Home Assistant.

## Pages

| | |
|---|---|
| [Architecture](Architecture) | How add-on, integration, and Lovelace card work together |
| [Features](Features) | Full feature list |
| [Installation & Configuration](Configuration) | Setup, options, smart plug |
| [Usage](Usage) | Shot archive, live mode, compare, fullscreen |
| [Shot Score](Shot-Score) | How the 0–100 score is calculated |
| [Analytics](Analytics) | Score trend, calendar heatmap, bean stats, profile performance |
| [Coffee Library](Coffee-Library) | Bean and grinder database with autocomplete |
| [Exports](Exports) | .shot export, CSV export |
| [Compatibility](Compatibility) | Supported firmware and hardware |
| [Data & Security](Data-and-Security) | Storage layout, API endpoints, security model |

## GLP Ecosystem

GLP consists of four components — install all of them for the full experience:

| Component | Description | Install |
|---|---|---|
| **GLP Add-on** | Core — shot storage, coffee library, web UI, REST API | This add-on |
| **GLP HA Integration** | HA sensors, events, automations, REST proxy for the cards | [HACS](https://github.com/mxkissnr/glp-integration) |
| **GLP Lovelace Card** | Machine status and shot card for your dashboard | [HACS](https://github.com/mxkissnr/glp-lovelace-card) |
| **GLP Order Card** | Customer-facing ordering card for your dashboard | [HACS](https://github.com/mxkissnr/glp-order-card) |

→ See [Architecture](Architecture) for a full diagram and explanation.

## Quick start

1. Add the repository to Home Assistant: **Settings → Add-ons → Add-on Store → ⋮ → Repositories**
2. Install **Gaggiuino Local Profiler**
3. Set `machine_url` to your controller's API URL (e.g. `http://192.168.1.42/api/shots`)
4. Start the add-on and open the dashboard via **Open Web UI**

```bash
# Verify connectivity from the HA terminal first:
curl http://<gaggiuino-ip>/api/shots/latest
```

## What's new?

Version 1.98.0 is a maintenance/polish round: a fixed customer-stats grouping bug, mobile-friendly CSV/.shot/backup exports (native share sheet), a repaired milk-stock deduction on order completion with a 🥛 milk-sourced-variants toggle, a collapsible month grouping in the shots sidebar, grinders gaining a burr type/purchase date/photo, a manual brew recommendation field on beans (temperature/ratio/time — no shop provides this as structured data), and a `scripts/dev-stats.mjs` activity/cost snapshot. See the [changelog](https://github.com/mxkissnr/gaggiuino-local-profiler/releases) for details.

Version 1.97.0 was a big library/analytics round: structured tasting notes with a **coffee flavor wheel** (SCA/WCR structure), an **interactive world map** of bean origins (zoom/pan, geocoded growing regions), **elbgold.com** as a third roaster import source, roast profile (espresso/filter/omni), product images, a computed bean rating, and altitude/importer/harvest/price/producer/certification fields.

## Links

- [GitHub — GLP Add-on](https://github.com/mxkissnr/gaggiuino-local-profiler)
- [GitHub — GLP HA Integration](https://github.com/mxkissnr/glp-integration)
- [GitHub — GLP Lovelace Card](https://github.com/mxkissnr/glp-lovelace-card)
- [GitHub — GLP Order Card](https://github.com/mxkissnr/glp-order-card)
- [Releases & Changelog](https://github.com/mxkissnr/gaggiuino-local-profiler/releases)
- [Issue Tracker](https://github.com/mxkissnr/gaggiuino-local-profiler/issues)
- [Gaggiuino Project](https://gaggiuino.github.io/)
