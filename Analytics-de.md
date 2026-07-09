> **Sprache:** [English](Analytics) | **Deutsch**

# Analytics

Der **Analytics**-Tab bietet eine aggregierte Sicht über alle gespeicherten Shots.

## Übersicht-KPIs

Shots gesamt, Ø Score, Kaffee gesamt, Shots diese Woche und längste tägliche Serie.

## Score-Trend

Linienchart der Shot-Scores über die Zeit mit gleitendem Durchschnitt. Filter: **30 Shots / 90 Shots / Alle**.

## Shot-Kalender

GitHub-artiger Heatmap für die letzten 52 Wochen. Zellgröße passt sich automatisch der verfügbaren Breite an — kein horizontales Scrollen.

- Dunkleres Rot = mehr Shots an diesem Tag
- Hover zeigt Datum, Anzahl Shots und Durchschnittsscore

## Persönliche Bestleistungen

Bester Shot (direkt verlinkt), längste Serie, Lieblingsbohne/-profil und aktivster Tag.

## Bohnen-Auswertung

Kacheln gruppiert nach Kaffee-Bohne. Jede Kachel zeigt Shots, Durchschnittsscore, besten Score und Durchschnittsdauer. Nur Shots mit eingetragenem Kaffee-Namen.

## Kaffee-Weltkarte

![Statistiken-Ansicht mit interaktiver Kaffee-Weltkarte](images/analytics.png)

Interaktive Karte deiner Bohnen-Herkünfte, gerendert mit [Apache ECharts](https://echarts.apache.org/):

- **Scrollen/Pinchen zum Zoomen, Ziehen zum Verschieben** (`roam: true`, Zoom zwischen 1× und 12× begrenzt)
- Eine **Choropleth**-Ebene füllt jedes Land mit mindestens einer Herkunftsbohne flächig mit der App-eigenen Amber/Orange-Akzentfarbe (folgt dem aktiven Theme/Akzent) — ein einfacher "hier kommt Kaffee her"-Indikator statt eines Farbverlaufs nach Shot-Anzahl
- Ein pulsierender **Punkt pro Bohne** — an der geocodeten Anbau-Region der Bohne, falls vorhanden (siehe [Kaffee-Bibliothek](Coffee-Library-de) → Anbau-Region), sonst ein leicht versetzter Ersatzpunkt am Länder-Mittelpunkt; Punkte mit mindestens einem erfassten Shot sind immer beschriftet, eng beieinanderliegende Beschriftungen werden automatisch ausgeblendet, um lesbar zu bleiben
- Die Startansicht **rahmt automatisch** die Länder/Punkte mit tatsächlichen Daten statt immer den ganzen Globus zu zeigen — danach lässt sich frei schwenken/zoomen
- Hover über ein Land zeigt Flagge, lokalisierten Namen, Shot-Anzahl und Bohnennamen; Hover über einen Punkt zeigt Bohnenname und Region

Der Weltumriss ist mit der App gebündelt (`countries-110m.json`, clientseitig via `topojson-client` konvertiert) — es wird kein externer Kartendienst genutzt. Bohnen brauchen ein gesetztes **Herkunftsland** in der Bibliothek, um überhaupt zu erscheinen; ohne mindestens eine Bohne mit Herkunftsland zeigt die Karte einen Hinweis statt eines Diagramms.

Länder, deren Umriss den Antimeridian kreuzt (Russlands arktische Inseln, Fidschi), zeigten früher eine störende gerade Linie über die gesamte Kartenbreite, da die rohe Konvertierung diese Ringe nicht an der Datumsgrenze durchtrennt. Ihre Ringe werden jetzt vor dem Zeichnen korrekt aufgeteilt und geschlossen, sodass die Karte unabhängig davon sauber bleibt, welche Länder Herkunftsdaten haben.

## Mühlen-Auswertung

Kacheln gruppiert nach Mühle (aus den Annotationen), analog zur Bohnen-Auswertung.

## Dosis & Ratio-Verteilung

Zwei Histogramme: Dosis-Verteilung (g) und Brew-Ratio-Verteilung, aus annotierten Shots gebaut.

## Tageszeit

Balkendiagramm der Shots nach Tagesstunde, eingefärbt nach Durchschnittsscore.

## Profil-Performance

Horizontales Balkendiagramm mit Durchschnittsscore je Profil, sortiert von bestem zu schlechtestem. Farbe folgt der Score-Skala. Hover über einen Balken zeigt die Gesamt-Shot-Anzahl für dieses Profil.

---

> **Tipp:** Je mehr Annotationen ausgefüllt sind (besonders Kaffee/Bohnen-Namen und Herkunftsländer), desto nützlicher werden Bohnen-Auswertung und Weltkarte.
