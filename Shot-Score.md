> **Language:** **English** | [Deutsch](Shot-Score-de)

# Shot Score

Each shot automatically receives a score from 0–100, shown in the top right of the profile view, as a colored pill in the sidebar, and on the GLP Shot Card. The score is computed once by the app backend (`go/internal/shots/score.go`) and served with each shot, so the web UI, the cards and the HA integration all show the same value.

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
| **Temperature** | 20 % | stable **and** on target | stability (σ) combined with accuracy vs. (in priority order) the shot's own target curve, the coffee bean's own `brewTempC` recommendation from the Library when set, or a fallback 90–96 °C band |
| **Shot duration** | 20 % | 25–35 s, or the profile's own target time when set (v3.9.0, see [Features](Features#target-time-per-profile-v390)) | 100 at optimum, 82 at 20–25 s or 35–42 s |
| **Dose → yield ratio** | 20 % | 1:1.8 – 1:2.5, or the coffee bean's own `brewRatio` recommendation when set | Only when dose is entered in annotations |
| **Extraction Yield (EY)** | 20 % | 18–22 % (SCA "Golden Cup") | Only when TDS **and** dose are entered |
| **Channeling** | 15 % | no channeling | 100 (none) or 20 (detected) |

## Notes

**Pressure:** The average is calculated only over values ≥ 5 bar to avoid penalizing the pre-infusion phase.

**Ratio & EY:** These factors are only included when the relevant annotations are present (dose for ratio; dose **and** TDS for Extraction Yield). Missing factors are dropped and the remaining weights are scaled proportionally.

**Temperature:** Combines stability (low σ) with how close the average temperature is to the shot's target. A perfectly stable but off-target shot (e.g. a boiler-off profile) no longer scores full on this factor.

**Bean-aware target (v2.12.0):** When the shot's coffee bean (via its annotation) has its own `brewTempC` and/or `brewRatio` recommendation set in the [Coffee Library](Coffee-Library), that becomes the target for the temperature-accuracy and ratio factors instead of the generic fallback band — the shot's own recorded target-temperature curve still takes priority over both. A bean with neither field set scores exactly as before. Since v2.13.0, a target-icon badge next to the verdict header's headline (tooltip: "Scored against this bean's own brew target") shows whenever this happened for the shot being viewed.

**Test shots:** The score is not shown for shots without active extraction pressure (≥ 5 bar). Idle or aborted shots show no score pill. A shot shorter than 8 seconds counts as aborted: it gets no score and is left out of the statistics.

## Channeling detection

A channeling event is detected when the pressure drops by more than 1.5 bar within a short window during the extraction phase. This penalizes the channeling factor heavily (100 → 20 points) and triggers a puck prep recommendation in the grind advice.
