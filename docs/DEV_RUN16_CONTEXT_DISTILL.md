# DEV_RUN16: on-policy context distillation (development)

**Status: pilot passed (2026-12-01); development comparison running.** Owner's goal for the tutor line: show that the AI student
**learns** from the AI tutor's explanation, i.e. improves on new items when the explanation is no longer
shown. Plan: validate a learning method on the notebook, the confirmed positive control
(CONFIRMATORY_NB), then use F4 tutor dialogues as the teacher's context with controls (answer only,
placebo explanation).

## Why this method (FINDINGS #52)

The earlier designs trained on note- or tutor-conditioned answers as if they were the plain policy's.
- **Off-policy targets:** those answers are about 54–79 nats per answer less likely under the plain
  prompt.
- **Group centring:** GRPO's group centring removes the note group's higher mean reward, which is the
  note's effect.

On-policy context distillation keeps the student's own samples and gives every token a dense signal:

A_t = A_outcome + λ · (log π_teacher(y_t | question + note) − log π(y_t | question)).

The teacher is the frozen base model shown the note. This is the reverse-KL policy gradient toward the
note-conditioned model, combined with the usual outcome advantage. Implementation: `grpo.distill_coefficient`,
`grpo.distill_note` (commit after `0477c3d`).

## Pilot

Qwen3-8B (thinking off), full fine-tuning, lr 3e-6, focused on boundaries + transitions, seed 0,
20 updates. Configs: `artifacts/qwen3_distill_pilot/configs/` (`make_full_ft_configs.py distill`).

| arm | teacher's note | λ |
|---|---|---|
| routed 1.0 | the item's routed sub-type note | 1.0 |
| routed 0.3 | the same | 0.3 |
| mismatched 1.0 (placebo) | a different sub-type's note of the same skill | 1.0 |

Reference: DEV_RUN15 grpo, seed 0 (the same setup without distillation). Focus accuracy, lenient:
u0 0.462, u10 0.456, u20 0.497.

Criteria, fixed before the results. The pilot passes if, at u20, focus accuracy without notes is:
- for some routed arm, at least 0.527 (reference + 0.03);
- at least 0.03 above the placebo;
- stable, as in DEV_RUN15 (unparseable not above u0's, length 0.5–2× base, other skills not more than
  3 points below base).

The development comparison (4 seeds; grpo, routed, placebo) follows only if the pilot passes.

### Pilot results (S, seed 0, lenient; base: focus 0.463, other 0.870, 654 characters, 21.4% strict-unparseable)

| arm | focus u5 / u10 / u15 / u20 | other u20 | strict unparseable u20 | length u20 | reverse KL to teacher u1 → u20 |
|---|---|---|---|---|---|
| **routed λ 0.3** | 0.497 / 0.478 / 0.494 / **0.556** | 0.900 | 11.7% | 948 | 0.295 → 0.210 |
| routed λ 1.0 | 0.516 / 0.497 / 0.484 / 0.544 | 0.903 | 25.8% (fails) | 1,019 | 0.295 → 0.184 |
| placebo λ 1.0 | 0.512 / 0.503 / 0.481 / 0.484 | 0.901 | 28.0% | 1,039 | 0.217 → 0.148 |
| reference: DEV_RUN15 grpo s0 | 0.456 at u10, 0.497 at u20 | | | | |

**Passed with λ 0.3.** At u20 its focus accuracy is 0.556:
- +0.059 over the reference (criterion +0.03);
- +0.072 over the placebo (criterion +0.03).

It is stable: strict-unparseable is below u0's, length is 1.45× base, and the other skills are at 0.900.
λ 1.0 reaches the accuracy criteria but fails stability (strict-unparseable above u0's).

Caveats: one seed and 320 items, so a single difference has an SD of about 0.04. Both routed arms dip
at u15 below the reference trajectory. This is the first design in the tutor line with a gain without the note,
and the placebo shows none, but it needs the development comparison.

## Development comparison

- **Arms:** routed λ 0.3 and placebo (mismatched) λ 0.3, at the same λ, seeds 0–3, 40 updates.
  Configs: `artifacts/qwen3_distill_dev/configs/`.
- **Control:** DEV_RUN15's grpo arm (`artifacts/qwen3_full_focus`, seeds 0–3, 40 updates). It has the
  same configuration without the distillation fields, and the code path for plain GRPO is unchanged.
- **Primary:** S boundaries + transitions at u40 without notes, lenient; routed − grpo and
  routed − placebo, paired by seed, t-interval and item bootstrap.
- **Secondary:** u10/u20/u30, strict scoring, other skills, length, reverse KL.
- **Reading:** routed − grpo and routed − placebo both clearly positive means the method transfers the
  note's effect into the weights. Then F4 tutor dialogues replace the notes as the teacher's context,
  with answer-only and placebo-explanation controls.
