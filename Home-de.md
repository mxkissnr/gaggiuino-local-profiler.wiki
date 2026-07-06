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

GLP besteht aus vier Komponenten — alle installieren für das vollständige Erlebnis:

| Komponente | Beschreibung | Installation |
|---|---|---|
| **GLP Add-on** | Kern — Shot-Speicher, Kaffee-Bibliothek, Web-UI, REST-API | Dieses Add-on |
| **GLP HA-Integration** | HA-Sensoren, Events, Automationen, REST-Proxy für die Karten | [HACS](https://github.com/mxkissnr/glp-integration) |
| **GLP Lovelace-Karte** | Maschinenstatus- und Shot-Karte fürs Dashboard | [HACS](https://github.com/mxkissnr/glp-lovelace-card) |
| **GLP Order Card** | Kundenseitige Bestellkarte fürs Dashboard | [HACS](https://github.com/mxkissnr/glp-order-card) |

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

## Was ist neu?

Version 1.98.0 ist eine Wartungs-/Politur-Runde: ein behobener Gruppierungs-Bug bei Kunden-Statistiken, mobilfreundliche CSV-/.shot-/Backup-Exporte (nativer Share-Sheet), ein reparierter Milch-Bestandsabzug bei Bestellabschluss mit einem 🥛-Toggle für milch-basierte Varianten, eine aufklappbare Monatsgruppierung in der Shots-Sidebar, Mühlen mit Mahlwerk-Typ/Kaufdatum/Foto, ein manuelles Zubereitungsempfehlung-Feld bei Bohnen (Temperatur/Verhältnis/Zeit — kein Shop liefert das als strukturierte Daten) sowie ein `scripts/dev-stats.mjs`-Aktivitäts-/Kosten-Snapshot. Details im [Changelog](https://github.com/mxkissnr/gaggiuino-local-profiler/releases).

Version 1.97.0 war eine große Bibliotheks-/Statistik-Runde: strukturierte Geschmacksnoten mit einem **Kaffee-Aroma-Rad** (SCA/WCR-Struktur), eine **interaktive Weltkarte** der Bohnen-Herkünfte (Zoom/Pan, geocodete Anbau-Regionen), Import von **elbgold.com** als dritter Rösterei-Quelle, Röstung (Espresso/Filter/Omni), Produktbilder, eine berechnete Bohnen-Bewertung sowie Höhenlage/Importeur/Ernte/Preis/Produzent/Zertifizierung-Felder.

## Links

- [GitHub — GLP Add-on](https://github.com/mxkissnr/gaggiuino-local-profiler)
- [GitHub — GLP HA-Integration](https://github.com/mxkissnr/glp-integration)
- [GitHub — GLP Lovelace-Karte](https://github.com/mxkissnr/glp-lovelace-card)
- [GitHub — GLP Order Card](https://github.com/mxkissnr/glp-order-card)
- [Releases & Changelog](https://github.com/mxkissnr/gaggiuino-local-profiler/releases)
- [Issues & Feedback](https://github.com/mxkissnr/gaggiuino-local-profiler/issues)
- [Gaggiuino Projekt](https://gaggiuino.github.io/)
