> **Sprache:** [English](Analytics) | **Deutsch**

# Analytics

Der **Statistiken**-Tab bietet eine aggregierte Sicht über alle gespeicherten Shots.

## Übersicht-KPIs

Shots gesamt, Ø Score, Kaffee gesamt, Shots diese Woche und längste tägliche Serie.

## Score-Trend

Linienchart der Shot-Scores über die Zeit mit gleitendem Durchschnitt. Filter: **30 Shots / 90 Shots / Alle**.

Seit v3.3.0 verwenden Scores in der Shot-Liste, auf der Share-Karte und in der API die eigene Zieltemperatur und das eigene Ziel-Verhältnis der Bohne, wie es die Score-Badges schon taten.

<!-- unreleased: publish with next release -->
## Übersichtszeile und Monatskalender

Über den Diagrammen sagt eine **Übersicht**-Zeile in einem Satz, wie es mit deinen Shots läuft: die Zahl der Shots der letzten 30 Tage mit ihrem Durchschnittsscore (zum Beispiel „42 Shots, Ø 81"), wie die letzte Woche zu diesem Schnitt steht (**deutlich über dem Schnitt**, **über dem Schnitt**, **im Schnitt**, **unter dem Schnitt** oder **deutlich unter dem Schnitt** — sobald die letzte Woche mindestens drei bewertete Shots hat), deine beste Bohne der letzten 30 Tage (**Bestes: Bohne, Ø Score** — braucht mindestens zwei bewertete Shots dieser Bohne) und ab sieben Tagen deine aktuelle Serie (**N Tage am Stück**).

Darunter beginnt der **Shot-Kalender** mit einem **Monatskalender**: eine Zelle pro Tag, Montag zuerst, mit Pfeilen zum vorigen und nächsten Monat (der aktuelle Monat ist der letzte, den du öffnen kannst; bleibt die App über einen Monatswechsel geöffnet, springt sie von selbst in den neuen Monat).

- Ein Tag mit Shots zeigt das Foto der Bohne, die du an diesem Tag am häufigsten gezogen hast, als runde Vorschau — oder die Tageszahl auf einer Scheibe, wenn diese Bohne kein Foto hat. Die Ringfarbe folgt dem Durchschnittsscore des Tages auf der App-weiten Score-Skala, und die Vorschau wächst mit der Zahl der Shots (1, 2, 3 oder mehr).
- Beim Überfahren eines Tages erscheinen Datum, Shot-Zahl, Durchschnittsscore und Hauptbohne, dazu **Barista-Marathon** bei Tagen mit sechs oder mehr Shots und **Neue Packung** an dem Tag, an dem eine Bohne zum ersten Mal gezogen wurde.
- Ein Tipp auf einen Tag öffnet eine Liste der Shots dieses Tages mit Uhrzeit, Profil und Score; ein Tipp auf einen Shot springt zu ihm, Esc schließt die Liste.

Die unten beschriebene 12-Monats-Heatmap bleibt als kompakte Jahresübersicht darunter erhalten.
<!-- /unreleased -->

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
