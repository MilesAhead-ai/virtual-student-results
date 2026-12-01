# DEV_RUN17: diagnose-first format and more training steps (development)

**Status: pilot running since 2026-12-01.** Owner's request after FINDINGS #53 and a reader's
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

## Main comparison (planned)

Arms A and B as above, plus C: distillation with the plain format. Seeds 0–3, 80 updates each.

- A vs B: distillation within the format.
- B vs C: the format.
- C at u40 vs DEV_RUN16: the extra steps.

**Primary:** S boundaries + transitions without notes, lenient, at u80; B − A and B − C paired by seed.
**Secondary:** u40; diagnosis accuracy; strict scoring; other skills; length; reverse KL.
