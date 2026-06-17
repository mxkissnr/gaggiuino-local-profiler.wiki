> **Sprache:** **Deutsch** | [English](Shot-Score)

# Shot-Score

Automatischer 0–100 Score, oben rechts in der Profil-Ansicht, als farbige Pill in der Sidebar und auf der GLP Lovelace-Karte. Der Score wird einmalig im App-Backend (`lib/score.js`) berechnet und pro Shot mitgeliefert — Web-UI, Karten und HA-Integration zeigen denselben Wert.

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
| **Temperatur** | 20 % | stabil **und** am Ziel | Stabilität (σ) kombiniert mit Genauigkeit ggü. der Zieltemperatur des Shots (Ersatzband 90–96 °C ohne Zielkurve) |
| **Bezugsdauer** | 20 % | 25–35 s | 100 bei Optimum, 82 bei 20–25 s oder 35–42 s |
| **Dose → Yield-Ratio** | 20 % | 1:1,8 – 1:2,5 | Nur wenn Dosis eingetragen |
| **Extraction Yield (EY)** | 20 % | 18–22 % (SCA „Golden Cup") | Nur wenn TDS **und** Dosis eingetragen |
| **Channeling** | 15 % | kein Channeling | 100 (keins) oder 20 (erkannt) |

**Druck:** Nur Werte ≥ 5 bar werden gemittelt (Preinfusion wird nicht bestraft).

**Ratio & EY:** Nur enthalten, wenn die nötigen Notizen vorhanden sind (Dosis für Ratio; Dosis **und** TDS für Extraction Yield). Fehlende Faktoren entfallen, die übrigen Gewichtungen werden anteilig hochgerechnet.

**Temperatur:** Kombiniert Stabilität (geringes σ) mit der Nähe zur Zieltemperatur. Ein stabiler, aber daneben liegender Shot (z. B. Boiler-off-Profil) bekommt hier nicht mehr die volle Punktzahl.

**Test-Shots:** Kein Score bei fehlendem Extraktionsdruck (≥ 5 bar).
