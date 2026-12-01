# DEV_RUN16: on-policy context distillation (development)

**Status: complete 2026-12-01.** Pilot passed; development comparison 8/8 runs (00:37 → 17:43 UTC), 0 failures. Owner's goal for the tutor line: show that the AI student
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

### Development results (`results/qwen3_distill_dev/analysis_stdout.txt`, `scripts/analyze_distill_dev.py`)

S boundaries + transitions (320 items) without notes, lenient (primary). Base 0.463.

| update | grpo | routed | placebo | routed − grpo | routed − placebo |
|---|---|---|---|---|---|
| 10 | 0.482 | 0.482 | 0.488 | +0.000 [−0.042, +0.042] | −0.006 [−0.032, +0.020] |
| 20 | 0.500 | 0.541 | 0.498 | +0.041 [−0.007, +0.090] | +0.044 [+0.028, +0.060] |
| 30 | 0.514 | 0.536 | 0.487 | +0.022 [+0.002, +0.042] | +0.049 [−0.000, +0.099] |
| **40** | **0.528** | **0.565** | **0.482** | **+0.037 [+0.010, +0.064], 4/4 seeds** | **+0.083 [+0.060, +0.105], 4/4** |

- **Item bootstrap at u40:** routed − grpo [+0.009, +0.067]; routed − placebo [+0.052, +0.116].
- **Where:** boundaries grpo 0.336, routed **0.411**, placebo 0.306; transitions 0.720 / 0.719 / 0.658.
  The gain is on boundaries, the skill with the largest in-context effect (+28 points).
- **Strict scoring** (secondary): u40 routed − grpo +0.013 [−0.017, +0.042]; routed − placebo
  +0.067 [+0.027, +0.108]. At u30 the strict score of routed drops, to 0.428 vs grpo 0.511.
- **Format and length:** strict-unparseable at u40 is grpo 5.4%, routed 9.3%, placebo 11.9%.
  Distillation leaves more answers in a form the strict parser misses. Length 918 / 893 / 881
  characters.
- **Other eight skills** at u40: 0.896 / 0.900 / 0.902 (0.870 at u0).
- **Reverse KL to the teacher**, routed: 0.309 at u1 → 0.192 at u40. The student moves toward the
  note-conditioned model.

### Reading

**First development evidence in the tutor line that guidance is learned.** Trained by on-policy
distillation toward the note-conditioned model, the student answers boundaries + transitions better
*without* the note:
- **+3.7 points over plain GRPO**, 4 of 4 seeds, item bootstrap above 0;
- **+8.3 points over the placebo**.

Part of the placebo contrast is placebo harm: the placebo is 4.6 points below grpo. Training toward a
wrong note hurts. The contrast with grpo is the cleaner one.

It is a partial transfer. The note shown at test time is worth about +22 points on these skills
(#52), and distillation recovered about a sixth of that, concentrated on boundaries.

Two limits:
- Under strict scoring the gain over grpo is not significant (+1.3), because distillation raises
  format failures. The effect is on choosing the right answer, not on the answer format.
- These are development data: S was used to choose λ and the lr.
