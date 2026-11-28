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

## Statistics, redesigned (since v3.4.0)

The Analytics tab reads like the coffee library now: open sections, two columns on wide screens and the rarer charts folded away. It opens with a one-line **verdict** (shots and average score of the selected period, how the last week compares, your best bean, your current streak), and one sticky toolbar filters the whole page by period, bean or profile. Section counters name the selected period, and the verdict names the machine or machines the numbers cover.

- **Coffee year:** a day grid of the year with streaks and perfect-shot days; tap a day to see its shots.
- **Surprising facts:** a few facts about your own coffee habits, a tap away from the details.
- **Beans by score:** your beans stand on one shelf ranked by score (only complete rows, photos included); tap a bean for its details.
- **Coffee map:** frames only your origins instead of the whole globe, draws routes to your cup and shows each country's beans with a tap (see *Coffee World Map* below).
- **Score trend:** uses the score colours, a monotone curve, a click-point popover and your recipe on average. On phones it stays calm with long periods.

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

The home point ("Your cup") uses the home country you choose in Settings → Appearance (v3.10.0): **Automatic**, a country, or **None**. The choice is the same on every device. The country count always matches the countries shown under the current filter.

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
