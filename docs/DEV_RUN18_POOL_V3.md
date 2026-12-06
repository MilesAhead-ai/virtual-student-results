# DEV_RUN18: distillation vs plain GRPO with a larger item pool (development)

**Status: complete 2026-12-06** (8/8 runs, 03:16 → 06:4x UTC, 0 failures). Follows FINDINGS #55. On the same 640 items per skill, distillation
and plain GRPO both plateau at about 0.55–0.56. So it is open whether distillation raises the end point
or only speeds learning. The item pool was the suspected limit, so it was grown (PLAN_FOCUS_POOL.md).

## Data: pool v3 (`configs/pool_v3_small8.dev.yaml`)

- **Contents:** pool v2 plus 4,397 new items (boundaries 2,021, transitions 2,376). They were generated
  by Claude Opus 5.5 and key-checked by Sonnet 5.5, at a cost of $201. Topic twins of S, E1, E2 and D
  were removed. Six items with an empty "no punctuation" choice were dropped (schema).
- **Calibration:** `pool-v3-small8`, the 8 small Ollama members, 3 passes each (no failed chunks after
  canary re-runs), with a joint W + P + P+ fit.
  - Old items' difficulty is unchanged: r = 0.996 vs pool-v2-small8, mean shift +0.02.
  - New boundaries items have the same median b as the old ones (−0.02). New transitions items are
    easier (median −0.22 vs +0.42), with 295 at b > 1.
- **Training pool now:** boundaries 2,957 and transitions 3,076, against 936 and 700 before.
- **Routes:** sub-type routes for the new items come from Sonnet 5.5 without the key
  (`artifacts/subtypes/routed_pool_v3.jsonl`, about $13; tutor ledger $514).

## Design

Qwen3-8B, thinking off, full fine-tuning, lr 3e-6, plain answer format, focus skills, PP16 on
`pool-v3-small8`. **80 updates × 32 items**: 1,280 items per skill, twice DEV_RUN17's 640, all of them
fresh. Seeds 0–3. Configs: `artifacts/qwen3_pool3_dev/configs/`; preflight passed.

| arm | training |
|---|---|
| distill | GRPO + on-policy context distillation (routed note, λ 0.3), as DEV_RUN16/17 C |
| grpo | plain GRPO, as DEV_RUN17 D |

## Analysis, fixed before the results

**Primary:** S boundaries + transitions without notes, lenient, at u80; distill − grpo paired by seed,
with a t-interval and an item bootstrap.

**Secondary:**
- u20/u40/u60;
- strict scoring;
- other skills;
- length;
- reverse KL;
- each arm's u80 vs its own u40, to see whether the plateau of about 0.56 is broken.

**Reading:**
- **distill − grpo clearly positive at u80:** with fresh items, distillation reaches a higher level than
  plain training. That is the condition for the F4 study.
- **Both arms rise above about 0.56 and the gap stays near 0:** the item supply was the limit for both
  arms, and distillation mainly speeds learning.
- **Neither arm rises:** the plateau is not about items. Other limits come next, such as student
  capacity or the lr.

## Results (`results/qwen3_pool3_dev/analysis_stdout.txt`, `scripts/analyze_pool3_dev.py`)

S boundaries + transitions without notes, lenient, mean of 4 seeds. Base 0.463.

| update | distill | grpo | distill − grpo (t, 3 df) | item bootstrap | per seed |
|---|---|---|---|---|---|
| 20 | 0.535 | 0.475 | **+0.060 [+0.030, +0.090]** | [+0.034, +0.086] | +0.088, +0.056, +0.044, +0.053 |
| 40 | 0.559 | 0.512 | +0.046 [−0.020, +0.113] | [+0.016, +0.075] | +0.106, +0.012, +0.041, +0.025 |
| 60 | 0.566 | 0.543 | +0.023 [−0.024, +0.071] | [−0.007, +0.056] | +0.025, +0.028, −0.016, +0.056 |
| **80** | **0.567** | **0.559** | **+0.009 [−0.077, +0.094]** | [−0.027, +0.045] | +0.062, −0.053, +0.044, −0.019 |

- **Plateau, distill:** u80 − u40 is +0.009 [−0.034, +0.051]. It stops at about 0.56–0.57 even with fresh
  items.
- **Catch-up, grpo:** u80 − u40 is +0.046 [−0.015, +0.107].
- **Per skill at u80:** boundaries distill 0.383 vs grpo 0.358; transitions 0.752 vs 0.759.
- **Other eight skills:** 0.870 at u0, then 0.903 (distill) and 0.882 (grpo) at u80.
- **Strict scoring at u80:** distill − grpo −0.045 [−0.113, +0.024]. Strict-unparseable is 13.3% for
  distill and 1.1% for grpo. Distillation's answers increasingly miss the strict format. Length 868 vs
  633.
- **Reverse KL to the teacher:** 0.32 → 0.17.

## Reading (by the rule fixed before the results)

1. **Distillation speeds learning; it does not raise the end point.** Its lead is clear early: +6.0 at
   u20, every seed positive, item bootstrap above 0. The lead shrinks steadily and is +0.9 (n.s.) at u80.
   This is the third time the pattern appears: DEV_RUN16 (+3.7 at 40 × 32), DEV_RUN17 (C − D +1.6 at
   80 × 16) and here.
2. **The plateau is not about items.** With twice as many items, all of them fresh, distillation still
   stops at about 0.567, and GRPO reaches the same level. By the pre-set rule, the limit lies elsewhere.
   Candidates: what the student can learn on these skills in this setup (capacity, lr, format), or how
   high the teacher's guidance reaches. The base model with the note scores about 0.68 here.
3. **For the tutor line,** the defensible claim is about **learning efficiency**: with a fixed small
   training budget, a student trained toward the tutor-informed model learns these skills faster. A
   higher final level is not shown.
