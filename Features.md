> **Language:** **English** | [Deutsch](Features-de)

# Features

## First-Run Onboarding & Demo Mode
When the configured `machine_host` isn't reachable **and** the database has no shots yet, a dismissible banner names the host so setup issues are obvious at a glance — requiring both conditions keeps the banner from reappearing for established users just because the espresso machine is powered off between brews. The same empty-history condition also gates an onboarding panel in the Shots view offering a **"Load demo data"** button that seeds a static sample dataset (~12 shots, 3 beans including a blend, 1 recipe) so Shots, Analytics and the flavor wheel can be evaluated before connecting real hardware. A "Demo mode" badge with "End demo" removes exactly the seeded rows.

## Guided Setup Wizard (v2.32.0)
A first-time install with zero machines configured opens a 3-step onboarding modal automatically: **welcome → connect your first machine → done**. Step 2 reuses the same add-machine/test-connect form as **Settings → Machines** directly rather than duplicating it, and offers an **"I don't have a machine yet, show me demo data"** shortcut that seeds the same demo dataset as [First-Run Onboarding & Demo Mode](#first-run-onboarding--demo-mode) and skips straight to done. Clicking "Later" (or closing before the done step) never marks the wizard complete, so it reappears on the next launch until either a machine is added or the wizard is seen through to the end. A **"Restart setup tour"** control in Settings → Machines reopens it on demand at any time. The existing "machine configured but unreachable" banner is unrelated and unchanged — it covers a separate case (a machine that's configured but not currently reachable, not a fresh install with none configured at all).

## Multi-Machine (v2.0.0+)
Manage more than one espresso machine from a single app instance — **Settings → Machines** lets you add, edit, test-connect and remove machines. A topbar switcher (shown once more than one machine is registered) scopes Shots, Analytics and Orders to a specific machine or "All machines"; the per-machine shot count is shown right in the Settings list. Existing single-machine installs upgrade automatically — the default machine keeps its existing shot ids and behavior unchanged, and a one-time DB backup is written before the migration runs. Two machine types are supported: **Gaggiuino** (full support) and **[GaggiMate](https://github.com/jniebuhr/gaggimate)** (live status, shot-history sync and, since v3.0.0, a full Standard/Pro profile editor saved straight to the machine all work; brew can't be started from GLP since GaggiMate's own API has no such command). See [Compatibility](Compatibility) for the full comparison. **Since v2.2.0, shot sync runs for every registered machine** (not just the default one) — earlier versions never actually synced a second machine's shots even though it appeared configured; live view is still default-machine-only, shown as an explanatory banner rather than stale data on other machines. The Machine Profile Editor's **Profiles** tab and **Maintenance** (descaling/backflush/group head/gaskets) now also follow the active machine — see below. The [Coffee Library](#coffee-library)'s bean/grinder lists are global across all machines (beans and grinders are shared equipment, not scoped to one machine). **Since v2.24.0**, each machine can also be given its own **colour theme** — 8 curated presets (Amber Americano, Ruby Ristretto, Copper Cortado, Twilight Turkish, Marbled Macchiato, Ember Espresso, Mulberry Mocha, Frosty Flat White) or a custom flat colour/two-stop gradient, picked from a swatch picker in the machine form. The theme colours a new, detailed Gaggia-style machine icon shown in the machine list, the machine form's live preview, and the topbar machine switcher; a machine with no theme set keeps rendering in the app's own accent colour. **Since v3.1.0**, every saved Gaggiuino machine's row also shows a firmware status badge (installed version, or the latest available one) — clicking it expands an update banner with a **Start update** button and a progress bar naming the firmware component currently being flashed, and the machine's edit form gets a **release channel** selector (Stable/Test/Debug); both were already working on the backend but had no UI before v3.1.0.

## Navigation (v2.7.0+, updated v2.8.0, v2.10.0, v2.35.0)
On desktop, a horizontal icon+label **topbar tab row** (Shots/Live/Library/Analytics/Dial-in/Maintenance/Orders/Settings) sits in `#content-topbar` next to the multi-machine switcher and, **since v2.35.0**, a small animated machine icon showing the active machine's live state (heating/hot/idle/brewing/steaming) on every tab — previously this icon only appeared in the Live view's idle panel and was hidden as soon as a shot started or you switched tabs. **This replaces v2.6.0's collapsible left navigation rail**, removed again after real Home Assistant Ingress testing showed it stacking a second left-hand menu on top of Ingress's own sidebar — nav button ids are unchanged so the rest of the shell logic (active-state toggling, live/orders visibility gating) kept working unmodified. If you liked the rail, comment on the repo. **Since v2.8.0 the topbar no longer shows a separate GLP brand icon** — it was redundant next to the tabs, given the app is already framed by HA's own Ingress panel; it was already hidden on mobile and is now gone on desktop too. On narrow viewports the topbar tabs are hidden and a **bottom navigation bar** takes over instead (Shots/Live/Library/Analytics by default, plus a "More" sheet for Dial-in/Maintenance/Settings/Orders) — every entry uses an inline icon, no emoji anywhere in the nav chrome. **Since v2.8.0, the Shots tab opens the shot detail view directly** (the last-selected shot, persisted in `localStorage`, falling back to the newest) instead of the shot list — the shot list itself lives exclusively in the **burger drawer**, an overlay (swipe-left or backdrop-tap to close) reachable from any view/mode alongside the bottom nav; tapping a shot there closes the drawer and opens its detail. **Since v2.10.0, the mobile bottom nav's 4 main-bar destinations are configurable** from Settings → "Mobile Navigationsleiste": a checkbox per destination to show/hide it plus up/down arrows to reorder (no drag-and-drop); Shots is pinned as a mandatory always-first slot; once 4 are checked, further checkboxes disable rather than silently evict an earlier pick; anything unchecked falls into the More sheet automatically. Existing capability gates (Live only when the machine is on, Orders only when enabled) still apply on top of the selection. Stored client-side only (`localStorage`, key `glp_bottom_nav_config`); missing/corrupted values fall back to exactly the default set above. Desktop's topbar is unaffected.

## Shot Archive
All shots synced from the Gaggiuino controller, displayed in a sidebar with pressure, flow, weight and temperature curves. Since v2.6.0 each sidebar card is a rich 3-line layout (thumbnail, profile name + score pill + machine badge, coffee + dose, star rating + grinder + grind setting + time-of-day) via a `groupShotsByDay()` helper — partially reverting v2.4.0's flattened 2-line rows. Since v2.7.0 that grouping is **hybrid**: recent shots (today/yesterday, up to ~14 days) keep their own per-day header, while older shots collapse into per-month headers (e.g. "July 2026") instead of accumulating one header per day forever — since v2.9.0, each month header is again a collapsible **▸/▾ accordion toggle**, collapsed by default with the expanded state kept for the rest of the session (this was the pre-v2.6.0 behavior, lost in the v2.7.0 hybrid-grouping redesign and restored in v2.9.0). The compare button only appears on row hover/focus on pointer devices (always visible on touch). **Since v2.8.0**, the primary mobile entry point for a shot is its detail view (see Navigation above) rather than the list; the shot detail's Bean & Grinder recipe card also shows the **grind setting**, and a bean's newest shot shows a **"Letzter Mahlgrad"** baseline chip with the last recorded grind for that bean. **Since v2.35.0**, a shot with a photo shows a larger circular **hero photo panel** above the chart — floated top-right of the verdict/recipe block on desktop, shrunk to fit the header's unused space on mobile — in addition to the existing small round sidebar thumbnail.

## Live Mode
Real-time display polling the controller directly via `/api/system/status` every second. Brew-start detection is immediate — no delay from the HA polling interval. Timer ticks smoothly every 100ms. **Since v2.27.3**, when the [MQTT or WebSocket transport](#mqtt-live-data-transport-v2270) is active, temperature/pressure/weight are shown from that transport's live push data instead of waiting on the once-a-second REST poll — actually real-time rather than just fast-polled. **Since v2.32.0**, the Live tab's telemetry chart and preheat/ready badge, plus the sidebar's shot counter, also push updates instantly over a server-sent-events connection instead of relying only on their existing 1s/10s/30s polling — automatically falling back to that previous polling behavior for the session whenever a live connection can't be established, so nothing breaks on setups that can't hold one open. **Since v2.36.0**, the tab is useful while idle too: instead of a bare "Ready to brew" it shows current temperature/target, pressure and water level at all times, and steam/flush mode get the same timer/readouts/badge/animated-icon treatment brewing already had; a network-level fetch failure (machine loses power or drops off the network) now clears stale readings instead of leaving the last known values on screen. The power toggle itself lives in the shot sidebar on desktop and, since v2.36.0, in the topbar on mobile too.

## Live Shot Setup
Choose the next shot's bean, dose, grinder, grind setting, basket, puck screen and recipe on the Live view before you pull. The selection is sticky per machine and is written onto the shot automatically once it finishes syncing. This applies to finished brews only (steam/flush sessions are ignored), and only while the shot is still unannotated.

## MQTT Live-Data Transport (v2.27.0)
An alternative to the WebSocket connection above for getting live sensor/system data out of the machine — selectable in **Settings → "Live connection: WebSocket / MQTT"**. Instead of GLP maintaining its own WebSocket session, it subscribes as an MQTT client to the topics the Gaggiuino's own built-in MQTT client publishes (`<prefix>/sensors`, `<prefix>/system`, plus `shot`/`profile/active`/`maintenance`/`notification`/`status`), decoding them into the exact same fields the WebSocket path already produces — nothing else in the app or [GLP HA Integration](https://github.com/mxkissnr/glp-integration) needs to know which transport is active underneath. Broker connection details are auto-discovered from Home Assistant's own Supervisor-managed MQTT service when one is installed, and pre-filled in Settings; manual host/port/user/password entry is available as a fallback for installs with no registered MQTT service. A one-click "Apply to machine" button points the Gaggiuino's own MQTT client settings at the same broker. Deliberately **not** the machine's native Home Assistant MQTT Discovery — GLP stays the single data path and single HA device rather than splitting entities across two uncoordinated integrations. MQTT only ever applies to the **default machine** — additional machines in a [multi-machine](#multi-machine-v200) setup keep using their own WebSocket session, since the broker/topic prefix is scoped to one physical unit. Command writes stay WebSocket-only; this feature is read-only live data.

## Auto-Sync
New shots load automatically when `sensor.gaggiuino_latest_shot_id` rises (requires the [Gaggiuino HA integration](https://github.com/mxkissnr/glp-integration)). Manual sync also available.

## Compare Mode
Compare two shots side by side. Click **⇄** to enter compare mode, then select Shot B from the sidebar. The two shots are named A and B, the verdict says which one scored higher, and the change for recipe, process and result is listed next to the chart.

## Addresses and the Back button
Every view and every shot has its own address, so you can bookmark it, share it or reload the page and land in the same place. Back closes an open sheet or dialog first and then returns to the previous view instead of leaving the app.

## Ghost Curve & Delta Chips
When an earlier shot with the same profile exists on the same machine, the shot detail compares against it automatically: a score delta chip on the verdict header, signed delta chips on pressure/flow/temperature, and the previous shot's curves overlaid on the chart as a dashed ghost. This works independently of the explicit Compare Mode.

## Annotations & Rating
Per-shot notes: coffee/bean, grinder, grind setting, dose (g), roast date, TDS %, free text, drink type. 1–5 star rating. All data persists in `/data/annotations.json`. Fields **auto-save** 1s after the last keystroke — there's no separate Save button (removed in v2.8.0, since it was redundant with auto-save); an inline status ("Speichert…" → "Gespeichert" with a check icon) tracks the save, and it's flushed immediately on field blur, tab/page hide, or switching shots/modes so a pending edit is never silently lost. **Since v2.8.0**, saving with no drink type selected (`drinkType: null`, the common case when Orders' drink menu isn't configured) is fixed — it previously failed validation silently on every save.

### Quick rating (v3.10.0)
Right after a shot ends, the Live tab shows a strip with 1–5 stars and a taste tag (sour, bitter, balanced, thin): two taps save the rating. The shot list shows the same strip on the newest shot while it has no rating.

## Shot donation for score research (v3.10.0)
Settings → Data → **Donate shots** saves an anonymised file of your rated shots (curves, profile structure, ratings and scores; no names, notes, photos or times). You post it yourself on the GLP Discord to help improve the shot score. GLP uploads nothing.

## Coffee Library
**Since v3.4.0** the bean tab is one shelf (bag photos with stock bars, a detail sheet per bean, archive instead of hide, stickers cut out on your device) — see [Coffee Library](Coffee-Library#shelf-and-bean-sheet). Persistent bean and grinder database: origin country (flag + localized name), variety, processing, tasting-note tags, roast profile, growing region (geocoded for the world map), a product image, computed star rating, and optional altitude/importer/harvest/price/producer/certification fields. Saved beans appear as autocomplete suggestions in annotation fields; roast date auto-fills when a matching bean is selected. Import beans directly from kaffeebraun.com, hoppenworth-ploch.de or elbgold.com, or from any other Shopify shop / page with structured product data via a generic fallback importer — since v2.4.0 the generic importer's flavor-tag vocabulary covers more specialty terms (lychee, tropical, lactic, guava, passion fruit, papaya) and no longer requires an elbgold-style "Sensorik/Geschmack" heading to find them. Since v2.7.0, when the shop's JSON leaves process/variety/producer/region/origin/elevation/roast-type or a brew guide empty, the importer makes a bounded, SSRF-checked second fetch of the product page and scrapes those fields out of the page's HTML — filling gaps into the bean's notes without ever overwriting a value the JSON already provided (verified live against sproutcoffeeroasters.art). **Since v2.8.0**: the importer prefers a real roaster name (`og:site_name`/header-logo-alt) over the bare shop hostname; the brew guide's Temp/Time/Ratio lines are mapped into the bean's structured `brewTempC`/`brewTimeS`/`brewRatio` fields (plus a notes caveat); the producer field, previously parsed but dropped, is now applied; text extraction is hardened against silently concatenating adjacent HTML blocks with no separator; and the downloaded product image is accepted up to 4 MB (up from 1.5 MB). On a multi-machine install, the bean/grinder lists are shown globally regardless of the topbar machine switcher — beans and grinders are shared consumables/equipment, not scoped to one machine (a brief v2.1.0 filter that hid beans/grinders unused on the active machine was reverted in v2.2.0). See [Coffee Library](Coffee-Library).

## Baskets & Puck Screens (v2.29.0)
Two further Coffee Library entity types alongside beans/grinders/recipes/milks: **Baskets** (wall type, shape) and **Puck Screens** (thickness), each with the same list/edit/delete/photo-upload layout Grinders use. Either can be linked to a shot from the annotation panel, right next to the bean picker — the same ID-based linkage beans already use, so a rename propagates to every shot referencing it. Once linked, shows up on the shot's recipe card, in CSV export and in `.shot` label export. See [Coffee Library](Coffee-Library#baskets--puck-screens).

## Coffee Flavor Wheel
Sunburst chart of the coffee flavor hierarchy (structure and colors after the real SCA/WCR *Coffee Taster's Flavor Wheel* poster, 2016) that highlights a bean's own tasting notes and their parent categories — matched segments render at full poster color with a glowing white border and a radial label following the wedge's spoke, everything else stays a muted, unlabeled sliver so the actual matches don't compete with ~100 unrelated segments. See [Coffee Library](Coffee-Library#coffee-flavor-wheel).

## Interactive World Map
Zoomable/pannable choropleth of your bean origin countries with a point per bean at its geocoded growing region. See [Analytics](Analytics#coffee-world-map).

## Achievements (v2.34.0)
A **stamp card** view: badges across categories (basics, craft, beans, endurance, care and house), unlocked automatically as you brew — event-driven, plus a one-time retroactive pass over your existing history the first time you open the view. Every field is pre-printed identically; only the stamp — a rough ink mark, fixed-angle per badge — tells earned from unearned apart. A fully-unlocked category gets a diagonal, dated "Full" overprint. No level, rank or point score. Per-install, not per-machine — multi-machine setups share one collection.

## Shot Score
Automatic 0–100 score based on extraction pressure, temperature stability, duration, dose-to-yield ratio and channeling — since v2.12.0, temperature and ratio target the coffee bean's own brew recommendation from the Library when set, instead of only a generic band; since v2.13.0, a target-icon badge next to the verdict headline shows whenever that happened for the shot being viewed. Shown as a colored pill in the sidebar and, since v2.4.0, as a score ring in the shot detail's **verdict header** — a plain-language dial-in headline and subline replacing the old green dial-in banner and separate score badge. Below the header, metrics are grouped into a **Recipe** zone (dose→yield, ratio+EY, duration+phases, bean & grinder) above the chart and a **Process** zone (pressure/flow/temperature) below it; there's no shot-to-shot delta view yet — that's a planned follow-up. See [Shot Score](Shot-Score).

## Analytics
Dedicated tab, redesigned in v3.4.0 (one-line verdict, coffee year with streaks, beans ranked by score, surprising facts — see [Analytics](Analytics#statistics-redesigned-since-v340)), with score trend chart, shot calendar heatmap, bean stats, profile performance, a weekday × hour heatmap, a sortable bean ranking table, a machine comparison table (once ≥2 machines are registered) and a per-bean dial-in progression chart. See [Analytics](Analytics).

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
Days since roast shown as a colored badge next to the bean name. Green = 7–21 days (optimal window). **Since v2.14.0**, if a bag has [frozen portions](Coffee-Library), the badge's day count pauses for the time those portions spend frozen — see [Coffee Library](Coffee-Library). **Since v3.6.0** the freshness bands and the grams that count as running low are yours to set in Settings → Bean freshness. A shot can also be split over up to four beans, each bag deducted by its own grams, and photos can be taken with a camera inside the app.

## Shot Search
Filter the sidebar by profile name, coffee/bean or grinder — live as you type. **Since v2.14.0**, clicking a bean's name in the [Coffee Library](Coffee-Library) sets an additional, clearable bean filter on the sidebar, ANDed with the text search.

## Fullscreen Chart
**⤢** button expands the chart to fullscreen overlay. Auto-rotates to landscape on mobile.

## Multi-Language UI
DE / EN / IT / FR / ES / NL selectable via dropdown in the sidebar footer. Auto-detected from browser, persisted in `localStorage` across sessions and app updates.

## Smart Plug
Optional: power the machine on/off via a HA switch entity. Live tab is automatically disabled when the machine is off. See [Configuration](Configuration).

## Preheat Timer
After the machine switches on, a progress bar + countdown shows the configured warm-up time; a "ready to brew" badge appears when done. Smart reset ignores brief off/on cycles while still warm. When a barista notify device is set, a localized "machine ready" notification is sent once per warm-up cycle.

**Machine's own warm-up time (v3.12.0+):** a Gaggiuino on firmware main-12fe499 or newer reports its own warm-up time. GLP then counts that time down and shows "ready" when it is over, as on the machine display. After a flush the Live tab shows "Reheating …", and "Temperature not stable" while the boiler is too hot after steaming.

**"Ready by" scheduling (v2.20.0+):** `POST /api/preheat/ready-by` lets a caller set a target wall-clock time by which the machine should be thermally ready — the existing preheat watcher works backward from the configured warm-up time and switches the machine on automatically once the planned switch-on time is reached, then clears the target (one-shot). ⚠ Backend capability only — there is currently no UI in the app, the HA integration, or the Shot Card to set a target; it becomes usable once a companion control ships.

## Maintenance Tracker
A dashboard view (v2.3.0+) for machine maintenance — descaling, backflush, group head, gaskets, water filter — and per-grinder cleaning, each with a configurable shot/day threshold and status (ok / soon / due / never). Summary tiles show due/soon/OK counts plus log entries this year, and an "up next" banner names the single most-overdue task with an inline done-button. A per-view **machine filter** (independent of the topbar switcher) scopes the whole dashboard to one machine or "all"; on a multi-machine install, descaling/backflush/group head/gaskets are tracked **per machine**, while water filter and grinder cleaning stay **global** ("shared" tag), since that equipment is genuinely shared across machines. Threshold input, the shots/days toggle and the **guided walkthrough** (a step-by-step checklist that unlocks the done button once every step is ticked) now live behind a per-tile "Details" expand. Below the tiles, a filterable **maintenance log table** (date/task/machine/shots/notes) records each completion (with the grinder's actual name, not its internal ID). Status is also exposed as HA sensors and can be marked done from the GLP Shot Card. **Since v2.22.0, on Gaggiuino firmware build 7889b7d+, descaling/backflush also auto-sync from the machine's own native Service Log** — if the machine reports a newer descale/backflush event than GLP last saw, the task is marked done automatically (backdated to the machine's real timestamp) and tagged "Auto" on the tile; older firmware is unaffected. **Since v3.2.0, you can add your own custom tasks** next to the five built-in ones (a name plus an optional shots and/or days interval), rename or delete them, and disable any task without deleting it — a disabled task collapses into its own section at the bottom, keeping its history; custom tasks are tracked per machine like the built-in ones. The page opens with what is due next; tasks and the log are simple lists, and tapping a task opens its details, including the step-by-step backflush and descaling guides.

## Machine Settings Backups (Gaggiuino)
Gaggiuino machines keep a history of their settings and profiles (**Settings → Machines → Backups**). GLP saves one daily (or weekly, or never), before every firmware update and whenever you ask; it stores a new automatic backup only when something changed. You can download, upload, compare two backups in plain words (settings, profiles and phases, default profile, firmware) and restore a backup onto its machine. Wi-Fi and MQTT passwords are never stored. Needs Gaggiuino firmware main-8aaf6f0 or newer; GaggiMate machines have no settings backup API.

## Grinder Burr Wear
A grinder card shows shots and grams ground since the last burr swap — tracked independently from the calendar/shot-count-based cleaning schedule above, since burrs dull with cumulative throughput, not time. A "Burrs replaced" button resets the counter.

**Zero-point history (v3.2.0+):** logging a grinder's current zero point (e.g. after cleaning) records a new value instead of editing past shots. Grind-setting suggestions and comparisons built from shot history re-normalize each historical value to what it would read on the grinder today, so a re-zero no longer skews them. A grinder that has never had a zero point set is unaffected.

## Notifications
An always-visible **Notifications** card on the main Settings page — reachable regardless of whether [Order Management](#order-management) is enabled. **Since v2.27.2**, the machine-ready (preheat) and low-bean-stock on/off toggles live here, so they're not stranded inside the Orders admin panel for installs that don't use ordering at all. Both default to on. The three order-specific notification toggles (shop opened/closed, new order to barista, order status to customer) stay in the Orders admin panel, since they only apply when ordering is enabled.

## Order Management
Barista backend to take espresso orders: a configurable menu (emoji + drink, variants, bean-sourced or milk-sourced variants, "new"/"trending" badges), a queue with accept-and-ETA / complete / decline, per-customer push notifications and milk-stock deduction on order completion (milks with no stock left drop out of the active list, same as beans). **Since v2.26.0**, its push notification settings have one on/off toggle per automatic notification next to the existing recipient pickers (broadcast devices, barista device, per-customer mapping); **since v2.27.2**, the two toggles that don't depend on ordering (machine ready, low bean stock) moved to the always-visible [Notifications](#notifications) card in Settings — see there. Customers order via the companion [GLP Order Card](https://github.com/mxkissnr/glp-integration/blob/main/DOCS.md#order-card), or via the built-in [Kiosk Mode](#kiosk-mode-v320) for a tablet on the table; the barista can also manage the queue from the GLP Shot Card.

## Kiosk Mode (v3.2.0)
A self-contained ordering page at `/ui/kiosk`, for a tablet that stays on a table instead of relying on customers' own phones — requires `enable_orders: true` and no separate login. A guest enters a name, picks a drink plus any optional variants and a note, places the order and sees a confirmation with the estimated time; the page then resets itself to the name step after 6 seconds for the next guest. A queue panel lists the active orders (waiting / being prepared) with their estimated times, refreshing every 8 seconds.

## AI Assistants (MCP)
Optionally expose a built-in Model Context Protocol server so Claude Code, Claude Desktop and other AI assistants can read your shots, beans, maintenance and analytics. It is off by default, with separate opt-ins for write and developer tools. With the write tools on, an assistant can save its analysis to a shot, shown apart from your own notes, and record the bean and dose it used (v3.12.0+). See [AI assistants (MCP server)](https://github.com/mxkissnr/gaggiuino-local-profiler/blob/main/gaggiuino-local-profiler/DOCS.md#ai-assistants-mcp-server).

## Dial-in Assistant
Compares a target shot with recent attempts of the same coffee + grinder + profile and suggests whether to grind finer/coarser based on which grind setting historically scored best.

## Guided Dial-In Wizard ⚠ Experimental
A step-by-step "set grind → pull shot → evaluate → next grind" loop, opened from the Dial-in tab or a 🎯 button on a bean card. Suggests a starting grind from your best historical (grinder, grind setting) combo for that bean, then narrows in on the target extraction window (25–32s) binary-search style — each overshoot halves the step size — until two shots land in the band back-to-back, or two scores of 80+ agree within half a grind unit. A new shot is never auto-assigned to the session: you confirm it explicitly, so a shot you pulled for a guest mid-session doesn't derail the loop. Once dialed in, save the winning grind as a bean's known setting for next time. The grinder field is a dropdown of the grinders in your Coffee Library (with a free-text fallback). **This feature is still work in progress — its suggestions are a starting point, not a guarantee of a good result.**

## Machine Profile Editor
A "Profiles" tab in the Coffee Library lists the brew profiles on the machine with edit/duplicate/delete, and a full visual phase editor lets you build a profile's name, water temperature, recipe and phases (type, target curve, restriction, stop conditions, plus an optional target volume and a phase-level temperature override) with a live preview chart, then send it straight to the machine over its WebSocket API. A "🎛 Create profile" button on a bean card pre-fills a suggestion built from that bean's decaf/process/roast attributes, reusing one proven phase structure (adaptive preinfusion → bloom → pressure ramp → declining-flow finish) rather than inventing a new one per bean. ⚠ **Experimental — work in progress:** treat the suggestion as a starting point to tune from, not a guarantee.

**Duplicate (v3.2.0+):** a "Duplicate" button on any profile in the list opens the editor pre-filled with that profile's own values — id cleared, name suffixed "(Copy)" — so sending it creates a new profile instead of overwriting the source. Works the same way for both Gaggiuino and GaggiMate profiles.

## Target Time per Profile (v3.9.0)
Profiles built to run longer or shorter than a classic espresso (adaptive, blooming, lever, turbo) can get their own **target time**: in the Coffee Library's **Profiles** tab, open a profile's ⋯ menu, choose **Target time** and enter a window in whole seconds (5 to 300). The window belongs to that profile name on the active machine: the same name on another machine keeps its own setting, and matching ignores upper/lower case and surrounding spaces. The profile row shows the window.

With a window set, three things measure a shot's time against it instead of the classic 25–35 s: the time part of the shot score (full marks inside the window, then the same steps as before, measured from its edges), the grind advice on the shot page, and the target band of the Guided Dial-In wizard. Setting, changing or removing a window rescores that profile's earlier shots too. The shot page shows the window next to the duration, for example 45 s / 40–48 s. Without a window nothing changes.

Utility profiles (flush, backflush) have no target time, and a renamed profile starts without one. The window is stored in GLP and included in backups; it is never sent to the machine. A bean's brew time and a recipe's target time stay informational and do not change the score.

## Profile Dial-In Wizard
Sibling to the Guided Dial-In wizard, opened via a 🧪 button on any profile in the Profiles tab's list — tunes a machine profile's phases against real trial shots instead of grind. Each round: confirm the trial shot (never auto-matched), see its score, and pick how it tasted (balanced/sour/bitter/watery/channeling). The pick maps to exactly one concrete phase adjustment (e.g. lengthen preinfusion, raise/lower ramp pressure, tighten the decline flow restriction), grounded in extraction science, with a binary-search step size that halves on direction reversal. Accepting a round sends the updated profile straight back to the machine before the next round starts waiting — live-verified against real hardware.

## Profile Selector
The Shot Card shows a dropdown to switch the active brew profile via `select.gaggiuino_profiler_profile` (provided by GLP Integration v1.9.0+).

## Barcode / QR Scanner
Scan coffee-bag barcodes (EAN/UPC) via the camera — name and roaster are looked up on Open Food Facts. Each bean card generates a shareable GLP QR code for full bean import between installations.

## Roaster URL Import
Paste a product URL from kaffeebraun.com, hoppenworth-ploch.de or elbgold.com — name, roaster, tasting notes, origin, variety, processing, roast profile, growing region, image and (where available) importer/harvest/altitude/price are imported automatically. Any other shop is handled by a generic fallback chain (Shopify product JSON → JSON-LD `Product` markup → OpenGraph tags), so importing works from essentially any roaster's product page, not just the 3 built-ins. A settings panel (gear icon next to 🔗 URL) lets you disable individual built-in parsers or register your own Shopify shop domains.

## What's New (v2.28.0)
An always-visible **"What's New" card** at the top of the main Settings page lists the last 8 releases, newest first, each with 1–3 short highlight bullets — so new capabilities are actually discoverable from inside the app instead of only in `CHANGELOG.md`, the GitHub release notes, or this wiki. Highlight text is English-only regardless of your chosen UI language (only the card's own title/description are translated); historical release notes aren't practical to keep translated.

## Themes
**Holiday decoration (v3.12.0+):** from December 1 to January 6 the app shows snow, a tree, a snowman, a sleigh and a little train. Switch it off per device under Settings → Appearance.

Six accent color schemes (Amber, Ocean, Aurora, Ember, Forest, Crema) plus a Light / Dark / Auto theme setting, where Auto follows the browser/OS colour-scheme preference and switches live; both persisted in `localStorage`. Crema also warms the neutral gray scale and pairs with a bundled serif (Fraunces) for bean names in the Library and on the share card. A matching `glp-ha-theme.yaml` themes the wider HA interface. **Since v2.25.0**, when the [default machine](#multi-machine-v200) has a colour theme configured, that theme's colours drive the **whole app's accent colour** instead — recomputed live whenever machines load or the default machine's theme is edited, no reload needed. This is additive: the accent swatch picker keeps working exactly as before when the default machine has no theme, and its swatches stay clickable even while overridden (your pick is still recorded for later) — just shown dimmed with a short note explaining why they currently have no visible effect. Only the default machine's theme drives the app accent this way; other machines' themes stay icon-only.

## Exports
- **.shot export** — Decent Espresso format, compatible with Visualizer.coffee
- **CSV export** — the current shot, or all shots, with all annotation fields
- **Share card** — any shot as a 1080×1080 PNG card with score, pressure curve, metadata and GLP branding. The share button uses the native Web Share API on mobile and downloads the PNG on desktop.


## Delete / Trash
Trash button (🗑) in the sidebar moves shots to a collapsible **Papierkorb** section. Trashed shots are auto-deleted after 30 days. Restore (↩) or permanently delete (✕) any time. Deleted shots are added to a blocklist so they are never re-synced from the machine.

## Backup & Restore (v2.30.0)
⚙ Settings → Backup & Restore opens a modal for a full-database backup, downloaded as a real `.zip` (an inspectable `backup.json` plus one file per photo) rather than one giant embedded-base64 JSON blob. Six independently selectable sections — Shots & library, Maintenance, Orders, Machines, Settings, and an opt-in encrypted API-token/MQTT-login section (AES-256-GCM, passphrase-protected, never stored) — cover both export and restore, so a scoped restore only touches what you picked and leaves the rest of the database untouched. A dry-run preview runs every validation step a real restore would, without writing anything, and reports what would actually change before you confirm. Restore also still accepts backups from before this format existed.

## Standalone Docker Install (v2.33.0)
GLP can run without a Home Assistant Supervisor — HA Container, HA Core, Unraid, TrueNAS SCALE, or any plain Docker host. A ready-made `docker-compose.standalone.yml` ships in the repo, with env-var fallbacks (`GLP_SYNC_INTERVAL`, `GLP_PREHEAT_TIME`, `GLP_ENABLE_ORDERS`, `GLP_DEBUG_LOGGING`) for the settings normally read from Supervisor app options, plus an optional HA long-lived-token integration (`GLP_HA_URL`/`GLP_HA_TOKEN`) that restores auto-sync, switch-entity power control and push notifications outside of Supervisor. See the [README](https://github.com/mxkissnr/gaggiuino-local-profiler#-standalone-docker-install-unraid-truenas-ha-container-) for the full compose file and setup steps.

## Data Persistence
Shots and annotations survive app updates and container restarts — all data lives in `/data/` (HA persistent storage).

## Features in Docker standalone

Everything about machines, shots, the coffee library, analytics and backups works the same. These points differ without a Home Assistant Supervisor:

| Feature | Docker standalone |
|---|---|
| Auto-sync, smart plug power control, push notifications | Need `GLP_HA_URL` and `GLP_HA_TOKEN` (a Home Assistant long-lived access token) |
| Sidebar panel | Not available; embed `http://<docker-host>:8099` with a [Webpage card](https://github.com/mxkissnr/gaggiuino-local-profiler/blob/main/README.md#embed-in-ha-dashboard) |
| MQTT | No auto-discovery; enter the broker under **Settings → MQTT** |
| GLP integration and cards | Work; enter the GLP URL by hand when you set up the integration |
| App options (`sync_interval` and others) | Set as environment variables |

Setup: [Docker standalone](Configuration#docker-standalone-without-home-assistant-supervisor)
