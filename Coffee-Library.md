> **Language:** **English** | [Deutsch](Coffee-Library-de)

# Coffee Library

The **Library** tab in the top navigation opens the library. The **Library** shortcut button (coffee-cup icon) in the annotation panel jumps there directly.

![Coffee library with bean cards](images/library.png)

## Beans

Store coffee beans with:
- **Name** — used for autocomplete in the annotation field
- **Roaster** — optional
- **Roast date** — auto-fills the annotation field when a matching bean is selected and the field is empty; also drives the **roast freshness badge** (days since roast, colored by degassing/peak/fading window) on the bean card
- **Origin country** — picked from a list of coffee-growing countries, shown with flag + localized name (ISO 3166-1 alpha-2 under the hood — the join key for the world map). A bean can have more than one origin country (a blend), each with an optional weighting percent, used to split its shots proportionally on the Analytics world map. The full multi-origin data (`origins[]`) is also exposed on `GET /api/orders/active-beans`, so the [Order Card](Exports) can render a blend's countries individually rather than just one.
- **Species** — a constrained dropdown (unset / Arabica / Robusta / Liberica / Blend), separate from Variety. Existing beans whose Variety field used to hold "Arabica"/"Robusta"/"Blend" were migrated into this field automatically on first boot after the update
- **Category** — a two-option dropdown (Normal / Speciality, defaults to Normal), manual-entry only with no auto-classification — lets you group everyday vs. unusual/high-end beans. Exposed on `GET /api/orders/active-beans` and `GET /api/library/beans-info` so the [Order Card](Exports) can group its bean list by category (since v2.18.0)
- **Variety** — free text with suggestions (now cultivars only — Geisha, Bourbon, Typica, Caturra, SL28, …; species like Arabica/Robusta/Blend live in the new Species field instead)
- **Processing** — free text with suggestions (Washed, Natural, Honey, Anaerobic, …)
- **Tasting notes** — a chips input (Enter/comma adds a tag, ✕ removes one); imports fill it automatically, and it feeds the [flavor wheel](#coffee-flavor-wheel)
- **Notes** — free text, stays for your own personal remarks
- **Roast profile** — espresso / filter / omni, shown as a small badge; imported from shop tags where available
- **Growing region** — free text (e.g. "Sidama, Bensa"); resolved server-side to map coordinates via Nominatim (see [Analytics](Analytics) → Coffee World Map)
- **Product image** — downloaded once from the shop on import, shown as a thumbnail on the card and large in the flavor wheel; click the thumbnail to open it fullscreen in the same lightbox used for shot photos (since v2.9.0)
- **Altitude (m)**, **importer**, **harvest**, **price (€)**, **producer**, **certification** — optional fields, only shown on the card when set
- **Brew recommendation** — temperature (°C), ratio (free text, e.g. "1:2.2"), time (s) and a short note; manual-only, shown only when at least one is set. No import source provides this as structured data — checked kaffeebraun.com, hoppenworth-ploch.de and elbgold.com, and elbgold only links to a generic (not per-bean) brew guide page
- **Decaf** flag
- **Robust consumption matching (v2.12.2)** — shots are matched to the bean they were brewed with via a stable internal `beanId`, not just the free-text coffee name, so consumption/stats keep tracking correctly even if you delete a bean and reimport it under the same name later. Existing shots are backfilled automatically; a shot whose original bean was genuinely deleted still falls back to name matching.
- **Bag/batch tracking** — roast date + initial weight per bag; consumption is tracked per active bag and totalled across all bags. Each bag can also carry an optional **batch/lot number** ("Chargennummer") — roasters assign one per production run, and it can differ between bags of the same bean bought at different times, so it lives on the bag rather than the bean. Editable in the bean form (synced to the active bag, same as roast date/stock) and in the "+ New bag" form; shown in the bag history list. Manual entry only — no import source provides it.
- **Frozen portion tracking (v2.14.0, refined in v2.15.0/v2.15.1)** — freeze one or more dated, weighed portions out of the active bag (grams + a count), e.g. vacuum-sealed single doses; the freeze date can be entered retroactively instead of always being "now". Freezing a portion doesn't touch the bag's stock — nothing is consumed. The bag's own **roast freshness badge** always reflects plain, real time-since-roast and is never discounted by freezing (v2.15.1 — earlier it wrongly subtracted the frozen time from the whole bag's badge, understating the age of coffee that was never frozen). Instead, each frozen portion tracks its own effective age in its own tooltip: it accrues normally until frozen, holds flat while frozen, and resumes once thawed. Thawing (v2.15.0: one portion at a time from a multi-portion batch, kept in the bag's history, not deleted) resumes that portion's aging from that point on. A portion's count/weight/freeze date can be corrected afterward if it was logged wrong. Frozen badges show the freeze year plus remaining/total count, plus (**since v2.35.0**) a colored **paused-age badge** for that portion's own effective age — separate from and never discounting the bag's own freshness badge, so a portion on ice no longer looks like it's aging at the same rate as the rest of the bag. **Shots can record which portion was used (v2.17.0)** — see [Usage](Usage#frozen-portion-on-a-shot); saving that choice automatically decrements the portion's remaining count here, reversed if the choice changes.
- **Several bags per bean (v3.3.0)** — a bean can hold several bags at once as a queue: the current bag, a list of upcoming full bags that you can reorder by dragging (**Reorder (drag)** handle), and past bags, each with its own stock. A bag can be marked as empty (**Mark as empty**) and its stock adjusted (**Adjust stock**); the bean's totals add up across all bags.

Saved beans appear as autocomplete suggestions in the **Coffee / Bean** annotation field. Selecting a matching entry auto-fills the roast date if the field is empty.

Clicking a bean's name on its card also filters the shot-history sidebar down to just that bean's shots (combined with the sidebar's own text search), with a clearable indicator above the list — an easy way to jump from the library straight into that bean's own shot history.

Beans with at least one rated shot show a **star rating** on the card — purely computed as the average of that bean's shot ratings (joined by name, case-insensitive); there is no manual rating field.

When there's enough shot history, a bean's card also shows its **best grinder + grind-setting combo** (e.g. "Best combo: Niche Zero @ 18 · Ø score 92") — computed by grouping the bean's shots by grinder and grind setting (rounded to the nearest 0.5) and averaging the shot score per group. A group needs at least 3 shots before it's shown, to keep the average from being noisy; only the single best combo is surfaced per bean.

## Shelf and bean sheet

![Bean detail sheet with bags, stock and actions](images/bean-sheet.png)

The bean tab is one **shelf**:

- Every bean stands as a tile with its bag photo, a stock bar for the open bag and — when more full bags wait behind it — a stack of bags with a **+N full** note. Beans you are drinking (an opened bag with stock left) come first and carry an **open** badge; the rest of your stock follows under **Stock**. Frozen portions are shown with a snowflake and their grams, and a frozen bean hangs icicles under its bag.
- Beans that are used up (nothing left and nothing in the freezer) or archived tidy themselves into a collapsed **Empty & archive** section, archived ones tagged **Archived**.
- The toolbar above the shelf has a search field (**Bean, roaster, origin**), filter chips for all beans, espresso, filter (which includes omni roasts) and decaf, a sort selector (**Recently roasted**, **Name**, **Most left**) and a switch between **Shelf** and **List** (a compact list instead of photo tiles). The view, filter and sort you choose follow you across devices.
- If the bean was imported from a shop page, **Reorder** in its stock line opens that page.

Tapping a bean opens its **detail sheet**: photo, origin, name, badges and stock at the top, then the buttons **Shot log** (filters the shot history to this bean), **New bag** and **Freeze**, and a **More actions** menu (⋯) with Edit, Create profile from this bean, Guided dial-in, QR code, Archive/Restore and Delete. Below that sit the bean's full card with its bags and details, and the flavor wheel in the **Aromas** section: a small wheel marks the bean's notes, and tapping it opens the large wheel full screen on the full overview with readable labels and a legend. On a phone the sheet closes with a swipe down; on desktop it fits the window with the header always visible.

**Archive** replaces the eye toggle described under *Enable/disable a bean* below: an archived bean moves to the archive section instead of being hidden, and **Restore** puts it back on the shelf.

Adding a bean happens in the sheet **New bean**, with the photo on top and **Save** always in reach. Editing an existing bean, grinder, basket, puck screen or recipe has no Save button: each change is saved by itself, and the form shows whether it was saved or could not be saved. A photo can be added right when you create the bean. **Save and add bag** saves the bean and opens the bag form. Bean photos are cropped to the bag's 3:4 shape. Saving a new coffee asks for its bag straight away, with the roast date filled in. Saved photos can be re-cropped at any time; GLP keeps the original.

### Photo as sticker

In the bean form, **Cut out as sticker** turns the bean's photo into a transparent sticker that stands on the shelf without a background. The cut-out runs entirely in your browser with two small models that ship with the app, so nothing leaves your network; a progress bar shows the current step (**Step n of 3**), and the first cut-out takes longer than later ones. The editor lets you touch up the result with **Add** and **Remove** brushes (**Brush size**, **Undo**, **Start over**), compare with the **Original**, pinch to zoom and **Fit**; **Use sticker** replaces the stored photo. If a photo can't be cut out you can still use it as it is. Shop product photos on a plain or transparent background are cut out cleanly because the bag is found first and only that part is sent to the models.

Frozen beans, the flat accent colours and the theme-aware badges are part of the same calmer look.

## Comparing two beans (v3.9.0)

**Compare** in a bean's ⋯ menu puts that bean next to a second one you pick from the library (the entry appears once the library holds two beans). The comparison opens inside the library: Back returns to the first bean's sheet, the button in the top bar swaps the two sides, and tapping the right bean's photo picks a different bean. At the top it says which bean works better for you and why (for example the same grinder and fewer shots until a good one), with the difference in average score as the big number; while either bean has fewer than 3 scored shots it says so instead of naming a winner. Below, rows compare the two beans: **Results** (average score, best shot, rating, number of shots, most common taste tag), **Dial-in** on the grinder both beans were used with most (best grind setting, average dose and yield, typical shot time, shots until the first one scoring 80 or more), **Aromas** (both flavor wheels, with the aromas they share highlighted and counted) and **Bean** (origin, roast age of the current bag, price per shot from the bag's price per gram and the average dose, grams left). A small dot marks the better value in rows where one value is better. Shots with more than one bean are left out, as in the other per-bean figures.

## Enable/disable a bean

Each bean card has an eye/eye-off toggle next to edit and delete. Disabling a bean is different from deleting it: a disabled bean stays fully visible on the card, keeps its stock, shot history and all fields editable — it's just removed from the bean picker used by the order card and any other "pick a bean to order/log" list. Use it to temporarily hide a bean you're out of stock on, discontinued, or not currently offering, without losing its data or breaking past shots that reference it (shot history always keeps showing the bean it was brewed with, regardless of enabled state). Deleting a bean, by contrast, removes it entirely. Beans default to enabled — nothing changes for existing beans until you toggle one off. **Since v2.36.0**, the same happens automatically based on stock: a bean with **zero remaining stock** is also hidden from the shot-annotation bean picker, without needing to be manually disabled.

## Coffee flavor wheel

Any bean with tasting-note tags shows a 🎡 button. It opens a sunburst chart of the coffee flavor hierarchy — the category structure follows the SCA/WCR *Coffee Taster's Flavor Wheel* (2016); this is GLP's own derived data, translated into all 6 UI languages (DE, EN, IT, FR, ES, NL), not the original artwork. The bean's flavor tags are matched against the wheel (exact label in any of the 6 languages → a German alias table for compound/colloquial terms → word-boundary text containment, diacritics-insensitive). Only the matched path — the bean's actual flavors plus their parent categories — is shown large, fully colored and labeled; everything else stays a narrow, muted, unlabeled sliver, keeping the full wheel visible for context without competing with the actual matches for attention. Matched segments render in the real official SCA/WCR poster colors (not procedurally generated hues), with a glowing white border so they stand out against the muted rest of the wheel. Top-category labels sit horizontally inside their own wedge; matched mid/outer-ring labels are rotated to follow their wedge's own spoke (ECharts' native radial label placement), just like the printed poster's outer rings — since only matched flavors are ever labeled, there's no density problem to manage no matter how many flavors match at once. Unmatched flavors are listed as plain chips below the chart so nothing is silently dropped. The wheel modal never scrolls — it always fits the screen — and closes via the ✕ or by tapping outside it.

Tap or click any wedge with sub-flavors to zoom into it — the whole circle fills with that branch, giving matched labels real room to read — and use the breadcrumb bar above the chart to jump back to any ancestor. Both work identically on touch and with a mouse. If a bean's matched flavors all fall under a single branch (the common case), the wheel opens already zoomed there instead of the full 9-category overview.

![Interactive flavor wheel for a bean](images/flavor-wheel.png)

## URL import

Click **🔗 URL** next to "Add Bean" and paste a product URL. Three shops have dedicated, most-complete parsers built in:

| Shop | Data source | Notes |
|---|---|---|
| [kaffeebraun.com](https://kaffeebraun.com) | Server-side HTML scrape | Name, roaster ("Kaffee Braun"), flavor tags, origin (mapped when unambiguous), processing, roast level. |
| [hoppenworth-ploch.de](https://hoppenworth-ploch.de) | Shopify product JSON | Structured "Auf einen Blick" block — flavors, origin (from the title), region, variety, processing, roast profile (from Espresso/Filter tags), decaf, importer, harvest, altitude, price, image. Most complete import source. |
| [elbgold.com](https://elbgold.com) | Shopify product JSON | No spec table — free German prose, so extraction is **best-effort**: flavors from a "Noten von …" sentence, region from a "Herkunft – …" heading, origin from a single-match country scan of the whole description (blends stay unmapped), roast profile from tags, decaf from the title, altitude from prose, price from the shop's price field. Always review the pre-filled form before saving. |

**Any other shop now works too.** Paste a URL from any roaster and a generic fallback chain runs automatically: (1) the Shopify product-JSON endpoint (`<url>/products/<handle>.js`), which every Shopify storefront exposes — reuses the same variant/price extraction as the built-ins; (2) `application/ld+json` `Product` markup, if the page ships it; (3) `og:title` / `og:image` / `og:description` meta tags as a last resort, with the same flavor-keyword and origin-country extraction run on whatever text is found. That last tier now also reads roaster name and price from `og:site_name`/`og:price:amount` tags, and — if the description text is too thin to yield anything useful — falls back to scanning the visible page body text for origin/flavor keywords instead of giving up. The import result shows which method produced the data — treat anything other than a dedicated built-in parser as a starting point to double-check before saving, since generic extraction is inherently best-effort.

**Since v2.7.0, the generic Shopify tier also enriches from the product page's HTML.** Some Shopify themes only render process/variety/producer/region/origin/elevation/roast-type and a brew guide into the page markup, not the `.js` JSON — verified live against sproutcoffeeroasters.art. When the JSON leaves those fields empty, a bounded, SSRF-checked second fetch of the product page scrapes accordion label:value lines, the tasting-notes subtitle and any brew-guide recipe block into the bean's notes, only filling gaps and never overwriting a value the JSON already provided. `roastType` is also now derived from the JSON's own options/tags, and elevation parsing recognizes plain-digit/MASL shapes alongside the existing German thousands-dot format.

**v2.8.0 rounds out this same importer**, ground-truthed against a real re-import of sproutcoffeeroasters.art/products/flower-power: the brew guide's Temp/Time/Ratio lines now also map into the bean's structured **brew recommendation** fields (temperature/ratio/time, midpoint-resolved for ranges) rather than only landing in free-text notes; the **roaster name** prefers a real name (`og:site_name` or a header-logo `alt` attribute) over the bare shop hostname; the **producer** field, previously parsed but silently dropped before reaching the import dialog, is now applied; text extraction inserts line breaks at `<br>`/`<p>`/`<div>`/`<li>`/heading/`<tr>` boundaries so adjacent HTML blocks (e.g. "Espresso" next to "In: 19.7g" next to "Out: 48g") no longer silently run together into one unreadable line; and the downloaded product image is now accepted up to **4 MB** (previously capped at 1.5 MB, which was silently dropping some real Shopify photos).

**v2.12.0: multi-recipe Brew Guides can import the extra recipes too.** Some roasters' Brew Guide accordion lists more than one recipe (e.g. "Espresso" and "Milky Espresso") — previously only the first was kept, for the bean's own brew recommendation fields, and every other block was silently discarded. The import dialog now shows each discarded block as an opt-in checkbox (checked by default, e.g. "Also import as recipe: Milky Espresso"); saving the bean also creates a matching entry in the Recipes tab below (dose, yield, time, water temperature, linked to the bean) for whichever stay checked. Pour-Over-style guides with a different field layout aren't parsed by this yet.

Click the gear icon next to **🔗 URL** to open **import settings**: disable any of the 3 built-in parsers individually, or add your own known-good Shopify shop domains so they get the structured Shopify-JSON path instead of falling all the way through to the generic chain.

Imported beans show a small **"Imported from \<shop\> · date"** line on the card so you always know where the data came from and when. If the imported bean's source URL, or its name + roaster, matches a bean already in your library, a non-blocking **"⚠ May already be in your library"** warning appears next to the import — you can still save (e.g. for a new bag of the same bean).

## Grinders

Store grinder names for quick selection in the **Grinder** annotation field and in the Guided Dial-In Wizard's grinder dropdown, plus:
- **Burr type** — free text with suggestions (Conical steel/ceramic, Flat steel/ceramic)
- **Purchase date** — free text, same convention as the bean roast date
- **Photo** — direct upload from your device (there's no URL import for grinders like beans have), with a zoom/pan crop step before the photo is saved (same crop editor as shot/bean photos); validated against the same content-type whitelist and size cap as bean images; click the thumbnail to open it fullscreen in the same lightbox used for shot/bean photos (since v2.9.0)
- **Burr wear** — a "🔩 N shots · X g since last burr swap" line, tracked independently from the calendar/shot-count-based cleaning schedule in [Maintenance](Features#maintenance-tracker) since burrs dull with cumulative throughput, not time. A "Burrs replaced" button resets the counter.

### Grind scale (v3.10.0)
A grinder can have a **grind scale**: stepped, stepless or **dial**. A dial scale fits grinders that read in parts, such as number and ticks (`8.3`, in between `8.2,5`), rotation.number.click (`1.2.3`) or number plus letter (`12E`). The grinder form shows only the fields of the chosen scale, a **Common layout** picker fills them for the usual layouts, and an example line shows how settings are written. Grind advice and the guided dial-in count in the dial's smallest step.

## Baskets & Puck Screens

Two further Library tabs catalogue your basket and puck-screen inventory, laid out the same list-plus-edit/delete-plus-photo way Grinders are:
- **Baskets** — a **wall type** (Solid / Precision / Dual-wall) and a **shape** (Round / D-shape), both constrained dropdowns, plus a directly-uploaded photo (same crop editor and lightbox as bean/grinder photos).
- **Puck Screens** — a **thickness** (constrained dropdown), plus a directly-uploaded photo.

Either can be linked to a shot from the shot annotation panel, right next to the bean picker — the same ID-based linkage beans already use, so renaming a basket or puck screen later updates every shot that references it. Once linked, the basket/puck-screen shows up on the shot's recipe card chip, in CSV export and in `.shot` label export.

## Machine profile editor

A **Profiles** tab lists the brew profiles stored on the machine, with edit/delete. On a multi-machine install (v2.2.0+), this tab shows the **active topbar machine's own profiles** and switches immediately when you change machines — earlier versions always showed the default machine's profiles regardless of the switcher. A full visual phase editor lets you build a profile's name, water temperature, recipe (dose/yield/ratio) and phases — each with a type (Flow/Pressure/Manual), target curve, restriction and stop conditions — with a live preview chart, then send it directly to the machine over its WebSocket API (the machine has no REST endpoint for writing profiles). A "🎛 Create profile" button on a bean card pre-fills a suggestion derived from that bean's decaf/process/roast attributes, reusing one proven 4-phase structure (adaptive preinfusion → bloom → pressure ramp → declining-flow finish) rather than inventing a new one per bean.

## Guided Dial-In wizard

A 🎯 button on a bean card (or the Dial-in tab) opens a step-by-step wizard that walks through the dial-in loop — set grind, pull a shot, get a concrete next-grind suggestion, repeat — until the shot converges. See [Features](Features#guided-dial-in-wizard) for the full algorithm description.

The beans, grinders, baskets, puck screens and recipes stored here are what the Live view's **Set up shot** panel offers before you pull (v3.3.0): pick bean, dose, grinder, grind setting, basket, puck screen and recipe, and they are saved to the shot automatically.

## Storage

The library is stored in the SQLite database (`/data/glp.db`, `library` table) and persists across app updates and restarts. Bean images live at `/data/bean-images/<bean-id>.<ext>`.

## Field limits (server-side)

| Field | Max length / range |
|---|---|
| Name, roaster, importer, producer, certification | 200 characters |
| Roast date | 10 characters |
| Notes | 1000 characters |
| Region, variety, process | 200 characters |
| Flavor tags | 20 tags × 50 characters, deduped |
| Harvest | 50 characters |
| Altitude | 0–3000 m |
| Price | 0–500 € |
| Bean image | 1.5 MB, JPEG/PNG/WebP/GIF only, from an allowlisted shop host |
| Brew temperature | 80–100 °C |
| Brew ratio | 20 characters |
| Brew time | 5–300 s |
| Brew note | 300 characters |
| Grinder burr type | 200 characters |
| Grinder purchase date | 10 characters |
| Grinder image | 1.5 MB, JPEG/PNG/WebP/GIF only, direct upload from your device |
| Basket wall type, shape | constrained dropdown |
| Basket image | 1.5 MB, JPEG/PNG/WebP/GIF only, direct upload from your device |
| Puck screen thickness | constrained dropdown |
| Puck screen image | 1.5 MB, JPEG/PNG/WebP/GIF only, direct upload from your device |
