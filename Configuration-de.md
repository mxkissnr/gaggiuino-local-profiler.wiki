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
| `machine_url` | API-URL des Gaggiuino-Controllers | `http://gaggia.intern/api/shots` |
| `sync_interval` | Automatischer Sync-Intervall in Minuten (1–60) | `5` |
| `switch_entity` | HA-Switch-Entität zum Ein-/Ausschalten der Maschine | *(leer)* |

### Beispiel

```yaml
machine_url: "http://192.168.1.42/api/shots"
sync_interval: 5
switch_entity: "switch.espresso_steckdose"
```

### Multi-Machine (ab v2.0.0)

Diese Add-on-Optionen konfigurieren nur die **erste/Standard-Maschine** (wird beim Update automatisch geseedet — keine manuellen Schritte nötig). Weitere Maschinen (Gaggiuino oder der experimentelle GaggiMate-Adapter) fügst du über **Einstellungen → Maschinen** in der App selbst hinzu, nicht über den Konfiguration-Tab des Add-ons. Siehe [Features](Features-de#multi-machine-ab-v200) und [Kompatibilität](Compatibility-de#multi-machine-ab-v200).

## Steckdosen-Steuerung (optional)

Wenn `switch_entity` konfiguriert ist, erscheint ein **⏻ Schalter-Button** in der Sidebar-Fußzeile:

- **Grün** → Maschine ist eingeschaltet
- **Grau** → Maschine ist ausgeschaltet
- Klicken togglet den Switch über die HA-API

Der **Live-Tab** wird automatisch deaktiviert wenn die Maschine ausgeschaltet ist.

## Auto-Sync

Das Add-on prüft `sensor.gaggiuino_latest_shot_id` alle 30 Sekunden im Hintergrund. Wenn der Sensorwert steigt, wird automatisch ein Sync ausgelöst. Erfordert die [Gaggiuino HA-Integration](https://github.com/mxkissnr/glp-integration).
