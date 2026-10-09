> **Sprache:** **Deutsch** | [English](Configuration)

# Installation & Konfiguration

## Voraussetzungen

- Gaggiuino-Controller per HTTP vom Home Assistant Host erreichbar
- Gaggiuino HA-Integration installiert (optional — erforderlich für Auto-Sync via `latest_shot_id`)

Verbindung im HA-Terminal testen:
```bash
curl http://<gaggiuino-ip>/api/shots/latest
```

## Installation

1. Home Assistant öffnen → **Einstellungen → Apps → App Store**
2. **⋮ → Repositories** und hinzufügen: `https://github.com/mxkissnr/gaggiuino-local-profiler`
3. **Gaggiuino Local Profiler** suchen und **Installieren** klicken
4. Optionen konfigurieren (siehe unten)
5. **Starten** → **Web-Oberfläche öffnen**

## Optionen

| Option | Beschreibung | Standard |
|---|---|---|
| `sync_interval` | Automatischer Sync-Intervall in Minuten (1–60) | `5` |
| `preheat_time` | Aufheizzeit in Minuten für den Vorheiz-Timer | `20` |
| `enable_orders` | Bestellverwaltungs-Tab aktivieren | `false` |
| `debug_logging` | Ausführliches Diagnose-Logging | `false` |
| `allowed_hosts` | Zusätzliche Hostnamen, auf die die App antwortet, durch Kommas getrennt. Seit v3.4.0 lehnt die App Anfragen für unbekannte Hostnamen ab; sie antwortet immer auf IP-Adressen, `localhost`, ihren Home-Assistant-Hostnamen und lokale Netzwerknamen wie `.local`, `.lan`, `.home.arpa` oder `.fritz.box`. Trage hier deine eigene Domain ein, wenn du die App über einen Reverse Proxy erreichst, zum Beispiel `glp.example.com`. | leer |

> **Vor dem Update auf v3.4.0:** Wenn du GLP unter einer eigenen Domain öffnest, zum Beispiel über einen Reverse Proxy, trage diese Domain gleich nach dem Update unter `allowed_hosts` ein, sonst funktioniert diese Adresse nicht mehr. Die Home-Assistant-Seitenleiste, IP-Adressen und lokale Namen funktionieren ohne Änderung weiter.

### Beispiel

```yaml
sync_interval: 5
preheat_time: 20
enable_orders: false
```

### ⚠ Konfigurationsänderung (ab v2.32.0) — `machine_host` / `switch_entity` entfernt

Der Konfiguration-Tab der App enthielt früher auch `machine_host` (die Controller-URL der Standardmaschine) und `switch_entity` (deren HA-Schalter). **Beide Felder sind ab v2.32.0 aus dem Konfiguration-Tab verschwunden.** Bei einem Update von einer älteren Version wird dein bestehender Wert automatisch übernommen — keine Aktion nötig, kein Datenverlust. Wenn du (oder eine Automation/ein Skript) diese Felder bisher direkt über den Konfiguration-Tab der App verwaltet hast, hat das ab jetzt keine Wirkung mehr: Host und Schalter-Entität der Standardmaschine werden jetzt vollständig unter **Einstellungen → Maschinen** in der App konfiguriert, genau wie bei jeder zusätzlichen Maschine schon bisher. Ein einmaliger In-App-Hinweis verweist bestehende Installationen mit einem noch nicht bestätigten Altwert auf Einstellungen → Maschinen.

### Multi-Machine (ab v2.0.0)

Jede Maschine — auch die Standardmaschine — wird über **Einstellungen → Maschinen** in der App selbst hinzugefügt und konfiguriert, nicht über den Konfiguration-Tab der App. Siehe [Features](Features-de#multi-machine-ab-v200) und [Kompatibilität](Compatibility-de#multi-machine-ab-v200).

## Steckdosen-Steuerung (optional)

Wenn für eine Maschine unter **Einstellungen → Maschinen** eine Schalter-Entität konfiguriert ist, erscheint ein **⏻ Schalter-Button** in der Sidebar-Fußzeile:

- **Grün** → Maschine ist eingeschaltet
- **Grau** → Maschine ist ausgeschaltet
- Klicken togglet den Switch über die HA-API

Der **Live-Tab** wird automatisch deaktiviert wenn die Maschine ausgeschaltet ist.

## Auto-Sync

Die App prüft `sensor.gaggiuino_latest_shot_id` alle 30 Sekunden im Hintergrund. Wenn der Sensorwert steigt, wird automatisch ein Sync ausgelöst. Erfordert die [Gaggiuino HA-Integration](https://github.com/mxkissnr/glp-integration).
