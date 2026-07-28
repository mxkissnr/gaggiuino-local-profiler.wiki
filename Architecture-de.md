> **Sprache:** **Deutsch** | [English](Architecture)

# Architektur — wie die vier GLP-Komponenten zusammenspielen

Das GLP-Ökosystem (GLP = Gaggiuino Local Profiler) besteht aus vier unabhängigen Komponenten, die aufeinander aufbauen.

## Übersicht

```
  Gaggiuino-Maschine
  └─ /api/shots          (Shot-Verlauf)
  └─ /api/system/status  (Live-Brühdaten)
  └─ /api/system/info    (Firmware-Version)
         │
         │  Sync alle N Min. + Live-Polling während des Bezugs
         ▼
  ┌────────────────────────────────────┐
  │            GLP Add-on              │  ← HA-Add-on (dieses Repo)
  │     Node.js-Server, Port 8099      │  ◄─ HA Ingress (Browser,
  │     speichert Shots + Bestellungen │     authentifiziert) — die eigene
  │     REST-API + Web-Oberfläche      │     Web-Oberfläche des Add-ons,
  └───┬────────────────────────────┬───┘     unabhängig von den Karten
      │  ▲                         │  ▲
      │  │ fragt ab (Port 8099,    │  │ nur im Direkt-URL-Modus
      │  │ X-GLP-Token):           │  │ (glp_url gesetzt):
      │  │ /api/status, /shots.json│  │ Order Card → Port 8099
      │  │ /api/preheat, /orders/* │  │ direkt, X-GLP-Token-Header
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
  │  GLP Lovelace-Karte     ├───────────────┘
  │  (Custom Card)          │  Bestell-Tab + Bohnen-Info,
  │  liest switch_entity    │  derselbe Proxy — ruft das
  │  aus machine_status     │  Add-on nie direkt auf
  └─────────────────────────┘
```

## GLP Add-on

**Repo:** [mxkissnr/gaggiuino-local-profiler](https://github.com/mxkissnr/gaggiuino-local-profiler)

Das zentrale Stück. Es synchronisiert den Shot-Verlauf von der Gaggiuino-Maschine, speichert ihn lokal und stellt Folgendes bereit:

- Eine **Web-Oberfläche** über HA Ingress (das ☕-Panel in der HA-Seitenleiste) — durch HA authentifiziert
- Eine **REST-API** auf Port 8099, die von der Integration und beiden Karten genutzt wird, einschließlich der Bestell-Warteschlange für die Order Card

Das Add-on fragt außerdem den Live-Status der Maschine während eines Bezugs sekündlich ab, sammelt Datenpunkte und speichert den Shot automatisch sobald der Bezug endet.

## GLP HA-Integration

**Repo:** [mxkissnr/glp-integration](https://github.com/mxkissnr/glp-integration) · Installation via HACS

Fragt das Add-on alle 60 Sekunden ab (konfigurierbar) und stellt alle GLP-Daten als native HA-Sensoren bereit:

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

Die Integration betreibt außerdem einen REST-Proxy (`/api/glp/orders/*`, `/api/glp/shots/*`, `/api/glp/library/beans-info`), den die Lovelace-Karte für ihre Bestell-/Bohnendaten immer nutzt und den die Order Card im Zero-Config-Modus (siehe unten) statt eines direkten Add-on-Zugriffs verwendet. Jeder proxied Unterpfad wird pro HTTP-Methode gegen eine feste Allowlist geprüft, die aus den tatsächlichen Aufrufstellen beider Karten abgeleitet ist; Anfragen außerhalb davon werden mit 400 abgelehnt, bevor sie das Add-on erreichen (Path-Traversal-Fix, #65, ausgeliefert in v1.22.2).

## GLP Order Card

**Repo:** [mxkissnr/glp-order-card](https://github.com/mxkissnr/glp-order-card) · Installation via HACS

Eine Custom-Lovelace-Karte zum Bestellen gegen die vom Add-on verwaltete Warteschlange — Kunden sehen das Menü durch und geben eine Bestellung auf; Baristas bearbeiten sie über die Lovelace-Karte oder die eigene Oberfläche des Add-ons. Sie spricht die REST-API des Add-ons über `_fetch()` an und wählt den Pfad danach, ob `glp_url` konfiguriert ist:

- **Zero-Config** (kein `glp_url` gesetzt): Anfragen laufen über den `/api/glp/*`-Proxy der HA-Integration, authentifiziert mit der bestehenden HA-Session des Browsers (`hass.fetchWithAuth`) — kein separater GLP-Token nötig.
- **Direkt-URL-Modus** (`glp_url` gesetzt): Anfragen gehen direkt an das Add-on auf Port 8099, authentifiziert mit dem `X-GLP-Token`-Header (bezogen von `/api/token`, oder explizit über `glp_token` konfiguriert, da dieser Endpunkt nur Supervisor-Anfragen oder bereits authentifizierte Aufrufer bedient).

## GLP Lovelace-Karte

**Repo:** [mxkissnr/glp-lovelace-card](https://github.com/mxkissnr/glp-lovelace-card) · Installation via HACS

Eine Custom-Lovelace-Karte mit Maschinenstatus, letztem Shot, Aufwärm-Fortschritt und Power-Button. Sie ruft die REST-API des Add-ons nie direkt auf — Maschinenstatus, Shot-Daten und Aufwärm-Fortschritt kommen vollständig aus den HA-Sensoren der Integration (sie liest `switch_entity` aus dem `machine_status`-Sensor-Attribut). Für ihren Bestell-Tab und Bohnen-Infos nutzt sie den `/api/glp/*`-Proxy der HA-Integration über `hass.fetchWithAuth`, genau wie die Order Card im Zero-Config-Modus. Die Option `glp_url`, falls gesetzt, dient nur zur Anzeige eines „GLP öffnen ↗"-Links — sie ändert nichts daran, wie die Karte Daten abruft.

## API-Token

Add-on und Integration authentifizieren sich automatisch — im Normalfall ohne Konfiguration. Die beiden Karten nutzen meist die HA-Session der Integration, statt selbst einen GLP-Token zu verwalten.

1. Das Add-on generiert beim ersten Start einen zufälligen 64-stelligen Token mit `crypto.randomBytes(32)` (Betriebssystem-CSPRNG — kein vorhersehbares Muster) und speichert ihn in `/data/api_token.txt`.
2. `/api/status` ist öffentlich zugänglich und gibt den Token zurück.
3. Browser-UI und Integration lesen den Token beim Start aus `/api/status` und schicken ihn als `X-GLP-Token`-Header bei allen Folge-Anfragen mit.
4. Anfragen über HA Ingress umgehen die Token-Prüfung — HA hat den Benutzer bereits authentifiziert. Dasselbe gilt für beide Karten, wenn sie über den authentifizierten `/api/glp/*`-Proxy der HA-Integration laufen (die Lovelace-Karte tut dies immer; die Order Card im Zero-Config-Modus, also ohne gesetztes `glp_url`).
5. Der Direkt-URL-Modus ist die Ausnahme: Nur die Order Card kann so konfiguriert werden (`glp_url` gesetzt) — sie braucht dann einen eigenen GLP-Token (automatisch von `/api/token` bezogen, sonst über die Option `glp_token`).

Token erneuern: `/data/api_token.txt` löschen und Add-on neu starten.
