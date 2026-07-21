> **Language:** **English** | [Deutsch](Home-de)

# Gaggiuino Local Profiler — Documentation

Local shot profiling dashboard for [Gaggiuino](https://gaggiuino.github.io/)- and [GaggiMate](https://github.com/jniebuhr/gaggimate)-based espresso machines. Syncs shots automatically, visualizes extraction profiles, and provides a real-time live view — all from Home Assistant.

> **Heads-up — this requires a machine running Gaggiuino or GaggiMate firmware.** GLP does not work with stock espresso machines. [Gaggiuino](https://gaggiuino.github.io/) and [GaggiMate](https://github.com/jniebuhr/gaggimate) are open-source hardware mods for Gaggia Classic and similar machines. If your machine doesn't run either firmware yet, start there first. Since v2.0.0, GLP can manage **multiple machines** from one add-on instance — Gaggiuino has full support, GaggiMate support is **experimental**.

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

1. Add the repository to Home Assistant: **Settings → Apps → App Store → ⋮ → Repositories**
2. Install **Gaggiuino Local Profiler**
3. Set `machine_url` to your controller's API URL (e.g. `http://192.168.1.42/api/shots`)
4. Start the add-on and open the dashboard via **Open Web UI**

```bash
# Verify connectivity from the HA terminal first:
curl http://<gaggiuino-ip>/api/shots/latest
```

## What's new?

Version 2.8.0 fixes an important silent bug and rounds out the shot-detail/mobile-nav work from the last few rounds. **Shot annotations were silently failing to save whenever no Orders drink menu was configured** — the common case for any non-commercial install — because the annotation schema didn't accept `drinkType: null`; every save request came back with a validation error the UI didn't surface clearly. This is fixed. **Grind setting is now surfaced throughout the shot workflow**: the shot detail's Bohne & Mühle recipe card shows it alongside the grinder, a bean's newest shot shows a "Letzter Mahlgrad" baseline chip with the last recorded grind for that bean so the baseline and grind advice read together, and the sidebar's shot-card meta line includes it too. On **mobile, the Shots bottom-nav tab now opens the shot detail directly** (the last-selected shot, falling back to the newest) instead of the shot list — the list is reachable exclusively through the left burger drawer. The annotation panel's **redundant explicit Save button is removed** (auto-save already existed); the status text now carries the full lifecycle ("Speichert…" → "Gespeichert" with a check icon), with the save flushed immediately on blur, tab-switch, shot-switch or mode-switch so no edit is silently lost. The **desktop topbar's redundant GLP brand icon is removed** — the app is already framed by the HA Ingress panel. Also: the **generic Shopify bean importer** now maps brew-guide Temp/Time/Ratio lines into the bean's structured fields, prefers a real roaster name over the bare hostname, applies the previously-dropped producer field, hardens text extraction against run-on concatenation, and accepts photos up to 4 MB (up from 1.5 MB). See [Features](Features) and [Coffee-Library](Coffee-Library).

Version 2.7.0 refines the shell again based on real usage feedback. **Desktop navigation moves back to a horizontal topbar tab row**, replacing v2.6.0's collapsible left navigation rail — real testing inside Home Assistant's Ingress panel showed the rail stacking a second left-hand menu on top of Ingress's own sidebar. Nav button ids are unchanged so the rest of the shell logic kept working unmodified. If you liked the rail, please comment on the repo. **Mobile gains a burger drawer**: a new burger button slides the shot sidebar in as an overlay drawer (swipe-left or backdrop-tap to close), reachable from any view alongside the existing bottom nav, so you can jump back to the shot list without leaving Live, Bibliothek or Statistiken first. The **shot sidebar's date grouping is now hybrid**: recent shots (today/yesterday, up to ~14 days) keep per-day headers, older shots collapse into per-month headers instead of accumulating one header per day forever. On the import side, the **generic Shopify bean importer now enriches from the product page's HTML**, not just its JSON — some shop themes only render process/variety/producer/region/origin/elevation/roast-type and a brew guide into the page markup; a bounded, SSRF-checked second fetch fills those gaps into the bean's notes without ever overwriting a value the JSON already provided. Also fixed: a non-fatal `ERR_ERL_KEY_GEN_IPV6` startup warning from the rate limiter. See [Features](Features).

Version 2.6.0 is an app-shell redesign, "Rail + Panel": on desktop, a collapsible icon+label **navigation rail** replaces the old horizontal tab row entirely (collapse state persisted, restored on reload), with the multi-machine switcher and the shot sidebar's own re-expand button moved into a slim topbar above the content area. The **shot sidebar** goes back to rich 3-line cards (thumbnail, profile name + score pill + machine badge, coffee + dose, star rating + grinder + time-of-day) grouped under day-separator headers ("Today"/"Yesterday"/date), partially reverting v2.4.0's flattened 2-line rows. On mobile, the **shot list is now the primary "Shots" screen** instead of a drawer/overlay — tapping a shot pushes to its detail view with a back-chevron returning to the list — and the bottom nav/"More" sheet icons are stroke-SVG instead of emoji. Alongside the shell work: the **verdict header and shot-list text are now readable in light themes** (Crema included) — both had hardcoded white text that was invisible against the light background — and the remaining decorative emoji in the shell chrome (favicon, empty-state icon, live-idle icon, preheat flame, orders-menu bean/milk toggles) are now stroke-SVG icons matching the rail's own icon language. A follow-up issue is deliberately left open: a broader emoji purge across view content (beyond the shell chrome touched here) is tracked separately and not part of this round. See [Features](Features).

Version 2.4.0 is a UI-hierarchy redesign round: the shot detail now opens with a **verdict header** — a score ring plus the dial-in advice as a plain-language headline and subline — instead of the old green dial-in banner and separate score badge, with metrics regrouped into a **Recipe** zone (dose→yield, ratio+EY, duration+phases, bean & grinder) above the chart and a **Process** zone (pressure/flow/temp) below it. This round is the header/grouping redesign only — there's no shot-to-shot delta view yet, that's a planned follow-up. The **sidebar shot list** was rebuilt as fixed 2-line data rows (name + score, then dose→yield · duration · date), with the compare button now only shown on hover/focus (always visible on touch). Underneath both, a shared **design tokens foundation** unifies border radii, the 3-tier score color scale (green/yellow/red, replacing five separate threshold implementations), tabular digits for all numbers, and a segmented-pill tab bar, plus raised label contrast. Also: **bean URL import** got a richer flavor-term vocabulary (lychee, tropical, lactic, guava, passion fruit, papaya) that now works on shops without an elbgold-style "Sensorik/Geschmack" heading, and the generic Shopify parser falls back to the shop's domain for the roaster field when the vendor value isn't a real roaster name. See [Features](Features) and [Analytics](Analytics).

Version 2.3.0 fixes a bug where **opening GLP through Home Assistant's Ingress could cause open HA tabs to reload on their own** — GLP's one-time service-worker cleanup unregistered every service worker sharing its page origin, which under Ingress is HA's own origin, so it was also unregistering HA frontend's own service worker (HA re-registers it and reloads every open tab in response). Now scoped to only GLP's own `sw.js` registration. Also fixed: the **P-Q chart was empty for GaggiMate pressure-profiled shots** (a flow field mapping was swapped); **"↩ Letzten" grind prefill** now uses the bean's actually-last-used grind instead of the best-scoring historical combo; the **active machine selection wasn't restored** on a direct (non-Ingress) browser reload; **dates in Orders/Live** now respect the selected app language (and Dutch got its missing locale-map entry); and **"all machines" maintenance stats** no longer silently showed machine 1's counters. On the feature side: the **Maintenance view was redesigned as a dashboard** (summary tiles, a next-due banner, a per-view machine filter, compact task tiles with details behind an expand, and a filterable log table), and **Analytics gained four new charts** — a weekday × hour heatmap, a sortable bean ranking table, a machine comparison table, and a per-bean dial-in progression chart. See [Analytics](Analytics) and [Features](Features).

Version 2.2.0 fixes five multi-machine rough edges from the v2.0.0/v2.1.0 rounds. **Shot sync now actually runs for every registered machine**, not just the default one — earlier versions let you add and test-connect a second machine (e.g. GaggiMate) but never actually synced its shots, since the sync pipeline was 100% legacy and only ever talked to the default machine. The **Bibliothek → Profile tab** now shows the active machine's own Gaggiuino profiles instead of always the default machine's. **Wartung** (descaling/backflush/group head/gaskets) is now tracked per machine, while water filter and grinder cleaning correctly stay global shared-equipment reminders. The **Coffee Library**'s bean/grinder lists are shown globally again regardless of the active machine — the v2.1.0 filter that hid beans/grinders unused on the current machine turned out to empty the library almost entirely as soon as a fresh, 0-shot machine was selected, so it's reverted. And the topbar machine switcher dropdown now matches the app's dark theme instead of rendering as a plain OS-native `<select>`. Live view remains default-machine-only (documented limitation, not a regression).

Version 2.1.0 added a per-machine shot count in **Settings → Machines**, and made the **Coffee Library** respect the topbar machine switcher — with a specific machine selected, the bean/grinder lists only show items actually used on that machine (a bean/grinder never brewed anywhere yet always stays visible, so it doesn't vanish the moment you filter). **This filter was reverted in v2.2.0** — see above.

Version 2.0.1 fixed the sidebar's animated shot-count digits sticking at "0000" right after upgrading to v2.0.0 (a startup race introduced by the new machine switcher — the header text next to it was always correct, only the flap-digit widget was affected).

Version 2.0.0 added **multi-machine support**: GLP can now manage more than one espresso machine from a single add-on instance, with a Settings → Machines registry, a topbar machine switcher, and machine-scoped Shots/Analytics/Orders views. Existing single-machine installs upgrade automatically (a one-time DB backup is written before the migration runs). Alongside Gaggiuino's full support, GLP gained an **experimental** [GaggiMate](https://github.com/jniebuhr/gaggimate) adapter — a clean-room client built from GaggiMate's own published protocol (live status + shot-history sync; profile editing is read-only; brew can't be started from GLP, since GaggiMate's own API has no such command). Not yet verified against real GaggiMate hardware — test it yourself against GaggiMate's own official desktop simulator before relying on it. See [Compatibility](Compatibility) for the full machine-type comparison.

Version 1.121.1 fixes a **critical bug**: an internal helper used by every order action (placing/accepting/completing/declining an order) was deleting the *entire* order-history table from the database and reinserting only the recent (last-7-days) subset — so any done order older than a week was silently and permanently lost from the database itself, not just hidden from a view. This is now fixed (upsert-only writes, no more full-table wipe); **there is no way to recover history lost before this fix** — if you have an earlier `/api/backup` export, that may still contain it. Also fixed: the Guided Dial-In wizard's new grinder dropdown wasn't dark-themed, and the bean-to-profile suggestion's "Decline Flow" phase — after 1.121.0's fix turned out to itself be wrong — is now reverted to match Max's own real, hardware-verified profiles exactly (`target.start: 0`, not a numerically-declining flow target).

Version 1.121.0 fixed order-queue ages showing raw minutes forever (now tiers to minutes/hours/days) and customer statistics being silently capped at the last 7 days despite claiming lifetime totals; the Guided Dial-In wizard's grinder field is now a library-backed dropdown instead of free text; the bean-to-profile suggestion's final "Decline Flow" phase no longer ramps flow *up* instead of down (a missing start value made it ascend, exactly backwards). The bean-to-profile suggestion and the Guided Dial-In wizard are both marked **⚠ Experimental / work in progress** in the docs — usable, but their suggestions are a starting point, not a guarantee.

Version 1.119.0 added the **Profile Dial-In wizard** — sibling to the Guided Dial-In (grind) wizard, but tunes a machine profile's phases against real trial shots instead. Pick how each shot tasted (balanced/sour/bitter/watery/channeling) and get one concrete phase adjustment per round, grounded in extraction science, sent straight back to the machine before the next round. Live-verified end to end against real hardware.

Version 1.118.2 reverted the flavor wheel to highlighting only a bean's own matched flavors (muting everything else) after the always-full-poster look from 1.118.0 turned out not to be what was wanted once seen live — kept the improved radial label placement and glowing highlight border, just scoped back to matched flavors only. Also fixed the profile editor's live preview chart showing a false "crash" at a pressure→flow phase transition (now two separate datasets with a legend), made the profile-suggestion Bloom phase genuinely adaptive (stops on residual pressure, not just a timer), and added a flow safety ceiling to the Ramp phase — both backed by auditing real official Gaggiuino community profiles.

Version 1.118.0 redesigned the **flavor wheel** to match the real SCA/WCR poster: every segment now always renders full-color and labeled (previously only a bean's own matched flavors were shown at full color, everything else dimmed with no label), with the bean's own flavors called out via a glowing white border instead. Outer-ring labels switched to radial per-wedge placement (following each wedge's spoke, like the printed original) since a shared-circumference layout couldn't fit ~100 simultaneous labels without overlap.

Version 1.117.0 shipped a big Coffee Library round: a **Guided Dial-In wizard** (step-by-step grind → shot → evaluate → next-grind loop with binary-search suggestions, from the Dial-in tab or a bean card), a full **Machine Profile Editor** (visual phase editor for the Gaggiuino's own brew profiles, sent directly over its WebSocket API, with bean-based suggestions built on a proven phase structure), **grinder burr wear tracking** (shots/grams ground since the last burr swap, separate from the calendar-based cleaning schedule), and a fix for milk stock silently never deducting when a drink was assigned to a shot.

Version 1.111.0 gave the coffee **flavor wheel** the real official SCA/WCR poster colors — matched segments now render their true hand-picked hex colors instead of procedurally-generated pastel hues, and the outermost ring's labels are colored to match their segment, mirroring the original paper poster.

Version 1.110.0 added a manual **enable/disable toggle** for beans in the Coffee Library (independent of stock — hides a bean from the order picker without deleting it), split the botanical **species** field (Arabica/Robusta/Liberica/Blend) out of the free-text Variety field so the two no longer mix, and fixed a bug where countries whose outline crosses the antimeridian (Russia's Arctic islands, Fiji) drew a stray horizontal line across the whole **Coffee World Map**.

Version 1.109.0 added a **click-to-enlarge lightbox** for shot photos and now shows the shot photo as a small avatar on the **share card**, improved the generic bean-import fallback (roaster/price from OpenGraph tags, body-text scanning for thin product pages, and a duplicate-bean warning on import), and fixed a bug where the machine-unreachable banner could stay stuck visible even with a full shot history.

Version 1.107.0 added a **batch/lot number** field per coffee bag (roasters assign one per production run, so it lives on the bag rather than the bean), fixed the machine-unreachable banner so it no longer shows for established users just because the espresso machine is powered off (it now also requires an empty shot history), and simplified the **Coffee World Map**'s country coloring from a shot-count gradient to a flat presence fill, with overlapping bean labels now auto-hidden.

Version 1.106.0 added a **best grinder + grind-setting combo** display per bean in the Coffee Library, let you **attach a photo to a shot** (thumbnail in the sidebar and annotation panel), redesigned the **Coffee World Map** to use the app's own amber accent with an auto-framed initial view and a visible shot-count legend, and redesigned the **share card** to match the app's own dark/amber theme with proper per-axis scaling for weight and temperature instead of a shared 0–100 axis.

Version 1.105.0 added first-run onboarding with a demo mode (sample dataset so Shots/Analytics/flavor-wheel can be tried before connecting real hardware), turned bean URL import into a provider registry with a generic fallback chain — any Shopify shop, JSON-LD or OpenGraph page now imports, not just the 3 built-in German roasters — and tightened `/api/token` to stop handing the API token to any device on the LAN.

Version 1.104.0 finished a multi-round flavor wheel redesign: only a bean's matched flavors and their parent categories are shown large/labeled now, everything else stays a muted, unlabeled sliver — much easier to read than earlier fully-labeled versions. The wheel modal also no longer scrolls on mobile and dropped a redundant close button. 1.104.1/1.104.2 were backend security hardening (no UI changes).

Version 1.99.0–1.100.0 rounded out the coffee library: blend beans (multiple origins with weighting), a price/weight variant picker on import, the flavor wheel translated into all 6 UI languages, and click-to-zoom navigation with a breadcrumb trail. See the [changelog](https://github.com/mxkissnr/gaggiuino-local-profiler/releases) for the full list of releases.

## Links

- [GitHub — GLP Add-on](https://github.com/mxkissnr/gaggiuino-local-profiler)
- [GitHub — GLP HA Integration](https://github.com/mxkissnr/glp-integration)
- [GitHub — GLP Lovelace Card](https://github.com/mxkissnr/glp-lovelace-card)
- [GitHub — GLP Order Card](https://github.com/mxkissnr/glp-order-card)
- [Releases & Changelog](https://github.com/mxkissnr/gaggiuino-local-profiler/releases)
- [Issue Tracker](https://github.com/mxkissnr/gaggiuino-local-profiler/issues)
- [Gaggiuino Project](https://gaggiuino.github.io/)
