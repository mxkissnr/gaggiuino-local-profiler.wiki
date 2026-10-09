> **Sprache:** **Deutsch** | [English](Data-and-Security)

# Daten & Sicherheit

## Datenspeicherung

Alle persistenten Daten liegen in `/data/` im App-Container — auf HA-Persistenz-Speicher gemappt, überlebt Updates und Neustarts.

| Datei | Inhalt |
|---|---|
| `/data/shots.json` | Maschinendaten aller synchronisierten Shots |
| `/data/annotations.json` | Notizen und Bewertungen (getrennte Datei, sync-sicher) |
| `/data/coffee_library.json` | Bohnen- und Mühlenbibliothek |
| `/data/trash.json` | Gelöschte Shots (automatisch nach 30 Tagen bereinigt) |
| `/data/blocklist.json` | Shot-IDs die nie erneut synchronisiert werden sollen |

## API-Endpunkte (intern)

| Endpunkt | Methode | Beschreibung |
|---|---|---|
| `/shots.json` | GET | Alle Shots mit Annotationen |
| `/api/status` | GET | Sync-Status, Shot-Anzahl, HA-Verbindung, GLP-Version |
| `/api/token` | GET | Gibt den API-Token zurück (Rate-Limit, siehe unten) |
| `/api/sync` | POST | Manuellen Sync auslösen (Rate-Limit: max. 1×/30 s) |
| `/api/shots/:id/annotate` | POST | Annotation für Shot speichern |
| `/api/shots/:id/delete` | POST | Shot in den Papierkorb verschieben |
| `/api/live/data` | GET | Aktuelle Live-Daten (Fetch-Polling, 1-Sekunden-Intervall) |
| `/api/debug/machine` | GET | Rohe Antwort des Controllers von `/api/system/status` |

## Sicherheit

### API-Token

Port 8099 ist durch einen automatisch generierten API-Token geschützt:

- Beim ersten Start generiert die App einen zufälligen 64-stelligen Token mit Go-`crypto/rand` (Betriebssystem-CSPRNG) und speichert ihn in `/data/api_token.txt`.
- `GET /api/token` gibt den Token an **jeden Aufrufer zurück, der Port 8099 erreichen kann**, begrenzt auf 10 Anfragen pro Minute je Quelladresse.
- Alle anderen `/api/*`- und `/shots.json`-Anfragen müssen den Header `X-GLP-Token: <token>` enthalten.
- Anfragen über **HA Ingress** umgehen die Token-Prüfung — sie werden bereits durch HA authentifiziert.
- Browser-UI, HA-Integration, installierbare PWA und Order Card (Direkt-URL-Modus) holen sich den Token automatisch beim Laden; der Token wird nicht im Browser zwischengespeichert — jeder Ladevorgang fordert einen frischen an.
- Token erneuern: `/data/api_token.txt` löschen und App neu starten.

**Vertrauensmodell:** Der API-Token gewährt vollen API-Zugriff, inklusive `/api/restore`, das die gesamte Datenbank löscht und ersetzt. Seit v2.19.2 gibt `/api/token` diesen Token an jeden heraus, der Port 8099 erreichen kann — die Erreichbarkeit des Ports ist damit innerhalb deines LANs die eigentliche Sicherheitsgrenze, nicht die Token-Prüfung selbst. Das ist eine bewusste Abwägung fürs Heimnetz: Die installierbare PWA und der Direkt-URL-Modus der Order Card haben keine andere Möglichkeit, an einen Token zu kommen (kein Eingabefeld, kein clientseitiger Cache seit v2.19.1) — eine frühere Version, die den Endpunkt auf HA-Supervisor-interne Aufrufer beschränkte, brach beide Clients vollständig, sobald der zwischengespeicherte Token entfernt wurde. Behandle die Erreichbarkeit von Port 8099 so, wie du die Erreichbarkeit der Datenbank selbst behandeln würdest, und gib ihn nie über dein lokales Netz hinaus frei.

### Sonstiges

- **Hostnamen-Prüfung (ab v3.4.0):** Die App lehnt Anfragen für unbekannte Hostnamen ab (Schutz vor DNS-Rebinding). IP-Adressen, `localhost`, der Home-Assistant-Hostname und lokale Namen (`.local`, `.lan`, `.home.arpa`, `.fritz.box`) werden immer akzeptiert; eigene Domains trägst du in der Option `allowed_hosts` ein, siehe [Installation & Konfiguration](Configuration-de).
- Das MQTT-Broker-Passwort wird nie an den Browser gesendet.
- Der HA-API-Zugriff ist **ausschließlich lesend** via Supervisor-Token (`SUPERVISOR_TOKEN`). Die einzige Schreib-Operation ist das Schalten der konfigurierten `switch_entity` bei der Steckdosen-Steuerung.
- Alle Benutzereingaben (Annotationen, Bibliothekseinträge) werden serverseitig mit Feldlängenlimits validiert.
- Shot-IDs werden als ganze Zahlen im bekannten Bereich validiert bevor Datei-Operationen ausgeführt werden.

## Sync-Verhalten

Der Sync ist **inkrementell und einseitig**: die App merkt sich die höchste lokale Shot-ID und holt nur Shots mit höherer ID von der Maschine. Lokal gelöschte Shots (in der Blockliste) werden nie erneut heruntergeladen.
