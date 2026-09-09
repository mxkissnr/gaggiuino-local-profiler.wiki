> **Sprache:** **Deutsch** | [English](Compatibility)

# Kompatibilität

## Multi-Machine (ab v2.0.0)

GLP kann mehr als eine Maschine aus einer einzigen Add-on-Instanz verwalten — **Einstellungen → Maschinen**. Jede Maschine hat einen **Typ**: `gaggiuino` (vollständig unterstützt, siehe unten) oder `gaggimate` (**experimentell**, siehe unten). Die erste Maschine (aus der Alt-Option `machine_host` des Add-ons geseedet) ist immer Gaggiuino und immer die Standard-Maschine — bestehende Einzelmaschinen-Installationen aktualisieren sich automatisch, keine manuellen Schritte nötig.

> **Seit v2.14.0 explizit dokumentiert:** Der `type` legt den **Firmware-Adapter** fest, mit dem GLP spricht — keine physische Markenangabe. Es gibt keinerlei Gaggia-spezifische (oder sonst markenspezifische) Logik im Code. Jede Einkreiser-Maschine mit einem Gaggiuino- oder GaggiMate-Board — Gaggia Classic, Rancilio Silvia, Lelit und andere — funktioniert identisch, sobald der passende `type` gewählt ist.

| | Gaggiuino | GaggiMate |
|---|---|---|
| Live-Status | ✅ | ✅ |
| Shot-Historie-Sync | ✅ | ✅ |
| Profil lesen | ✅ | ✅ |
| Profil erstellen/bearbeiten | ✅ | ✅ (seit v3.0.0 — Standard- + Pro-Profile, direkt an die Maschine gespeichert) |
| Brühen aus GLP starten/stoppen | ✅ (nur Erkennung über physischen Schalter — GLP sendet nie selbst einen Startbefehl) | ❌ (GaggiMates eigene API hat für keinen Client einen Start/Stop-Befehl) |
| Gegen echte Hardware verifiziert | ✅ | ❌ **noch nicht** — nur anhand von GaggiMates veröffentlichter Protokollbeschreibung gebaut |
| Settings-/Steuerungs-API-Proxy (ab v2.24.0, nur Backend, noch ohne GLP-UI) | ✅ | ❌ (501) |
| MQTT-Live-Datenübertragung (ab v2.27.0, Alternative zu WebSocket, nur Standardmaschine) | ✅ | ❌ |

*Die Shot-Historie-Synchronisierung für Nicht-Standardmaschinen funktionierte erst ab v2.2.0 tatsächlich — frühere v2.0.0/v2.1.0-Installationen ließen sich eine zweite Maschine hinzufügen und testen, deren Shots wurden aber nie tatsächlich abgeholt.*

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

## Software (GaggiMate-Firmware) — experimentell

GLPs [GaggiMate](https://github.com/jniebuhr/gaggimate)-Adapter ist ein von Grund auf selbst geschriebener Client gegen GaggiMates eigene, veröffentlichte JSON-WebSocket-Protokollbeschreibung (`ws://<host>/ws`) und deren `.slog`/`index.bin`-Shot-Historie-Formate — kein Code oder Assets aus dem GaggiMate-Repository wurden in GLP übernommen. **Beim Entwickeln stand keine echte GaggiMate-Hardware zur Verfügung**, deshalb gilt das als experimentell, bis du es selbst gegen dein eigenes Gerät (oder GaggiMates offiziellen Desktop-Simulator — siehe die `sim/README.md` im [jniebuhr/gaggimate](https://github.com/jniebuhr/gaggimate)-Repository) verifiziert hast. Überall wo GLP eine GaggiMate-Maschine in der UI zeigt, ist sie deshalb als "experimentell" markiert.

## Hardware (Espressomaschine)

GLP kommuniziert ausschließlich mit dem Gaggiuino- oder GaggiMate-Controller — nicht direkt mit der Maschinenhardware. Funktioniert mit jeder Gaggiuino- oder GaggiMate-modifizierten Maschine.

**Getestet und bestätigt (Gaggiuino):**
- Gaggia Classic (vor 2015)
- Gaggia Classic Pro / Evo

Andere Gaggia-Modelle mit Gaggiuino-Installation sollten funktionieren, wurden aber nicht explizit getestet. GaggiMate-modifizierte Maschinen wurden bisher gar nicht gegen echte Hardware getestet (siehe oben). Community-Berichte willkommen — [Issue öffnen](https://github.com/mxkissnr/gaggiuino-local-profiler/issues) wenn du Kompatibilität mit einem anderen Modell oder ein funktionierendes GaggiMate-Setup bestätigen kannst.
