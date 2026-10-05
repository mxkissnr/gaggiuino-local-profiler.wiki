> **Language:** **English** | [Deutsch](Analytics-de)

# Analytics

The **Analytics** tab provides an aggregated view across all stored shots.

## Summary KPIs

Total shots, average score, total coffee consumed, shots this week, and longest daily streak.

## Score Trend

Line chart of shot scores over time with a moving-average overlay.

- Filter buttons: **30 Shots / 90 Shots / All**
- The moving average smooths out outliers and shows the trend direction
- Since v3.3.0, scores in the shot list, the share card and the API use the bean's own target temperature and ratio, like the score badges already did

<!-- unreleased: publish with next release -->
## Summary line and month calendar

Above the charts, a **Summary** line says in one sentence how your shots are going: the number of shots in the last 30 days with their average score (for example "42 shots, Ø 81"), how the last week compares with that average (**well above**, **above**, **on par with**, **below** or **well below** the average — shown once the last week has at least three scored shots), your best bean of the last 30 days (**Best: bean, Ø score** — needs at least two scored shots of that bean) and, from seven days on, your current streak (**N days in a row**).

Below it, the **Shot Calendar** starts with a **month calendar**: one cell per day, Monday first, with arrows to move to the previous or next month (the current month is the last one you can open; if the app stays open over a month change, it moves on to the new month by itself).

- A day with shots shows the photo of the bean you pulled most that day as a round thumbnail, or the day number on a disc when that bean has no photo. The ring colour follows the day's average score on the app-wide score scale, and the thumbnail grows with the number of shots (1, 2, 3 or more).
- Hovering a day shows its date, shot count, average score and main bean, plus **Barista marathon** for days with six or more shots and **New bag** on the day a bean was pulled for the first time.
- Tapping a day opens a list of that day's shots with time, profile and score; tapping a shot jumps to it, and Esc closes the list.

The 12-month heatmap described below stays as the compact year overview underneath.
<!-- /unreleased -->

## Shot Calendar

GitHub-style activity heatmap for the past 52 weeks. Cell size is calculated dynamically to fit the available screen width — no horizontal scrolling.

- Each cell represents one day
- Darker red = more shots that day
- Hover a cell to see: date, shot count, average score

## Personal Bests

Best shot (linked directly), longest streak, favourite bean/profile, and busiest day.

## Bean Stats

Cards grouped by coffee bean (from annotations). Each card shows total shot count, average score, best score, and average duration. Only shots with a coffee name in the annotation are included.

## Coffee World Map

![Analytics view with interactive coffee world map](images/analytics.png)

Interactive map of your bean origins, rendered with [Apache ECharts](https://echarts.apache.org/):

- **Scroll/pinch to zoom, drag to pan** (`roam: true`, zoom limited between 1× and 12×)
- A **choropleth** layer gives any country with at least one origin bean a flat fill in the app's own amber/orange accent (follows whichever theme/accent color is active) — a simple "coffee comes from here" indicator rather than a shot-count intensity gradient
- A pulsing **point per bean** — placed at the bean's geocoded growing region if one was resolved (see [Coffee Library](Coffee-Library) → growing region), otherwise a jittered fallback point at the country's centroid; points with at least one logged shot are always labeled, with overlapping labels for closely clustered origins automatically hidden to stay readable
- The initial view **auto-frames** on whichever countries/points actually have data, instead of always showing the whole globe — you can still pan/zoom freely afterward
- Hover a country for its flag, localized name, shot count and bean names; hover a point for the bean name and region

The world outline is bundled with the app (`countries-110m.json`, converted client-side via `topojson-client`) so no external map-tile service is used. Beans need an **origin country** set in the library to appear at all; the map shows a hint instead of a chart until at least one bean has one.

Countries whose outline crosses the antimeridian (Russia's Arctic islands, Fiji) used to render a stray straight line spanning the full width of the map, since the raw conversion doesn't cut those rings at the date line. Their rings are now split and closed properly before drawing, so the map is clean regardless of which countries have origin data.

## Grinder Stats

Cards grouped by grinder (from annotations), mirroring the Bean Stats layout.

## Dose & Ratio Distribution

Two histograms: dose distribution (g) and brew-ratio distribution, built from annotated shots.

## Time of Day

Bar chart of shots by hour of day, colored by average score.

## Profile Performance

Horizontal bar chart showing the average score per extraction profile, sorted from best to worst. Bar color follows the app-wide score color scale (green ≥90, yellow ≥70, red below — unified across the app in v2.4.0, see [Features](Features#shot-score)). Hover a bar to see the total shot count for that profile.

## Weekday × Hour Heatmap

![Analytics view with weekday x hour heatmap, bean ranking, machine comparison and dial-in progression](images/analytics-machines.png)

A true 7×24 matrix of shot counts by weekday and hour, using the same red-intensity visual language as the Shot Calendar heatmap above. Weekday labels come from the browser's own locale (`Intl`/`toLocaleDateString`) rather than a hardcoded translation, matching the convention already used for month labels elsewhere in Analytics.

## Bean Ranking

A sortable table: bean name, shot count, average score, last grind setting used, and a trend indicator comparing the bean's last 5 scored shots against the previous 5. Click a column header to sort by it; clicking the already-active column flips the sort direction.

## Machine Comparison

Only shown once **2 or more machines** are registered (see [Multi-Machine](Features#multi-machine-v200)). A table of average score, average duration, and temperature stability (mean absolute deviation from target temperature) per machine. Deliberately reads across **all** shots regardless of the topbar machine switcher — comparing machines only makes sense when nothing is filtered out.

## Dial-In Progression

A per-bean line chart of grind setting and score plotted across that bean's own shot sequence, with a bean picker above the chart. Useful for seeing at a glance whether recent dial-in adjustments for a bean are trending toward a better score or just moving the grind setting around without improvement. Bean matching is case-insensitive, same convention used by the grind-suggestion logic elsewhere in the app.

---

> **Tip:** The more annotations you fill in (especially coffee/bean names and bean origin countries), the more useful Bean Stats and the World Map become.
