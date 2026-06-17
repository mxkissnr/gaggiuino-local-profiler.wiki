> **Language:** **English** | [Deutsch](Features-de)

# Features

## Shot Archive
All shots synced from the Gaggiuino controller, displayed in a sidebar with pressure, flow, weight and temperature curves. Each shot shows profile name, timestamp, bean, grinder and a colored score pill.

## Live Mode
Real-time display polling the controller directly via `/api/system/status` every second. Brew-start detection is immediate — no delay from the HA polling interval. Timer ticks smoothly every 100ms.

## Auto-Sync
New shots load automatically when `sensor.gaggiuino_latest_shot_id` rises (requires the [Gaggiuino HA integration](https://github.com/mxkissnr/gaggiuino-profiler-integration)). Manual sync also available.

## Compare Mode
Overlay two shots side by side in the chart. Click **⇄** to enter compare mode, then select Shot B from the sidebar.

## Annotations & Rating
Per-shot notes: coffee/bean, grinder, grind setting, dose (g), roast date, TDS %, free text. 1–5 star rating. All data persists in `/data/annotations.json`.

## Coffee Library
Persistent bean and grinder database. Saved beans appear as autocomplete suggestions in annotation fields. Roast date auto-fills when a matching bean is selected. See [Coffee Library](Coffee-Library).

## Shot Score
Automatic 0–100 score based on extraction pressure, temperature stability, duration, dose-to-yield ratio and channeling. Shown as a colored pill in the sidebar and top-right of the shot view. See [Shot Score](Shot-Score).

## Analytics
Dedicated tab with score trend chart, shot calendar heatmap, bean stats and profile performance. See [Analytics](Analytics).

## Sidebar Sorting
Sort shots by: **Newest / Score / Rating / Duration**. Click the active button again to reverse order (↑/↓).

## Analysis Metrics
- Dose → Yield → Ratio (e.g. 18 g → 36 g · 1:2.0)
- Extraction Yield % (EY) — calculated from TDS and dose
- Temperature stability (±σ)
- Phase detection: Preinfusion and Extraction with timestamps
- Channeling warning (sudden pressure drop > 1.5 bar)

## P·Q Diagram
Alternate chart tab showing pressure (Y) vs. pump flow (X). Reveals extraction signature of the puck — tight curve = even extraction, wide curve = channeling.

## Grind Recommendation
Automatic advice based on shot duration and channeling detection.

| Duration | Recommendation |
|---|---|
| < 18 s | Grind finer |
| 18–22 s | Grind slightly finer |
| 23–42 s | Grind setting is good |
| 43–50 s | Grind slightly coarser |
| > 50 s | Grind coarser |
| Channeling detected | Check puck prep (distribution & tamping) |

## Roast Date & Freshness
Days since roast shown as a colored badge next to the bean name. Green = 7–21 days (optimal window).

## Shot Search
Filter the sidebar by profile name, coffee/bean or grinder — live as you type.

## Fullscreen Chart
**⤢** button expands the chart to fullscreen overlay. Auto-rotates to landscape on mobile.

## Multi-Language UI
DE / EN / IT / FR / ES / NL selectable via dropdown in the sidebar footer. Auto-detected from browser, persisted in `localStorage` across sessions and add-on updates.

## Smart Plug
Optional: power the machine on/off via a HA switch entity. Live tab is automatically disabled when the machine is off. See [Configuration](Configuration).

## Exports
- **.shot export** — Decent Espresso format, compatible with Visualizer.coffee
- **CSV export** — current shot with all annotation fields

## Delete / Trash
Trash button (🗑) in the sidebar moves shots to a collapsible **Papierkorb** section. Trashed shots are auto-deleted after 30 days. Restore (↩) or permanently delete (✕) any time. Deleted shots are added to a blocklist so they are never re-synced from the machine.

## Data Persistence
Shots and annotations survive add-on updates and container restarts — all data lives in `/data/` (HA persistent storage).
