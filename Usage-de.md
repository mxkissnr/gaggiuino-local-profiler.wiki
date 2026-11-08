> **Sprache:** **Deutsch** | [English](Usage)

# Verwendung

## Shot-Archiv

![Shots-Ansicht mit Druck-/Fluss-/Gewichts-/Temperaturchart](images/shots.png)

1. App starten und Dashboard über **Web-Oberfläche öffnen** aufrufen
2. Shots erscheinen nach dem ersten Sync in der Seitenleiste
3. Shot anklicken → Profil-Ansicht mit Chart und allen Messwerten
4. **⇄**-Button → Vergleichsmodus (Shot B aus der Sidebar wählen)
5. Notizen-Panel unterhalb des Charts → Daten eingeben und **Speichern** klicken
6. **⤢**-Button → Vollbild-Chart (dreht automatisch auf Querformat auf Mobile)
7. **‹**-Button → Sidebar einklappen für mehr Chart-Platz (Desktop)

Bei Sortierung nach "Neueste" werden Shots älter als der aktuelle Monat in der Sidebar zu einem aufklappbaren „Monat JJJJ"-Abschnitt zusammengefasst — der aktuelle Monat bleibt immer eine flache Liste. Andere Sortiermodi (Score/Bewertung/Dauer) behalten die flache Liste, da eine chronologische Gruppierung dort keinen Sinn ergäbe.

### Shot-Foto

Jeder Shot kann ein Foto haben (z.B. von Tasse/Crema) — Upload über das Notizen-Panel unterhalb des Charts. Nach der Dateiauswahl öffnet sich zuerst ein Zuschneide-Editor: Zoomen (Schieberegler, Mausrad oder Pinch-Geste) und per Ziehen verschieben, mit einer runden Live-Vorschau passend zur Thumbnail-Form, bestätigt mit **Übernehmen**. Das zugeschnittene Foto wird danach als Thumbnail mit Entfernen-Button gezeigt, sowie als kleines rundes Thumbnail neben dem Shot in der Sidebar-Liste. Klick auf das Thumbnail im Notizen-Panel öffnet es als Vollbild-Lightbox (schließbar per Klick auf den Hintergrund, den Schließen-Button oder Escape). Ein gespeichertes Foto lässt sich jederzeit mit **Foto zuschneiden** erneut zuschneiden; GLP behält das Original.

### Share-Karte

Der **Teilen**-Button erzeugt eine Instagram-taugliche Share-Karte (Quadrat- oder Story-Format) mit Chart, Score und Bohnenname des Shots. **Seit v2.13.3** übernimmt die Karte das tatsächlich aktive Theme und die Akzentfarbe statt eines hartcodierten dunklen Amber-Schnappschusses, und Gewicht und Temperatur im Chart teilen sich eine Achsenskalierung — dieselbe, die auch das Live-Chart verwendet — statt zwei unabhängiger, optisch irreführender Skalen. **Seit v2.13.4** entspricht die Bildsprache der Karte dem aktuellen App-Design: ein dickerer Donut-Score-Ring statt eines dünnen Kreis-Umrisses, einzeln umrandete Statistik-Kacheln statt einer gerahmten Tabelle, sowie eine einheitliche Chip-/Badge-Form durchgängig. Hat der Shot ein Foto, wird es als kleiner runder Avatar neben dem Bohnennamen auf der Karte gezeigt.

## Live-Modus

1. Tab **Live** oben im Dashboard anklicken
2. Sobald der Brew-Switch aktiv ist, startet die Echtzeit-Anzeige automatisch
3. Stat-Boxen und Chart aktualisieren sich sekündlich direkt vom Controller
4. Shot-Timer tickt smooth alle 100ms (client-seitig, re-synchronisiert mit Maschinendaten pro Poll)
5. Nach Ende des Bezugs wird der vollständige Shot automatisch synchronisiert

Der Live-Modus fragt `/api/system/status` direkt ab — **nicht** über HA-Sensoren. Brew-Start-Erkennung ist sofort.

### Datenquellen Live-Modus

| Feld | Quelle | Endpunkt |
|---|---|---|
| Brew-Switch | Gaggiuino direkt | `/api/system/status` → `brewSwitchState` |
| Druck | Gaggiuino direkt | `/api/system/status` → `pressure` |
| Temperatur | Gaggiuino direkt | `/api/system/status` → `temperature` |
| Gewicht / Fluss | Gaggiuino direkt | `/api/system/status` → `weight` |
| Auto-Sync | HA-Sensor (optional) | `sensor.gaggiuino_latest_shot_id` |

## Notizen

| Feld | Hinweis |
|---|---|
| Kaffee / Bohne | Autocomplete aus der Kaffee-Bibliothek |
| Mühle | Autocomplete aus der Kaffee-Bibliothek |
| Dosis (g) | Erforderlich für Ratio- und EY-Berechnung |
| Röstdatum | Automatisch aus Bibliothek; für Frische-Badge |
| TDS % | Erforderlich für EY-Berechnung |

### Eingefrorene Portion bei einem Shot

Wenn die aktive Packung der ausgewählten Bohne zum Shot-Zeitpunkt aufgetaute eingefrorene Portionen hat (v2.17.0), erscheint eine Auswahlreihe: eine Pille pro eingefrorener Portion (Datum + verbleibende/gesamte Anzahl) plus eine explizite **„nicht eingefroren"**-Pille — „nicht eingefroren" steht dabei immer neben den eingefrorenen Chargen zur Auswahl, damit auch das eine bewusste Entscheidung ist statt nur das Fehlen einer Wahl. Speichern oder Ändern der Auswahl passt automatisch den Restbestand dieser Portion in der [Kaffeebibliothek](Coffee-Library-de) an (reduziert bei Auswahl, rückgängig gemacht bei Abwahl oder Wechsel zu einer anderen Portion/Bohne). Ein kleines ❄-Badge markiert den Shot in der Shot-Liste, sobald eine Portion gesetzt ist.

## Extraction Yield (EY)

EY = (Bezugsgewicht × TDS %) / Dosis

| Farbe | Bereich | Bedeutung |
|---|---|---|
| Grün | 18–22 % | Optimale Extraktion |
| Gelb | 16–17 % oder 23–24 % | Leichte Unter-/Überextraktion |
| Rot | < 16 % oder > 24 % | Deutliche Unter-/Überextraktion |

## Shots löschen

| Was gelöscht wird | Ergebnis |
|---|---|
| Älterer Shot (nicht der neueste) | Sicher — bleibt gelöscht |
| Neuester Shot (höchste ID) | Kommt beim nächsten Sync zurück |
