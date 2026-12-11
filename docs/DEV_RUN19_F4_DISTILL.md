# DEV_RUN19: does the F4 tutor's explanation make the student learn faster? (development)

**Status: complete 2026-12-10** (12/12 runs, 0 failures; tutor ledger $576 → about $745). Owner's choice after FINDINGS #56: test the tutor line's
question under the defensible claim, **learning efficiency**. With a small training budget, does a
student trained toward the F4-tutored model learn the focus skills faster than with controls?
Budget approved: about $200–260 of API (tutor ledger $517 → about $780 of $1,000).

## Method

- **On-policy context distillation** (DEV_RUN16), with the teacher's context changed from notes to the
  **F4 tutor dialogue**.
- **Where the dialogue comes from:** when the current student answers a presented item wrongly
  (greedy), the F4 tutor (Claude Opus 5.5) holds its usual conversation with that student. It
  diagnoses the student's reasoning, does not reveal the answer in turns 1–2, uses at most 6 turns,
  and every protected turn is leak-checked by Sonnet 5.5.
- **The teacher:** the frozen base model, given that conversation and then asked the question again in
  the student's own answer format (`feedback.dialogue_only`, `teacher_reask: answer`). It scores each
  token of the student's plain rollouts for that item.
- Items answered correctly, and items whose dialogue failed, get plain GRPO only.
- Code: `grpo.distill_source: tutor`, `grpo.distill_tutor_placebo`. No re-solve targets are made.

**Smoke tests** (Qwen, seed 0):
- **Cost and dialogues:** about $0.8–1.4 per update and about 10 minutes. 15–19 items are wrong per
  update; 14 dialogues succeed, the rest fail leak retries.
- **Reverse KL to the teacher is large:** 2.47 per token with the re-solve wording, 2.08 with the answer
  format, against 0.3 with notes. It falls quickly with training (2.47 → 1.01 in 3 updates). The
  coefficient λ therefore needs a pilot.

## Pilot

Seed 0, 10 updates, `teacher_reask: answer`, **λ 0.05** vs **λ 0.3**. Configs:
`artifacts/qwen3_f4_pilot/configs/`.

Criteria, fixed before the results:
- **Stable:**
  - S strict-unparseable at u10 not above u0's (21.4%);
  - mean length 0.5–2× base (654), and never a bare-answer collapse (< 100 characters);
  - other skills not more than 3 points below base (0.870).
- **Choose:** among the stable λ, the one with higher focus accuracy at u10, without notes and lenient.
  If they are within 0.02, take the smaller λ.
- **If neither is stable,** stop and report.

### Pilot attempt 1: invalid (2026-12-07)

λ 0.05 and λ 0.3 gave identical S results at u5 and u10, and their manifests had identical checkpoint
hashes. With `grpo_feedback` and no SFT examples, the grpo settings were missing from the student's
history hash. The two runs therefore shared cache keys, so each replayed the other's generations. They
also shared a publish dir, which caused one failed attempt each ("No such file or directory"). The
pilot was discarded and its dirs moved aside. The hash and the dir name were fixed (commit after this
note), with a test. Earlier experiments are unaffected:
- DEV_RUN16–18 used `grpo`, whose hash includes the grpo block;
- in DEV_RUN12 every arm added different SFT examples to the history.

Rerun with the same configs.

### Pilot attempt 2 (valid; distinct checkpoint hashes)

S, seed 0; base: focus 0.463, other 0.870, 654 characters, 21.4% strict-unparseable.

| λ | focus u5 / u10 | other u10 | strict unparseable u10 | length u5 → u10 | reverse KL per update |
|---|---|---|---|---|---|
| 0.05 | 0.450 / 0.441 | 0.878 | 0.3% | 265 → **10** | 2.08, 1.01, 1.51, 1.74, 5.28, 6.68, 7.27, 7.27, 6.77, 6.63 |
| 0.3 | 0.466 / 0.459 | 0.830 | 6.3% | 181 → **11** | 2.08, 1.23, 1.78, 2.36, 5.73, 7.32, 7.49, 6.88, 4.45, 4.13 |

**Neither λ is stable. Both collapse to bare answers ("Answer: X") by u10**, and the student moves away
from the teacher: reverse KL rises from about 2 to 5–7 from update 5 on. By the pre-set rule the main
comparison is not started.

**A likely factor is seed 0 itself.** DEV_RUN18's plain GRPO on the same seed and pool also collapsed to
bare answers at u10 (FINDINGS #57). Note distillation on that seed did not: its teacher, shown the
note, kept the student writing reasoning. The F4-dialogue teacher does not.

Cost: $14 for both pilot attempts (tutor ledger $536).

### Pilot attempt 3: after the audit fixes (2026-12-09)

Same design (λ 0.05 vs 0.3, 10 updates, `teacher_reask: answer`), with these changes:
- parser `answer-line-v3`;
- leak retries are real rewrites, and the leak check matches whole words;
- **seed 1**, on which plain GRPO did not collapse under v3 (DEV_RUN20).

Configs: `artifacts/qwen3_f4_pilot_v3/configs/`.

Criteria, fixed before the results (unchanged except the first):
- **Stable:**
  - unparseable under v3 at u10 ≤ 2%. The old "not above u0's" rule meant 0.6% under v3, too tight;
  - no bare-answer collapse (S answers under 40 characters ≤ 20% at u5 and u10);
  - length 0.5–2× base;
  - other skills not more than 3 points below base.
- **Choose:** the stable λ with higher focus accuracy at u10 (v3); if within 0.02, the smaller.
- **If neither is stable,** stop and report.

The reference is DEV_RUN20 GRPO seed 1: focus at u10 0.486 mean over seeds; bare 0.13 at u10.

#### Results (valid; distinct checkpoint hashes)

S, seed 1, scored with v3; base: focus 0.466, other 0.894, 654 characters, 0.6% unparseable, 22% of
answers under 40 characters.

| λ | focus u5 / u10 | other u10 | unparseable u10 | bare share u5 → u10 | length u10 | reverse KL per update |
|---|---|---|---|---|---|---|
| 0.05 | 0.475 / 0.447 | 0.892 | 0.0% | **0.85** → 0.00 | 465 | 1.23, 2.00, 2.27, 3.70, 5.56, 4.65, 1.43, 1.34, 1.26, 1.13 |
| 0.3 | 0.487 / 0.478 | 0.872 | 0.9% | **0.99 → 1.00** | 11 | 1.23, 1.63, 2.63, 3.91, 6.59, 8.00, 5.01, 4.26, 4.34, 3.39 |

**Neither λ is stable:** both pass through a bare-answer collapse. Dialogues reached 10–16 of the
11–18 wrong items per update. Cost: $18 (tutor ledger $558).

**This time the collapse is due to F4-dialogue distillation itself.**
- On the same seed under v3, plain GRPO did not collapse (bare 0.23 → 0.13, DEV_RUN20).
- Note distillation on that seed did not collapse either.
- Here the larger λ collapses faster and more completely.

A likely mechanism, not yet checked: a teacher that has just been through a tutoring dialogue that
worked out the answer re-answers tersely, and pulling the student toward it pulls the student toward
bare answers.

### Mechanism check (FINDINGS #63) and pilot attempt 4

After a dialogue, the base teacher re-answers bare under the `answer` re-ask: median 9 characters, 54%
bare. With `brief_reasoned` it writes 601 characters and is never bare; the student writes 759.

Attempt 4 is attempt 3 with `teacher_reask: brief_reasoned` (seed 1, λ 0.05 vs 0.3, 10 updates).
Configs: `artifacts/qwen3_f4_pilot_v4/configs/`. Criteria as in attempt 3.

Incident: at 06:47 UTC an Xid 45 killed the GPU contexts of all four vLLM servers. Both pilot runs
crashed at update 3 (rc 134), and the queues paused on `SERVER_UNHEALTHY`. The servers were restarted
at 17:00, and the queues retried both runs from scratch at 17:03: a technical failure, re-run.

#### Attempt 4 results (valid; distinct checkpoint hashes; 18:07–18:22 UTC after the Xid restart)

| λ | focus u5 / u10 (v3) | other u10 | unparseable u10 | bare u5 / u10 | length u10 | reverse KL u1 → u10 | verdict |
|---|---|---|---|---|---|---|---|
| **0.05** | 0.491 / 0.456 | 0.898 | 0.1% | **0.00 / 0.00** | 668 | 1.63 → 0.99 | **stable** |
| 0.3 | 0.447 / 0.463 | 0.859 (−3.5) | 3.1% | 0.00 / 0.00 | 610 | 1.63 → 0.83 | fails (unparseable > 2%, other −3.5) |

- **The collapse is gone with `brief_reasoned`.** Reverse KL settles near 1.0 instead of rising to 5–8.
- **Dialogue coverage:** 11–18 of 15–19 wrong items per update, about 90% (real retries).
- **Cost:** $18 (tutor ledger $576).
- **λ 0.05 is chosen.** It is the only stable λ.

## Main comparison (running)

**Settings:**
- λ 0.05, `teacher_reask: brief_reasoned`, parser v3, pool v3;
- 20 updates × 32 items, seeds 0–3, no weights saved;
- arms f4, placebo (letters masked) and f1.

Configs: `artifacts/qwen3_f4_dev/configs/`; preflight passed. Each seed's slot runs f4, then placebo,
then f1.

**Reference control:** DEV_RUN20's plain GRPO at u20 (same parser, pool, lr and schedule up to u20).
Its seed 0 collapsed for a while around u15–u20 (#61), so it is reported with and without that seed.

The analysis is as specified below:
- primary: F4 − placebo and F4 − F1 at u20, v3 scoring, paired by seed;
- secondary: lenient scoring, taxonomy-unseen S items, bare share, coverage, reverse KL, cost.

### Results (`results/qwen3_f4_dev/analysis_stdout.txt`, `scripts/analyze_f4_dev.py`)

S boundaries + transitions without any help, v3, mean of 4 seeds. Base 0.466.

| arm | u5 | u10 | u15 | **u20** |
|---|---|---|---|---|
| **F4** (own dialogue) | 0.463 | 0.467 | 0.481 | **0.498** |
| placebo (another item's dialogue, letters masked) | 0.457 | 0.463 | 0.453 | 0.476 |
| **F1** (answer key + student's explanation) | 0.478 | 0.486 | 0.512 | **0.527** |
| reference: plain GRPO (DEV_RUN20) | 0.469 | 0.486 | 0.492 | 0.508 |
| reference: note distillation (DEV_RUN20) | 0.494 | 0.484 | 0.498 | 0.545 |

**Primary (u20):**

| contrast | mean | t-interval (3 df) | item bootstrap | per seed |
|---|---|---|---|---|
| **F4 − placebo** | +0.022 | [−0.012, +0.055] | [−0.009, +0.053] | +0.009, +0.009, +0.053, +0.016 |
| **F4 − F1** | **−0.030** | [−0.061, +0.001] | **[−0.058, −0.002]** | −0.047, −0.041, −0.003, −0.028 |

**Secondary:**
- **F4 − placebo:** u15 +0.028 [+0.004, +0.053]; lenient u20 +0.020; on taxonomy-unseen items +0.018.
- **F4 − F1:** lenient u20 −0.037 [−0.063, −0.010].
- **References:** F4 − plain GRPO −0.010 [−0.029, +0.009] (−0.006 without GRPO's collapsed seed 0); F4 − note
  distillation −0.047 [−0.072, −0.022].
- **Stability:** no bare answers in any F4, placebo or F1 run. Other skills 0.893–0.904.
- **Dialogue coverage:** F4 0.92–0.94, placebo 0.91–0.93, F1 1.00.
- **Reverse KL to the teacher, first → last update:** F4 about 2.1 → 0.95, placebo 1.7 → 0.77, F1
  2.1 → 0.48.

### Reading

- **The F4 tutor's explanation did not speed learning beyond what the answer key alone gives.**
  Distilling toward an F1 teacher, which saw only the key and its own explanation of why it is right,
  is **3 points ahead of distilling toward the F4-tutored teacher** at u20. The item bootstrap is below 0;
  the t-interval just reaches 0; 3 of 4 seeds are clearly negative.
- **The F4 content helps a little relative to an unrelated dialogue.** F4 − placebo is +2.2 at u20
  (n.s.; 4/4 seeds positive) and +2.8 at u15 (interval above 0). So the explanation's content matters,
  but less than simply knowing the answer.
- **Against the references, F4 is not faster than plain GRPO** (−1.0). Note distillation (+4.7 over F4)
  remains the only teacher that clearly speeds learning.
- **A plausible reason (not tested):** the F4 teacher's context is a long multi-turn dialogue, and its
  distribution over the student's tokens stays further away (KL about 0.95 vs 0.48 for F1). The F1
  teacher's context is short and states the answer, so its per-token signal is sharper.

So on this student and these skills, the AI tutor's Socratic dialogue is **not** a more effective
training signal than the answer key, or than a short general rule note.

### Follow-up: F4 + key (owner-approved 2026-12-11, about $70)

Motivated by the teacher diagnostics (FINDINGS #68). The F4 dialogue alone separates correct from wrong
student answers weakly (+3.3 nats against +16.8 for F1); stating the key restores it (+13.2).

The new arm `f4key` is the F4 arm plus `feedback.teacher_reveal_key: true`: "The correct answer is X."
before the brief-reasoned re-ask. The setting is in the student's history hash. Seeds 0–3, 20 updates.
Configs: `artifacts/qwen3_f4key_dev/configs/`.

Analysis, fixed before the results:
- **Primary:** u20 F4 + key − F1 (v3), paired by seed. F1 and F4 come from the main comparison.
- **Secondary:** F4 + key − F4; u10/u15; lenient scoring.
- **Reading:**
  - **F4 + key > F1:** the dialogue adds value beyond the answer, which is the tutor line's claim.
  - **≈ F1:** the value is the answer itself.
  - **< F1:** the dialogue dilutes the answer's signal.

#### F4 + key results (2026-12-11; `scripts/analyze_f4_dev.py`, valid, distinct checkpoint hashes)

| arm (focus, v3, no help) | u0 | u10 | u15 | u20 |
|---|---|---|---|---|
| F4 + key | 0.466 | 0.469 | 0.489 | **0.509** |
| F1 (key) | 0.466 | 0.486 | 0.512 | **0.527** |
| F4 | 0.466 | 0.467 | 0.481 | 0.498 |
| plain GRPO (DEV_RUN20) | 0.466 | 0.486 | 0.492 | 0.508 |

- **Primary, u20 F4 + key − F1: −0.019** [−0.069, +0.032], per seed −0.034 / −0.053 / +0.019 / −0.006; item bootstrap [−0.047, +0.011].
- **Secondary:**
  - u20 F4 + key − F4: +0.011 [−0.015, +0.037].
  - u10 −0.017, u15 −0.023, lenient −0.023 (all n.s.).
  - Other skills 0.893.
  - No bare answers; dialogue coverage 0.89–0.93.
  - Reverse KL at the last update is 1.0–1.3 (F1 0.48).
- **Reading (pre-set): ≈ F1.** Stating the key makes the F4 arm about as good as the key alone, not better. The tutor's dialogue adds nothing measurable on top of the answer. The point estimate is below F1, and 4 seeds cannot tell "equal" from "slightly worse". The strong offline separation (#68) was not enough to reach F1's learning. FINDINGS #69.

### Design as planned

Twenty updates × 32 items, pool v3, seeds 0–3, at the chosen λ. Arms:

| arm | teacher's context |
|---|---|
| **F4** | the item's own F4 dialogue |
| **placebo** | the item's own question and wrong answer, then the tutoring turns of another wrong same-skill item from the same update, with option letters masked ("[option]") |
| **F1** | the answer key: "the answer is X; explain why" (the F1 template) and the student's reply |

References, not tested: DEV_RUN18 note-distillation and plain GRPO at u20. GRPO seed 0 collapsed
(FINDINGS #57).

**Primary:** S boundaries + transitions without any help at u20, lenient; **F4 − placebo** and
**F4 − F1**, paired by seed, with a t-interval and an item bootstrap.

**Secondary:**
- u5, u10, u15;
- strict scoring;
- other skills;
- length;
- reverse KL;
- dialogue success rate;
- cost.

**Reading:**
- **F4 − placebo > 0:** the tutor's item-specific explanation, not just extra training toward a tutored
  model, speeds learning.
- **F4 − F1 > 0:** the explanation adds beyond knowing the answer.
