> **Sprache:** **Deutsch** | [English](Compatibility)

# Kompatibilität

## Software (Gaggiuino-Firmware)

GLP benötigt die **Gaggiuino-Web-Interface-Firmware** (GCP — Gaggiuino Control Panel), die eine HTTP-REST-API bereitstellt. Die ältere reine Serial/USB-Firmware wird nicht unterstützt.

### Benötigte API-Endpunkte

| Endpunkt | Zweck |
|---|---|
| `GET /api/shots` / `GET /api/shots/latest` | Shot-Archiv-Sync |
| `GET /api/system/status` | Live-Modus (Brew-Status, Druck, Temp, Gewicht) |
| `GET /api/system/info` | Firmware-Version (optional, wird ignoriert wenn nicht vorhanden) |

### Brew-Erkennung

Das Add-on unterstützt mehrere Feldnamen über verschiedene Firmware-Versionen:

| Feld | Firmware-Variante |
|---|---|
| `brewSwitchState` | Aktuelle GCP-Builds |
| `brewActive` | Ältere Builds |
| `isBrewing` | Alternative Benennung |

Wenn keines dieser Felder in `/api/system/status` vorhanden ist, funktioniert die Brew-Erkennung im Live-Modus nicht.

> **Getestet mit:** Gaggiuino GCP-Firmware (ESP32-basiert). Ältere Builds mit derselben API-Oberfläche sollten funktionieren. Fehlt ein Endpunkt, degradiert GLP graceful — Live-Modus oder Versionsanzeige können eingeschränkt sein.

## Hardware (Espressomaschine)

GLP kommuniziert ausschließlich mit dem Gaggiuino-Controller — nicht direkt mit der Maschinenhardware. Funktioniert mit jeder Gaggiuino-modifizierten Maschine.

**Getestet und bestätigt:**
- Gaggia Classic (vor 2015)
- Gaggia Classic Pro / Evo

Andere Gaggia-Modelle mit Gaggiuino-Installation sollten funktionieren, wurden aber nicht explizit getestet. Community-Berichte willkommen — [Issue öffnen](https://github.com/mxkissnr/gaggiuino-local-profiler/issues) wenn du Kompatibilität mit einem anderen Modell bestätigen kannst.
