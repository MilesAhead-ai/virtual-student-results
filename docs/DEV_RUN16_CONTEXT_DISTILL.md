# DEV_RUN16: on-policy context distillation (development)

**Status: pilot running since 2026-11-30.** Owner's goal for the tutor line: show that the AI student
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
