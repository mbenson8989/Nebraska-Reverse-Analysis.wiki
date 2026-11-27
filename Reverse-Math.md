# Reverse Math

> **\*All 2026 figures are UNOFFICIAL.** Nebraska Secretary of State (SOS) results site, "Unofficial Results," county data re-downloaded Nov 27, 2026 10:21–10:24 AM CT (1,322 of 1,322 precincts; 779,787 ballots cast). The State Board of Canvassers meets Nov 30, 2026 at 11:30 AM CT; numbers can still change. Registration: SOS VR Statistics Count Report processed Nov 1, 2026. **Treating the removed votes as injected votes is the analyst's hypothesis.** The arithmetic measures a pattern. It cannot test cause, and nothing here is proof of wrongdoing. PRIVATE working copy: not for publication.

The arithmetic behind the full reversal, in one place. Every number here is from the two verified passes (see [Full Reversal Analysis](Full-Reversal-Analysis#verification-two-independent-passes)).

## The forward equation

- **D** = Democratic registered voters ÷ all registered voters × 100 (SOS VR report, Nov 1, 2026)
- **S** = Democratic (challenger) votes ÷ total ballots cast × 100
- **G (gap)** = S − D, in points

## The locked Nebraska line

G = m × (D/100) + b. **m** = multiplier (coefficient). **b** = offset (constant). Fit by least squares, unweighted, across all 93 counties, Nebraska SOS data only, one fit per race, from the Nov 27, 2026 10:21 AM CT download.

| Race | Candidates | m (multiplier) | b (offset) | R² | Votes removed* |
|---|---|---|---|---|---|
| [U.S. Senate](Full-Reversal-Senate-Counties) | Dan Osborn (independent) vs Pete Ricketts (R) | 22.3099 | **5.7078** | 0.115 | 89,919 |
| [Governor](Full-Reversal-Governor-Counties) | Lynne Walz / Ben Steffen (D) vs Jim Pillen / Joe Kelly (R) | 27.3807 | **3.1747** | 0.200 | 69,038 |
| [Secretary of State](Full-Reversal-Secretary-of-State-Counties) | Sarah J. Slattery (D) vs Scott Petersen (R) | 28.1245 | **0.3426** | 0.222 | 49,284 |
| [State Treasurer](Full-Reversal-Treasurer-Counties) | Daniel Ebers (D) vs Joey Spellerberg (R) | 29.7465 | **1.2905** | 0.277 | 48,777 |
| [Attorney General](Full-Reversal-Attorney-General-Counties) | Jocelyn Brasher (D) vs Mike Hilgers (R) | 33.5312 | **1.8372** | 0.259 | 59,724 |

Auditor of Public Accounts is not reversed (no Democratic or independent challenger). The public Nebraska wiki's "S = 0.36 × (D/100) + 1.5" does not reproduce from the county data and is not used.

## Residual + offset: the full reversal

1. **Line value** for a county = m × (D/100) + b.
2. **Residual** (distance from the line) = G − line value. Positive = above the line.
3. **Full reversal (removal, pts)** = residual + b. This takes out the distance above the line *and* Nebraska's own offset. If the result is negative, it is set to 0 ("zeroed").
4. **Removal votes** = removal ÷ 100 × ballots, rounded half away from zero.
5. **Move** the removal votes from the challenger to the Republican; the race total does not change.
6. **Sum** all 93 counties for the statewide total, one race at a time. Races are never added together (same ballots in every race).

Algebraically, removal = G − m × (D/100), so a county sitting exactly on the line still loses b points.

## Worked example: Sarpy County, Governor 2026\*

| Step | Value |
|---|---|
| S | 38,666 ÷ 81,633 × 100 = 47.37\* |
| D | 34,521 ÷ 133,068 × 100 = 25.94 |
| G | +21.42\* |
| Line value = 27.3807 × (25.94/100) + 3.1747 | 10.28 |
| Residual | +11.15\* |
| Removal = residual + 3.1747 | 14.32 pts |
| Removal votes | **11,690** |
| Walz → after; Pillen → after | 38,666 → 26,976; 36,464 → 48,154 |

A county below the line comes out negative and is zeroed. Cedar (Governor): residual -4.57\*, + 3.1747 = -1.40 → 0.

---
[Home](Home) · [Methodology](Methodology-What-the-Analyst-Did) · [Full Reversal Analysis](Full-Reversal-Analysis) · [Graphs](Graphs)
