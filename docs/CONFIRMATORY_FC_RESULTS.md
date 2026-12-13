# Confirmatory FC: results

Study: PREREGISTRATION_CONFIRMATORY_FC.md, frozen 2026-12-12 (tag `confirmatory-fc-frozen`). The student was
Falcon3-3B, with three arms: R, PJ (Opus 5.5 rating) and PP16 (panel b). Each arm ran 72 seeds (300–371).
The primary measure is E2 accuracy at update 20.

The runs went from 2026-12-12 18:44 to 2026-12-13 09:24 UTC. All 216 completed, with no retries and no
seed missing. The analysis was `scripts/confirmatory_fc_analysis.py`, run once after every queue logged
END; its sha256 matches FROZEN.json. Output: `results/falcon3b_grpo_confirmatory_fc/analysis/confirmatory_fc_analysis.json`.

## Pre-registered result

E2 accuracy at u0 is 0.563. At u20 it is R 0.719, PJ 0.729 and PP16 0.733.

| hypothesis | mean | 95% t-interval | p | Holm p | seeds positive | supported |
|---|---|---|---|---|---|---|
| **H1** PP16 − PJ (primary) | +0.003 | [−0.007, +0.014] | 0.54 | 0.54 | 36 / 72 | **no** |
| H2 PP16 − R | +0.014 | [+0.002, +0.026] | 0.025 | **0.074** | 45 / 72 | **no** |
| H3 PJ − R | +0.011 | [−0.003, +0.024] | 0.14 | 0.27 | 43 / 72 | **no** |

**None of the three hypotheses is supported.**
- **H2.** Its interval excludes 0, but its Holm-adjusted p is 0.074. The pre-registered rule needs both,
  so H2 is not supported.
- **Item bootstrap of H1 (secondary):** [−0.001, +0.007].
- **At u40 (secondary):** PP16 − PJ +0.007 [−0.015, +0.029]; PP16 − R +0.006 [−0.016, +0.028]; PJ − R
  −0.000.

## Exploratory (no confirmatory claim)

- **S at u20.** PP16 − R +0.019 [+0.005, +0.032]; PJ − R +0.013 [−0.001, +0.027]; PP16 − PJ +0.006
  [−0.005, +0.017]. On the fresh seeds, S shows about half the development gap (+0.042).
- **The seed SD was about twice the pre-registration's estimate.** PP16 − PJ 0.044 (assumed 0.024),
  PP16 − R 0.051, PJ − R 0.059. So the realised power for H1 was far below 0.8.
  - **Cause 1, unstable training.** Between consecutive checkpoints, E2 accuracy fell by more than 8
    points in 18 R runs, 12 PP16 runs and 10 PJ runs (of 72 each).
  - **Cause 2, a few low runs at u20.** The lowest runs were R 0.47, PJ 0.50 and PP16 0.62.
  - **Medians of the paired differences:** PP16 − R +0.007, PJ − R +0.009, PP16 − PJ +0.001.
- **E2 saturates early.** Mean E2 accuracy by update:

  | arm | u0 | u5 | u10 | u20 | u40 |
  |---|---|---|---|---|---|
  | R | 0.563 | 0.692 | 0.702 | 0.719 | 0.728 |
  | PP16 | 0.563 | 0.689 | 0.712 | 0.733 | 0.735 |
  | PJ | 0.563 | 0.689 | 0.716 | 0.729 | 0.728 |

  Most of the gain comes in the first 5 updates, the same for every arm. Selection acts on the small
  remaining gain.
- **Selection worked as designed.**
  - Mean panel b of the chosen items by quarter:

    | arm | Q1 | Q2 | Q3 | Q4 |
    |---|---|---|---|---|
    | R | +0.00 | −0.01 | −0.01 | +0.00 |
    | PJ | −0.02 | +0.26 | +0.38 | +0.43 |
    | PP16 | −0.06 | +0.38 | +0.57 | +0.68 |

  - Gradient-bearing groups in the last 10 updates: PP16 0.37, PJ 0.30, R 0.29.
- **Per skill at u20, PP16 − R.** The largest gaps are transitions +0.039, form_structure +0.033 and
  text_structure +0.025. Every other skill is between −0.001 and +0.018.
- **Answers are bare.** Mean final length is 11–23 characters. Unparseable answers are at most 1.1%.

## Reading

- **H1: the panel was not shown to beat a single strong model's rating, even with 72 seeds.** The
  estimate is +0.3 points with an upper bound of +1.4. If the panel has an advantage at u20 for this
  student, it is at most about one point.
- **H2 and H3: difficulty-targeted selection speeds learning a little, but not by the pre-registered
  standard.** PP16 − R is +1.4 points; it passes the unadjusted test, not Holm.
- **The development result was optimistic.** The development comparison found +4.2 at u20 with 12/12
  seeds positive (FINDINGS #67). Here, with fresh seeds, it is +1.9 on S and +1.4 on E2. Two
  development choices together inflated it:
  - u20 was picked after seeing the curves;
  - there were only 12 seeds.
  - The training noise of Falcon3 at lr 2e-4 adds to this.
- **This matches the OLMo studies.** Confirmatory v1 supported PP − R (+1.9), and DC supported H2
  (+1.0) but not H1. The panel-vs-single-model question has now failed twice under pre-registration.
  - **Defensible claim:** targeted selection gives a small speed-up of about 1–2 points.
  - **Not supported:** that panel calibration beats a strong model's direct rating.
