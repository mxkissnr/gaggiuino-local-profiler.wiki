> **Language:** **English** | [Deutsch](Home-de)

# Gaggiuino Local Profiler — Documentation

Local shot profiling dashboard for [Gaggiuino](https://gaggiuino.github.io/)-based espresso machines. Syncs shots automatically, visualizes extraction profiles, and provides a real-time live view — all from Home Assistant.

## Pages

| | |
|---|---|
| [Features](Features) | Full feature list |
| [Installation & Configuration](Configuration) | Setup, options, smart plug |
| [Usage](Usage) | Shot archive, live mode, compare, fullscreen |
| [Shot Score](Shot-Score) | How the 0–100 score is calculated |
| [Analytics](Analytics) | Score trend, calendar heatmap, bean stats, profile performance |
| [Coffee Library](Coffee-Library) | Bean and grinder database with autocomplete |
| [Exports](Exports) | .shot export, CSV export |
| [Compatibility](Compatibility) | Supported firmware and hardware |
| [Data & Security](Data-and-Security) | Storage layout, API endpoints, security model |

## Quick start

1. Add the repository to Home Assistant: **Settings → Add-ons → Add-on Store → ⋮ → Repositories**
2. Install **Gaggiuino Local Profiler**
3. Set `machine_url` to your controller's API URL (e.g. `http://192.168.1.42/api/shots`)
4. Start the add-on and open the dashboard via **Open Web UI**

```bash
# Verify connectivity from the HA terminal first:
curl http://<gaggiuino-ip>/api/shots/latest
```

## Links

- [GitHub Repository](https://github.com/mxkissnr/gaggiuino-local-profiler)
- [Releases & Changelog](https://github.com/mxkissnr/gaggiuino-local-profiler/releases)
- [Issue Tracker](https://github.com/mxkissnr/gaggiuino-local-profiler/issues)
- [Gaggiuino Project](https://gaggiuino.github.io/)
