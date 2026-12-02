# DEV_RUN17: diagnose-first format and more training steps (development)

**Status: format pilot done 2026-12-02 (passes its format criteria); main comparison running (arm C since 12-01 22:34; arms A, B from 12-02).** Owner's request after FINDINGS #53 and a reader's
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
