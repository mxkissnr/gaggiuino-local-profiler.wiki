> **Sprache:** **Deutsch** | [English](Home)

# Gaggiuino Local Profiler — Dokumentation

Lokales Shot-Profiling-Dashboard für [Gaggiuino](https://gaggiuino.github.io/)-basierte Espressomaschinen. Synchronisiert Shots automatisch, visualisiert Extraktionsprofile und bietet einen Echtzeit-Live-Modus — direkt aus Home Assistant.

## Seiten

| | |
|---|---|
| [Architektur](Architecture-de) | Wie Add-on, Integration und Lovelace-Karte zusammenspielen |
| [Features](Features-de) | Vollständige Feature-Übersicht |
| [Installation & Konfiguration](Configuration-de) | Einrichtung, Optionen, Steckdosen-Steuerung |
| [Verwendung](Usage-de) | Shot-Archiv, Live-Modus, Vergleich, Vollbild |
| [Shot-Score](Shot-Score-de) | Wie der 0–100 Score berechnet wird |
| [Analytics](Analytics-de) | Score-Trend, Kalender-Heatmap, Bohnen-Auswertung, Profil-Performance |
| [Kaffee-Bibliothek](Coffee-Library-de) | Bohnen- und Mühlendatenbank mit Autocomplete |
| [Exporte](Exports-de) | .shot-Export, CSV-Export |
| [Kompatibilität](Compatibility-de) | Unterstützte Firmware und Hardware |
| [Daten & Sicherheit](Data-and-Security-de) | Speicherstruktur, API-Endpunkte, Sicherheitsmodell |

## GLP-Ökosystem

GLP besteht aus drei Komponenten — alle drei installieren für das vollständige Erlebnis:

| Komponente | Beschreibung | Installation |
|---|---|---|
| **GLP Add-on** | Kern — Shot-Speicher, Web-UI, REST-API | Dieses Add-on |
| **GLP HA-Integration** | HA-Sensoren, Events, Automationen | [HACS](https://github.com/mxkissnr/gaggiuino-profiler-integration) |
| **GLP Lovelace-Karte** | Maschinenstatus-Karte fürs Dashboard | [HACS](https://github.com/mxkissnr/glp-lovelace-card) |

→ Siehe [Architektur](Architecture-de) für das vollständige Diagramm und die Erklärung.

## Schnellstart

1. Repository zu Home Assistant hinzufügen: **Einstellungen → Add-ons → Add-on Store → ⋮ → Repositories**
2. **Gaggiuino Local Profiler** installieren
3. `machine_url` auf die API-URL des Controllers setzen (z.B. `http://192.168.1.42/api/shots`)
4. Add-on starten und Dashboard über **Web-Oberfläche öffnen** aufrufen

```bash
# Verbindung im HA-Terminal testen:
curl http://<gaggiuino-ip>/api/shots/latest
```

## Links

- [GitHub — GLP Add-on](https://github.com/mxkissnr/gaggiuino-local-profiler)
- [GitHub — GLP HA-Integration](https://github.com/mxkissnr/gaggiuino-profiler-integration)
- [GitHub — GLP Lovelace-Karte](https://github.com/mxkissnr/glp-lovelace-card)
- [Releases & Changelog](https://github.com/mxkissnr/gaggiuino-local-profiler/releases)
- [Issues & Feedback](https://github.com/mxkissnr/gaggiuino-local-profiler/issues)
- [Gaggiuino Projekt](https://gaggiuino.github.io/)
