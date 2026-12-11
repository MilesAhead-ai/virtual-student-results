# DEV_RUN21: PanelProbe vs random with weaker students (development)

**Status: complete 2026-12-10.** Falcon3 with 12 seeds: early PP advantage clear, end point not. Granite dropped by its lr-check rule. The disk filled once during the follow-up, so 17 runs failed and were re-run. The 2-update smoke runs worked end to end:
- Granite: D unparseable 12% → 0.5%, accuracy 0.47 → 0.53;
- Falcon3: unparseable 30% → 26%.

Early training includes format learning, the same in both arms; lenient scoring is reported alongside.
The servers are LoRA vLLM: Granite on GPUs 0/2 (8130/8131), Falcon3 on GPUs 4/6 (8132/8133).
Trainers run two per GPU, Granite on GPUs 1/3 and Falcon3 on 5/7. Owner's request: try a weaker student, and
run both Granite and Falcon3.

## Why

In confirmatory DC (OLMo-3-7B), PP16's gain over random sits on mid-level skills:
- start accuracy 0.68–0.85: +2 to +4 points;
- near-ceiling skills: about 0;
- the weak rule skills, where the student barely learns: about 0.

OLMo has 4 of 10 skills in the 0.4–0.8 band. The round-3 screen (`STUDENT_SCREEN_3.md`) found two
weaker students outside the panel families with 7 of 10 skills in that band.

## Design

| student | revision | start accuracy (S, lenient) | panel-scale θ (S, v3, mean over skills) | tracker θ₀ |
|---|---|---|---|---|
| Granite-3.3-2B-Instruct | `707f574` | 0.472 | −0.33 | −0.3 |
| Falcon3-3B-Instruct | `411bb94` | 0.482 | −0.47 | −0.5 |

Everything else is as OLMo's development R-vs-PP16 runs (DEV_RUN10 configs):
- LoRA r16 / α32, lr 2e-4, KL 0.05, outcome Dr. GRPO, 8 rollouts;
- **all 10 skills**, PP16 (target success 0.5, slate 16);
- **40 updates × 32 items**, seeds 0–3.

The changes are:
- pool v3 with calibration `pool-v3-small8`;
- parser `answer-line-v3`;
- θ₀ from each student's screen.

Configs: `artifacts/{granite2b,falcon3b}_grpo_pool_v3/configs/`.

Caveat from the screen: both students answer almost without reasoning (about 90% of answers under 40
characters). Training is answer selection, not written reasoning.

## Analysis, fixed before the results

**Per student:**
- **Primary:** PP16 − R in S accuracy at u40 (v3), paired by seed, with a t-interval and an item
  bootstrap.
- **Secondary:**
  - the same on the **mid-band skills**, defined from the screen as start accuracy 0.4–0.8 (lenient);
  - per skill;
  - u10/u20/u30;
  - lenient scoring;
  - unparseable rate;
  - answer length.

**Reading:**
- **PP16 − R clearly larger than OLMo's** (DC S: +1.5 at u40): more skills in the middle band let PP's
  targeting pay more, which supports the "student-difficulty match" explanation.
- **About the same or smaller:** the weaker students do not show a larger PanelProbe gain.

Both students together guard against a result that is particular to one model.

## Results (`results/weak_students/analysis_stdout.txt`, `scripts/analyze_weak_students.py`)

### Falcon3-3B: valid

S, v3, mean of 4 seeds. Unparseable at u40 is 0.0% in both arms (28.6% at u0).

| update | R | PP16 | PP16 − R (t, 3 df) | per seed |
|---|---|---|---|---|
| 10 | 0.614 | 0.627 | **+0.013 [+0.004, +0.023]** | +0.009, +0.010, +0.022, +0.011 |
| 20 | 0.648 | 0.684 | +0.036 [−0.010, +0.082] | +0.039, +0.018, +0.076, +0.011 |
| 30 | 0.664 | 0.696 | +0.031 [−0.083, +0.146] | −0.048, +0.029, +0.126, +0.018 |
| **40** | **0.687** | **0.716** | **+0.029 [−0.023, +0.080]**, 4/4 positive | +0.006, +0.008, +0.075, +0.027 |

- **Item bootstrap at u40:** [+0.016, +0.042].
- **Mid-band skills** (7, start 0.4–0.8 in the screen): **+0.038** [−0.024, +0.100], item bootstrap
  [+0.025, +0.050]. The other 3 skills: +0.008.
- **Per skill at u40:**
  - text_structure +0.086, cross_text +0.061, form_structure +0.047;
  - central_ideas +0.042, inferences +0.041, command_of_evidence +0.027, rhetorical_synthesis +0.022;
  - transitions +0.009, words_in_context −0.012, boundaries −0.033.
- **Learning is large in both arms:** 0.42 → 0.69–0.72, partly format (unparseable 29% → 0%).

**Reading:** PP16's advantage for the weaker Falcon3 is about twice OLMo's: +2.9 vs +1.5 on S at u40
(DC). It is concentrated on the mid-band skills. This fits the student–difficulty-match explanation,
but on 4 seeds the t-interval includes 0, so it is suggestive, not established.

### Granite-3.3-2B: inconclusive

- **R seeds 0 and 3 broke format at u40.** One wrote an explanation after the answer line, the other a
  bare "A". Accuracy fell to 0.03 and 0.00 (unparseable 0.96 and 1.00), so the u40 comparison is
  invalid (+0.232, meaningless).
- **Even stable seeds swing by up to 0.2 between checkpoints** (e.g. PP s3: 0.61 → 0.41 → 0.62;
  PP s1: 0.68 → 0.46).
- Before the collapses, PP16 − R was −0.09 at u10, −0.10 at u20 and −0.04 at u30, all n.s.

The LoRA lr of 2e-4, copied from OLMo-3-7B, is probably too high for this 2B model. A Granite result
needs an lr check first.

## Follow-up (owner-approved 2026-12-10)

**A. Falcon3, seeds 4–11 (8 more per arm, 12 in all).** Same configs. The analysis repeats the
primary and secondary contrasts on all 12 seeds.

**B. Granite lr check, then a re-run.** R arm, seeds 0 and 3 (the two that collapsed at 2e-4),
lr 5e-5 and 1e-4, 40 updates. Configs: `artifacts/granite2b_lr/configs/`.

Criteria, fixed now:
- **Stable:** at every checkpoint (every 5 updates), unparseable ≤ 5%, and no drop in S accuracy
  larger than 0.15 between consecutive checkpoints.
- **Choose** the largest stable lr. Then re-run R vs PP16 with Granite at that lr, seeds 0–3, with
  the same analysis.
- **If neither is stable,** Granite is dropped as a student.

## Follow-up results

### A. Falcon3, 12 seeds (0–11)

S, v3. R 0.422 → 0.607 / 0.644 / 0.672 / **0.692**; PP16 0.422 → 0.625 / 0.687 / 0.699 / **0.700**
(u10 / u20 / u30 / u40).

| update | PP16 − R (t, 11 df) | seeds positive |
|---|---|---|
| 10 | +0.018 [+0.002, +0.034] | 9/12 |
| **20** | **+0.042 [+0.029, +0.055]** | **12/12** |
| 30 | +0.027 [−0.005, +0.059] | 7/12 |
| **40** | **+0.008 [−0.021, +0.036]** (item bootstrap [−0.001, +0.016]) | 8/12 |

On the mid-band skills at u40 the gap is +0.008, against +0.006 on the others.

**Reading.** The first 4 seeds overstated the u40 gap (+0.029). With 12 seeds, the weaker student shows
**a large and very consistent early advantage** (+4.2 points at u20, every seed positive), which fades by
u40 as both arms approach the same level. That is the same speed-not-end-point pattern as
distillation (#61). OLMo's PP advantage also peaked around u40 and faded later (#20). Falcon3 learns
faster, so its peak comes earlier. The mid-band concentration seen in the first 4 seeds does not
replicate at u40.

### B. Granite lr check

R arm, seeds 0 and 3; criterion: unparseable ≤ 5% at every checkpoint from u5 on, and no drop larger
than 0.15. (u0 is the untrained model and is excluded; its 11% unparseable is not training
instability.)

| lr | seed | S accuracy u0 → u40 (every 5) | max unparseable u5–u40 | max drop | stable? |
|---|---|---|---|---|---|
| 5e-5 | 0 | 0.45 0.58 0.58 0.63 0.61 0.63 0.65 0.67 0.68 | **7.6% (u10)** | 0.03 | no (narrowly) |
| 5e-5 | 3 | 0.45 0.60 0.56 0.61 0.64 0.66 0.66 0.68 0.68 | 0.3% | 0.04 | yes |
| 1e-4 | 0 | 0.45 0.61 0.61 0.60 0.63 0.41 0.53 0.56 0.60 | 25.3% (u25) | 0.22 | no |
| 1e-4 | 3 | 0.45 0.63 0.60 0.64 0.67 0.64 0.63 0.66 0.67 | 0.0% | 0.03 | yes |

**Neither lr is stable on both seeds, so by the pre-set rule Granite is dropped.** 5e-5 missed only
narrowly: one checkpoint at 7.6%, which recovered with no accuracy drop. A lower lr (e.g. 2e-5) would be
a new check, not a relaxation of this one.

## Follow-up C: Falcon3 with the single-model difficulty (PJ), owner-approved 2026-12-11

Question: with the weaker student, where PP16 − R is large early (+0.042 at u20, 12/12), does panel
calibration beat one strong model's rating? On OLMo the head-to-head was +0.010 n.s. (DEV_RUN11), and
the confirmatory DC H1 was not supported.

- **Arm PJ.** PP16 unchanged except the difficulty: Claude Opus 5.5's rating (`rate_difficulty_llm.py`,
  prompt `difficulty-rating-v1`). It is quantile-mapped within each skill onto the pool-v3-small8 panel
  b of P + P+ (`build_rating_calibration.py`, calibration `pool-v3-opus55q`, data root `pool_v3_opus`).
  The distribution is exactly the panel's; only the order differs.
  - 4,479 pool v3 training items had no rating. They were rated now, about $17, rating ledger.
  - Refused items get the skill median.
- **Seeds and settings.** Seeds 0–11, the same as R and PP16. The 40 × 32 settings are unchanged.
  Configs: `artifacts/falcon3b_grpo_pool_v3_pj/configs/`.
- **Analysis, fixed before the runs** (`scripts/analyze_weak_students.py`, S, v3, paired by seed, t 11 df,
  plus item bootstrap):
  - **Primary:** PP16 − PJ at u20. u20 is chosen because the R comparison peaked there (#67); this choice
    is stated, so the result is development evidence.
  - **Secondary:**
    - PP16 − PJ at u10, u30 and u40;
    - PJ − R at each checkpoint;
    - panel b of chosen items by quarter.
- **Reading:**
  - **PP16 − PJ > 0 (CI excludes 0):** the panel beats a single strong model's judgement for this
    student. That would be a pre-registration candidate.
  - **≈ 0, with PJ − R > 0:** the strong model's ordering is enough; the panel's value is not shown.
  - **PJ ≈ R:** the single model's ordering does not help.

### Follow-up C results (2026-12-11, 12/12 seeds valid)

S, v3, mean of 12 seeds:

| update | R | PJ | PP16 | PP16 − PJ (t, 11 df) | PJ − R |
|---|---|---|---|---|---|
| 10 | 0.607 | 0.618 | 0.625 | +0.007 [−0.004, +0.019] | +0.011 |
| **20** | 0.644 | 0.678 | 0.687 | **+0.008 [−0.005, +0.021]**, 9/12 | **+0.034 [+0.018, +0.050]**, 12/12 |
| 30 | 0.672 | 0.680 | 0.699 | +0.019 [−0.017, +0.054] | +0.009 |
| 40 | 0.692 | 0.678 | 0.700 | +0.022 [−0.024, +0.067] | −0.014 |

- **Item bootstrap at u20 (secondary):** PP16 − PJ [+0.003, +0.013].
- **u40 is noisy.** PJ seeds 0 and 4 dropped about 14 points at u40 after about 0.70 at u35. Answers
  stayed short, so this is not a format collapse.
- **Chosen items by quarter:**

  | arm | greedy success | mean panel b |
  |---|---|---|
  | R | 0.557 / 0.628 / 0.651 / 0.694 | +0.01 / +0.00 / +0.02 / −0.02 |
  | PP16 | 0.543 / 0.560 / 0.595 / 0.607 | −0.04 / +0.42 / +0.68 / +0.75 |
  | PJ | 0.549 / 0.570 / 0.601 / 0.626 | −0.02 / +0.28 / +0.42 / +0.44 |

**Reading (pre-set): ≈ 0, with PJ − R > 0.** The strong model's ordering is enough for most of the early
gain (+3.4 of PP16's +4.2 points at u20). PP16 picks harder items, closer to the target success, and leads
PJ at every checkpoint. The lead is small, within seed noise, and not shown. FINDINGS #70.
