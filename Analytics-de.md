> **Sprache:** [English](Analytics) | **Deutsch**

# Analytics

Der **Statistiken**-Tab bietet eine aggregierte Sicht über alle gespeicherten Shots.

## Übersicht-KPIs

Shots gesamt, Ø Score, Kaffee gesamt, Shots diese Woche und längste tägliche Serie.

## Score-Trend

Linienchart der Shot-Scores über die Zeit mit gleitendem Durchschnitt. Filter: **30 Shots / 90 Shots / Alle**.

Seit v3.3.0 verwenden Scores in der Shot-Liste, auf der Share-Karte und in der API die eigene Zieltemperatur und das eigene Ziel-Verhältnis der Bohne, wie es die Score-Badges schon taten.

## Statistiken, neu gestaltet (ab v3.4.0)

Der Statistiken-Tab liest sich jetzt wie die Kaffee-Bibliothek: offene Abschnitte, auf breiten Bildschirmen zwei Spalten und die selteneren Diagramme eingeklappt. Er beginnt mit einem einzeiligen **Urteil** (Shots und Ø Score des gewählten Zeitraums, Vergleich der letzten Woche, deine beste Bohne, deine aktuelle Serie), und eine feste Werkzeugleiste filtert die ganze Seite nach Zeitraum, Bohne oder Profil. Die Abschnitts-Zähler nennen den gewählten Zeitraum, und das Urteil nennt die Maschine(n), die die Zahlen abdecken.

- **Kaffeejahr:** ein Tagesraster des Jahres mit Serien und perfekten Shot-Tagen; ein Tippen auf einen Tag zeigt seine Shots.
- **Überraschende Fakten:** ein paar Fakten über deine eigenen Kaffeegewohnheiten, einen Tipp von den Details entfernt.
- **Bohnen nach Score:** deine Bohnen stehen in einem Regal nach Score sortiert (nur vollständige Reihen, mit Fotos); ein Tipp auf eine Bohne zeigt ihre Details.
- **Kaffee-Karte:** zeigt nur deine Herkunftsländer statt des ganzen Globus, zeichnet Routen zu deiner Tasse und zeigt mit einem Tipp die Bohnen jedes Landes (siehe *Kaffee-Weltkarte* unten).
- **Score-Trend:** nutzt die Score-Farben, eine monotone Kurve, ein Popover am Klickpunkt und dein Rezept im Schnitt. Auf dem Smartphone bleibt er auch bei langen Zeiträumen ruhig.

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

Der Heimatpunkt („Deine Tasse") nutzt das Heimatland, das du unter Einstellungen → Darstellung wählst (v3.10.0): **Automatisch**, ein Land oder **Keine**. Die Wahl gilt auf jedem Gerät. Die Länderzahl passt immer zu den Ländern, die unter dem aktuellen Filter gezeigt werden.

## Mühlen-Auswertung

Kacheln gruppiert nach Mühle (aus den Annotationen), analog zur Bohnen-Auswertung.

## Dosis & Ratio-Verteilung

Zwei Histogramme: Dosis-Verteilung (g) und Brew-Ratio-Verteilung, aus annotierten Shots gebaut.

## Tageszeit

Balkendiagramm der Shots nach Tagesstunde, eingefärbt nach Durchschnittsscore.

## Profil-Performance

Horizontales Balkendiagramm mit Durchschnittsscore je Profil, sortiert von bestem zu schlechtestem. Farbe folgt der app-weiten Score-Farbskala (Grün ≥90, Gelb ≥70, Rot darunter — seit v2.4.0 app-weit vereinheitlicht, siehe [Features](Features-de#shot-score)). Hover über einen Balken zeigt die Gesamt-Shot-Anzahl für dieses Profil.

## Wochentag × Uhrzeit-Heatmap

![Statistiken-Ansicht mit Wochentag-Uhrzeit-Heatmap, Bohnen-Rangliste, Maschinenvergleich und Dial-In-Verlauf](images/analytics-machines.png)

Eine echte 7×24-Matrix der Shot-Anzahl nach Wochentag und Uhrzeit, in der gleichen rot-abgestuften Optik wie der Shot-Kalender oben. Die Wochentags-Beschriftungen kommen aus der Browser-Locale (`Intl`/`toLocaleDateString`) statt aus einer fest hinterlegten Übersetzung — dieselbe Konvention wie bei den Monatsbeschriftungen an anderer Stelle in Analytics.

## Bohnen-Rangliste

Eine sortierbare Tabelle: Bohnenname, Anzahl Shots, Durchschnittsscore, zuletzt verwendeter Mahlgrad und ein Trendindikator, der die letzten 5 bewerteten Shots einer Bohne mit den vorherigen 5 vergleicht. Klick auf eine Spaltenüberschrift sortiert danach; Klick auf die bereits aktive Spalte dreht die Sortierrichtung um.

## Maschinenvergleich

Erscheint nur, sobald **2 oder mehr Maschinen** registriert sind (siehe [Multi-Machine](Features-de#multi-machine-ab-v200)). Eine Tabelle mit Durchschnittsscore, Durchschnittsdauer und Temperatur-Stabilität (mittlere absolute Abweichung vom Zieltemperaturwert) je Maschine. Wertet bewusst alle Shots aus, unabhängig vom Topbar-Maschinenumschalter — ein Maschinenvergleich ist nur sinnvoll, wenn nichts herausgefiltert ist.

## Dial-In-Verlauf

Ein Liniendiagramm pro Bohne mit Mahlgrad und Score über die Shot-Reihenfolge dieser Bohne, mit Bohnen-Auswahl oberhalb des Charts. Nützlich, um auf einen Blick zu erkennen, ob aktuelle Dial-In-Anpassungen für eine Bohne den Score wirklich verbessern oder nur den Mahlgrad verschieben, ohne etwas zu bringen. Der Bohnen-Abgleich ist Groß-/Kleinschreibung-unabhängig, dieselbe Konvention wie bei der Mahlgrad-Vorschlagslogik an anderer Stelle in der App.

---

> **Tipp:** Je mehr Annotationen ausgefüllt sind (besonders Kaffee/Bohnen-Namen und Herkunftsländer), desto nützlicher werden Bohnen-Auswertung und Weltkarte.
