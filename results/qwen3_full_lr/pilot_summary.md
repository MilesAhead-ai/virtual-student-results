### Pilot results (S, seed 0, 20 updates; lenient scoring; base: focus 0.463, other skills 0.870, 654 characters, 21.4% strict-unparseable)

| lr | focus u5 / u10 / u15 / u20 | other skills u20 | length u5 → u20 | strict unparseable u20 |
|---|---|---|---|---|
| **3e-6** | 0.469 / 0.456 / 0.494 / **0.497** | 0.891 | 249 → 727 | 0.5% |
| 1e-5 | 0.447 / 0.472 / 0.456 / 0.472 | 0.848 (0.888 at u15) | 592 → 1,285 | 4.9% |
| 3e-5 | 0.388 / 0.319 / 0.253 / 0.241 | 0.781 | collapses (all unparseable at u5, 10 characters at u10) | 31.6% |

**Deviation from the stated rule (owner's decision, 2026-11-26).** By the letter of the rule
(largest stable lr), 1e-5 qualifies. Its length is 1.96× base (limit 2×) and its other skills are
−2.2 points (limit 3). Both metrics were still worsening at u20 (length 934 → 1,285; other skills
0.888 → 0.848), and its focus gain is +0.009. Stage 2 runs 40 updates, so 1e-5 was likely to cross
the limits. **3e-6 is chosen:** stable, and focus +0.034 by u20. The lr arms are single runs; this
choice is not a comparison between them.

