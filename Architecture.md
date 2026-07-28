> **Language:** **English** | [Deutsch](Architecture-de)

# Architecture — how the four GLP components work together

The GLP (Gaggiuino Local Profiler) ecosystem consists of four independent components that build on each other.

## Overview

```
  Gaggiuino Machine
  └─ /api/shots          (shot history)
  └─ /api/system/status  (live brew data)
  └─ /api/system/info    (firmware version)
         │
         │  sync every N min + live polling during brew
         ▼
  ┌────────────────────────────────────┐
  │            GLP Add-on              │  ← HA add-on (this repo)
  │     Node.js server, port 8099      │  ◄─ HA Ingress (browser,
  │     stores shots + orders          │     authenticated) — the add-on's
  │     REST API + web UI              │     own web UI, unrelated to the cards
  └───┬────────────────────────────┬───┘
      │  ▲                         │  ▲
      │  │ polls (port 8099,       │  │ direct-URL mode only
      │  │ X-GLP-Token):           │  │ (glp_url set):
      │  │ /api/status, /shots.json│  │ Order Card → port 8099
      │  │ /api/preheat, /orders/* │  │ direct, X-GLP-Token header
      ▼  │                         ▼  │
┌─────────────────────────┐   ┌──────────────────────────┐
│   GLP HA Integration    │   │      GLP Order Card      │
│   (custom component)    │◄──│  customer-facing: browse │
│   creates sensors,      │   │  menu, place order       │
│   fires HA events,      │   │  zero-config mode (no    │
│   proxies /api/glp/*    │   │  glp_url) routes through │
│   (allowlisted, #65,    │   │  the Integration proxy   │
│   v1.22.2) for both     │   └───────────────────────────┘
│   cards' order/bean     │                 ▲
│   calls                 │                 │  /api/glp/* proxy
└──────────┬───────────────┘                │  (hass.fetchWithAuth)
           │  sensor attrs                  │
           │  (switch_entity from           │
           │  machine_status)               │
           ▼                                │
  ┌─────────────────────────┐               │
  │    GLP Lovelace Card    ├───────────────┘
  │    (custom card)        │  orders tab + bean info,
  │    reads switch_entity  │  same proxy — never calls
  │    from machine_status  │  the add-on directly
  └─────────────────────────┘
```

## GLP Add-on

**Repo:** [mxkissnr/gaggiuino-local-profiler](https://github.com/mxkissnr/gaggiuino-local-profiler)

The central piece. It syncs shot history from the Gaggiuino machine, stores it locally, and serves:

- A **web UI** accessible via HA Ingress (the ☕ panel in the HA sidebar) — authenticated by HA
- A **REST API** on port 8099 consumed by the integration and both cards, including the coffee-order queue used by the Order Card

The add-on also polls the machine's live status every second during a brew, accumulates datapoints, and saves the shot automatically once brewing stops.

## GLP HA Integration

**Repo:** [mxkissnr/glp-integration](https://github.com/mxkissnr/glp-integration) · Install via HACS

Polls the add-on every 60 s (configurable) and exposes all GLP data as native HA sensors:

| Sensor | Description |
|---|---|
| `sensor.glp_shot_count` | Total number of shots stored |
| `sensor.glp_shots_today` | Shots pulled today |
| `sensor.glp_last_shot_profile` | Profile name of the last shot |
| `sensor.glp_last_shot_score` | Score (0–100) of the last shot |
| `sensor.glp_last_shot_duration` | Duration in seconds |
| `sensor.glp_last_shot_weight` | Yield in grams |
| `sensor.glp_machine_status` | `online` / `error` — also carries `switch_entity` as attribute |
| `binary_sensor.glp_preheat_ready` | `true` once preheat time has elapsed |
| `sensor.glp_preheat_remaining` | Seconds until machine is ready |

Fires a `gaggiuino_profiler_shot_completed` event after each shot — use it to trigger automations.

The integration also runs a REST proxy (`/api/glp/orders/*`, `/api/glp/shots/*`, `/api/glp/library/beans-info`) that the Lovelace Card always uses for its orders/bean data, and that the Order Card uses in zero-config mode (see below) instead of talking to the add-on directly. Each proxied sub-path is checked per HTTP method against a fixed allowlist derived from the real call sites in both cards; requests outside it are rejected with 400 before ever reaching the add-on (path-traversal fix, #65, shipped in v1.22.2).

## GLP Order Card

**Repo:** [mxkissnr/glp-order-card](https://github.com/mxkissnr/glp-order-card) · Install via HACS

A custom Lovelace card for placing coffee orders against the queue the add-on manages — customers browse the menu and submit an order; baristas act on it from the Lovelace Card or the add-on's own UI. It talks to the add-on's REST API via `_fetch()`, choosing the path based on whether `glp_url` is configured:

- **Zero-config** (no `glp_url` set): requests go through the HA Integration's `/api/glp/*` proxy, authenticated with the browser's existing HA session (`hass.fetchWithAuth`) — no separate GLP token needed.
- **Direct-URL mode** (`glp_url` set): requests go straight to the add-on on port 8099, authenticated with the `X-GLP-Token` header (obtained from `/api/token`, or configured explicitly via `glp_token` since that endpoint only serves Supervisor-originating or already-authenticated callers).

## GLP Lovelace Card

**Repo:** [mxkissnr/glp-lovelace-card](https://github.com/mxkissnr/glp-lovelace-card) · Install via HACS

A custom Lovelace card showing machine status, last shot summary, preheat progress and a power button. It never calls the add-on's REST API directly — machine status, shot data and preheat progress all come from the HA sensors the integration creates (it reads `switch_entity` from the `machine_status` sensor attribute). For its orders tab and bean info it uses the HA Integration's `/api/glp/*` proxy via `hass.fetchWithAuth`, the same as the Order Card's zero-config mode. The `glp_url` option, if set, is only used to render an "Open GLP ↗" link — it does not change how the card fetches data.

## API token

The add-on and the integration authenticate automatically — no configuration required in the common case. The two cards mostly ride on the integration's HA session instead of handling a GLP token themselves.

1. The add-on generates a random 64-character token at first start using `crypto.randomBytes(32)` (OS-level CSPRNG — no predictable pattern) and persists it in `/data/api_token.txt`.
2. `/api/status` is public and returns the token.
3. The browser UI and the integration read the token from `/api/status` on startup and include it as `X-GLP-Token` on all subsequent requests.
4. Requests via HA Ingress bypass the token check — HA already authenticated the user. The same applies to both cards when they go through the HA Integration's authenticated `/api/glp/*` proxy (the Lovelace Card always does this; the Order Card does it in zero-config mode, i.e. no `glp_url` set).
5. Direct-URL mode is the exception: only the Order Card can be configured this way (`glp_url` set) — it then needs a GLP token of its own (auto-fetched from `/api/token` where possible, otherwise the `glp_token` option).

To rotate the token: delete `/data/api_token.txt` and restart the add-on.
