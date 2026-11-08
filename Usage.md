> **Language:** **English** | [Deutsch](Usage-de)

# Usage

## Shot Archive

![Shots view with pressure/flow/weight/temperature chart](images/shots.png)

1. Start the app and open the dashboard via **Open Web UI**
2. Shots appear in the sidebar after the first sync
3. Click a shot → profile view with chart and all measurements
4. **⇄** button → compare mode (select Shot B from the sidebar)
5. Annotation panel below the chart → enter data and click **Save**
6. **⤢** button → fullscreen chart (auto-rotates to landscape on mobile)
7. **‹** button → collapse sidebar for more chart space (desktop)

When sorted by "Newest", shots older than the current calendar month collapse into a collapsible "Month YYYY" section in the sidebar — the current month always stays a flat list. Other sort modes (Score/Rating/Duration) keep the flat list, since chronological grouping wouldn't make sense there.

### Shot photo

Each shot can have a photo attached (e.g. the cup/crema) — uploaded from the annotation panel below the chart. Picking a file opens a crop editor first: zoom (slider, scroll wheel, or pinch) and drag to pan, against a live circular guide matching the thumbnail shape, before confirming with **Apply**. The cropped photo is then shown as a thumbnail with a remove button, and as a small round thumbnail next to that shot in the sidebar list. Click the thumbnail in the annotation panel to open it fullscreen in a lightbox (close via backdrop click, the close button, or Escape). A saved photo can be cropped again at any time with **Crop photo**; GLP keeps the original.

### Share card

The **Teilen** (Share) button generates an Instagram-ready share card (Square or Story format) with the shot's chart, score and bean name. **Since v2.13.3**, the card matches your actual active theme and accent color instead of a hardcoded dark/amber snapshot, and the chart's weight and temperature lines share one axis scale — the same one the live chart itself uses — instead of two independent, visually misleading scales. **Since v2.13.4**, the card's visual language matches the app's current design: a thicker donut-style score ring instead of a thin outlined circle, individually boxed stat tiles instead of a bordered table, and a consistent chip/badge shape throughout. If the shot has a photo attached, it's shown as a small circular avatar next to the bean name on the card.

## Live Mode

1. Click the **Live** tab at the top of the dashboard
2. Once the brew switch is active, the real-time display starts automatically
3. Stat boxes and chart update every second directly from the controller
4. The shot timer ticks smoothly every 100ms (client-side, re-synced with machine data each poll)
5. After the shot ends, the complete shot is synced automatically

The live mode polls `/api/system/status` on the Gaggiuino controller directly — **not** via HA sensors. Brew-start detection is immediate.

### Live mode data sources

| Field | Source | Endpoint |
|---|---|---|
| Brew switch (start/stop) | Gaggiuino direct | `/api/system/status` → `brewSwitchState` |
| Pressure | Gaggiuino direct | `/api/system/status` → `pressure` |
| Temperature | Gaggiuino direct | `/api/system/status` → `temperature` |
| Weight / flow | Gaggiuino direct | `/api/system/status` → `weight` |
| Target temperature | Gaggiuino direct | `/api/system/status` → `targetTemperature` |
| Auto-sync (new shot) | HA sensor (optional) | `sensor.gaggiuino_latest_shot_id` |

## Compare Mode

1. Select Shot A from the sidebar (shown in the main chart)
2. Click the **⇄** button in the toolbar
3. Click Shot B in the sidebar — both shots overlay in the chart
4. Datasets are labeled **(A)** and **(B)** in compare mode

## Annotations

Enter per-shot data in the panel below the chart:

| Field | Notes |
|---|---|
| Coffee / Bean | Autocomplete from Coffee Library |
| Grinder | Autocomplete from Coffee Library |
| Grind setting | Free text |
| Dose (g) | Required for Ratio and EY calculation |
| Roast date | Auto-fills from Coffee Library; used for freshness badge |
| TDS % | Required for EY calculation |
| Notes | Free text |
| Rating | 1–5 stars |

Click **Save** to persist. Annotations are stored separately from shot data and survive sync operations.

### Frozen portion on a shot

When the selected bean's active bag has unthawed frozen portions available at the shot's own timestamp (v2.17.0), a pill row appears: one pill per frozen portion (date + remaining/total count) plus an explicit **"not frozen"** pill — "not frozen" is always offered alongside the frozen batches, so it's a deliberate choice rather than the absence of one. Saving or changing the pick automatically adjusts that portion's remaining count in the [Coffee Library](Coffee-Library) (decremented on pick, reversed on un-pick or when switching to a different portion/bean). A small ❄ badge marks the shot in the shot list once a portion is set.

## Extraction Yield (EY)

EY = (Beverage Weight × TDS %) / Dose

Enter **dose** and **TDS %** (measured with a refractometer) to have EY calculated automatically.

| Color | Range | Meaning |
|---|---|---|
| Green | 18–22 % | Optimal extraction |
| Yellow | 16–17 % or 23–24 % | Slight under/over-extraction |
| Red | < 16 % or > 24 % | Significant under/over-extraction |

## Deleting Shots

The trash button (🗑) in the sidebar moves a shot to the **Papierkorb** (trash) section. Trashed shots are auto-deleted after 30 days. You can restore (↩) or permanently delete (✕) at any time.

The sync is incremental and one-directional — it only fetches shots with an ID higher than the current local maximum. Deleted shots are added to a blocklist so they are never re-downloaded.

| What you delete | Result |
|---|---|
| An older shot (not the latest) | Safe — stays deleted |
| The most recent shot (highest ID) | Will come back on the next sync |
