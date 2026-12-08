# DEV_RUN20: distillation vs plain GRPO, redone with the format-tolerant parser (development)

**Status: complete 2026-12-08** (8/8 runs, 0 failures). Redoes the DEV_RUN18 comparison after the audit
(`AUDIT_TUTOR_LINE_2026-12-07.md`, FINDINGS #59/#60). The strict parser had penalised Qwen's bold answer
lines, which pushed plain GRPO into bare-answer collapses and confounded #53/#55/#56.

## Design

Same as DEV_RUN18 except:
- parser `answer-line-v3`, used for reward, tutoring trigger, tracker and evaluation;
- **40 updates × 32 items**;
- no final weights saved: the disk had 62 GB free, and evaluation records are kept.

The rest is unchanged:
- Qwen3-8B, thinking off, full fine-tuning, lr 3e-6;
- pool v3 (`pool-v3-small8`), focus skills, PP16;
- seeds 0–3.

Configs: `artifacts/qwen3_v3_dev/configs/`; preflight passed.

| arm | training |
|---|---|
| distill | GRPO + on-policy context distillation (routed note, λ 0.3) |
| grpo | plain GRPO |

## Analysis, fixed before the results

**Primary:** S boundaries + transitions without notes, at u20 and u40; distill − grpo paired by seed,
with a t-interval and an item bootstrap. Scored with **v3, the training parser**; lenient as secondary.

**Secondary:**
- u10, u30;
- bare-answer share (< 40 characters) per arm and seed;
- other skills;
- length;
- reverse KL;
- the same contrast restricted to S items **not** in the taxonomy's induction sample (audit point 6).

**Reading:**
- **distill − grpo > 0 at u20 or u40, with GRPO not collapsing:** distillation's faster learning holds
  under clean scoring. Then DEV_RUN19 (F4) is re-piloted with the new parser.
- **About 0:** the earlier lead came from the format artifact. Then tutor-informed distillation offers
  no measurable efficiency gain on these skills.

## Results (`results/qwen3_v3_dev/analysis_stdout.txt`, `scripts/analyze_v3_dev.py`)

S boundaries + transitions without notes, scored with v3, mean of 4 seeds. Base 0.466.

| update | distill | grpo | distill − grpo (t, 3 df) | item bootstrap | per seed |
|---|---|---|---|---|---|
| 10 | 0.484 | 0.486 | −0.002 [−0.042, +0.039] | [−0.031, +0.028] | +0.019, −0.037, +0.013, 0.000 |
| **20** | **0.545** | **0.508** | **+0.037 [+0.031, +0.043]** | **[+0.006, +0.070]** | +0.038, +0.041, +0.031, +0.038 |
| 30 | 0.536 | 0.518 | +0.018 [−0.037, +0.073] | [−0.009, +0.046] | +0.066, −0.016, +0.019, +0.003 |
| **40** | **0.548** | **0.544** | **+0.005 [−0.047, +0.057]** | [−0.023, +0.032] | +0.019, −0.044, +0.028, +0.016 |

Robustness checks:
- **Lenient scoring:** u20 +0.040 [+0.032, +0.047]; u40 +0.006.
- **S items not shown when the taxonomy was induced** (250 of 320; audit point 6): u20
  **+0.040 [+0.021, +0.059]**, item bootstrap [+0.005, +0.075]; u40 +0.010.
- **Bare-answer share** (S answers < 40 characters):
  - GRPO s0 still collapses for a while under v3 (0.85 at u15, 0.93 at u20, recovered by u30). The
    other GRPO seeds stay ≤ 0.23.
  - Distillation is not immune either: s3 sits at 0.11–0.35 from u10 on.
  - Without GRPO s0, distill − grpo at u20 is +0.041, +0.031, +0.038 for the other three seeds, so the
    u20 lead does not depend on the collapsed seed.
- **Other skills at u40:** distill 0.902, grpo 0.890 (u0 0.894). Length 860 vs 893.
- **Reverse KL to the teacher:** 0.33 → 0.19.

## Reading (by the pre-set rule)

**Distillation's faster learning holds under clean scoring.** At u20 it leads plain GRPO by
**+3.7 points**, every seed positive, with a tight t-interval and an item bootstrap above 0. The lead
holds on taxonomy-unseen items and without the one GRPO seed that collapsed. **The end point is the
same:** +0.5 at u40 (n.s.).

This is the cleanest version of the efficiency result. Under a small training budget, training toward
the note-informed model makes the student learn these skills faster. It does not reach a higher level.
As the rule set out, DEV_RUN19 (F4) is next, re-piloted with parser v3 and real leak retries.
