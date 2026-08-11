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

1. Home Assistant öffnen → **Einstellungen → Add-ons → Add-on Store**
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

### Beispiel

```yaml
sync_interval: 5
preheat_time: 20
enable_orders: false
```

### ⚠ Konfigurationsänderung (ab v2.32.0) — `machine_host` / `switch_entity` entfernt

Der Konfiguration-Tab des Add-ons enthielt früher auch `machine_host` (die Controller-URL der Standardmaschine) und `switch_entity` (deren HA-Schalter). **Beide Felder sind ab v2.32.0 aus dem Konfiguration-Tab verschwunden.** Bei einem Update von einer älteren Version wird dein bestehender Wert automatisch übernommen — keine Aktion nötig, kein Datenverlust. Wenn du (oder eine Automation/ein Skript) diese Felder bisher direkt über den Konfiguration-Tab des Add-ons verwaltet hast, hat das ab jetzt keine Wirkung mehr: Host und Schalter-Entität der Standardmaschine werden jetzt vollständig unter **Einstellungen → Maschinen** in der App konfiguriert, genau wie bei jeder zusätzlichen Maschine schon bisher. Ein einmaliger In-App-Hinweis verweist bestehende Installationen mit einem noch nicht bestätigten Altwert auf Einstellungen → Maschinen.

### Multi-Machine (ab v2.0.0)

Jede Maschine — auch die Standardmaschine — wird über **Einstellungen → Maschinen** in der App selbst hinzugefügt und konfiguriert, nicht über den Konfiguration-Tab des Add-ons. Siehe [Features](Features-de#multi-machine-ab-v200) und [Kompatibilität](Compatibility-de#multi-machine-ab-v200).

## Steckdosen-Steuerung (optional)

Wenn für eine Maschine unter **Einstellungen → Maschinen** eine Schalter-Entität konfiguriert ist, erscheint ein **⏻ Schalter-Button** in der Sidebar-Fußzeile:

- **Grün** → Maschine ist eingeschaltet
- **Grau** → Maschine ist ausgeschaltet
- Klicken togglet den Switch über die HA-API

Der **Live-Tab** wird automatisch deaktiviert wenn die Maschine ausgeschaltet ist.

## Auto-Sync

Das Add-on prüft `sensor.gaggiuino_latest_shot_id` alle 30 Sekunden im Hintergrund. Wenn der Sensorwert steigt, wird automatisch ein Sync ausgelöst. Erfordert die [Gaggiuino HA-Integration](https://github.com/mxkissnr/glp-integration).
