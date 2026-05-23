> **Language:** **English** | [Deutsch](Shot-Score-de)

# Shot Score

Each shot automatically receives a score from 0–100, shown in the top right of the profile view and as a colored pill in the sidebar.

## Color scale

| Color | Range | Meaning |
|---|---|---|
| Green | 88–100 | Excellent shot |
| Yellow-green | 75–87 | Good shot |
| Amber | 60–74 | Solid shot |
| Orange | 45–59 | Room for improvement |
| Red | 0–44 | Problematic shot |

## Score factors

| Factor | Weight | Optimum | Scoring |
|---|---|---|---|
| **Extraction pressure** | 25 % | 7–9.5 bar (avg of values ≥ 5 bar) | 100 at optimum, linear penalty outside |
| **Temperature stability (σ)** | 20 % | σ ≤ 0.3 °C | 100 / 90 / 72 / 50 / <50 depending on σ |
| **Shot duration** | 20 % | 25–35 s | 100 at optimum, 82 at 20–25 s or 35–42 s |
| **Dose → yield ratio** | 20 % | 1:1.8 – 1:2.5 | Only when dose is entered in annotations |
| **Channeling** | 15 % | no channeling | 100 (none) or 20 (detected) |

## Notes

**Pressure:** The average is calculated only over values ≥ 5 bar to avoid penalizing the pre-infusion phase.

**Ratio:** This factor is only included when a dose is entered under Annotations. Without dose, the remaining weights are scaled proportionally.

**Test shots:** The score is not shown for shots without active extraction pressure (≥ 5 bar). Idle or aborted shots show no score pill.

## Channeling detection

A channeling event is detected when the pressure drops by more than 1.5 bar within a short window during the extraction phase. This penalizes the channeling factor heavily (100 → 20 points) and triggers a puck prep recommendation in the grind advice.
