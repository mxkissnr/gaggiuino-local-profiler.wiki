> **Sprache:** **Deutsch** | [English](Shot-Score)

# Shot-Score

Automatischer 0–100 Score, oben rechts in der Profil-Ansicht, als farbige Pill in der Sidebar und auf der GLP Shot Card. Der Score wird einmalig im App-Backend (`go/internal/shots/score.go`) berechnet und pro Shot mitgeliefert — Web-UI, Karten und HA-Integration zeigen denselben Wert.

## Farbskala

| Farbe | Bereich | Bedeutung |
|---|---|---|
| Grün | 88–100 | Sehr guter Bezug |
| Gelbgrün | 75–87 | Guter Bezug |
| Amber | 60–74 | Solider Bezug |
| Orange | 45–59 | Verbesserungswürdig |
| Rot | 0–44 | Problematischer Bezug |

## Berechnungsfaktoren

| Faktor | Gewichtung | Optimum | Bewertung |
|---|---|---|---|
| **Extraktionsdruck** | 25 % | 7–9,5 bar (Ø der Werte ≥ 5 bar) | 100 bei Optimum, lineare Abwertung außerhalb |
| **Temperatur** | 20 % | stabil **und** am Ziel | Stabilität (σ) kombiniert mit Genauigkeit ggü. (in Prioritätsreihenfolge) der eigenen Zielkurve des Shots, der eigenen `brewTempC`-Empfehlung der Bohne aus der Bibliothek (sofern gesetzt) oder einem Ersatzband 90–96 °C |
| **Bezugsdauer** | 20 % | 25–35 s, oder die eigene Zielzeit des Profils, sofern gesetzt (v3.9.0, siehe [Funktionen](Features-de#zielzeit-pro-profil-v390)) | 100 bei Optimum, 82 bei 20–25 s oder 35–42 s |
| **Dose → Yield-Ratio** | 20 % | 1:1,8 – 1:2,5, oder die eigene `brewRatio`-Empfehlung der Bohne (sofern gesetzt) | Nur wenn Dosis eingetragen |
| **Extraction Yield (EY)** | 20 % | 18–22 % (SCA „Golden Cup") | Nur wenn TDS **und** Dosis eingetragen |
| **Channeling** | 15 % | kein Channeling | 100 (keins) oder 20 (erkannt) |

**Druck:** Nur Werte ≥ 5 bar werden gemittelt (Preinfusion wird nicht bestraft).

**Ratio & EY:** Nur enthalten, wenn die nötigen Notizen vorhanden sind (Dosis für Ratio; Dosis **und** TDS für Extraction Yield). Fehlende Faktoren entfallen, die übrigen Gewichtungen werden anteilig hochgerechnet.

**Temperatur:** Kombiniert Stabilität (geringes σ) mit der Nähe zur Zieltemperatur. Ein stabiler, aber daneben liegender Shot (z. B. Boiler-off-Profil) bekommt hier nicht mehr die volle Punktzahl.

**Bohnen-Zielwert (v2.12.0):** Hat die Bohne des Shots (über die Annotation) eine eigene `brewTempC`- und/oder `brewRatio`-Empfehlung in der [Coffee Library](Coffee-Library-de) gesetzt, wird diese als Zielwert für Temperatur-Genauigkeit und Ratio genutzt statt des generischen Ersatzbands — die eigene Zieltemperaturkurve des Shots hat weiterhin Vorrang vor beidem. Eine Bohne ohne diese Felder wird exakt wie bisher bewertet. Seit v2.13.0 zeigt ein Zielsymbol-Badge neben der Verdict-Header-Überschrift (Tooltip: „Gegen die eigene Zubereitungsempfehlung dieser Bohne bewertet"), wann das für den gerade angezeigten Shot der Fall war.

**Test-Shots:** Kein Score bei fehlendem Extraktionsdruck (≥ 5 bar). Ein Shot unter 8 Sekunden gilt als abgebrochen: Er bekommt keinen Score und zählt nicht in den Statistiken.
