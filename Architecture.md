> **Language:** **English** | [Deutsch](Architecture-de)

# Architecture — how the four GLP components work together

The GLP (Gaggiuino Local Profiler) ecosystem consists of four independent components that build on each other.

## Overview


The ecosystem at a glance (same diagram as in the README):

```mermaid
%%{init: {"flowchart": {"curve": "step", "nodeSpacing": 40, "rankSpacing": 60}}}%%
flowchart LR
  GGU["Gaggiuino controller"]
  GM["GaggiMate controller"]
  APP["GLP App<br/>Go, port 8099<br/>SQLite /data/glp.db"]
  BR["Browser"]
  HA["HA sensors & automations"]
  subgraph INTG["GLP HA Integration"]
    INT["Integration core"]
    SC["GLP Shot Card"]
    OC["GLP Order Card"]
  end
  GGU -->|"REST /api/shots, /api/system/status, WebSocket or MQTT"| APP
  GM -->|"WebSocket ws://host/ws, /api/history/*.slog"| APP
  BR -->|"HA Ingress"| APP
  INT -->|"port 8099"| APP
  INT -->|"sensors / attributes"| SC
  INT -->|"sensors / attributes"| OC
  SC -->|"/api/glp/* proxy"| INT
  OC -->|"/api/glp/* proxy (default)"| INT
  OC -.->|"port 8099 (only with glp_url)"| APP
  INT -->|"sensors / automations"| HA

  classDef toneBlue fill:#dbeafe,stroke:#2563eb,stroke-width:1.5px,color:#172554
  classDef toneIndigo fill:#e0e7ff,stroke:#4f46e5,stroke-width:1.5px,color:#312e81
  classDef toneAmber fill:#fef3c7,stroke:#d97706,stroke-width:1.5px,color:#78350f
  classDef toneMint fill:#dcfce7,stroke:#16a34a,stroke-width:1.5px,color:#14532d
  classDef toneRose fill:#ffe4e6,stroke:#e11d48,stroke-width:1.5px,color:#881337
  classDef toneTeal fill:#ccfbf1,stroke:#0f766e,stroke-width:1.5px,color:#134e4a
  classDef toneNeutral fill:#f8fafc,stroke:#334155,stroke-width:1.5px,color:#0f172a
  class APP toneIndigo
  class GGU,GM toneAmber
  class INT,SC,OC,HA toneTeal
  class BR toneBlue
  style INTG fill:#f8fafc10,stroke:#94a3b8
```

### Inside the app

```mermaid
%%{init: {"flowchart": {"curve": "step", "nodeSpacing": 40, "rankSpacing": 60}}}%%
flowchart TB
  USER(("Home Assistant user"))
  MACHINE(("Gaggiuino / GaggiMate"))
  HASVC(("Home Assistant"))
  ROAST(("Roaster web shops"))
  BROKER(("MQTT broker"))

  subgraph DASH["Dashboard"]
    SPA["SPA<br/>[public-src]"]
    LIVE["Live updates<br/>[sse.ts]"]
  end

  subgraph APP["Application"]
    API["REST API<br/>[cmd/server + handlers]"]
    SSE["Event stream<br/>[internal/sse]"]
    BACKUP["Backup & Restore<br/>[internal/backup]"]
    DB[("SQLite<br/>[internal/db]")]
  end

  subgraph CONN["Machine Connectivity"]
    POLL["Poller & Shot Sync<br/>[internal/system]"]
    MACH["Machine Registry & Adapters<br/>[internal/machines]"]
    MQTT["MQTT Transport<br/>[internal/mqtt]"]
  end

  subgraph SHOTDATA["Shot Data"]
    SHOTS["Shots<br/>[internal/shots]"]
  end

  subgraph COFFEE["Coffee Operations"]
    LIB["Coffee Library<br/>[internal/library]"]
    IMP["Bean Import<br/>[internal/importer]"]
    ORD["Orders<br/>[internal/orders]"]
    MAINT["Maintenance & Achievements<br/>[internal/maintenance, internal/achievements]"]
  end

  subgraph PLATFORM["Platform"]
    HA["HA Supervisor client<br/>[internal/ha]"]
    NET["Outbound guard<br/>[internal/netguard]"]
  end

  USER -->|"opens via HA Ingress"| SPA
  SPA -->|"HTTP"| API
  SSE -->|"push"| LIVE
  LIVE --> SPA
  API -->|"routes"| SHOTS
  API -->|"routes"| LIB
  API -->|"routes"| ORD
  API -->|"routes"| MAINT
  API -->|"routes"| BACKUP
  API -->|"routes"| MACH
  POLL -->|"polls"| MACH
  MACH -->|"HTTP / WebSocket"| MACHINE
  MQTT -.->|"subscribes"| BROKER
  BROKER -.->|"publishes"| MACHINE
  POLL -->|"syncs shots"| SHOTS
  POLL -->|"live state"| SSE
  MQTT -->|"live data"| POLL
  IMP -->|"fetch"| NET
  NET -.->|"HTTPS"| ROAST
  ORD -->|"notify"| HA
  POLL -->|"switch / sensors"| HA
  HA -.->|"Supervisor API"| HASVC
  SHOTS -->|"read / write"| DB
  LIB --> DB
  ORD --> DB
  MAINT --> DB
  BACKUP --> DB
  MACH --> DB

  classDef toneBlue fill:#dbeafe,stroke:#2563eb,stroke-width:1.5px,color:#172554
  classDef toneIndigo fill:#e0e7ff,stroke:#4f46e5,stroke-width:1.5px,color:#312e81
  classDef toneAmber fill:#fef3c7,stroke:#d97706,stroke-width:1.5px,color:#78350f
  classDef toneMint fill:#dcfce7,stroke:#16a34a,stroke-width:1.5px,color:#14532d
  classDef toneRose fill:#ffe4e6,stroke:#e11d48,stroke-width:1.5px,color:#881337
  classDef toneTeal fill:#ccfbf1,stroke:#0f766e,stroke-width:1.5px,color:#134e4a
  classDef toneNeutral fill:#f8fafc,stroke:#334155,stroke-width:1.5px,color:#0f172a
  class USER,SPA,LIVE toneBlue
  class API,SSE,BACKUP,DB toneIndigo
  class POLL,MACH,MQTT,MACHINE,BROKER toneAmber
  class SHOTS toneMint
  class LIB,IMP,ORD,MAINT,ROAST toneRose
  class HA,NET,HASVC toneTeal
  style DASH fill:#f8fafc10,stroke:#94a3b8
  style APP fill:#f8fafc10,stroke:#94a3b8
  style CONN fill:#f8fafc10,stroke:#94a3b8
  style SHOTDATA fill:#f8fafc10,stroke:#94a3b8
  style COFFEE fill:#f8fafc10,stroke:#94a3b8
  style PLATFORM fill:#f8fafc10,stroke:#94a3b8
```

### Detailed data flow

Endpoints, authentication and proxy paths in detail:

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
  │       Go server, port 8099        │  ◄─ HA Ingress (browser,
  │     stores shots + orders          │     authenticated) — the add-on's
  │     REST API + web UI              │     own web UI, unrelated to the cards
  └───┬────────────────────────────┬───┘
      │  ▲                         │  ▲
      │  │ polls (port 8099,       │  │ direct-URL mode only
      │  │ X-GLP-Token):           │  │ (glp_url set):
      │  │ /api/status, /shots.json│  │ Order Card → port 8099
      │  │ /api/preheat, /orders/* │  │ direct, X-GLP-Token header
      │  │ + push (v1.30.0):       │  │
      │  │ GET /api/events (SSE)   │  │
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

The central piece. Since v3.0.0 the add-on runs a **Go backend** (the Node.js/Express implementation it replaced was removed from the repository, archived at tag `archive/node-backend-final`); behaviour and the on-disk SQLite database are unchanged. It syncs shot history from the Gaggiuino machine, stores it locally, and serves:

- A **web UI** accessible via HA Ingress (the ☕ panel in the HA sidebar) — authenticated by HA
- A **REST API** on port 8099 consumed by the integration and both cards, including the coffee-order queue used by the Order Card

The add-on also polls the machine's live status every second during a brew, accumulates datapoints, and saves the shot automatically once brewing stops — that per-second REST poll is what drives brew detection and shot recording; the WebSocket/MQTT live transports (see [Live data](#live-data-websocket-sse-and-mqtt) below) only supply fresher point-in-time values for the live display on top of it. It also manages any additional configured machines (see [Multi-machine](#multi-machine) below).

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

Since v1.30.0, the `Brewing` binary sensor is driven primarily by the add-on's SSE push rather than the 2 s REST poll it used before — see [Live data](#live-data-websocket-sse-and-mqtt) below.

The integration also runs a REST proxy (`/api/glp/orders/*`, `/api/glp/shots/*`, `/api/glp/library/beans-info`) that the Lovelace Card always uses for its orders/bean data, and that the Order Card uses in zero-config mode (see below) instead of talking to the add-on directly. Each proxied sub-path is checked per HTTP method against a fixed allowlist derived from the real call sites in both cards; requests outside it are rejected with 400 before ever reaching the add-on (path-traversal fix, #65, shipped in v1.22.2).

## GLP Order Card

**Repo:** [mxkissnr/glp-order-card](https://github.com/mxkissnr/glp-order-card) · Install via HACS

A custom Lovelace card for placing coffee orders against the queue the add-on manages — customers browse the menu and submit an order; baristas act on it from the Lovelace Card or the add-on's own UI. It talks to the add-on's REST API via `_fetch()`, choosing the path based on whether `glp_url` is configured:

- **Zero-config** (no `glp_url` set): requests go through the HA Integration's `/api/glp/*` proxy, authenticated with the browser's existing HA session (`hass.fetchWithAuth`) — no separate GLP token needed.
- **Direct-URL mode** (`glp_url` set): requests go straight to the add-on on port 8099, authenticated with the `X-GLP-Token` header (obtained from `/api/token`, or configured explicitly via `glp_token` since that endpoint only serves Supervisor-originating or already-authenticated callers).

## GLP Lovelace Card

**Repo:** [mxkissnr/glp-lovelace-card](https://github.com/mxkissnr/glp-lovelace-card) · Install via HACS

A custom Lovelace card showing machine status, last shot summary, preheat progress and a power button. It never calls the add-on's REST API directly — machine status, shot data and preheat progress all come from the HA sensors the integration creates (it reads `switch_entity` from the `machine_status` sensor attribute). For its orders tab and bean info it uses the HA Integration's `/api/glp/*` proxy via `hass.fetchWithAuth`, the same as the Order Card's zero-config mode. The `glp_url` option, if set, is only used to render an "Open GLP ↗" link — it does not change how the card fetches data.

## Multi-machine

Since v2.0.0 (#317), one add-on instance can manage more than one physical machine. **Settings → Machines** is backed by a SQLite `machines` table (`lib/machines/registry.js`) — id, display name, `type` (`gaggiuino` or `gaggimate`), host, switch entity, theme. The first machine is auto-seeded from the add-on's legacy `machine_host`/`switch_entity` options on first run, so existing single-machine installs upgrade with zero manual steps.

Each machine type has its own adapter under `lib/machines/` (`gaggiuino/adapter.js`, `gaggimate/adapter.js`) behind a shared async interface (`getStatus`, `getShot`, `listProfiles`, `capabilities`, …, documented in `adapter-base.js`); `lib/machines/index.js`'s `getAdapter(machine)` dispatches on `machine.type`. Gaggiuino has full support; GaggiMate is a from-scratch client against GaggiMate's own published WebSocket/file-format protocol, marked **experimental** (read-only profile editing, no brew-start, not yet verified against real hardware) — see [Compatibility](Compatibility) for the full comparison.

Shots from any non-default machine get a synthetic id (`machineId × 10,000,000 + nativeId`), so ids never collide with the default machine's untouched native numbering without needing a schema change. Per-machine live/preheat runtime state lives in its own `MachineRuntimeState` instance (`lib/machine-runtime-state.js`), keyed by machine id — a hard rule in this repo's `CLAUDE.md` after the same "shared scalar instead of a per-machine map" bug class shipped three times (sync-progress toasts, live shot counters). Shot sync runs for every registered machine; Shots/Analytics/Orders are machine-scoped via a topbar switcher. Live telemetry (the WebSocket/MQTT push described below, and preheat tracking) stays **default-machine-only** — a documented limitation, not a bug.

On the integration side, `coordinator.py` exposes the registry itself as a `machines` attribute on the `machine_status` sensor (mirroring the add-on's own `GET /api/status` "machines" array, #47) — this is what the Lovelace and Order cards' machine switchers read.

## Live data: WebSocket, SSE, and MQTT

The Overview diagram above shows the REST/polling backbone the ecosystem started with; three push-based paths sit alongside it.

**Add-on → machine.** The add-on opens a persistent WebSocket session per machine (`lib/gaggiuino-live-client.js`) to receive the Gaggiuino's unsolicited `sensor_snap`/`sys_state` protobuf pushes, decodes them, and caches the latest values (reconnects every 3 s on drop; a cached value older than 15 s reads as unavailable rather than stale). Since v2.27.0, **MQTT is an opt-in alternative** (`lib/gaggiuino-mqtt-client.js`, #598): instead of a WebSocket, the add-on subscribes to the topics the Gaggiuino's own built-in MQTT client already publishes (`<prefix>/sensors`, `<prefix>/system`, …) and normalizes the payload into the same field shape the WebSocket path produces, so nothing downstream (`lib/machine-state.js`'s `deriveMachineState()`) needs to know which transport is active — `lib/live-transport.js` is the dispatch seam. Broker connection details are auto-discovered from HA Supervisor's `/services/mqtt` (`lib/mqtt-discovery.js`, requires `services: [mqtt:want]` in `config.yaml`) or entered manually as a fallback. WebSocket stays the default transport; MQTT only ever applies to the **default machine** — additional machines in a multi-machine setup always keep their own WebSocket session, since one broker/topic prefix is scoped to a single physical unit.

**Add-on → browser and integration.** A single multiplexed SSE endpoint, `GET /api/events` (`routes/sse.js`, backed by `lib/events.js`'s event bus), pushes four event types — `sync-progress`, `sync-complete`, `live-snapshot`, `preheat-update` — over one connection. Since v2.32.0 the add-on's own frontend (`public-src/sse.js`) uses it for the Live tab's telemetry chart, the preheat/ready badge and the sidebar's shot counter, falling back to polling for the session if the stream can't be established. Since v1.30.0, the **HA Integration's `GlpLiveCoordinator`** (`live_coordinator.py`) consumes the same stream instead of only polling `GET /api/live/data` every 2 s: `async_sse_loop()` runs as a background task for the life of the config entry and calls `async_set_updated_data()` directly on every `live-snapshot` event, reconnecting on any drop with capped exponential backoff (1 s, doubling, capped at 30 s). The 2 s REST poll stays as a fallback safety net — a no-op while the stream looks healthy, only actually re-fetching once no SSE event has arrived within the last 5 s. The other two coordinators, `GlpDataCoordinator` (60 s) and `GlpMachineCoordinator` (5 s), are unaffected and stay REST-polling — see the integration repo's `CLAUDE.md` for the full three-coordinator table.

## Standalone Docker deployment

Since #715, the add-on is also published as a plain multi-arch Docker image (`ghcr.io/mxkissnr/gaggiuino-local-profiler/{arch}`), independent of Home Assistant OS/Supervisor — the path for **HA Container**, **HA Core**, and any Docker-based NAS running its own separate HA Container instance (Unraid, TrueNAS SCALE, Synology, …). A `docker-compose.standalone.yml` is provided.

Two things the Supervisor normally provides for free — the add-on's Configuration page and a Supervisor token for talking back to HA — don't exist outside HA OS, so the standalone image falls back to environment variables for both (`MACHINE_URL`, `GLP_SYNC_INTERVAL`, `GLP_HA_URL`+`GLP_HA_TOKEN`, …), all optional. If a `options.json` bind-mount exists (e.g. left over from an earlier Supervisor install), it still wins over the env vars — same [Multi-machine](#multi-machine) config-ownership rule applies regardless of deployment mode. Ingress and MQTT auto-discovery are Supervisor-only and have no standalone equivalent; everything else (machine config, backup/restore, HA auto-sync via a long-lived token, the HA Integration's zero-config mode) works identically once `GLP_HA_URL`/`GLP_HA_TOKEN` or a manually-entered GLP URL replace what the Supervisor would otherwise wire up automatically. See [Standalone Docker Installation](https://github.com/mxkissnr/gaggiuino-local-profiler/blob/main/gaggiuino-local-profiler/DOCS.md#standalone-docker-installation) in DOCS.md for the full env-var table and feature-parity matrix.

## API token

The add-on and the integration authenticate automatically — no configuration required in the common case. The two cards mostly ride on the integration's HA session instead of handling a GLP token themselves.

1. The add-on generates a random 64-character token at first start using `crypto.randomBytes(32)` (OS-level CSPRNG — no predictable pattern) and persists it in `/data/api_token.txt`.
2. `/api/status` is public and returns the token.
3. The browser UI and the integration read the token from `/api/status` on startup and include it as `X-GLP-Token` on all subsequent requests.
4. Requests via HA Ingress bypass the token check — HA already authenticated the user. The same applies to both cards when they go through the HA Integration's authenticated `/api/glp/*` proxy (the Lovelace Card always does this; the Order Card does it in zero-config mode, i.e. no `glp_url` set).
5. Direct-URL mode is the exception: only the Order Card can be configured this way (`glp_url` set) — it then needs a GLP token of its own (auto-fetched from `/api/token` where possible, otherwise the `glp_token` option).

To rotate the token: delete `/data/api_token.txt` and restart the add-on.
