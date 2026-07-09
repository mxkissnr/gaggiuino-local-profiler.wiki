> **Language:** **English** | [Deutsch](Analytics-de)

# Analytics

The **Analytics** tab provides an aggregated view across all stored shots.

## Summary KPIs

Total shots, average score, total coffee consumed, shots this week, and longest daily streak.

## Score Trend

Line chart of shot scores over time with a moving-average overlay.

- Filter buttons: **30 Shots / 90 Shots / All**
- The moving average smooths out outliers and shows the trend direction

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

Horizontal bar chart showing the average score per extraction profile, sorted from best to worst. Bar color follows the score color scale (green → red). Hover a bar to see the total shot count for that profile.

---

> **Tip:** The more annotations you fill in (especially coffee/bean names and bean origin countries), the more useful Bean Stats and the World Map become.
