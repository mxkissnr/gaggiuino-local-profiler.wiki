> **Sprache:** **Deutsch** | [English](Architecture)

# Architektur — wie die vier GLP-Komponenten zusammenspielen

Das GLP-Ökosystem (GLP = Gaggiuino Local Profiler) besteht aus vier unabhängigen Komponenten, die aufeinander aufbauen.

## Übersicht


Das Ökosystem im Überblick (dasselbe Diagramm wie im README):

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

### Aufbau der App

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

### Datenfluss im Detail

Endpunkte, Authentifizierung und Proxy-Pfade im Detail:

```
  Gaggiuino-Maschine
  └─ /api/shots          (Shot-Verlauf)
  └─ /api/system/status  (Live-Brühdaten)
  └─ /api/system/info    (Firmware-Version)
         │
         │  Sync alle N Min. + Live-Polling während des Bezugs
         ▼
  ┌────────────────────────────────────┐
  │            GLP App              │  ← HA-App (dieses Repo)
  │       Go-Server, Port 8099        │  ◄─ HA Ingress (Browser,
  │     speichert Shots + Bestellungen │     authentifiziert) — die eigene
  │     REST-API + Web-Oberfläche      │     Web-Oberfläche der App,
  └───┬────────────────────────────┬───┘     unabhängig von den Karten
      │  ▲                         │  ▲
      │  │ fragt ab (Port 8099,    │  │ nur im Direkt-URL-Modus
      │  │ X-GLP-Token):           │  │ (glp_url gesetzt):
      │  │ /api/status, /shots.json│  │ Order Card → Port 8099
      │  │ /api/preheat, /orders/* │  │ direkt, X-GLP-Token-Header
      │  │ + Push (v1.30.0):       │  │
      │  │ GET /api/events (SSE)   │  │
      ▼  │                         ▼  │
┌─────────────────────────┐   ┌──────────────────────────┐
│  GLP HA-Integration     │   │      GLP Order Card      │
│  (Custom Component)     │◄──│  kundenseitig: Menü      │
│  erstellt Sensoren,     │   │  durchsehen, bestellen   │
│  feuert HA-Events,      │   │  Zero-Config-Modus (kein │
│  proxied /api/glp/*     │   │  glp_url) läuft über den │
│  (Allowlist, #65,       │   │  Integration-Proxy       │
│  v1.22.2) für die       │   └───────────────────────────┘
│  Order-/Bean-Aufrufe    │                 ▲
│  beider Karten          │                 │  /api/glp/*-Proxy
└──────────┬───────────────┘                │  (hass.fetchWithAuth)
           │  Sensor-Attribute              │
           │  (switch_entity aus            │
           │  machine_status)               │
           ▼                                │
  ┌─────────────────────────┐               │
  │  GLP Shot Card          ├───────────────┘
  │  (Custom Card)          │  Bestell-Tab + Bohnen-Info,
  │  liest switch_entity    │  derselbe Proxy — ruft das
  │  aus machine_status     │  App nie direkt auf
  └─────────────────────────┘
```

## GLP App

**Repo:** [mxkissnr/gaggiuino-local-profiler](https://github.com/mxkissnr/gaggiuino-local-profiler)

Das zentrale Stück. Die App ist ein **Go-Server** mit einem **TypeScript-Frontend** (siehe [Code-Aufbau](#code-aufbau) unten). Es synchronisiert den Shot-Verlauf von Gaggiuino- und GaggiMate-Maschinen, speichert ihn lokal in SQLite und stellt Folgendes bereit:

- Eine **Web-Oberfläche** über HA Ingress (das ☕-Panel in der HA-Seitenleiste) — durch HA authentifiziert
- Eine **REST-API** auf Port 8099, die von der Integration und beiden Karten genutzt wird, einschließlich der Bestell-Warteschlange für die Order Card

Die App fragt außerdem den Live-Status der Maschine während eines Bezugs sekündlich ab, sammelt Datenpunkte und speichert den Shot automatisch sobald der Bezug endet — dieses sekündliche REST-Polling steuert die Bezugserkennung und Shot-Aufzeichnung; die WebSocket-/MQTT-Live-Transporte (siehe [Live-Daten](#live-daten-websocket-sse-und-mqtt) unten) liefern nur aktuellere Momentaufnahmen für die Live-Anzeige obendrauf. Es verwaltet außerdem alle zusätzlich konfigurierten Maschinen (siehe [Multi-Machine](#multi-machine) unten).

### Code-Aufbau

Die App liegt im Verzeichnis `gaggiuino-local-profiler/` des Repositorys:

| Pfad | Aufgabe |
|---|---|
| `go/cmd/server` | Das einzelne Server-Binary: verdrahtet die folgenden Pakete zu einem `net/http`-Server auf Port 8099 und startet den Hintergrund-Poller |
| `go/cmd/frontend-build` | Bündelt das Frontend mit der Go-API von esbuild (wird vom Docker-Build genutzt) |
| `go/internal/machines` | Maschinen-Registry, Gaggiuino- und GaggiMate-Adapter, Live-Verbindungen, Profile, Firmware-Prüfung |
| `go/internal/system` | Maschinenstatus, Live-Daten, Aufwärmen, Version, Token und die Hintergrund-Abfrageschleife |
| `go/internal/shots` | Shot-Verlauf, Bewertung, Annotationen, Papierkorb |
| `go/internal/library` | Kaffeebibliothek: Bohnen, Packungen, Mühlen, Siebe, Puck Screens, Milchsorten, Rezepte |
| `go/internal/orders` | Bestell-Warteschlange des Baristas |
| `go/internal/maintenance`, `go/internal/achievements` | Wartungsaufgaben und Abzeichen |
| `go/internal/importer` | Bohnen-Import aus Shop-Seiten von Röstereien |
| `go/internal/backup` | Backup-Export und Wiederherstellung |
| `go/internal/db` | SQLite-Datenzugriff |
| `go/internal/sse`, `go/internal/mqtt`, `go/internal/mcp` | Event-Stream, MQTT-Live-Transport, optionaler MCP-Server |
| `go/internal/auth`, `go/internal/netguard`, `go/internal/ratelimit` | Token und Ingress-Vertrauen, Schutz für ausgehende Anfragen, Rate-Limit |
| `go/internal/ha`, `go/internal/uiprefs`, `go/internal/webapp` | Home-Assistant-Client, UI-Auswahl pro Installation, Auslieferung von Dashboard und Kiosk |
| `public-src/` | Das TypeScript-Frontend (Dashboard- und Kiosk-Seiten): Views, Komponenten, ein aus der OpenAPI-Beschreibung generierter typisierter API-Client, i18n für sieben Sprachen. Es wird gebündelt und in das Go-Binary eingebettet — die App besteht also aus einem Server ohne separate Node.js-Laufzeit |

## GLP HA-Integration

**Repo:** [mxkissnr/glp-integration](https://github.com/mxkissnr/glp-integration) · Installation über den Marketplace (HA 2026.11+) oder HACS

Fragt die App alle 60 Sekunden ab (konfigurierbar) und stellt alle GLP-Daten als native HA-Sensoren bereit:

| Sensor | Beschreibung |
|---|---|
| `sensor.glp_shot_count` | Gesamtanzahl gespeicherter Shots |
| `sensor.glp_shots_today` | Shots heute |
| `sensor.glp_last_shot_profile` | Profilname des letzten Shots |
| `sensor.glp_last_shot_score` | Score (0–100) des letzten Shots |
| `sensor.glp_last_shot_duration` | Dauer in Sekunden |
| `sensor.glp_last_shot_weight` | Ausbeute in Gramm |
| `sensor.glp_machine_status` | `online` / `error` — enthält `switch_entity` als Attribut |
| `binary_sensor.glp_preheat_ready` | `true` sobald die Aufwärmzeit abgelaufen ist |
| `sensor.glp_preheat_remaining` | Sekunden bis die Maschine brühbereit ist |

Löst nach jedem Shot ein `gaggiuino_profiler_shot_completed`-Event aus — ideal für Automationen.

Seit v1.30.0 wird der `Brewing`-Binärsensor primär über den SSE-Push der App gespeist statt über das bisherige 2-Sekunden-REST-Polling — siehe [Live-Daten](#live-daten-websocket-sse-und-mqtt) unten.

Die Integration betreibt außerdem einen REST-Proxy (`/api/glp/orders/*`, `/api/glp/shots/*`, `/api/glp/library/beans-info`), den die Shot Card für ihre Bestell-/Bohnendaten immer nutzt und den die Order Card im Zero-Config-Modus (siehe unten) statt eines direkten App-Zugriffs verwendet. Jeder proxied Unterpfad wird pro HTTP-Methode gegen eine feste Allowlist geprüft, die aus den tatsächlichen Aufrufstellen beider Karten abgeleitet ist; Anfragen außerhalb davon werden mit 400 abgelehnt, bevor sie die App erreichen (Path-Traversal-Fix, #65, ausgeliefert in v1.22.2).

## GLP Order Card

**Quelle:** [glp-integration `cards/order/`](https://github.com/mxkissnr/glp-integration/tree/main/cards/order) · wird mit der Integration ausgeliefert (keine separate Installation)

Eine Custom-Lovelace-Karte zum Bestellen gegen die von der App verwaltete Warteschlange — Kunden sehen das Menü durch und geben eine Bestellung auf; Baristas bearbeiten sie über die Shot Card oder die eigene Oberfläche der App. Sie spricht die REST-API der App über `_fetch()` an und wählt den Pfad danach, ob `glp_url` konfiguriert ist:

- **Zero-Config** (kein `glp_url` gesetzt): Anfragen laufen über den `/api/glp/*`-Proxy der HA-Integration, authentifiziert mit der bestehenden HA-Session des Browsers (`hass.fetchWithAuth`) — kein separater GLP-Token nötig.
- **Direkt-URL-Modus** (`glp_url` gesetzt): Anfragen gehen direkt an die App auf Port 8099, authentifiziert mit dem `X-GLP-Token`-Header (bezogen von `/api/token`, oder explizit über `glp_token` konfiguriert, da dieser Endpunkt nur Supervisor-Anfragen oder bereits authentifizierte Aufrufer bedient).

## GLP Shot Card

**Quelle:** [glp-integration `cards/shot/`](https://github.com/mxkissnr/glp-integration/tree/main/cards/shot) · wird mit der Integration ausgeliefert (keine separate Installation)

Eine Custom-Lovelace-Karte mit Maschinenstatus, letztem Shot, Aufwärm-Fortschritt und Power-Button. Sie ruft die REST-API der App nie direkt auf — Maschinenstatus, Shot-Daten und Aufwärm-Fortschritt kommen vollständig aus den HA-Sensoren der Integration (sie liest `switch_entity` aus dem `machine_status`-Sensor-Attribut). Für ihren Bestell-Tab und Bohnen-Infos nutzt sie den `/api/glp/*`-Proxy der HA-Integration über `hass.fetchWithAuth`, genau wie die Order Card im Zero-Config-Modus. Die Option `glp_url`, falls gesetzt, dient nur zur Anzeige eines „GLP öffnen ↗"-Links — sie ändert nichts daran, wie die Karte Daten abruft.

## Multi-Machine

Seit v2.0.0 (#317) kann eine einzelne App-Instanz mehr als eine physische Maschine verwalten. **Settings → Machines** wird von einer SQLite-Tabelle `machines` (`go/internal/machines/registry.go`) gespeist — id, Anzeigename, `type` (`gaggiuino` oder `gaggimate`), Host, Switch-Entity, Theme. Die erste Maschine wird beim ersten Start automatisch aus den alten `machine_host`/`switch_entity`-Optionen der App übernommen, sodass bestehende Single-Machine-Installationen ohne manuelle Schritte hochgestuft werden.

Jeder Maschinentyp hat einen eigenen Adapter in `go/internal/machines` (`gaggiuino_adapter.go`, `gaggimate_adapter.go`) hinter einer gemeinsamen Adapter-Schnittstelle (`adapter.go`), gewählt über den `type` der Maschine. Gaggiuino und GaggiMate werden beide unterstützt; der GaggiMate-Adapter ist ein von Grund auf neu geschriebener Client gegen GaggiMates eigenes veröffentlichtes WebSocket-/Dateiformat-Protokoll — siehe [Kompatibilität](Compatibility-de) für den vollständigen Vergleich.

Shots einer Nicht-Standard-Maschine bekommen eine synthetische id (`machineId × 10.000.000 + nativeId`), damit ids nie mit der unveränderten nativen Nummerierung der Standardmaschine kollidieren, ohne dass ein Schema-Umbau nötig wäre. Der Live-Laufzeitstatus pro Maschine ist nach Maschinen-id geschlüsselt statt gemeinsam genutzt. Der Shot-Sync läuft für jede registrierte Maschine; Shots/Analytics/Orders sind über einen Topbar-Switcher maschinenbezogen. Live-Telemetrie (der unten beschriebene WebSocket-/MQTT-Push sowie das Aufwärm-Tracking) bleibt **auf die Standardmaschine beschränkt** — eine dokumentierte Einschränkung, kein Bug.

Auf Seiten der Integration stellt `coordinator.py` die Registry selbst als `machines`-Attribut am `machine_status`-Sensor bereit (spiegelt das eigene `machines`-Array der App in `GET /api/status`, #47) — genau daraus lesen die Maschinen-Switcher der Lovelace- und Order-Card.

## Live-Daten: WebSocket, SSE und MQTT

Das Overview-Diagramm oben zeigt das REST-/Polling-Rückgrat, mit dem das Ökosystem begann; drei push-basierte Pfade liegen daneben.

**App → Maschine.** Die App öffnet pro Maschine eine dauerhafte WebSocket-Session (`go/internal/machines`), um die unaufgefordert gesendeten `sensor_snap`/`sys_state`-Protobuf-Pushes der Gaggiuino zu empfangen, dekodiert sie und cached die aktuellsten Werte (verbindet bei Abbruch alle 3 s neu; ein gecachter Wert, der älter als 15 s ist, gilt als nicht verfügbar statt veraltet-aber-ausgeliefert). Seit v2.27.0 ist **MQTT eine Opt-in-Alternative** (`go/internal/mqtt`, #598): Statt eines WebSockets abonniert die App die Topics, die der eingebaute MQTT-Client der Gaggiuino ohnehin veröffentlicht (`<prefix>/sensors`, `<prefix>/system`, …), und normalisiert die Payload auf dieselbe Feldform, die der WebSocket-Pfad liefert, sodass nichts Nachgelagertes wissen muss, welcher Transport gerade aktiv ist. Broker-Verbindungsdaten werden über den Supervisor-Endpunkt `/services/mqtt` automatisch erkannt (benötigt `services: [mqtt:want]` in `config.yaml`) oder manuell als Fallback eingegeben. WebSocket bleibt der Standard-Transport; MQTT gilt ausschließlich für die **Standardmaschine** — zusätzliche Maschinen in einem Multi-Machine-Setup behalten immer ihre eigene WebSocket-Session, da ein Broker/Topic-Prefix auf genau eine physische Einheit bezogen ist.

**App → Browser und Integration.** Ein einzelner, gebündelter SSE-Endpunkt, `GET /api/events` (`go/internal/sse`), pusht vier Event-Typen — `sync-progress`, `sync-complete`, `live-snapshot`, `preheat-update` — über eine Verbindung. Seit v2.32.0 nutzt das eigene Frontend der App (`public-src/sse.ts`) ihn für das Telemetrie-Chart im Live-Tab, das Aufwärm-/Ready-Badge und den Shot-Zähler der Sidebar, mit Fallback auf Polling für die Sitzung, falls die Verbindung nicht aufgebaut werden kann. Seit v1.30.0 konsumiert der **`GlpLiveCoordinator` der HA-Integration** (`live_coordinator.py`) denselben Stream, statt nur alle 2 s `GET /api/live/data` abzufragen: `async_sse_loop()` läuft als Background-Task für die Lebensdauer des Config Entry und ruft bei jedem `live-snapshot`-Event direkt `async_set_updated_data()` auf, mit Reconnect bei jedem Abbruch über gedeckelten exponentiellen Backoff (1 s, verdoppelnd, gedeckelt bei 30 s). Das 2-Sekunden-REST-Polling bleibt als Fallback-Sicherheitsnetz erhalten — ein No-op solange der Stream gesund wirkt, es fragt erst wieder aktiv ab, sobald 5 s lang kein SSE-Event mehr eingetroffen ist. Die beiden anderen Coordinators, `GlpDataCoordinator` (60 s) und `GlpMachineCoordinator` (5 s), sind davon unberührt und bleiben beim REST-Polling — die vollständige Drei-Coordinator-Tabelle steht in der `CLAUDE.md` des Integration-Repos.

## Standalone-Docker-Deployment

Seit #715 wird die App zusätzlich als reines Multi-Arch-Docker-Image (`ghcr.io/mxkissnr/gaggiuino-local-profiler/{arch}`) veröffentlicht, unabhängig von Home Assistant OS/Supervisor — der Weg für **HA Container**, **HA Core** und jedes Docker-basierte NAS mit eigener, separater HA-Container-Instanz (Unraid, TrueNAS SCALE, Synology, …). Eine `docker-compose.standalone.yml` liegt bei.

Zwei Dinge, die der Supervisor sonst kostenlos mitliefert — die Configuration-Seite der App und ein Supervisor-Token zum Zurücksprechen mit HA — gibt es außerhalb von HA OS nicht; das Standalone-Image weicht dafür auf Umgebungsvariablen aus (`MACHINE_URL`, `GLP_SYNC_INTERVAL`, `GLP_HA_URL`+`GLP_HA_TOKEN`, …), alle optional. Existiert ein `options.json`-Bind-Mount (z. B. Rest einer früheren Supervisor-Installation), gewinnt es weiterhin gegenüber den Env-Vars — dieselbe Config-Ownership-Regel wie bei [Multi-Machine](#multi-machine) gilt unabhängig vom Deployment-Modus. Ingress und MQTT-Auto-Discovery sind Supervisor-exklusiv und haben kein Standalone-Äquivalent; alles andere (Maschinen-Konfiguration, Backup/Restore, HA-Auto-Sync über ein Langlebiges Token, der Zero-Config-Modus der HA-Integration) funktioniert identisch, sobald `GLP_HA_URL`/`GLP_HA_TOKEN` bzw. eine manuell eingetragene GLP-URL das ersetzen, was der Supervisor sonst automatisch verdrahtet. Die vollständige Env-Var-Tabelle und Feature-Parität stehen unter [Standalone Docker Installation](https://github.com/mxkissnr/gaggiuino-local-profiler/blob/main/gaggiuino-local-profiler/DOCS.de.md#standalone-docker-installation) in DOCS.de.md.

## API-Token

App und Integration authentifizieren sich automatisch — im Normalfall ohne Konfiguration. Die beiden Karten nutzen meist die HA-Session der Integration, statt selbst einen GLP-Token zu verwalten.

1. Die App generiert beim ersten Start einen zufälligen 64-stelligen Token mit Go-`crypto/rand` (Betriebssystem-CSPRNG — kein vorhersehbares Muster) und speichert ihn in `/data/api_token.txt`.
2. `/api/status` ist öffentlich zugänglich und gibt den Token zurück.
3. Browser-UI und Integration lesen den Token beim Start aus `/api/status` und schicken ihn als `X-GLP-Token`-Header bei allen Folge-Anfragen mit.
4. Anfragen über HA Ingress umgehen die Token-Prüfung — HA hat den Benutzer bereits authentifiziert. Dasselbe gilt für beide Karten, wenn sie über den authentifizierten `/api/glp/*`-Proxy der HA-Integration laufen (die Shot Card tut dies immer; die Order Card im Zero-Config-Modus, also ohne gesetztes `glp_url`).
5. Der Direkt-URL-Modus ist die Ausnahme: Nur die Order Card kann so konfiguriert werden (`glp_url` gesetzt) — sie braucht dann einen eigenen GLP-Token (automatisch von `/api/token` bezogen, sonst über die Option `glp_token`).

Token erneuern: `/data/api_token.txt` löschen und App neu starten.
