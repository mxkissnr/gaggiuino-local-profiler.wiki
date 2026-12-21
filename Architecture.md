> **Language:** **English** | [Deutsch](Architecture-de)

# Architecture — how the four GLP components work together

The GLP (Gaggiuino Local Profiler) ecosystem consists of four independent components that build on each other.

## Overview


The ecosystem at a glance (same diagram as in the README):

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 30, "rankSpacing": 70}}}%%
flowchart LR
  subgraph MACHINES["Espresso machines"]
    direction TB
    GGU["Gaggiuino"]
    GM["GaggiMate"]
  end

  subgraph CLIENTS["Clients"]
    direction TB
    BR["Browser<br/>via HA Ingress"]
    AI["AI assistant<br/>MCP client"]
  end

  APP["<b>GLP App</b><br/>Go · port 8099<br/>SQLite"]

  subgraph HA["Home Assistant"]
    direction TB
    INT["GLP Integration"]
    SC["Shot Card"]
    OC["Order Card"]
    AUTO["Sensors &amp; automations"]
  end

  GGU -->|"REST · WebSocket · MQTT"| APP
  GM -->|"WebSocket"| APP
  BR --> APP
  AI -.->|"/api/mcp (opt-in)"| APP
  APP -->|"polled on :8099"| INT
  INT -->|"entities"| AUTO
  INT -->|"entities · API proxy"| SC
  INT -->|"entities · API proxy"| OC
  OC -.->|"direct with glp_url"| APP

  classDef machine fill:#fef3c7,stroke:#d97706,stroke-width:1.5px,color:#78350f
  classDef client fill:#dbeafe,stroke:#2563eb,stroke-width:1.5px,color:#172554
  classDef app fill:#e0e7ff,stroke:#4f46e5,stroke-width:2px,color:#312e81
  classDef ha fill:#ccfbf1,stroke:#0f766e,stroke-width:1.5px,color:#134e4a
  class GGU,GM machine
  class BR,AI client
  class APP app
  class INT,SC,OC,AUTO ha
  style MACHINES fill:#f8fafc10,stroke:#94a3b8
  style CLIENTS fill:#f8fafc10,stroke:#94a3b8
  style HA fill:#f8fafc10,stroke:#94a3b8
```

### Inside the app

```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 18, "rankSpacing": 45, "padding": 10}}}%%
flowchart TB
  subgraph L1["1 · Machines"]
    direction LR
    GGU["&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Gaggiuino&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;controller&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"]
    GM["&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GaggiMate&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;controller&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"]
    BRK["&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MQTT broker&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;optional&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"]
  end
  subgraph L2["2 · Connectivity"]
    direction LR
    ADP["&nbsp;&nbsp;&nbsp;Machine adapters&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;internal/machines&nbsp;&nbsp;&nbsp;"]
    MQ["&nbsp;&nbsp;&nbsp;&nbsp;MQTT transport&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;internal/mqtt&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"]
    POLL["&nbsp;&nbsp;Poller &amp; shot sync&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;internal/system&nbsp;&nbsp;&nbsp;&nbsp;"]
  end
  subgraph L3["3 · Domain & storage"]
    direction LR
    SHOTS["&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Shots&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;internal/shots&nbsp;&nbsp;&nbsp;&nbsp;"]
    LIB["&nbsp;&nbsp;&nbsp;&nbsp;Coffee library&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;internal/library&nbsp;&nbsp;&nbsp;"]
    BK["&nbsp;&nbsp;&nbsp;Backup &amp; restore&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;internal/backup&nbsp;&nbsp;&nbsp;&nbsp;"]
    MNT["&nbsp;Maintenance, badges&nbsp;&nbsp;<br/>&nbsp;internal/maintenance&nbsp;"]
    ORD["&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Orders&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;internal/orders&nbsp;&nbsp;&nbsp;&nbsp;"]
    IMP["&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Bean import&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;internal/importer&nbsp;&nbsp;&nbsp;"]
    DB[("&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;SQLite&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;internal/db&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;")]
  end
  subgraph L4["4 · Interfaces"]
    direction LR
    API["&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;REST API&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;cmd/server&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"]
    SSE["&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Event stream&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;internal/sse&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"]
    MCP["&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MCP server&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;internal/mcp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"]
    WEB["&nbsp;&nbsp;Dashboard + kiosk&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;internal/webapp&nbsp;&nbsp;&nbsp;"]
    HAC["&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;HA client&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;internal/ha&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"]
    NET["&nbsp;&nbsp;&nbsp;&nbsp;Outbound guard&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;internal/netguard&nbsp;&nbsp;&nbsp;"]
  end
  subgraph L5["5 · Consumers"]
    direction LR
    SPA["&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Dashboard&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;browser&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"]
    AI["&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;AI assistant&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MCP client&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"]
    KIO["&nbsp;&nbsp;&nbsp;&nbsp;Kiosk display&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;wall tablet&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"]
    HA["&nbsp;&nbsp;&nbsp;&nbsp;Home Assistant&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Supervisor&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"]
    RS["&nbsp;&nbsp;&nbsp;&nbsp;Roaster shops&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;web&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"]
  end

  GGU -->|"HTTP · WS"| ADP
  GM -->|"WebSocket"| ADP
  BRK -.->|"MQTT"| MQ
  ADP --> POLL
  MQ --> POLL
  POLL -->|"new shots"| SHOTS
  POLL -->|"live state"| SSE
  SHOTS --> DB
  LIB --> DB
  BK --> DB
  MNT --> DB
  ORD --> DB
  IMP --> DB
  DB --> API
  DB --> MCP
  DB --> WEB
  ORD -->|"notify"| HAC
  IMP --> NET
  API -->|"HTTP"| SPA
  SSE -->|"push"| SPA
  MCP -.->|"opt-in"| AI
  WEB --> KIO
  HAC -->|"Supervisor API"| HA
  NET -->|"HTTPS"| RS
  classDef machine fill:#fef3c7,stroke:#d97706,stroke-width:1.5px,color:#78350f
  classDef conn fill:#ffedd5,stroke:#ea580c,stroke-width:1.5px,color:#7c2d12
  classDef domain fill:#dcfce7,stroke:#16a34a,stroke-width:1.5px,color:#14532d
  classDef store fill:#f1f5f9,stroke:#475569,stroke-width:1.5px,color:#0f172a
  classDef iface fill:#e0e7ff,stroke:#4f46e5,stroke-width:1.5px,color:#312e81
  classDef consumer fill:#dbeafe,stroke:#2563eb,stroke-width:1.5px,color:#172554
  class GGU,GM,BRK machine
  class ADP,MQ,POLL conn
  class SHOTS,LIB,ORD,MNT,BK,IMP domain
  class DB store
  class API,SSE,MCP,WEB,HAC,NET iface
  class SPA,AI,KIO,HA,RS consumer
  style L1 fill:#f8fafc10,stroke:#94a3b8
  style L2 fill:#f8fafc10,stroke:#94a3b8
  style L3 fill:#f8fafc10,stroke:#94a3b8
  style L4 fill:#f8fafc10,stroke:#94a3b8
  style L5 fill:#f8fafc10,stroke:#94a3b8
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
  │            GLP App              │  ← HA app (this repo)
  │       Go server, port 8099        │  ◄─ HA Ingress (browser,
  │     stores shots + orders          │     authenticated) — the app's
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
  │      GLP Shot Card      ├───────────────┘
  │    (custom card)        │  orders tab + bean info,
  │    reads switch_entity  │  same proxy — never calls
  │    from machine_status  │  the app directly
  └─────────────────────────┘
```

## GLP App

**Repo:** [mxkissnr/gaggiuino-local-profiler](https://github.com/mxkissnr/gaggiuino-local-profiler)

The central piece. The app is a **Go server** with a **TypeScript frontend** (see [Code layout](#code-layout) below). It syncs shot history from Gaggiuino and GaggiMate machines, stores it locally in SQLite, and serves:

- A **web UI** accessible via HA Ingress (the ☕ panel in the HA sidebar) — authenticated by HA
- A **REST API** on port 8099 consumed by the integration and both cards, including the coffee-order queue used by the Order Card

The app also polls the machine's live status every second during a brew, accumulates datapoints, and saves the shot automatically once brewing stops — that per-second REST poll is what drives brew detection and shot recording; the WebSocket/MQTT live transports (see [Live data](#live-data-websocket-sse-and-mqtt) below) only supply fresher point-in-time values for the live display on top of it. It also manages any additional configured machines (see [Multi-machine](#multi-machine) below).

### Code layout

The app lives in the `gaggiuino-local-profiler/` directory of the repository:

| Path | Role |
|---|---|
| `go/cmd/server` | The single server binary: wires the packages below into one `net/http` server on port 8099 and starts the background poller |
| `go/cmd/frontend-build` | Bundles the frontend with esbuild's Go API (used by the Docker build) |
| `go/internal/machines` | Machine registry, Gaggiuino and GaggiMate adapters, live connections, profiles, firmware checks |
| `go/internal/system` | Machine status, live data, preheat, version, token and the background polling loop |
| `go/internal/shots` | Shot history, scoring, annotations, trash |
| `go/internal/library` | Coffee library: beans, bags, grinders, baskets, puck screens, milks, recipes |
| `go/internal/orders` | Barista order queue |
| `go/internal/maintenance`, `go/internal/achievements` | Maintenance tasks and badges |
| `go/internal/importer` | Bean import from roaster shop pages |
| `go/internal/backup` | Backup export and restore |
| `go/internal/db` | SQLite data access |
| `go/internal/sse`, `go/internal/mqtt`, `go/internal/mcp` | Event stream, MQTT live transport, optional MCP server |
| `go/internal/auth`, `go/internal/netguard`, `go/internal/ratelimit` | Token and ingress trust, outbound request guard, rate limiting |
| `go/internal/ha`, `go/internal/uiprefs`, `go/internal/webapp` | Home Assistant client, per-install UI choices, dashboard and kiosk serving |
| `public-src/` | The TypeScript frontend (dashboard and kiosk pages): views, components, a typed API client generated from the OpenAPI description, i18n for seven languages. It is bundled and embedded into the Go binary, so the app ships as one server with no separate Node.js runtime |

## GLP HA Integration

**Repo:** [mxkissnr/glp-integration](https://github.com/mxkissnr/glp-integration) · Install via the Marketplace (HA 2026.11+) or HACS

Polls the app every 60 s (configurable) and exposes all GLP data as native HA sensors:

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

Since v1.30.0, the `Brewing` binary sensor is driven primarily by the app's SSE push rather than the 2 s REST poll it used before — see [Live data](#live-data-websocket-sse-and-mqtt) below.

The integration also runs a REST proxy (`/api/glp/orders/*`, `/api/glp/shots/*`, `/api/glp/library/beans-info`) that the Shot Card always uses for its orders/bean data, and that the Order Card uses in zero-config mode (see below) instead of talking to the app directly. Each proxied sub-path is checked per HTTP method against a fixed allowlist derived from the real call sites in both cards; requests outside it are rejected with 400 before ever reaching the app (path-traversal fix, #65, shipped in v1.22.2).

## GLP Order Card

**Source:** [glp-integration `cards/order/`](https://github.com/mxkissnr/glp-integration/tree/main/cards/order) · ships with the integration (no separate install)

A custom Lovelace card for placing coffee orders against the queue the app manages — customers browse the menu and submit an order; baristas act on it from the Shot Card or the app's own UI. It talks to the app's REST API via `_fetch()`, choosing the path based on whether `glp_url` is configured:

- **Zero-config** (no `glp_url` set): requests go through the HA Integration's `/api/glp/*` proxy, authenticated with the browser's existing HA session (`hass.fetchWithAuth`) — no separate GLP token needed.
- **Direct-URL mode** (`glp_url` set): requests go straight to the app on port 8099, authenticated with the `X-GLP-Token` header (obtained from `/api/token`, or configured explicitly via `glp_token` since that endpoint only serves Supervisor-originating or already-authenticated callers).

## GLP Shot Card

**Source:** [glp-integration `cards/shot/`](https://github.com/mxkissnr/glp-integration/tree/main/cards/shot) · ships with the integration (no separate install)

A custom Lovelace card showing machine status, last shot summary, preheat progress and a power button. It never calls the app's REST API directly — machine status, shot data and preheat progress all come from the HA sensors the integration creates (it reads `switch_entity` from the `machine_status` sensor attribute). For its orders tab and bean info it uses the HA Integration's `/api/glp/*` proxy via `hass.fetchWithAuth`, the same as the Order Card's zero-config mode. The `glp_url` option, if set, is only used to render an "Open GLP ↗" link — it does not change how the card fetches data.

## Multi-machine

Since v2.0.0 (#317), one app instance can manage more than one physical machine. **Settings → Machines** is backed by a SQLite `machines` table (`go/internal/machines/registry.go`) — id, display name, `type` (`gaggiuino` or `gaggimate`), host, switch entity, theme. The first machine is auto-seeded from the app's legacy `machine_host`/`switch_entity` options on first run, so existing single-machine installs upgrade with zero manual steps.

Each machine type has its own adapter in `go/internal/machines` (`gaggiuino_adapter.go`, `gaggimate_adapter.go`) behind a shared adapter interface (`adapter.go`), selected by the machine's `type`. Gaggiuino and GaggiMate are both supported; the GaggiMate adapter is a from-scratch client against GaggiMate's own published WebSocket/file-format protocol — see [Compatibility](Compatibility) for the full comparison.

Shots from any non-default machine get a synthetic id (`machineId × 10,000,000 + nativeId`), so ids never collide with the default machine's untouched native numbering without needing a schema change. Per-machine live runtime state is keyed by machine id rather than shared. Shot sync runs for every registered machine; Shots/Analytics/Orders are machine-scoped via a topbar switcher. Live telemetry (the WebSocket/MQTT push described below, and preheat tracking) stays **default-machine-only** — a documented limitation, not a bug.

On the integration side, `coordinator.py` exposes the registry itself as a `machines` attribute on the `machine_status` sensor (mirroring the app's own `GET /api/status` "machines" array, #47) — this is what the Lovelace and Order cards' machine switchers read.

## Live data: WebSocket, SSE, and MQTT

The Overview diagram above shows the REST/polling backbone the ecosystem started with; three push-based paths sit alongside it.

**App → machine.** The app opens a persistent WebSocket session per machine (`go/internal/machines`) to receive the Gaggiuino's unsolicited `sensor_snap`/`sys_state` protobuf pushes, decodes them, and caches the latest values (reconnects every 3 s on drop; a cached value older than 15 s reads as unavailable rather than stale). Since v2.27.0, **MQTT is an opt-in alternative** (`go/internal/mqtt`, #598): instead of a WebSocket, the app subscribes to the topics the Gaggiuino's own built-in MQTT client already publishes (`<prefix>/sensors`, `<prefix>/system`, …) and normalizes the payload into the same field shape the WebSocket path produces, so nothing downstream needs to know which transport is active. Broker connection details are auto-discovered from HA Supervisor's `/services/mqtt` (requires `services: [mqtt:want]` in `config.yaml`) or entered manually as a fallback. WebSocket stays the default transport; MQTT only ever applies to the **default machine** — additional machines in a multi-machine setup always keep their own WebSocket session, since one broker/topic prefix is scoped to a single physical unit.

**App → browser and integration.** A single multiplexed SSE endpoint, `GET /api/events` (`go/internal/sse`), pushes four event types — `sync-progress`, `sync-complete`, `live-snapshot`, `preheat-update` — over one connection. Since v2.32.0 the app's own frontend (`public-src/sse.ts`) uses it for the Live tab's telemetry chart, the preheat/ready badge and the sidebar's shot counter, falling back to polling for the session if the stream can't be established. Since v1.30.0, the **HA Integration's `GlpLiveCoordinator`** (`live_coordinator.py`) consumes the same stream instead of only polling `GET /api/live/data` every 2 s: `async_sse_loop()` runs as a background task for the life of the config entry and calls `async_set_updated_data()` directly on every `live-snapshot` event, reconnecting on any drop with capped exponential backoff (1 s, doubling, capped at 30 s). The 2 s REST poll stays as a fallback safety net — a no-op while the stream looks healthy, only actually re-fetching once no SSE event has arrived within the last 5 s. The other two coordinators, `GlpDataCoordinator` (60 s) and `GlpMachineCoordinator` (5 s), are unaffected and stay REST-polling — see the integration repo's `CLAUDE.md` for the full three-coordinator table.

## Standalone Docker deployment

Since #715, the app is also published as a plain multi-arch Docker image (`ghcr.io/mxkissnr/gaggiuino-local-profiler/{arch}`), independent of Home Assistant OS/Supervisor — the path for **HA Container**, **HA Core**, and any Docker-based NAS running its own separate HA Container instance (Unraid, TrueNAS SCALE, Synology, …). A `docker-compose.standalone.yml` is provided.

Two things the Supervisor normally provides for free — the app's Configuration page and a Supervisor token for talking back to HA — don't exist outside HA OS, so the standalone image falls back to environment variables for both (`MACHINE_URL`, `GLP_SYNC_INTERVAL`, `GLP_HA_URL`+`GLP_HA_TOKEN`, …), all optional. If a `options.json` bind-mount exists (e.g. left over from an earlier Supervisor install), it still wins over the env vars — same [Multi-machine](#multi-machine) config-ownership rule applies regardless of deployment mode. Ingress and MQTT auto-discovery are Supervisor-only and have no standalone equivalent; everything else (machine config, backup/restore, HA auto-sync via a long-lived token, the HA Integration's zero-config mode) works identically once `GLP_HA_URL`/`GLP_HA_TOKEN` or a manually-entered GLP URL replace what the Supervisor would otherwise wire up automatically. See [Standalone Docker Installation](https://github.com/mxkissnr/gaggiuino-local-profiler/blob/main/gaggiuino-local-profiler/DOCS.md#standalone-docker-installation) in DOCS.md for the full env-var table and feature-parity matrix.

## API token

The app and the integration authenticate automatically — no configuration required in the common case. The two cards mostly ride on the integration's HA session instead of handling a GLP token themselves.

1. The app generates a random 64-character token at first start using Go's `crypto/rand` (OS-level CSPRNG — no predictable pattern) and persists it in `/data/api_token.txt`.
2. `/api/status` is public and returns the token.
3. The browser UI and the integration read the token from `/api/status` on startup and include it as `X-GLP-Token` on all subsequent requests.
4. Requests via HA Ingress bypass the token check — HA already authenticated the user. The same applies to both cards when they go through the HA Integration's authenticated `/api/glp/*` proxy (the Shot Card always does this; the Order Card does it in zero-config mode, i.e. no `glp_url` set).
5. Direct-URL mode is the exception: only the Order Card can be configured this way (`glp_url` set) — it then needs a GLP token of its own (auto-fetched from `/api/token` where possible, otherwise the `glp_token` option).

To rotate the token: delete `/data/api_token.txt` and restart the app.
