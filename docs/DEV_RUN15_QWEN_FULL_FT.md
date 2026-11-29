# DEV_RUN15: Qwen3-8B as the training student, full fine-tuning (development)

**Status: complete 2026-11-29.** Stage 2: 8/8 runs, 02:36 → 17:38 UTC, 0 failures. Owner's plan after FINDINGS #49: switch the
student to Qwen3-8B, with full fine-tuning, thinking off, and DEV_RUN13/14's focused note-distillation
design.

## Why

With OLMo-3-7B, distilling note-guided rollouts did not internalise the notes, with LoRA (#48) or with
full fine-tuning (#49). The remaining explanation is the student. Qwen3-8B transfers tutoring better
on the bench (near transfer F4 +0.105 vs OLMo +0.043, #43).

## Setup

- **Student:** `Qwen/Qwen3-8B` @ `b968826d…`.
- **Non-thinking mode:** `templates/qwen3_nothink.jinja` is Qwen's own template with
  `enable_thinking = false`. Every generation prompt ends in an empty think block. The trainer and the
  bench use the same file.
- **Precondition (FINDINGS #50):** with thinking off, the test-time note still raises boundaries
  0.306 → 0.581 and transitions 0.619 → 0.781 on S.
- **Engineering:**
  - Full fine-tuning as DEV_RUN14. Smoke run: peak trainer memory 34.2 GB of 40, about 3 min of
    gradient flush per update, publish 25 s.
  - `STUDENT=qwen3_8b FULL=1 scripts/start_vllm.sh`.
  - Configs: `scripts/make_full_ft_configs.py --student qwen`.
- **Format:** with thinking off, 17.5% of Qwen's D answers fail the strict `answer-line-v2` parser at
  u0 (smoke). They get the −0.1 unparseable reward, so early GRPO partly learns the answer format.

## Stage 1: lr pilot

The design follows DEV_RUN14: focused GRPO (boundaries + transitions), seed 0, 20 updates, lr 3e-6 /
1e-5 / 3e-5. The criteria are DEV_RUN14's:
- pick the largest stable lr: S unparseable ≤ 2% at u20 **or not above u0's**, length 0.5–2× base,
  other skills not more than 3 points below base;
- prefer focus accuracy at u20 above base.

### Pilot results (S, seed 0, 20 updates; lenient scoring; base: focus 0.463, other skills 0.870, 654 characters, 21.4% strict-unparseable)

| lr | focus u5 / u10 / u15 / u20 | other skills u20 | length u5 → u20 | strict unparseable u20 |
|---|---|---|---|---|
| **3e-6** | 0.469 / 0.456 / 0.494 / **0.497** | 0.891 | 249 → 727 | 0.5% |
| 1e-5 | 0.447 / 0.472 / 0.456 / 0.472 | 0.848 (0.888 at u15) | 592 → 1,285 | 4.9% |
| 3e-5 | 0.388 / 0.319 / 0.253 / 0.241 | 0.781 | collapses (all unparseable at u5, 10 characters at u10) | 31.6% |

**Deviation from the stated rule (owner's decision, 2026-11-26).** By the letter of the rule
(largest stable lr), 1e-5 qualifies. Its length is 1.96× base (limit 2×) and its other skills are
−2.2 points (limit 3). Both metrics were still worsening at u20 (length 934 → 1,285; other skills
0.888 → 0.848), and its focus gain is +0.009. Stage 2 runs 40 updates, so 1e-5 was likely to cross
the limits. **3e-6 is chosen:** stable, and focus +0.034 by u20. The lr arms are single runs; this
choice is not a comparison between them.

## Stage 2

grpo vs note (every item, distilled), seeds 0–3, 40 updates, lr 3e-6. Configs:
`artifacts/qwen3_full_focus/configs/` (`make_full_ft_configs.py focus --student qwen`); preflight passed.

Four slots run one seed each, grpo then note:
- trainer GPU 1 + server 8120 (GPU 0);
- trainer GPU 3 + server 8122 (GPU 2);
- trainer GPU 5 + server 8124 (GPU 4);
- trainer GPU 7 + server 8126 (GPU 6).

Analysis: `scripts/analyze_note_focus.py --exp artifacts/qwen3_full_focus --lenient` (primary); without
`--lenient` for strict (secondary).

Analysis, fixed now:
- **Primary:** S boundaries + transitions at u40 without notes, note − grpo paired by seed. Scoring
  is the run's own completions **re-scored with the lenient parser** (`tutor_bench.lenient`, as #44/#50),
  so that learning the answer format does not count as learning the skill.
- **Secondary:** strict scoring (the runs' own `correct`); the other eight skills; answer length;
  the note groups' correct rollouts.
- **Reading:**
  - A clearly positive note − grpo means this student internalises the guidance where OLMo did not.
  - A null means the failure holds across two students and both adapters.

### Results (`results/qwen3_full_focus/analysis_lenient.txt`, primary; `analysis_strict.txt`)

S boundaries + transitions (320 items), without notes, lenient scoring. Base 0.463 (boundaries 0.300,
transitions 0.625).

| update | grpo | note | note − grpo | t-interval (3 df) | per seed |
|---|---|---|---|---|---|
| 10 | 0.482 | 0.493 | +0.011 | [−0.064, +0.086] | +0.066, −0.025, −0.031, +0.034 |
| 20 | 0.500 | 0.490 | −0.010 | [−0.044, +0.024] | −0.009, +0.003, −0.041, +0.006 |
| 30 | 0.514 | 0.487 | −0.027 | [−0.063, +0.009] | −0.056, −0.009, −0.034, −0.009 |
| **40** | **0.528** | **0.501** | **−0.027** | **[−0.060, +0.006]** | −0.031, +0.003, −0.041, −0.041 |

- Item bootstrap at u40: [−0.054, −0.001]. Per skill: transitions 0.720 vs 0.673, boundaries 0.336
  vs 0.328.
- **Strict scoring** (secondary): u40 grpo 0.512, note 0.499, −0.013 [−0.084, +0.057].
- Other eight skills: 0.870 at u0, then 0.896 (grpo) and 0.898 (note). Length 918 vs 841 characters.
- **The signal was there:** 5,120 note groups; correct rollouts per 8 rose from 3.79 plain to 5.11
  with the note.

### Reading

**No internalisation with Qwen3-8B either.** Distilling note-guided rollouts into the plain question
gives no gain without the note. If anything it is lower: the t-interval includes 0, and the item
bootstrap lies just below 0. Plain focused GRPO improves the skills (+0.065 by u40); the notes add
nothing to that.

Across two students (OLMo-3-7B, Qwen3-8B) and both adapters (LoRA, full), the result is the same:
the guidance works when shown at test time but is not learned.
