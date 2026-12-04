# DEV_RUN17: diagnose-first format and more training steps (development)

**Status: complete 2026-12-04**, including arm D (the control added after the first analysis). Owner's request after FINDINGS #53 and a reader's
questions on the F4 overview. Two changes target the two weaknesses of DEV_RUN16's distillation:
- the student never learns to diagnose the question type itself (#52);
- 40 optimisation steps are few, and reverse KL to the teacher had plateaued by u20.

## The format

`prompts/student_answer_diagnose.txt` lists the skill's question kinds: the sub-type ids with their
definitions from `artifacts/subtypes/taxonomy.json`, example numbers removed. It asks for a line
`Kind: <id>` with the rule that applies, then the usual reasoning and `Answer: X`.

The same template is used for training rollouts, item selection, evaluation, and the distillation
teacher (which also gets the routed note). The definitions themselves carry rule hints. So the format
is informative even without training, and arm A below controls for that.

Diagnosis accuracy can be measured directly: the share of `Kind:` lines that match the Sonnet router's
sub-type, without the key.

## Pilot

Qwen3-8B, full fine-tuning, lr 3e-6, focus skills, seed 0, 20 updates, diagnose-first format.
Configs: `artifacts/qwen3_diag_pilot/configs/`.

| arm | training |
|---|---|
| A | GRPO |
| B | GRPO + distillation (routed note, λ 0.3) |

The pilot only checks that the format works:
- the `Kind:` line is present in most answers;
- strict-unparseable at u20 is not above u0's;
- length is 0.5–2× base;
- the other skills are not more than 3 points below base.

### Pilot results (S, seed 0, 20 updates, diagnose-first format; lenient)

Diagnosis accuracy is the share of `Kind:` lines naming the Sonnet router's sub-type, on boundaries +
transitions (all skills in brackets).

| arm | focus u0 / u10 / u20 | other skills u20 | strict unparseable u20 | length u20 | `Kind:` line | diagnosis accuracy u0 → u20 |
|---|---|---|---|---|---|---|
| A, GRPO | 0.453 / 0.475 / 0.478 | 0.887 | 0.0% | 223 | 99.9% | 0.391 → 0.312 (0.552 → 0.478) |
| B, distillation | 0.453 / 0.441 / 0.441 | 0.885 | 0.0% | 219 | 99.9% | 0.391 → 0.359 (0.552 → 0.549) |

**The format works by its criteria:** the `Kind:` line is present, the answers parse, and length and
other skills are stable.

Two observations, one seed:
- **The format shortens answers sharply.** About 220 characters, against about 650 with the plain format
  at u0. Qwen states a kind and a rule, then answers with little reasoning. Base focus accuracy is about
  the same (0.453 vs 0.463).
- **No sign of learning.** Distillation is 3.7 points below GRPO at u20; with the plain format, the
  DEV_RUN16 pilot was +5.9 at u20. Diagnosis accuracy does not rise in either arm.

The pilot was not designed to judge effects, so the main comparison proceeds as planned.

## The item pool limits the number of updates

The focus skills have 700 (transitions) and 936 (boundaries) practice items in P, and an item is never
presented twice. At 32 items per update, the 40-update runs already presented 640 items per skill,
nearly the whole transitions pool. So 80 updates × 32 items cannot run: preflight `selection.pool_support`
fails, needing 1,280 per skill.

**The main comparison therefore uses 16 items per update, 80 updates.** Logical batch and gradient
accumulation are both 16. The student sees the same 640 items per skill as in DEV_RUN16, but gets twice
as many optimisation steps, each on half as many items. The lr is unchanged (3e-6).

Incident, 2026-12-01 22:32: the first arm-C launch was chained after a preflight that had failed on
pool support. Each `run execute` re-ran preflight and refused to start. The queues were stopped within
a minute, no training happened, and the failed run dirs were moved to `artifacts/_failed_starts/`.
The configs were rebuilt with 16 items per update, and preflight passed before launch.

## Main comparison

Incident, 2026-12-02: the root disk filled up, because every full run writes 16 GB of final weights.
A s0 and A s1 failed at their final save, and the queue re-ran them from scratch: a technical failure,
re-run as the run rules allow. The pilots' final weights were deleted (owner-approved), freeing 175 GB.

Arms A and B as above, plus C: distillation with the plain format. Seeds 0–3, 80 updates of 16 items
each. Configs: `artifacts/qwen3_diag_dev/configs/`. C started first: it needs no format pilot, and
arms A and B follow once the pilot passes.

- A vs B: distillation within the format.
- B vs C: the format.
- C vs DEV_RUN16 (40 updates × 32 items, the same items): twice the optimisation steps on the same data.

**Primary:** S boundaries + transitions without notes, lenient, at u80; B − A and B − C paired by seed.
**Secondary:** u40; diagnosis accuracy; strict scoring; other skills; length; reverse KL.

## Results (`results/qwen3_diag_dev/analysis_stdout.txt`, `scripts/analyze_diag_dev.py`)

S boundaries + transitions without notes, lenient, mean of 4 seeds.

| arm (80 updates × 16 items unless noted) | u20 | u40 | u60 | u80 |
|---|---|---|---|---|
| A: diagnose-first + GRPO | 0.441 | 0.432 | 0.508 | **0.552** |
| B: diagnose-first + distillation | 0.447 | 0.454 | 0.395 | **0.279** |
| C: plain format + distillation | 0.514 | 0.553 | 0.571 | **0.562** |
| reference DEV_RUN16 routed distillation (40 × 32) | 0.541 | 0.565 | | |
| reference DEV_RUN15 GRPO (40 × 32) | 0.500 | 0.528 | | |

Primary, u80:
- **B − A: −0.273** [−0.618, +0.071], seeds −0.43 / −0.49 / −0.09 / −0.08 (item bootstrap
  [−0.312, −0.234]).
- **B − C: −0.283** [−0.610, +0.045], seeds −0.43 / −0.49 / −0.10 / −0.11.

**B collapses.** Two of four seeds fall to 0.156 and 0.059. Other skills fall to 0.699 (0.885 at u0),
and the answers degenerate (strict accuracy 0.279). Reverse KL to the teacher stays at 0.68–0.91 and
never converges; with the plain format it is 0.20–0.30.

**Diagnosis is not learned.** Accuracy of the `Kind:` line on the focus skills falls in both arms:
A 0.391 → 0.295, B 0.391 → 0.194.

**More steps add nothing to distillation.** C at u80 − DEV_RUN16 routed at u40, the same items with
twice the steps: −0.003 [−0.027, +0.021].

**A catches up.** Diagnose-first GRPO is low until u40 (0.432) and then reaches 0.552 at u80.
C − A at u80: +0.009 [−0.012, +0.031].

### Reading

1. **The diagnose-first format does not work with distillation.** It destabilises training and teaches
   no diagnosis. One likely reason: the student's answers become terse (about 220–420 characters), and
   the note-conditioned teacher disagrees with them far more (KL about 0.8 vs 0.25). The format is
   dropped.
2. **Twice the steps on the same items gives distillation no further gain.** Its effect plateaus at
   about 0.56 on these items.
3. **A control is missing.** No arm runs plain-format GRPO at 80 × 16. A (GRPO with the diagnose format)
   reaches C's level by u80, so the more-steps schedule may also let plain GRPO catch up with
   distillation. If it does, DEV_RUN16's +3.7 would be faster learning, not a higher end point.
   Settling this needs arm D, plain-format GRPO at 80 × 16, seeds 0–3.

## Arm D (owner-approved 2026-12-03)

D is plain-format GRPO at 80 × 16, seeds 0–3: the missing control for C. Its final weights are not
saved (`training.full.save_weights: none`), because the disk is full; this does not change training.
Configs: `artifacts/qwen3_diag_dev/configs/D_plain_grpo_s*.yaml`.

Reading, fixed before the results:
- If C − D at u80 is clearly positive, distillation raises the end point, not only the speed.
- If D reaches about 0.56, DEV_RUN16's +3.7 at u40 was faster learning on the same items.

### Arm D results (4/4 runs, 22:43 → 05:46 UTC)

S boundaries + transitions without notes, lenient. Same schedule (80 × 16), same items.

| update | C: plain + distillation | D: plain + GRPO | C − D (t-interval, 3 df) | item bootstrap | per seed |
|---|---|---|---|---|---|
| 20 | 0.514 | 0.503 | +0.011 [−0.072, +0.094] | [−0.018, +0.039] | 0.000, −0.019, −0.025, +0.088 |
| 40 | 0.553 | 0.524 | +0.029 [−0.033, +0.091] | [−0.001, +0.061] | +0.006, +0.041, −0.009, +0.078 |
| 60 | 0.571 | 0.536 | +0.035 [−0.039, +0.110] | [+0.002, +0.067] | +0.094, +0.022, −0.019, +0.044 |
| **80** | **0.562** | **0.546** | **+0.016 [−0.055, +0.086]** | [−0.017, +0.048] | +0.075, −0.009, −0.025, +0.022 |

- **Strict scoring at u80:** C − D −0.043 [−0.127, +0.041]. Distillation has more format failures.
- **D with twice the steps on the same items:** D@u80 − DEV_RUN15 grpo@u40 +0.018 [−0.024, +0.060].
- **Other skills at u80:** C 0.900, D 0.890. Length C 878, D 698.

### Reading, final

**Distillation's advantage over plain GRPO at the same schedule is not established.** It leads by
about 3 points mid-training (u40–u60; item bootstrap above 0 at u60), but by u80 the lead is +1.6
points with 2 of 4 seeds positive. The interval is wide (−5.5 to +8.6). Under strict scoring it
reverses.

DEV_RUN16's +3.7 at 40 × 32 (4/4 seeds) is consistent with this picture: distillation **speeds up**
learning on these 640 items, but it is not shown to **raise the end point**. Both arms plateau at
about 0.55–0.56, which points to the item supply, not the method, as the limit.

FINDINGS #53 is to be read with this qualification.
