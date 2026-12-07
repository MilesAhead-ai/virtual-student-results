# Audit of the tutor line (external review, 2026-12-07)

A colleague's review: 14 reviewers, 7 auditing the pipeline and 7 trying to refute each major
finding from cached data. Each point below is marked as checked here, or as taken from the review
and not re-computed.

## What is clean (per the review)

- No test question was trained on.
- What was trained matches what was logged.
- The distillation code is correct.

## Findings

| # | issue | status here | consequence |
|---|---|---|---|
| 1 | **The strict answer parser rejects bold answer lines** (`**Answer: B**`, `**Answer:** B`, `Answer: **B**`), so they get the unparseable reward −0.1, below a wrong answer (0). Qwen writes them in about 21% of answers at u0. GRPO is rewarded for dropping the reasoning and writing a bare "Answer: X". | **Checked**: parser test (`evaluation/parsing.py`, `training/grpo.py:9-13`). Bare-answer share (S answers < 40 characters) at u5 in DEV_RUN15's GRPO control: 0.65 / 0.50 / 0.83 / 0.46; DEV_RUN18 GRPO s2 re-collapses at u40 (0.98). | FINDINGS #57 understated the collapses (corrected below). Distillation's early lead (#53, #55, #56) was partly measured against a control the artifact had set back. "No higher end point" is doubtful: distillation students keep writing bold answers, so about 12% of their correct answers get the penalty, against about 1% for plain GRPO (review). #58: the F4 pilot collapsed in step with plain GRPO on the same seed, so it does not show that the tutor destabilises training. OLMo writes bold lines < 0.5% (review): v1, DC and DEV_RUN12 are not materially affected. |
| 2 | **Hint-guided GRPO kept the hint in the training prompt.** | **Checked** (`training/loop.py`, hinted groups use the hinted prompt). | #38–#40 do not test learning from hints. |
| 3 | **Leak "retries" were replays.** The tutor cache key has no seed (Anthropic: `supports_seed = False`), and attempts ≥ 1 send identical text (`REGENERATION_NOTE`). So rewrites 2–3 return rewrite 1 from the cache. | **Checked** (`backends/tutor.py` cache key; `feedback/conditions.py`). Loss rates per review: 22.6% of F4 dialogues and about 28% of hints dropped, mostly on form_structure_sense (38%) and boundaries (32%). A substring bug in the leak check adds false flags (review; not checked). | The F4 and hint arms reached fewer items than documented, least on the skills they were meant to help. |
| 4 | **The re-solve validator checks only the final letter** (`prompts/standalone_judge.txt`). | **Checked** (prompt text). Hand-coded share of accepted DEV_RUN12 targets with flawed reasoning: 26–31%; F1 about 50% (review; not checked). | Weaker SFT targets than documented. Plain GRPO's own correct answers are at least as flawed (review), so this explains "no gain" better than "harm". |
| 5 | **Some "wrong" items were not wrong.** Bold correct answers went to the tutor as "no valid option"; about 10% of DEV_RUN19 dialogue contexts (review). In the bench (#42/#43), 37% of Qwen's "wrongly answered" items were truncated reasoning (review). | Mechanism **checked** (`feedback/conditions.py:170`); counts taken from the review. | Qwen far transfer for F2 ranges 0 to +10.7 depending on the truncation scoring; "no tutoring style transfers" (#42) is fragile for Qwen. Near transfer (#43) holds (review). |
| 6 | **The sub-type taxonomy was induced from items shown with their keys, 313 of the 400 being S items** (`scripts/subtype_labels.py`). | **Checked** (code: all S items plus bench items, with keys). | Measured bias is small. On S items never shown, DEV_RUN16's +3.7 becomes +2.9, interval just including 0 (review). The placebo contrast and CONFIRMATORY_NB (on E2) are unaffected. |
| — | Smaller points: | Consistent with the code. | — |
| | the KL pull to the base acts only on gradient-bearing groups, so it vanishes as a run collapses; | | |
| | seed 0 of five development comparisons replays the pilot that chose their settings; | | |
| | DEV_RUN19's placebo usually ends on another question's answer letter. | | |

## What it changes

**Not affected:**
- confirmatory v1 and DC (OLMo; bold lines negligible);
- MV (measurement);
- CONFIRMATORY_NB (E2, lenient scoring);
- near transfer (#43).

**To be read with this audit:**
- **#53, #55, #56:** distillation's early lead is confounded by the format artifact in the control.
  "Faster learning" and "no higher end point" are both not cleanly tested.
- **#57:** corrected below.
- **#58:** not evidence that F4 destabilises training.
- **#33–#40:** the nulls stand, but they tested weaker treatments than documented: hint in the prompt,
  one real rewrite instead of three, validator-accepted targets with flawed reasoning.
- **#42:** far-transfer conclusion fragile for Qwen.

**Bottom line:** whether AI-tutor explanations help an AI student learn has not been cleanly tested.

## Actions

1. **Done 2026-12-07:** stopped the seed-1 DEV_RUN19 pilot, which used the flawed reward. Its dirs are in
   `artifacts/_failed_starts/qwen3_f4_pilot_s1_STOPPED_format_artifact/`. Tutor ledger $539.
2. **Done 2026-12-07: parser `answer-line-v3`.** It applies v2 to the final non-blank line after
   removing `*` and `_`, and is used everywhere through `evaluation.answer_parser`: reward, tutoring
   trigger, ability tracker and evaluation. On Qwen's u0 S answers, unparseable falls from 21.4% (v2) to
   0.6%; v3 equals v2 wherever v2 parses. Old configs keep v2. **Result (FINDINGS #60):** with v3, plain
   GRPO's bare-answer share at u10 is 0.00–0.18, against 0.01–1.00 with v2. The collapse largely
   disappears, with a residual early pull toward short answers.
3. **Done 2026-12-07: real retries and a whole-word leak check.** From rewrite 2 on, the regeneration
   note carries the attempt number, so rewrites are fresh calls; rewrite 1 is unchanged, so cached
   calls stay valid. This applies to F4, F3 and hints. The verbatim-option leak check now matches whole
   words only.
4. **Then:** re-pilot DEV_RUN19 on a seed that does not collapse, with a placebo that does not hand over
   a wrong letter, and with a plain-GRPO control run under the new reward.
