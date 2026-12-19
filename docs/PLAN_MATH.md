# Plan: moving the study to competition mathematics (started 2026-12-13)

**Why.** The owner decided to move from SAT Reading and Writing to mathematics. The purpose is the
experiment: to test the study's hypotheses on a second domain, not to build product features. SAT
reading is where FINDINGS #71 leaves it:
- targeted selection gives a small speed-up of about 1–2 points;
- panel vs single model is not supported;
- the tutor line's training value comes from the answer.

The hypotheses to test in mathematics:
1. **Targeting.** Choosing items near predicted success 0.5 speeds learning over random choice (PP vs R).
2. **Panel vs single model.** Panel-calibrated difficulty beats a single strong model's rating (PP vs PJ).
3. **Tutor.** AI-tutor explanations make the student learn, measured without help.

## What exists

The data lives in the competitive repo (`/efs/claude_projs/competitive`, Qiang Zhou's; local git, not ours
to change). Database `competitive_math` on port 5433 has 2,456 items.

| source | items | notes |
|---|---|---|
| AMC 12 (2000–) | 1,259 | 5-choice |
| AIME (1983–) | 1,065 | integer 0–999 |
| AI-generated (in the DB) | 132 | |
| original AMC 12 mock papers | 75 | 3 × 25, verified solutions |
| official AoPS worked solutions | 7,736 for 2,389 of the 2,415 problem files | per-problem files `{amc,aime}/<contest>/Problem_XX.json` (`solutions`: title, text, figures); the DB export omitted them (corrected 2026-12-17). The 91 AMC files absent from the DB have no published answer. |
| AIME study booklets | 143 | 21 topics, each with lecture, practice, hints and solutions |

- Every real item carries an Opus skill label: 27 leaf skills, about 2 per item.
- Every real item also has an `irt_difficulty` from a 6-model Ollama panel, run 2026-06-22…27:
  gemma2:2b, llama3.2:3b, phi3:3.8b, llama3.1:8b, qwen2:7b, qwen3:8b.
  - Overall accuracy is 0.26.
  - Five of the six members are near chance on labels 2–5 (6–15%).
  - Only qwen3:8b separates the items (D1–D3 about 0.9, D5 0.44), so the calibration is weak.
- A copy of the 2,324 real items is at `data/raw/math_v0/real_items.jsonl` (sha256 `76dbf19cead0cd60…`).
  It is not committed, and the items are MAA material, so they stay off GitHub like the SAT items.

## What changes from the SAT setting

- **Answers are checked exactly.** A letter for AMC, an integer for AIME. No LLM key check is needed,
  and the rewards are clean.
- **Reasoning is long.** Answers need thousands of tokens, not 9–650 characters. Rollout cost grows
  accordingly.
- **The pool is small.** There are about 2,300 real items. The SAT pool had more than 20,000, and
  40 × 32 presentations already use 1,280 items. Generation with exact answer verification is the
  likely way to extend it.
- **The panel must be stronger.** The current one has almost no information above the easiest items.

## Steps

| step | what | status |
|---|---|---|
| 0a | Student screen: 8 candidates, greedy, all 2,324 real items, ≤ 8,192 tokens (`scripts/math_screen.py`, `run_math_screen.sh`). Accuracy by contest and problem position; accuracy within 1k/2k/4k/8k tokens; correlation with the existing calibration | done (MATH_SCREEN.md): student Olmo-3-7B-Instruct-SFT (owner, 12-14) |
| 0b | Strengthen the panel (13 members; deepseek-r1 excluded for truncation) and fit it | done 12-15: student AUC 0.881, 884 items in band (MATH_SCREEN.md) |
| 1 | Pipeline for mathematics (answer kinds, parser, prompt; `build_math_data.py`): 2,316 items (8 AMC items without choices dropped), S 399 / D 99 / P 1,818 stratified by contest band, calibration math-v0-p13; rollouts and evaluation ≤ 1,024 tokens; parser math-answer-v2 (a 2-update smoke run showed 120 of 168 unparseable u0 answers ending in `\boxed{}` or "Final Answer"; v2 parses 0.84 vs v1 0.58 and matches the screen's scoring on all 2,324 8k answers) | done 12-15 |
| 2b | **Learning check (owner, 2026-12-16):** can OLMo-3-SFT learn clearly more than the +0.018 of #73 in 20 updates? R only, `artifacts/olmo3sft_math_v0_lr/configs`. Reference: lr 2e-4, KL 0.05, 1,024 tokens, 8 rollouts. Arms: lr 5e-4 KL 0.05 (s0, s1); lr 5e-4 KL 0 (s0, s1); lr 1e-3 KL 0; lr 2e-4 KL 0; lr 5e-4 KL 0 with 2,048 tokens; lr 5e-4 KL 0 with 16 rollouts. Reading **amended 2026-12-17, before any result was read** (external review of #73): the measure is the window gain, mean S+D accuracy over u10/u15/u20 minus u0. On the #73 R runs it is +0.021 with seed SD 0.006; u20 alone gives +0.019 with SD 0.013. A setting passes if its window gain is ≥ +0.05 on every seed and unparseable at u20 is not above u0. Secondary: the same gain on the 188 in-band S+D items, answer length and gradient-bearing groups (`analyze_math_lr.py`). If none passes, the student/bank pairing is reconsidered (easier bank or stronger student). Not one change at a time throughout: lr × KL is a 2 × 2 at seed 0 (with the reference), and the 2,048-token and 16-rollout arms each differ from lr 5e-4 KL 0 in one setting. | running 12-16 |
| 2b′ | **Deviation (2026-12-17):** the 2,048-token arm was dropped. Sharing GPU 7, it ran out of memory three times; run alone it stopped deterministically on an item whose prompt is 2,652 tokens (2,652 + 2,048 > the 4,096 context of the student and its vLLM server). Rerunning it would need a larger context on the servers. The screen already shows that the cap costs this student little (0.338 vs 0.344). The 16-rollout arm lost its first attempt to the same shared-GPU memory limit and was rerun from the start. | recorded |
| 2b″ | **2b complete (2026-12-17): no setting passes.** Window gain (pass ≥ +0.05): reference +0.021; lr 5e-4 KL 0.05 +0.017; lr 2e-4 KL 0 +0.021; lr 5e-4 KL 0 −0.033 (2 seeds; unparseable 0.62 at u20, answers lengthen past the cap); lr 5e-4 KL 0 16 rollouts −0.031 (0.32 unparseable); lr 1e-3 KL 0 −0.103. `results/olmo3sft_math_v0_lr/analysis_stdout.txt`. | done |
| 2d | **Learning from worked solutions (external proposal, 2026-12-17).** R order throughout, seeds 0–1, LoRA/evaluation as #73, 20 updates × 32. **A** reference (#73 R). **B** SFT on the official solution of each presented P item (`build_math_solutions.py`: P only, asserted; no figure; stated answer = key; ≤ 1,024 tokens; signatures removed; final "Answer: X" line): 1,579 of 1,818 P items have a target (231 answer mismatches, 414 figure solutions, 101 too long). **C** B's final adapter, then 20 updates of the reference GRPO (`training.init_adapter`). **D** SFT on the student's own first correct answer of 8 samples at T 1 (`build_math_own_targets.py`). Items without a target are skipped (counts reported). **Measure and rule fixed before any result:** the 2b window gain (S+D, mean of u10/u15/u20 minus u0); pass ≥ +0.05 on every seed with unparseable not up; secondary: accuracy among parseable answers, AMC vs AIME, length, in-band items. Reading: B or C passes → continue with that student (next: selection under 2c); B passes and B ≈ D → the gain is SFT, not solution content; nothing passes → change the pairing. **Memorisation check:** the student's u0 S answers share 0.7% of their word 8-grams with the official solutions (control 0.0%; no item ≥ 30%), so verbatim recall is not evident (`results/math_solutions/memorisation_check.txt`). | B launched 12-17 |
| 2d′ | **Deviation (2026-12-17, external early warning, checked):** arm B (solution SFT, lr 2e-4, mean-token loss, sft_kl 0) breaks at once. S+D 0.333 → 0.269/0.275 at u5, unparseable 0.15 → 0.64/0.62, median answer 1,736 → 2,306 characters (cut at the cap); seed 1 at u10 0.133. Arm D (own correct answers, same settings; 1,059 of 1,818 P items have a target, 4,007 of 14,544 samples correct) stays readable at u5: 0.349/0.341, unparseable 0.10/0.13. So the official solutions' style, not the SFT step itself, breaks the student at this lr. **Arm C is held** (it would start from B's damaged adapter). B and D run to u20 for the record. The pass rule is unchanged; the follow-up (lower lr and/or SFT KL for B, or student-style rewrites of the solutions) is chosen after D completes. | C held |
| 2d″ | **B and D at u20 (2026-12-17): both fail.** Window gain B −0.190 (both seeds; u20 accuracy 0.149/0.145, unparseable 0.33, answers shrink to about 620 characters), D −0.098 (seed 0 0.147 → 0.367, seed 1 0.235; at u10–u15 the median answer is 9 characters: bare "Answer: X"). `results/olmo3sft_math_v0_sol/analysis_stdout.txt`. **Diagnosis:** the SFT loss is the mean token loss per example averaged over examples (`per_example`), so a short target weighs as much as a long one. 17 of D's 1,059 targets are a bare "Answer: X" (3 tokens), which then outweigh a 600-token answer about 200× per token; B's targets are short (median 270 tokens vs the student's about 600). **Deviation, rule unchanged:** a rerun with `training.sft_normalization: batch_tokens` (token sums over the batch / its target tokens; hashed into the history), D's targets without the 17 bare ones (`own_targets_v2.jsonl`, 1,042), at lr 2e-4 and 5e-5, seeds 0–1 (B2, D2; 8 runs). C stays held until a B or D variant passes. | done 12-18 (FINDINGS #74): D2 stable but +0.016/+0.015 (no gain over GRPO); B2 still breaks (−0.202 / −0.109). **No arm passes; by the fixed rule the pairing is reconsidered.** C not run. |
| 2e | **Next (owner, 2026-12-18): a larger pool at the student's level plus longer training, on two machines** (`MATH_TWO_MACHINES.md`). Main: M1 OLMo-3-SFT R × 55 updates (rule: mean S+D over u45/u50/u55 − u0 ≥ +0.05 on both seeds), M2 NuminaMath-1.5 pool + panel, M3 style-matched rewrites, M4 a generated held-out set later. p4de (Qiang Zhou): P1 Olmo-3-7B-Instruct learning check, P2 SFT on the rewrites (batch tokens). | superseded 12-18 by the shared plan below |
| 2f | **Shared two-machine plan** (Qiang Zhou, `/efs/claude_projs/new_instance_bundle/MATH_WORK_PLAN.md`, adopted by the owner 2026-12-18). Hand-off through EFS only; only the main session edits FINDINGS, PLAN_MATH and the registry and assigns numbers; comparisons and seeds stay on one machine. **Main:** M1 style-matched rewrites → `solution_rewrites.jsonl`: 1,303 of 1,579 kept, median 753 tokens, spot check 10/10 method kept, Sonnet 5.5, $34.15 (above the $10–20 estimate), on EFS with sha256 `f5725f59…` (`REWRITE_REPORT.md`); M2 trained-vs-untrained re-scoring of the #73 R checkpoints: done (FINDINGS #75), trained items +0.023 / +0.002 vs matched untrained +0.026, so no item-specific learning (`M2_REPORT.md`); M3 Olmo-3-7B-Instruct supply at θ +1.12: 755 P items in band, so 20 × 32 fails the 2c rule (needs 960) and 15 × 32 or 20 × 24 passes; draft R/PP16 configs (15 updates, 4k cap, 8k context, seeds 100–103) on EFS (`M3_REPORT.md`). **p4de:** P0 reproduction, P1 Olmo-3-7B-Instruct learning check, P2 SFT on the rewrites. **Kept on main as extra evidence (owner, 2026-12-18):** the 55-update OLMo-3-SFT R runs (2e M1), which the shared plan lists as not planned. The NuminaMath-1.5 download is kept for the plan's "neither passes" branch. | running |
| 2g | **Reading rules fixed before P1's u10 and the P2 re-score (owner, 2026-12-18 21:45 UTC; Qiang Zhou's MAIN_NEXT_STEPS A1/A2).** **A1, P2 at a 2,048 cap:** evaluation-only re-score on p4de of the 4 P2 runs at u0/u10/u15/u20, S+D, `max_completion_tokens` 2048, all else unchanged, after checking every S/D prompt + 2,048 fits the 4,096 context. Reading: window gain ≥ +0.05 on every seed with unparseable not up → the rewrites' content teaches and the 1,024 cap broke it (next: a length-controlled variant, rewrites ≤ 600 tokens or train/evaluate at 2,048); 0 to +0.05 → not passing, length confound noted; negative → P2 fails on content (FINDINGS). **A2, P1:** primary unchanged (window gain at the 4,096 cap ≥ +0.05 on both seeds, unparseable not up). Required secondary: evaluation-only re-score of u0/u10/u15/u20 of both seeds at a longer cap (8,192 if the server context is raised to about 10k, otherwise 6,144 within 8k). Reading: 4k passes and long-cap window gain ≥ +0.025 → real learning, go to the Phase-2 selection study on this student; 4k passes but long-cap gain < +0.025 → mostly learned brevity, reported as such; 4k fails → P1 fails, Phase 2 falls back to an easier or larger set. Report the cut-at-cap share and accuracy among uncut answers at every checkpoint. | fixed |
| 2h | **C1–C3 (MAIN_NEXT_STEPS), branch `math-speedups`, not merged until P1 ends.** C1 `selection.measurement_lookahead` (greedy measurements of the next L picks over every outcome path in one batch): identical to L 0 on the fixture for 6 policies × 2 methods; vLLM greedy batch-invariant with LoRA (8/8); on GPU, update 1 identical, later updates diverge as much as an L0-vs-L0 control (training nondeterminism, #16); 45–55% less time per update at a 1,024 cap. C2 adapter names include the config hash. C3 `/artifacts/` in .gitignore, so `src/virtual_student/artifacts` is tracked (it was missing from clones). Report: `C_REPORT.md` on EFS. | done, unmerged |
| 2c | **Rules for the next selection comparison** (external review of #73, adopted 2026-12-17): (1) supply check before launch, in-band items ≥ 1.5 × (updates × 32) at the student's current θ, recounted if the student has learned; (2) a window primary (e.g. mean u10–u20), not a single checkpoint; (3) the primary counts only fresh seeds, and seeds that guided the design are reported separately. Candidate arm: PP with a fallback to random picks once in-band supply runs low. | adopted |
| 2 | Development R vs PP16, OLMo-3-SFT, seeds 0–3, 40 updates (`make_math_configs.py`, DC settings otherwise); then PJ (Opus rating) and a pre-registered study on newly written items | 40-update runs 12-15/16 |
| 2a | **Supply diagnosis (2026-12-16, a teammate's analysis, checked against the logs).** PP16 exhausts the student's in-band items (predicted success 0.3–0.7): 693 unused at the start, about 140 at u20, about 4 at u30. Its picks in band fall from 100% (u1–15) to 54% (u21–25), 19%, then 2%, and its lead peaked at u20 (+0.023, 4/4, interim). The band does not move because the student barely improves (tracker θ about −0.8 throughout). The 1,024-token cap costs this student little (0.338 vs 0.344 in the screen). **Owner's decision:** 20 updates (640 picks below the 693 in band), seeds 4–11 added to seeds 0–3 (u20 of the 40-update runs; constant lr), primary PP16 − R at u20 (`analyze_math_dev.py`). Later: more level-appropriate items so longer runs stay in supply. | done 12-16 (FINDINGS #73): u20 PP16 − R +0.010 [−0.005, +0.025], 7/12, not reliable; R gains only +0.018 in 20 updates |

Candidates in 0a:
- Qwen3-8B and Qwen3-4B, thinking off;
- Olmo-3-7B-Instruct and -SFT;
- Falcon3-7B and -3B;
- Ministral-8B;
- SmolLM3-3B, thinking off.

Panel families still matter: a student from a panel family would share its calibration's blind spots. The
choice is made in step 1.
