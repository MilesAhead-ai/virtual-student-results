# Experiment registry

The single global record of every experiment: what ran, with which
parameters, on which data, whether it is still valid, and what it found.
Use it to keep later runs consistent with earlier ones.

- **This file** is the source of truth for *parameters, data versions,
  validity and headline numbers*. The per-run tables at the end are
  generated from the committed run files; never edit them by hand.
- **`FINDINGS.md`** holds the *interpretation* (one row per finding).
- **`DEV_RUN*.md`** and the other reports hold the full analysis of each experiment.
- **`OPEN_DECISIONS.md`** records the owner's decisions (E1–E8) that fixed the settings.

**After every experiment:** copy the small run files to `results/<experiment>/`
(as in earlier experiments), then run `uv run python scripts/build_registry.py`
while `artifacts/` is still present. Add a row to the index below (and to
FINDINGS.md), commit all of it together, push to
`MilesAhead-ai/virtual-student` (private), and run
`scripts/publish_results.sh` to update the public mirror
[`MilesAhead-ai/virtual-student-results`](https://github.com/MilesAhead-ai/virtual-student-results).

## 1. Fixed setup (unchanged unless stated)

| component | value | since |
|---|---|---|
| Student | `allenai/Olmo-3-7B-Instruct-SFT` @ `e1452fc572d51966ff4aaeb25118b891eb93e549`, bf16, chat template sha `edbb35ef…afe6` | 2026-10-09 (STUDENT_SCREEN.md) |
| Adapter | LoRA r16, α32, dropout 0.05, all attention and MLP projections | 2026-10-09 |
| Training | outcome-only (`feedback.condition: outcome`), Dr. GRPO, 8 rollouts at T 1.0, ≤ 512 completion tokens, 32 items per update, AdamW, wd 0, clip 1.0, warmup 5 | 2026-10-09 |
| Reward | correct 1, wrong 0, unparseable −0.1 | M0 default |
| Prompt | `prompts/student_answer.txt` ("Think briefly, then … `Answer: <A\|B\|C\|D>`") | M0 |
| Parser | `answer-line-v1`: the last non-blank line must be `Answer: X`; markdown (`**Answer: B**`) is unparseable | M0 |
| Evaluation | greedy, ≤ 512 tokens, every 5 updates, dense on S and D | 2026-10-13 (E7) |
| Schedule | rotating round-robin over the 10 SAT R&W skills | M0 |
| Panel | 8 Ollama models on GPU, 3 passes per item, per-skill MAP IRT, calibration `pool-v1-gpu3`, repeat weighting `mean` | 2026-10-06 (E3) |
| Generation backend | vLLM 0.25.1 server + hot-swapped LoRA, training in HF/PEFT | 2026-10-09 |
| Item-selection policies | R random; PP PanelProbe difficulty targeted to the band; PT oracle via 4 student rollouts per candidate | M0 / dev run 4 |

### Data versions (from each run's manifest)

| label | items.parquet sha | split lock | contents | primary set | used by |
|---|---|---|---|---|---|
| **pool-P1P2** | `d3651289` | `3b17766d` | 8,786 items (P1+P2 + W), 1 split file `pool_v1_dev_p1p2.json` | D (200) | dev, dev_vllm, short40, timing* |
| **pool-v1-final** | `b4e060d6` | `6147da9a` | 14,052 generated + 706 W; P+P+ ≥ 298 items with b > 0.5 per skill; `pool_v1_dev.json` | S (1,600) | short40_v2 and everything after |

**Runs on different data versions are not comparable**: their S/D sets
differ, and a re-import permutes choice positions.

## 2. Experiment index

Validity: **valid** means the numbers stand; **superseded** means the
numbers stand but a later experiment answers the question better;
**invalid** means do not use.

| # | experiment (`artifacts/`, `results/`) | date | question | arms × seeds | settings that differ from §1 | data | eval mode | validity | headline | report | commit |
|---|---|---|---|---|---|---|---|---|---|---|---|
| F1 | `student_screen` (no training) | 10-09 | Which student? | 4 models | — | pool-P1P2 | HF greedy | valid | OLMo-3-7B-Instruct-SFT sits mid-panel; PanelProbe b predicts its correctness (ρ −0.39 to −0.45) | STUDENT_SCREEN.md | `c1ea25d` |
| — | `m0_dev_satbank` | 10-02 | M0 software end-to-end | dummy | dummy backend | sat bank | — | valid (software only) | pipeline runs end to end | M0_PLAN.md | `8d401cd` |
| — | `olmo3sft_grpo_dev` | 10-09 | First real run (HF generation) | R, PP × 2 | lr 2e-5, slate 64, 100 upd | pool-P1P2 | HF | **invalid** (stopped, `failed_terminal`) | too slow (10.5 min/update); replaced by vLLM | — | — |
| — | `olmo3sft_grpo_timing`, `_timing_vllm` | 10-09 | Throughput | 1 + 1 | 2 updates | pool-P1P2 | HF / vLLM | valid (timing only) | 10.5 → 2.7 min/update with vLLM | — | `2c3c01b` |
| F2 | `olmo3sft_grpo_dev_vllm` | 10-10 | PP vs R, 100 updates | R, PP × 2 | lr 2e-5, slate 64, 100 upd, AULC on D | pool-P1P2 | vLLM, not invariant | superseded | ΔAULC +0.0006; PP ran out of hard items | DEV_RUN1_RESULTS.md | `11470e3` |
| F3 | `olmo3sft_grpo_short40` | 10-11 | PP vs R, 40 updates | R, PP × 3 | lr 2e-5, slate 64, AULC on D | pool-P1P2 | not invariant | superseded | ΔAULC −0.0012 | DEV_RUN2_SHORT40.md | `6aa3e7c` |
| F4 | `olmo3sft_grpo_short40_v2` | 10-13 | PP vs R on the final pool | R, PP × 3 | lr 2e-5, slate 64 | pool-v1-final | not invariant | valid, but **format-only learning** (F6) | PP − R final S 0.0000 | DEV_RUN3_SHORT40_POOLV1.md | `5f268c5` |
| F5 | `olmo3sft_grpo_pt16` | 10-14 | Does any targeting help? | R, PP, PT × 3 | lr 2e-5, slate 16 | pool-v1-final | not invariant | valid, but **format-only learning** (F6) | PT − R +0.0048, PP − R +0.0042 | DEV_RUN4_PT16.md | `671a903` |
| F6 | re-analysis of F4 and F5 | 10-16 | What is the ~2-point gain? | 15 runs | — | pool-v1-final | — | valid | gain = parse recovery; accuracy among parseable answers −0.0005 | FINDINGS.md | `f9f4868` |
| — | `olmo3sft_grpo_lr_sweep_INVALID_hash_collision` | 10-16 | lr sweep, first attempt | R, PP × 3 lr | — | pool-v1-final | not invariant | **invalid** (history-hash bug: replayed lr 2e-5 cache) | — | DEV_RUN5_LR_SWEEP.md | fixed `fd41d22` |
| F7 | `olmo3sft_grpo_lr_sweep` | 10-16 | Does a higher lr learn? | R, PP × lr {5e-5, 1e-4, 2e-4} × 1 | lr varies | pool-v1-final | **not invariant** (noise sd ≈ 0.006) | valid in direction; single noisy trajectories | real learning at ≥ 1e-4, but reasoning is dropped / letters collapse | DEV_RUN5_LR_SWEEP.md | `bf622ed` |
| F8 | `determinism` (no training) | 10-19 | Deterministic eval? Direct-answer baseline? | — | — | pool-v1-final | both | valid | batch-invariant: 0 flips; direct answer 0.687 on S | FINDINGS.md | `a0ad1ee`, `52dd4c2` |
| F9 | `olmo3sft_grpo_stability` | 10-19 | KL or cosine to stabilise? | R × {1e-4, 2e-4} × {KL 0, KL 0.05, cosine} × 1 | lr, KL, schedule vary | pool-v1-final | **invariant** | valid (1 seed) | 2e-4 cosine best (0.754, ~150-char answers); KL 0.05 keeps reasoning, about half the gain | DEV_RUN6_STABILITY.md | `e7e741c` |
| F10 | `olmo3sft_grpo_kl05_seeds` | 10-20, ext. 10-27 | R vs PP vs PT with real learning | R, PP × 7; PT × 3 | **lr 2e-4, KL 0.05, slate 16, 40 upd (E8)** | pool-v1-final | **invariant** | **valid; current reference** | PP − R +0.0192 [+0.008, +0.031] (7 seeds, p 0.007); PT − R +0.0206 [+0.012, +0.029] (3 seeds); ratio 0.98 | DEV_RUN7_KL05_SEEDS.md | `344209c`, `936fefb` |
| F11 | `olmo3sft_grpo_kl_strength` | 10-27 | Does a stronger KL keep the reasoning, and at what cost? | R × KL {0.1, 0.2} × seeds 3–6 | KL varies (pairs with F10 R s3–6) | pool-v1-final | invariant | valid (4 seeds) | KL 0.1: 0/4 shortened, final −0.011, ~60% of skill gain; KL 0.2: −0.016 | DEV_RUN8_PRECONFIRMATORY.md | `82e41b3` |
| F12 | `olmo3sft_grpo_tracker_theta0` (+ offline replay `tracker_diagnosis`) | 10-27 | Does a calibrated tracker start improve PP? | PP × θ₀ 1.0 × seeds 0–3 | `tracker.theta_initial: 1.0` | pool-v1-final | invariant | valid (4 seeds) | early calibration fixed; final S and PP − R unchanged (+0.019); late targeting is pool-limited | DEV_RUN8_PRECONFIRMATORY.md | `964c5b6`, `9698441` |
| **C1** | `olmo3sft_grpo_confirmatory_v1` | 10-28 → 10-29 | **Confirmatory: does PP beat R on held-out E1?** | R, PP × 16 (seeds 100–115); PT × 8 (100–107) | §3 + θ₀ 1.0, E1 primary (E9, E10) | pool-v1-final | invariant | **valid; confirmatory** | **H1 PP − R +0.0191 [+0.0085, +0.0296], p 0.0016; H2 PT − R +0.0319 [+0.020, +0.044]**; twin-free PP − R +0.027 | CONFIRMATORY_V1_RESULTS.md | `fd6aee0` (frozen), `45dd4fd` |
| F13 | `ministral8b_grpo_lr_check` | 10-30 | Which lr for the second student (Ministral-8B)? | R × lr {1e-4, 2e-4, 4e-4} × 2 | student Ministral-8B (`2f494a1`), `vllm_prompt_format: token_ids`, lr varies | pool-v1-final | invariant | valid (2 seeds) | lr 1e-4 stable: S 0.640 → 0.790, parsed-only +0.054; 2e-4 oscillates; 4e-4 collapses | FINDINGS #13 | this commit |
| F14 | `ministral8b_grpo_dev_rpp` | 10-30 | Does PP beat R on the second student? | R, PP × 4 | Ministral-8B, lr 1e-4, θ₀ 1.0, token-id prompts | pool-v1-final | invariant | valid (4 seeds); strict metric distorted by a format attractor | PP − R −0.008 [−0.020, +0.003]; PP ahead early (u10–25), both plateau ~0.78 by u40 | FINDINGS #14 | this commit |
| F15 | `ministral8b_grpo_dev_rpp8` | 10-31 | Second student, 8 seeds, parser v2: does PP beat R? | R, PP × 8 | as F14 + `evaluation.answer_parser: answer-line-v2` | pool-v1-final | invariant | valid (8 seeds) | no PP advantage: AULC −0.001 [−0.010, +0.008], u40 −0.003; targeting itself works | FINDINGS #15 | this commit |
| F16 | `olmo3sft_grpo_long100` | 10-31 → 11-01 | Does PP's advantage grow with longer training? Does slate 64 help? | R, PP16, PP64 × 4 | C1 settings, **100 updates**, slate 16/64 | pool-v1-final | invariant | valid (4 seeds) | PP16 − R +0.019 at u40 → +0.005 at u80; pool depletion; slate 64 no help | DEV_RUN9_OLMO_LONG100.md | this commit |
| F17 | `pool_v2` pilots (`data/raw/pool_v2/H1pilot`, `candidates_W`) | 11-01 → 11-02 | Can harder items be generated and calibrated? | panel candidates; G1/G2 × 6 skills × 100 | no training | pool-v1-final W | panel only | valid | Open models cap at θ ≈ 2.6; G2 hard only on inferences/CoE | PLAN_HARD_POOL.md, FINDINGS #17 | — |
| F18 | API panel candidates | 11-02 | Do API models extend the panel upward? | 10 Bedrock models | no training | W + pilot | panel only | valid | Graded ladder above qwen3:14b on hard items | FINDINGS #18 | — |
| F19 | panel v2 calibration (`data/processed/pool_v2*`) | 11-03 | W-only vs joint W+P fit | — | 15 members | pool v2 | panel only | valid | Joint fit needed; +200/+150 hard items | FINDINGS #19 | — |
| F20 | `olmo3sft_grpo_pool_v2` | 11-03 → 11-04 | Does pool v2 keep PP ahead late? | R, PP16 × 4 | 100 updates, **pool v2**, parser v2 | pool v2 (`pool-v2-wp`, lock `4f468bd2`) | invariant | valid (4 seeds; S has 2% twin exposure, FINDINGS #31) | u40 +0.017, late advantage does not grow | DEV_RUN10_POOL_V2.md | — |
| F21 | tutor pilots (`olmo3sft_feedback_pilot{,2}`) | 11-04 | Does the tutor pipeline work live? | F1, F2, F4 × 1, 5 updates | **SFT**, Opus 5.5 tutor | pool v2 | invariant | pilot only | Works after fixes; ~8 min/update; F4 ≈ $1.2/update | FINDINGS #23, #24 | — |
| F22 | `olmo3sft_grpo_pool_v2_ppall` (+ `_rerun`) | 11-04 | PP from the whole pool instead of a slate of 16 | PP-all × 4 | slate 4096 | pool v2 | invariant | valid (reruns are replays) | AULC +0.0074 [+0.003, +0.012] vs R | FINDINGS #25 | — |
| F23 | `olmo3sft_grpo_pool_v2_controls` | 11-04 → 11-05 | Panel b vs Opus rating (PJ) vs generator labels (L) | PJ, L × 4 | calibration `pool-v2-opus55q` / policy l | pool v2 | invariant | valid (4 seeds) | Only PP16 clearly beats R at u40 | DEV_RUN11_DIFFICULTY_CONTROLS.md | — |
| F24 | `olmo3sft_grpo_pool_v2_controls2` | 11-08 → 11-09 | Small panel only (PS), panel-free rating (PJ-raw) | PS, PJ-raw × 4 | calibrations `pool-v2-small8`, `opus55-logit` | pool v2 | invariant | valid (4 seeds; 2 PJ-raw runs lost reasoning) | All targeting arms within noise | FINDINGS #30 | — |
| F25 | `olmo3sft_feedback_lr`, `_lr2`, `olmo3sft_hybrid_pilot2` | 11-11 → 11-13 | SFT lr checks; hybrid pilots | F1 × 3 lr; hybrid × 2 weights | SFT / grpo_feedback | pool v2 | invariant | pilot only (hybrid pilot 1 invalid, #35) | pure SFT collapses or degenerates; scaled hybrid stable | FINDINGS #33–36 | — |
| F26 | `olmo3sft_hybrid_dev` | 11-15 | Does a tutor improve GRPO? | GRPO+F1/F2/F4 × 3 | grpo_feedback, sft_weight 0.5 (GRPO scale), 40 updates | pool v2 | invariant | valid (3 seeds) | no gain over GRPO (u40 within ±0.003) | DEV_RUN12_TUTOR_HYBRID.md | — |
| F27 | `olmo3sft_hint_pilot`, `olmo3sft_hint_dev` | 11-15 → 11-16 | Hint-guided GRPO | hints × 1 (20 upd), × 4 (40 upd) | grpo.hint_max_correct 1, Opus 5.5 hints | pool v2 | invariant | valid (4 seeds) | no gain over GRPO (u40 +0.002) | FINDINGS #38, #39 | — |
| F28 | `olmo3sft_hint_long` | 11-16 | Higher-dose hints over 100 updates | hints≤3 × 4 | grpo.hint_max_correct 3, 100 updates | pool v2 | invariant | valid (4 seeds) | no gain (u100 +0.009, AULC −0.002) | FINDINGS #40 | — |
| F29 | `olmo3sft_note_focus` | 11-23 → 11-24 | Focused note distillation (boundaries + transitions only) | grpo, note × 4 | schedule 2 skills, grpo.note_max_correct 8, note_distill, 40 updates | pool v2 | invariant | valid (4 seeds) | no gain: focus skills u40 note − grpo −0.005 [−0.053, +0.044] | DEV_RUN13_NOTE_FOCUS.md | — |
| F30 | `olmo3sft_full_lr`, `olmo3sft_full_focus` | 11-24 → | Full fine-tuning: lr pilot, then focused note distillation | lr 3e-6/1e-5/3e-5 × 1; grpo, note × 4 | training.adapter full, lr 1e-5, 40 updates | pool v2 | invariant | valid (4 seeds) | lr 1e-5 chosen; focus u40 note − grpo −0.026 [−0.061, +0.010], no gain | DEV_RUN14_FULL_FT.md | commit `009530d` |
| F31 | `qwen3_full_lr`, `qwen3_full_focus` | 11-25 → | Qwen3-8B (thinking off), full fine-tuning: lr pilot, then focused note distillation | lr 3e-6/1e-5/3e-5 × 1; grpo, note × 4 | training.adapter full, lr 3e-6 (deviation from the lr rule, owner-approved), 40 updates | pool v2 | invariant | valid (4 seeds) | focus u40 note − grpo −0.027 [−0.060, +0.006], no gain | DEV_RUN15_QWEN_FULL_FT.md | — |
| F32 | `qwen3_distill_pilot`, `qwen3_distill_dev` | 11-30 → | On-policy context distillation (teacher: frozen base + note) on focused GRPO, Qwen3-8B full FT | pilot: routed λ1/λ0.3, placebo λ1 × seed 0; dev: routed, placebo λ0.3 × 4 (+ DEV_RUN15 grpo) | grpo.distill_coefficient, distill_note, lr 3e-6 | pool v2 | invariant | valid (4 seeds) | u40 focus routed − grpo +0.037 [+0.010, +0.064], routed − placebo +0.083 (4/4 seeds) | DEV_RUN16_CONTEXT_DISTILL.md | — |
| F33 | `qwen3_diag_pilot`, `qwen3_diag_dev` | 12-01 → 12-03 | Diagnose-first format, more steps (80 × 16) | pilot A, B × 1; dev A, B, C × 4 | experiment.answer_prompt student_answer_diagnose; logical batch 16; 80 updates | pool v2 | invariant | valid (4 seeds) incl. control D | u80 A 0.552, B 0.279 (collapse), C 0.562, D 0.546; C − D +0.016 n.s. | DEV_RUN17_DIAGNOSE_STEPS.md | — |
| F34 | `qwen3_pool3_dev` | 12-05 → 12-06 | Distillation vs GRPO with the larger pool (pool v3) | distill, grpo × 4 | pool-v3-small8, 80 × 32 fresh items, lr 3e-6 | pool v3 (lock pool_v3_small8) | invariant | valid (4 seeds) | u20 +0.060 (CI > 0); u80 +0.009 n.s.; both plateau ≈ 0.56–0.57 | DEV_RUN18_POOL_V3.md | — |
| F35 | `qwen3_v3_dev` | 12-07 → 12-08 | Distill vs GRPO with parser v3 (audit fix) | distill, grpo × 4 | answer-line-v3, pool-v3-small8, 40 × 32, no weights saved | pool v3 | invariant | valid (4 seeds) | u20 +0.037 [+0.031, +0.043] 4/4; u40 +0.005 n.s. | DEV_RUN20_V3_PARSER.md | — |
| F36 | `qwen3_f4_pilot*`, `qwen3_f4_dev` | 12-06 → 12-10 | F4-dialogue distillation vs placebo vs F1 (tutor line) | pilots × 4 attempts; dev f4, placebo, f1 × 4 | grpo_feedback dialogue_only, distill_source tutor, teacher_reask brief_reasoned, λ 0.05, v3, 20 updates | pool v3 | invariant | valid (4 seeds); pilots 1–3 invalid or unstable (recorded) | u20 F4 − F1 −0.030 (item bootstrap < 0); F4 − placebo +0.022 n.s. | DEV_RUN19_F4_DISTILL.md | ledger about $745 |
| F37 | `falcon3b_grpo_pool_v3`, `granite2b_grpo_pool_v3` | 12-10 | R vs PP16 with weaker students | R, PP16 × 4 per student | LoRA lr 2e-4, θ₀ −0.5 / −0.3, v3, pool-v3-small8, 40 × 32, 10 skills | pool v3 | invariant | Falcon3 valid (12 seeds); Granite dropped (lr check failed) | Falcon3 u20 PP16 − R +0.042 (12/12); u40 +0.008 n.s. | DEV_RUN21_WEAK_STUDENTS.md | — |
| F38 | `qwen3_f4key_dev` | 12-10 → 12-11 | F4 + key: F4 dialogue distillation with the key stated to the teacher (tutor line; #68 follow-up) | f4key × 4 | as F36 f4 + `teacher_reveal_key: true` | pool v3 | invariant | valid (4 seeds) | u20 F4 + key − F1 −0.019 n.s. (≈ F1); − F4 +0.011 n.s. | DEV_RUN19_F4_DISTILL.md | ledger $794.66 |
| F39 | `falcon3b_grpo_pool_v3_pj` | 12-11 | Falcon3: panel b vs Opus 5.5 rating (PJ) | PJ × 12 | as F37 PP16, calibration `pool-v3-opus55q` (data root `pool_v3_opus`) | pool v3 | invariant | valid (12 seeds); first launch failed on stale server ports, nothing trained (moved to `_failed_starts`) | u20 PP16 − PJ +0.008 n.s. (item bootstrap > 0); PJ − R +0.034 12/12 | DEV_RUN21_WEAK_STUDENTS.md | ratings $18.26 (rating ledger $116.92) |
| F40 | `falcon3b_grpo_confirmatory_fc` | 12-12 → | **Confirmatory FC**: Falcon3 R vs PJ vs PP16, primary E2 at u20 (H1 PP16 − PJ, H2 PP16 − R, H3 PJ − R; Holm) | R, PJ, PP16 × 72 (seeds 300–371) | frozen 2026-12-12 (`configs/confirmatory/fc/FROZEN.json`, tag `confirmatory-fc-frozen`) | pool v3 + E2 | invariant | valid (216/216, no retries) | H1 PP16 − PJ +0.003 n.s.; H2 PP16 − R +0.014 (Holm 0.074, not supported); H3 +0.011 n.s. | CONFIRMATORY_FC_RESULTS.md | no API |
| F41 | `olmo3sft_math_v0_dev` | 12-15 → 12-16 | Math: R vs PP16, OLMo-3-SFT on the real AMC/AIME bank | R, PP16 × 12 (seeds 0–3 × 40 updates, 4–11 × 20) | DC settings; math-v0-p13; math-answer-v2; ≤ 1,024 tokens; θ₀ −0.85 | math v0 | invariant | valid (24/24) | u20 PP16 − R +0.010 n.s. (7/12); in-band supply used up by u20 | PLAN_MATH.md | no API |
| F42 | `olmo3sft_math_v0_lr` | 12-16 → 12-17 | Math learning check: R, lr × KL, 16 rollouts (2,048 tokens dropped) | 7 runs | as F41 R | math v0 | invariant | valid; 2,048-token arm dropped (context overflow) | no setting passes; KL 0 at lr ≥ 5e-4 collapses | PLAN_MATH 2b | no API |
| F43 | `olmo3sft_math_v0_sol` | 12-17 → 12-18 | Math SFT: official solutions (B), own correct answers (D); reruns with batch-token normalisation (B2, D2) at lr 2e-4 / 5e-5 | 12 runs | method sft, feedback.condition solution | math v0 | invariant | valid; arm C held | no arm passes; D2 +0.016, B2 −0.20/−0.11 | PLAN_MATH 2d | no API |
| C2 | `olmo3sft_grpo_confirmatory_dc` | 11-06 → 11-07 | **Confirmatory:** panel b vs Opus rating vs random | R, PP16, PJ × 24 | 40 updates, E2 primary, seeds 200–223 | pool_v2_dc (lock `d80feded`) + fresh E2 | invariant, confirmatory | valid | H1 PP16 − PJ +0.0014 (not supported); H2 +0.0104, H3 +0.0090 (supported) | CONFIRMATORY_DC_RESULTS.md | freeze `8f5cef2`, tag `confirmatory-dc-frozen` |
| C3 | confirmatory MV (no training; uses C1 and C2 outcomes) | 11-11 → | **Confirmatory:** does the small panel predict E1/E2 errors better than the Opus rating? | — | — | E1, E2 | — | valid | H1 small panel − Opus +0.118 [+0.069, +0.167] (supported) | CONFIRMATORY_MV_RESULTS.md | freeze `2bef581`, tag `confirmatory-mv-frozen` |
| C4 | confirmatory NB (no training; DC checkpoints at u40) | 11-23 | **Confirmatory:** does a test-time sub-type note raise trained students' E2 accuracy? | R, PP16, PJ × 24, plain vs note | notes `artifacts/notebook/notebook.jsonl`, Sonnet 5.5 router without the key | E2 (pool_v2_dc) | invariant | valid | H1 PP16 note − plain +0.037 [+0.031, +0.043], H2 R +0.043, H3 PP16 note − R plain +0.047 (all supported) | CONFIRMATORY_NB_RESULTS.md | tag `confirmatory-nb-frozen` |

## 3. Current reference settings

Use these for new development runs unless the owner decides otherwise. **Since DEV_RUN10 (2026-11-03) the
reference config to copy is `results/olmo3sft_grpo_pool_v2/configs/r_s0.yaml`** (pool v2, parser v2,
θ₀ 1.0); change only `experiment_id`, `root_seed`, `selection.policy` and `student.vllm_url`. The older
pool-v1 reference (`results/olmo3sft_grpo_kl05_seeds/configs/r_s0.yaml`) is kept for comparisons with
confirmatory v1.

| setting | value | reason |
|---|---|---|
| `training.learning_rate` | 2.0e-04 | lr 2e-5 learns only format (F6); 2e-4 learns skill (F7, F9) |
| `training.lr_schedule` | constant_with_warmup (5 steps) | cosine shortens answers to about 150 characters, rejected by E8 |
| `grpo.kl_coefficient` | 0.05 | keeps full reasoning (E8, F9) |
| `training.updates` | 40 | dev budget (E7) |
| `selection.candidate_slate_size` | 16 | F5, F10 |
| `student.generation_backend` / `vllm_batch_invariant` | vllm / true | deterministic evaluation (F8) |
| `evaluation.primary_set` / `statistics.primary_metric` | s / final_accuracy | E7 |
| data | pool v2 (`data/processed/pool_v2_wp`, calibration `pool-v2-wp`, lock `4f468bd2`); pool-v1-final (`b4e060d6`, lock `6147da9a`) for v1 comparisons | FINDINGS #19 |
| `evaluation.answer_parser` | answer-line-v2 | v1 misses `Answer: <X>` (F16) |
| `tracker.theta_initial` | 1.0 | E9 |

**Confirmatory v1 commits** (stated together after the 2026-11-11 audit): code frozen at `bded020`, freeze
commit and tag `confirmatory-v1-frozen` at `fd6aee0`, analysis script `aa9c0d1` added after the freeze
and before E1 was read.

**Confirmatory study (frozen 2026-10-28):** `PREREGISTRATION_CONFIRMATORY_V1.md`,
`configs/confirmatory/v1/` (40 configs + `FROZEN.json` + `topic_twins.json`),
tag `confirmatory-v1-frozen`. Settings = §3 plus `tracker.theta_initial: 1.0`,
E1 as primary set, fresh seeds 100+ (E9, E10). Experiment dir
`artifacts/olmo3sft_grpo_confirmatory_v1/`; completed 2026-10-29, results in
`CONFIRMATORY_V1_RESULTS.md` (C1).

## 4. Comparability rules

1. Compare final accuracy only within one data version (§1).
2. Runs at lr 2e-5 (F2–F5) measure format learning, not skill (F6). Do not
   pool them with lr ≥ 1e-4 runs.
3. Runs before batch-invariant evaluation (everything up to F7) carry about
   0.006 of extra evaluation noise per contrast. Their u0 often came from a
   shared cache and hid it.
4. With fewer than about 5 seeds the built-in bootstrap CI in
   `analysis/report.md` is just the min–max of the seed differences. Quote
   a t-interval over seeds instead (as in DEV_RUN7).
5. Identical config → identical run id → cache replay. Under batch-invariant
   generation that is an exact reproduction (e.g. the F10 R seed 0 replay of
   F9's lr 2e-4 KL 0.05 run).
6. **Machines (2026-12-18, FINDINGS #77):** main (8 × A100 40 GB) and p4de (8 × A100 80 GB, Qiang Zhou) do
   not reproduce each other item by item, though each is deterministic: at u0 they differ on 59 of 399 S and
   21 of 99 D items (S 0.356 vs 0.323). Never pool runs, arms or seeds across machines; read each run
   against its own u0; keep every comparison on one machine. Registry rows from p4de are marked
   "machine: p4de".

## 5. Per-run parameters and results (generated)

Status, parameters and initial/final/AULC come from `results/`. The *
columns come from `artifacts/` and are cached in `results/registry/runs.csv`.
"initial", "final" and "AULC" are on the run's primary set (D for pool-P1P2,
S for pool-v1-final).

<!-- BEGIN GENERATED: scripts/build_registry.py -->

Generated from `results/*/*/` (281 runs). Full per-run data: `results/registry/runs.csv`.
Columns marked * need the full artifacts and are cached in the CSV.

### `m0_dev_satbank`

Shared: student=dummy-student@dummy-v, generation=dummy, batch_invariant=False, method=sft, lr=REQUIRED, schedule=REQUIRED, warmup=REQUIRED, updates=4, kl=REQUIRED, group_size=8, rollout_temp=1, max_completion_tokens=512, lora=rREQUIRED/aREQUIRED, batch_items=32, slate=8, primary_set=d, primary_metric=aulc, items_sha=ba034e57, split_lock=e4e7c078.

| run_id | status | policy | seed | initial | final | AULC | Δparsed* | unparse u0→end* | len end* | max letter* | grad groups* | min* |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `pp-f4-sft-s000-f1105f40` | complete | pp | 0 | 0.6392 | 0.7526 | 0.7152 | +0.113 | 0.0%→0.0% | 49 | 0.29 | — | 0 |

### `ministral8b_grpo_dev_rpp`

Shared: student=Ministral-8B-Instruct-2410@2f494a1, generation=vllm, batch_invariant=True, method=grpo, lr=1e-04, schedule=constant_with_warmup, warmup=5, updates=40, kl=0.05, group_size=8, rollout_temp=1, max_completion_tokens=512, lora=r16/a32.0, batch_items=32, slate=16, primary_set=s, primary_metric=final_accuracy, items_sha=b4e060d6, split_lock=6147da9a.

| run_id | status | policy | seed | initial | final | AULC | Δparsed* | unparse u0→end* | len end* | max letter* | grad groups* | min* |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `pp-outcome-grpo-s000-0e8b9323` | complete | pp | 0 | 0.6400 | 0.7881 | 0.7653 | +0.051 | 13.1%→0.0% | 324 | 0.26 | 0.76 | 147 |
| `pp-outcome-grpo-s001-f7b7c229` | complete | pp | 1 | 0.6400 | 0.7731 | 0.6451 | +0.040 | 13.1%→0.4% | 387 | 0.28 | 0.85 | 184 |
| `pp-outcome-grpo-s002-b987568f` | complete | pp | 2 | 0.6400 | 0.7619 | 0.6160 | +0.025 | 13.1%→0.0% | 9 | 0.30 | 0.70 | 184 |
| `pp-outcome-grpo-s003-433d463c` | complete | pp | 3 | 0.6400 | 0.7794 | 0.7549 | +0.044 | 13.1%→0.1% | 75 | 0.31 | 0.59 | 182 |
| `r-outcome-grpo-s000-182fb137` | complete | r | 0 | 0.6400 | 0.7894 | 0.7479 | +0.053 | 13.1%→0.0% | 163 | 0.30 | 0.32 | 45 |
| `r-outcome-grpo-s001-d2450e9d` | complete | r | 1 | 0.6400 | 0.7913 | 0.7473 | +0.055 | 13.1%→0.1% | 308 | 0.29 | 0.42 | 50 |
| `r-outcome-grpo-s002-eb827d64` | complete | r | 2 | 0.6400 | 0.7675 | 0.6864 | +0.041 | 13.1%→1.3% | 193 | 0.28 | 0.73 | 180 |
| `r-outcome-grpo-s003-1d2143b2` | complete | r | 3 | 0.6400 | 0.7875 | 0.7470 | +0.051 | 13.1%→0.1% | 378 | 0.29 | 0.37 | 134 |

### `ministral8b_grpo_dev_rpp8`

Shared: student=Ministral-8B-Instruct-2410@2f494a1, generation=vllm, batch_invariant=True, method=grpo, lr=1e-04, schedule=constant_with_warmup, warmup=5, updates=40, kl=0.05, group_size=8, rollout_temp=1, max_completion_tokens=512, lora=r16/a32.0, batch_items=32, slate=16, primary_set=s, primary_metric=final_accuracy, items_sha=b4e060d6, split_lock=6147da9a.

| run_id | status | policy | seed | initial | final | AULC | Δparsed* | unparse u0→end* | len end* | max letter* | grad groups* | min* |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `pp-outcome-grpo-s000-86a08bf2` | complete | pp | 0 | 0.6400 | 0.7600 | 0.7321 | +0.024 | 13.1%→0.0% | 297 | 0.27 | 0.74 | 193 |
| `pp-outcome-grpo-s001-c796526f` | complete | pp | 1 | 0.6400 | 0.7812 | 0.7551 | +0.047 | 13.1%→0.2% | 288 | 0.26 | 0.46 | 159 |
| `pp-outcome-grpo-s002-aba350fe` | complete | pp | 2 | 0.6400 | 0.7913 | 0.7583 | +0.055 | 13.1%→0.0% | 102 | 0.29 | 0.52 | 155 |
| `pp-outcome-grpo-s003-1a70c1f8` | complete | pp | 3 | 0.6400 | 0.7694 | 0.7153 | +0.033 | 13.1%→0.0% | 340 | 0.33 | 0.50 | 186 |
| `pp-outcome-grpo-s004-1e718341` | complete | pp | 4 | 0.6400 | 0.7794 | 0.7544 | +0.043 | 13.1%→0.0% | 459 | 0.27 | 0.57 | 206 |
| `pp-outcome-grpo-s005-29c39c38` | complete | pp | 5 | 0.6400 | 0.7800 | 0.7491 | +0.046 | 13.1%→0.3% | 472 | 0.30 | 0.55 | 182 |
| `pp-outcome-grpo-s006-a9d61028` | complete | pp | 6 | 0.6400 | 0.7806 | 0.7564 | +0.044 | 13.1%→0.0% | 337 | 0.28 | 0.61 | 166 |
| `pp-outcome-grpo-s007-bf6403fc` | complete | pp | 7 | 0.6400 | 0.7913 | 0.7476 | +0.056 | 13.1%→0.1% | 251 | 0.27 | 0.60 | 172 |
| `r-outcome-grpo-s000-9634ef35` | complete | r | 0 | 0.6400 | 0.7756 | 0.7462 | +0.041 | 13.1%→0.2% | 355 | 0.30 | 0.39 | 138 |
| `r-outcome-grpo-s001-d27f4707` | complete | r | 1 | 0.6400 | 0.7719 | 0.7471 | +0.037 | 13.1%→0.1% | 269 | 0.29 | 0.44 | 138 |
| `r-outcome-grpo-s002-957a615a` | complete | r | 2 | 0.6400 | 0.7881 | 0.7541 | +0.052 | 13.1%→0.0% | 416 | 0.28 | 0.50 | 165 |
| `r-outcome-grpo-s003-f1d7ba5d` | complete | r | 3 | 0.6400 | 0.7819 | 0.7332 | +0.046 | 13.1%→0.1% | 388 | 0.28 | 0.39 | 165 |
| `r-outcome-grpo-s004-e11c8cec` | complete | r | 4 | 0.6400 | 0.7706 | 0.7498 | +0.036 | 13.1%→0.2% | 348 | 0.29 | 0.39 | 129 |
| `r-outcome-grpo-s005-1cf8f52b` | complete | r | 5 | 0.6400 | 0.7975 | 0.7489 | +0.061 | 13.1%→0.0% | 196 | 0.28 | 0.39 | 143 |
| `r-outcome-grpo-s006-f047d0b9` | complete | r | 6 | 0.6400 | 0.7700 | 0.7422 | +0.036 | 13.1%→0.3% | 438 | 0.26 | 0.46 | 154 |
| `r-outcome-grpo-s007-60c4613d` | complete | r | 7 | 0.6400 | 0.7987 | 0.7540 | +0.063 | 13.1%→0.0% | 227 | 0.27 | 0.34 | 115 |

### `ministral8b_grpo_lr_check`

Shared: student=Ministral-8B-Instruct-2410@2f494a1, generation=vllm, batch_invariant=True, method=grpo, schedule=constant_with_warmup, warmup=5, updates=40, kl=0.05, group_size=8, rollout_temp=1, max_completion_tokens=512, lora=r16/a32.0, batch_items=32, slate=16, primary_set=s, primary_metric=final_accuracy, items_sha=b4e060d6, split_lock=6147da9a.

| run_id | status | policy | seed | lr | initial | final | AULC | Δparsed* | unparse u0→end* | len end* | max letter* | grad groups* | min* |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `r-outcome-grpo-s000-ba9dc522` | complete | r | 0 | 1e-04 | 0.6400 | 0.7894 | 0.7479 | +0.053 | 13.1%→0.0% | 163 | 0.30 | 0.32 | 134 |
| `r-outcome-grpo-s001-80c8a41a` | complete | r | 1 | 1e-04 | 0.6400 | 0.7913 | 0.7473 | +0.055 | 13.1%→0.1% | 308 | 0.29 | 0.42 | 147 |
| `r-outcome-grpo-s000-3aec08ed` | complete | r | 0 | 2e-04 | 0.6400 | 0.7219 | 0.7271 | +0.140 | 13.1%→17.7% | 224 | 0.27 | 0.57 | 152 |
| `r-outcome-grpo-s001-5fed1a34` | complete | r | 1 | 2e-04 | 0.6400 | 0.7037 | 0.7534 | +0.041 | 13.1%→9.5% | 440 | 0.30 | 0.47 | 155 |
| `r-outcome-grpo-s000-767309fa` | complete | r | 0 | 4e-04 | 0.6400 | 0.6937 | 0.6799 | -0.037 | 13.1%→0.8% | 666 | 0.30 | 0.53 | 150 |
| `r-outcome-grpo-s001-6e80af22` | complete | r | 1 | 4e-04 | 0.6400 | 0.6825 | 0.6977 | -0.054 | 13.1%→0.0% | 9 | 0.31 | 0.55 | 156 |

### `olmo3sft_feedback_lr`

Shared: student=Olmo-3-7B-Instruct-SFT@e1452fc, generation=vllm, batch_invariant=True, method=sft, schedule=constant_with_warmup, warmup=5, updates=20, kl=0.05, group_size=8, rollout_temp=1, max_completion_tokens=512, lora=r16/a32.0, batch_items=32, slate=16, primary_set=s, primary_metric=final_accuracy, items_sha=8a38e5a7, split_lock=4f468bd2.

| run_id | status | policy | seed | lr | initial | final | AULC | Δparsed* | unparse u0→end* | len end* | max letter* | grad groups* | min* |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `pp-f1-sft-s000-9bdf31f3` | complete | pp | 0 | 1e-04 | 0.6763 | 0.6919 | 0.6771 | -0.003 | 2.8%→0.0% | 9 | 0.33 | — | 148 |
| `pp-f1-sft-s000-85708cfc` | complete | pp | 0 | 2e-04 | 0.6763 | 0.7256 | 0.6337 | +0.030 | 2.8%→0.0% | 9 | 0.31 | — | 123 |
| `pp-f1-sft-s000-4212d7e9` | complete | pp | 0 | 5e-05 | 0.6763 | 0.6831 | 0.6743 | -0.012 | 2.8%→0.0% | 9 | 0.27 | — | 174 |

### `olmo3sft_feedback_lr2`

Shared: student=Olmo-3-7B-Instruct-SFT@e1452fc, generation=vllm, batch_invariant=True, method=sft, schedule=constant_with_warmup, warmup=5, updates=30, kl=0.05, group_size=8, rollout_temp=1, max_completion_tokens=512, lora=r16/a32.0, batch_items=32, slate=16, primary_set=s, primary_metric=final_accuracy, items_sha=8a38e5a7, split_lock=4f468bd2.

| run_id | status | policy | seed | lr | initial | final | AULC | Δparsed* | unparse u0→end* | len end* | max letter* | grad groups* | min* |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `pp-f1-sft-s000-a8fe8b38` | complete | pp | 0 | 1e-04 | 0.6763 | 0.4250 | 0.5613 | -0.026 | 2.8%→36.5% | 1180 | 0.29 | — | 464 |
| `pp-f1-sft-s000-e2c9bd09` | complete | pp | 0 | 2e-04 | 0.6763 | 0.0000 | 0.4354 | -0.695 | 2.8%→100.0% | 2163 | — | — | 526 |
| `pp-f1-sft-s000-82e4b0d0` | complete | pp | 0 | 5e-05 | 0.6763 | 0.4556 | 0.6245 | -0.047 | 2.8%→29.7% | 1328 | 0.33 | — | 403 |

### `olmo3sft_grpo_confirmatory_dc`

Shared: student=Olmo-3-7B-Instruct-SFT@e1452fc, generation=vllm, batch_invariant=True, method=grpo, lr=2e-04, schedule=constant_with_warmup, warmup=5, updates=40, kl=0.05, group_size=8, rollout_temp=1, max_completion_tokens=512, lora=r16/a32.0, batch_items=32, slate=16, primary_set=e2, primary_metric=final_accuracy, items_sha=90b5d4e1, split_lock=d80feded.

| run_id | status | policy | seed | initial | final | AULC | Δparsed* | unparse u0→end* | len end* | max letter* | grad groups* | min* |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `pp-outcome-grpo-s200-3a3fe830` | complete | pp | 200 | 0.7750 | 0.8100 | 0.8034 | +0.022 | 1.7%→0.0% | 282 | 0.26 | 0.52 | 251 |
| `pp-outcome-grpo-s200-e749ac14` | complete | pp | 200 | 0.7750 | 0.8167 | 0.7957 | +0.029 | 1.7%→0.0% | 381 | 0.28 | 0.65 | 288 |
| `pp-outcome-grpo-s201-a14c1a1c` | complete | pp | 201 | 0.7750 | 0.8233 | 0.8005 | +0.035 | 1.7%→0.0% | 246 | 0.29 | 0.65 | 311 |
| `pp-outcome-grpo-s201-b8aff0f8` | complete | pp | 201 | 0.7750 | 0.8200 | 0.8009 | +0.032 | 1.7%→0.0% | 387 | 0.26 | 0.60 | 302 |
| `pp-outcome-grpo-s202-52587272` | complete | pp | 202 | 0.7750 | 0.7933 | 0.7966 | +0.005 | 1.7%→0.0% | 395 | 0.26 | 0.60 | 297 |
| `pp-outcome-grpo-s202-76736947` | complete | pp | 202 | 0.7750 | 0.8217 | 0.8137 | +0.035 | 1.7%→0.2% | 416 | 0.30 | 0.67 | 280 |
| `pp-outcome-grpo-s203-07b93d86` | complete | pp | 203 | 0.7750 | 0.8250 | 0.8012 | +0.038 | 1.7%→0.2% | 460 | 0.27 | 0.64 | 317 |
| `pp-outcome-grpo-s203-e2ab186f` | complete | pp | 203 | 0.7750 | 0.8183 | 0.8006 | +0.030 | 1.7%→0.0% | 456 | 0.28 | 0.68 | 325 |
| `pp-outcome-grpo-s204-2458aa83` | complete | pp | 204 | 0.7750 | 0.8200 | 0.7974 | +0.033 | 1.7%→0.2% | 329 | 0.26 | 0.59 | 289 |
| `pp-outcome-grpo-s204-40defab5` | complete | pp | 204 | 0.7750 | 0.8117 | 0.7992 | +0.024 | 1.7%→0.0% | 458 | 0.30 | 0.65 | 271 |
| `pp-outcome-grpo-s205-084d4d38` | complete | pp | 205 | 0.7750 | 0.8067 | 0.8030 | +0.043 | 1.7%→3.0% | 274 | 0.26 | 0.65 | 314 |
| `pp-outcome-grpo-s205-65d6bcc2` | complete | pp | 205 | 0.7750 | 0.8250 | 0.8048 | +0.038 | 1.7%→0.2% | 448 | 0.26 | 0.63 | 310 |
| `pp-outcome-grpo-s206-6597a20c` | complete | pp | 206 | 0.7750 | 0.8383 | 0.8017 | +0.050 | 1.7%→0.0% | 334 | 0.27 | 0.63 | 294 |
| `pp-outcome-grpo-s206-8a76b665` | complete | pp | 206 | 0.7750 | 0.8183 | 0.7971 | +0.032 | 1.7%→0.2% | 325 | 0.27 | 0.66 | 292 |
| `pp-outcome-grpo-s207-383aac90` | complete | pp | 207 | 0.7750 | 0.8167 | 0.8003 | +0.029 | 1.7%→0.0% | 343 | 0.28 | 0.72 | 315 |
| `pp-outcome-grpo-s207-84be7456` | complete | pp | 207 | 0.7750 | 0.8167 | 0.8028 | +0.029 | 1.7%→0.0% | 338 | 0.28 | 0.55 | 307 |
| `pp-outcome-grpo-s208-35b03ba3` | complete | pp | 208 | 0.7750 | 0.8100 | 0.7949 | +0.022 | 1.7%→0.0% | 412 | 0.26 | 0.71 | 291 |
| `pp-outcome-grpo-s208-aaf0a773` | complete | pp | 208 | 0.7750 | 0.8150 | 0.8050 | +0.027 | 1.7%→0.0% | 308 | 0.26 | 0.58 | 239 |
| `pp-outcome-grpo-s209-4b38a72f` | complete | pp | 209 | 0.7750 | 0.8017 | 0.7987 | +0.015 | 1.7%→0.2% | 433 | 0.26 | 0.69 | 310 |
| `pp-outcome-grpo-s209-c60da2ff` | complete | pp | 209 | 0.7750 | 0.8267 | 0.8061 | +0.039 | 1.7%→0.0% | 177 | 0.26 | 0.64 | 291 |
| `pp-outcome-grpo-s210-98231589` | complete | pp | 210 | 0.7750 | 0.8117 | 0.7996 | +0.025 | 1.7%→0.2% | 386 | 0.26 | 0.67 | 287 |
| `pp-outcome-grpo-s210-bacb9154` | complete | pp | 210 | 0.7750 | 0.8233 | 0.8014 | +0.037 | 1.7%→0.2% | 445 | 0.27 | 0.65 | 286 |
| `pp-outcome-grpo-s211-4072d795` | complete | pp | 211 | 0.7750 | 0.8200 | 0.8053 | +0.033 | 1.7%→0.2% | 383 | 0.27 | 0.60 | 299 |
| `pp-outcome-grpo-s211-a9b8780f` | complete | pp | 211 | 0.7750 | 0.8167 | 0.8001 | +0.030 | 1.7%→0.2% | 425 | 0.26 | 0.68 | 317 |
| `pp-outcome-grpo-s212-bac17bde` | complete | pp | 212 | 0.7750 | 0.8200 | 0.8030 | +0.033 | 1.7%→0.2% | 398 | 0.26 | 0.72 | 295 |
| `pp-outcome-grpo-s212-d2c701ef` | complete | pp | 212 | 0.7750 | 0.8283 | 0.7965 | +0.040 | 1.7%→0.0% | 321 | 0.26 | 0.59 | 289 |
| `pp-outcome-grpo-s213-0fbfd5c0` | complete | pp | 213 | 0.7750 | 0.8200 | 0.8064 | +0.032 | 1.7%→0.0% | 331 | 0.27 | 0.47 | 286 |
| `pp-outcome-grpo-s213-9e6c4f0e` | complete | pp | 213 | 0.7750 | 0.8200 | 0.7968 | +0.033 | 1.7%→0.2% | 455 | 0.26 | 0.70 | 330 |
| `pp-outcome-grpo-s214-38ef1f71` | complete | pp | 214 | 0.7750 | 0.8383 | 0.7994 | +0.050 | 1.7%→0.0% | 360 | 0.28 | 0.63 | 297 |
| `pp-outcome-grpo-s214-3fcaf994` | complete | pp | 214 | 0.7750 | 0.8117 | 0.7994 | +0.025 | 1.7%→0.2% | 409 | 0.27 | 0.69 | 294 |
| `pp-outcome-grpo-s215-873926a4` | complete | pp | 215 | 0.7750 | 0.8300 | 0.8051 | +0.042 | 1.7%→0.0% | 427 | 0.27 | 0.54 | 297 |
| `pp-outcome-grpo-s215-f4e44ab7` | complete | pp | 215 | 0.7750 | 0.8250 | 0.8054 | +0.037 | 1.7%→0.0% | 373 | 0.26 | 0.63 | 322 |
| `pp-outcome-grpo-s216-ad05af95` | complete | pp | 216 | 0.7750 | 0.8117 | 0.7965 | +0.025 | 1.7%→0.2% | 275 | 0.27 | 0.63 | 276 |
| `pp-outcome-grpo-s216-fab262ad` | complete | pp | 216 | 0.7750 | 0.8217 | 0.8002 | +0.034 | 1.7%→0.0% | 114 | 0.28 | 0.46 | 243 |
| `pp-outcome-grpo-s217-135a57d5` | complete | pp | 217 | 0.7750 | 0.8233 | 0.7980 | +0.035 | 1.7%→0.0% | 563 | 0.27 | 0.70 | 327 |
| `pp-outcome-grpo-s217-674f70df` | complete | pp | 217 | 0.7750 | 0.8183 | 0.8073 | +0.030 | 1.7%→0.0% | 406 | 0.27 | 0.68 | 300 |
| `pp-outcome-grpo-s218-da82d8eb` | complete | pp | 218 | 0.7750 | 0.8233 | 0.8047 | +0.037 | 1.7%→0.2% | 477 | 0.26 | 0.70 | 293 |
| `pp-outcome-grpo-s218-e9e7ee02` | complete | pp | 218 | 0.7750 | 0.8200 | 0.8014 | +0.033 | 1.7%→0.2% | 445 | 0.28 | 0.70 | 306 |
| `pp-outcome-grpo-s219-63cae958` | complete | pp | 219 | 0.7750 | 0.8150 | 0.8048 | +0.028 | 1.7%→0.2% | 402 | 0.26 | 0.70 | 307 |
| `pp-outcome-grpo-s219-cabe23f3` | complete | pp | 219 | 0.7750 | 0.8367 | 0.8055 | +0.049 | 1.7%→0.0% | 366 | 0.28 | 0.63 | 310 |
| `pp-outcome-grpo-s220-70e380a9` | complete | pp | 220 | 0.7750 | 0.8367 | 0.8005 | +0.049 | 1.7%→0.0% | 358 | 0.27 | 0.57 | 278 |
| `pp-outcome-grpo-s220-8db72dda` | complete | pp | 220 | 0.7750 | 0.8200 | 0.7986 | +0.032 | 1.7%→0.0% | 192 | 0.27 | 0.64 | 278 |
| `pp-outcome-grpo-s221-5927a6bc` | complete | pp | 221 | 0.7750 | 0.8150 | 0.7990 | +0.027 | 1.7%→0.0% | 454 | 0.26 | 0.67 | 292 |
| `pp-outcome-grpo-s221-701498a6` | complete | pp | 221 | 0.7750 | 0.8233 | 0.8072 | +0.037 | 1.7%→0.2% | 425 | 0.26 | 0.61 | 297 |
| `pp-outcome-grpo-s222-7a136517` | complete | pp | 222 | 0.7750 | 0.8233 | 0.7966 | +0.035 | 1.7%→0.0% | 439 | 0.27 | 0.58 | 263 |
| `pp-outcome-grpo-s222-9dfb6fab` | complete | pp | 222 | 0.7750 | 0.8100 | 0.8041 | +0.025 | 1.7%→0.3% | 399 | 0.26 | 0.65 | 278 |
| `pp-outcome-grpo-s223-a98f1e94` | complete | pp | 223 | 0.7750 | 0.8250 | 0.8027 | +0.037 | 1.7%→0.0% | 278 | 0.27 | 0.57 | 283 |
| `pp-outcome-grpo-s223-b9430b33` | complete | pp | 223 | 0.7750 | 0.8167 | 0.7914 | +0.030 | 1.7%→0.2% | 253 | 0.27 | 0.57 | 291 |
| `r-outcome-grpo-s200-b2e58b70` | complete | r | 200 | 0.7750 | 0.7967 | 0.7949 | +0.009 | 1.7%→0.0% | 405 | 0.28 | 0.52 | 272 |
| `r-outcome-grpo-s201-ad1c09dd` | complete | r | 201 | 0.7750 | 0.8167 | 0.7955 | +0.029 | 1.7%→0.0% | 372 | 0.28 | 0.50 | 297 |
| `r-outcome-grpo-s202-1f4cd875` | complete | r | 202 | 0.7750 | 0.8133 | 0.7982 | +0.028 | 1.7%→0.3% | 409 | 0.26 | 0.53 | 269 |
| `r-outcome-grpo-s203-6309061a` | complete | r | 203 | 0.7750 | 0.8050 | 0.7985 | +0.020 | 1.7%→0.3% | 379 | 0.28 | 0.56 | 297 |
| `r-outcome-grpo-s204-5c50661e` | complete | r | 204 | 0.7750 | 0.7967 | 0.7961 | +0.028 | 1.7%→2.3% | 448 | 0.27 | 0.62 | 280 |
| `r-outcome-grpo-s205-5e270a06` | complete | r | 205 | 0.7750 | 0.8017 | 0.7967 | +0.015 | 1.7%→0.2% | 465 | 0.26 | 0.55 | 289 |
| `r-outcome-grpo-s206-4a647e3e` | complete | r | 206 | 0.7750 | 0.8083 | 0.7906 | +0.020 | 1.7%→0.0% | 429 | 0.26 | 0.50 | 267 |
| `r-outcome-grpo-s207-ca95c667` | complete | r | 207 | 0.7750 | 0.8100 | 0.7970 | +0.022 | 1.7%→0.0% | 378 | 0.26 | 0.56 | 283 |
| `r-outcome-grpo-s208-aec4bf27` | complete | r | 208 | 0.7750 | 0.8067 | 0.7989 | +0.019 | 1.7%→0.0% | 489 | 0.27 | 0.57 | 263 |
| `r-outcome-grpo-s209-fb37015d` | complete | r | 209 | 0.7750 | 0.8133 | 0.7968 | +0.025 | 1.7%→0.0% | 323 | 0.26 | 0.45 | 272 |
| `r-outcome-grpo-s210-141415be` | complete | r | 210 | 0.7750 | 0.8217 | 0.8004 | +0.034 | 1.7%→0.0% | 405 | 0.28 | 0.50 | 258 |
| `r-outcome-grpo-s211-28299250` | complete | r | 211 | 0.7750 | 0.7967 | 0.7989 | +0.011 | 1.7%→0.3% | 332 | 0.26 | 0.53 | 255 |
| `r-outcome-grpo-s212-bd28c7b7` | complete | r | 212 | 0.7750 | 0.7983 | 0.7923 | +0.010 | 1.7%→0.0% | 538 | 0.27 | 0.57 | 269 |
| `r-outcome-grpo-s213-0b382a26` | complete | r | 213 | 0.7750 | 0.8150 | 0.7998 | +0.028 | 1.7%→0.2% | 418 | 0.26 | 0.54 | 298 |
| `r-outcome-grpo-s214-8a5ab9c3` | complete | r | 214 | 0.7750 | 0.8000 | 0.8001 | +0.013 | 1.7%→0.2% | 396 | 0.26 | 0.54 | 262 |
| `r-outcome-grpo-s215-ad2e91dc` | complete | r | 215 | 0.7750 | 0.8150 | 0.7994 | +0.027 | 1.7%→0.0% | 369 | 0.26 | 0.53 | 277 |
| `r-outcome-grpo-s216-01936da8` | complete | r | 216 | 0.7750 | 0.8133 | 0.7941 | +0.027 | 1.7%→0.2% | 391 | 0.27 | 0.58 | 262 |
| `r-outcome-grpo-s217-f645def2` | complete | r | 217 | 0.7750 | 0.8350 | 0.7987 | +0.047 | 1.7%→0.0% | 213 | 0.28 | 0.49 | 252 |
| `r-outcome-grpo-s218-75608a24` | complete | r | 218 | 0.7750 | 0.8267 | 0.8022 | +0.039 | 1.7%→0.0% | 351 | 0.26 | 0.49 | 239 |
| `r-outcome-grpo-s219-838a7bcf` | complete | r | 219 | 0.7750 | 0.8133 | 0.7993 | +0.027 | 1.7%→0.2% | 431 | 0.27 | 0.57 | 273 |
| `r-outcome-grpo-s220-ef6e77cf` | complete | r | 220 | 0.7750 | 0.8183 | 0.8000 | +0.032 | 1.7%→0.2% | 374 | 0.27 | 0.47 | 250 |
| `r-outcome-grpo-s221-d68c9b7f` | complete | r | 221 | 0.7750 | 0.8067 | 0.8016 | +0.019 | 1.7%→0.0% | 430 | 0.27 | 0.51 | 277 |
| `r-outcome-grpo-s222-cc7a4f02` | complete | r | 222 | 0.7750 | 0.8033 | 0.7903 | +0.015 | 1.7%→0.0% | 401 | 0.25 | 0.55 | 230 |
| `r-outcome-grpo-s223-461592d5` | complete | r | 223 | 0.7750 | 0.8050 | 0.8025 | +0.017 | 1.7%→0.0% | 385 | 0.26 | 0.47 | 231 |

### `olmo3sft_grpo_confirmatory_v1`

Shared: student=Olmo-3-7B-Instruct-SFT@e1452fc, generation=vllm, batch_invariant=True, method=grpo, lr=2e-04, schedule=constant_with_warmup, warmup=5, updates=40, kl=0.05, group_size=8, rollout_temp=1, max_completion_tokens=512, lora=r16/a32.0, batch_items=32, slate=16, primary_set=e1, primary_metric=final_accuracy, items_sha=b4e060d6, split_lock=6147da9a.

| run_id | status | policy | seed | initial | final | AULC | Δparsed* | unparse u0→end* | len end* | max letter* | grad groups* | min* |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `pp-outcome-grpo-s100-c1b7675e` | complete | pp | 100 | 0.6917 | 0.7533 | 0.7236 | +0.049 | 2.0%→0.2% | 406 | 0.27 | 0.66 | 234 |
| `pp-outcome-grpo-s101-02d8bc60` | complete | pp | 101 | 0.6917 | 0.7533 | 0.7186 | +0.049 | 2.0%→0.2% | 511 | 0.27 | 0.58 | 233 |
| `pp-outcome-grpo-s102-41da1354` | complete | pp | 102 | 0.6917 | 0.7633 | 0.7030 | +0.060 | 2.0%→0.3% | 505 | 0.26 | 0.71 | 242 |
| `pp-outcome-grpo-s103-3702ac88` | complete | pp | 103 | 0.6917 | 0.7267 | 0.7180 | +0.025 | 2.0%→0.5% | 367 | 0.27 | 0.69 | 231 |
| `pp-outcome-grpo-s104-01078304` | complete | pp | 104 | 0.6917 | 0.7467 | 0.7209 | +0.042 | 2.0%→0.2% | 477 | 0.26 | 0.68 | 264 |
| `pp-outcome-grpo-s105-11ce62e5` | complete | pp | 105 | 0.6917 | 0.7583 | 0.7225 | +0.054 | 2.0%→0.2% | 512 | 0.26 | 0.64 | 228 |
| `pp-outcome-grpo-s106-219fbd52` | complete | pp | 106 | 0.6917 | 0.7183 | 0.7112 | +0.016 | 2.0%→0.5% | 524 | 0.27 | 0.69 | 239 |
| `pp-outcome-grpo-s107-ed22ccbf` | complete | pp | 107 | 0.6917 | 0.7567 | 0.7201 | +0.053 | 2.0%→0.3% | 502 | 0.28 | 0.65 | 256 |
| `pp-outcome-grpo-s108-efa738e8` | complete | pp | 108 | 0.6917 | 0.7533 | 0.7255 | +0.049 | 2.0%→0.2% | 443 | 0.26 | 0.61 | 228 |
| `pp-outcome-grpo-s109-fa2d54aa` | complete | pp | 109 | 0.6917 | 0.7617 | 0.7252 | +0.061 | 2.0%→0.7% | 566 | 0.27 | 0.65 | 242 |
| `pp-outcome-grpo-s110-44898b43` | complete | pp | 110 | 0.6917 | 0.7467 | 0.7284 | +0.041 | 2.0%→0.0% | 417 | 0.27 | 0.65 | 255 |
| `pp-outcome-grpo-s111-a2cba09b` | complete | pp | 111 | 0.6917 | 0.7700 | 0.7282 | +0.064 | 2.0%→0.0% | 385 | 0.27 | 0.65 | 245 |
| `pp-outcome-grpo-s112-aefbe702` | complete | pp | 112 | 0.6917 | 0.7567 | 0.7161 | +0.052 | 2.0%→0.2% | 468 | 0.27 | 0.67 | 238 |
| `pp-outcome-grpo-s113-9d26a577` | complete | pp | 113 | 0.6917 | 0.7417 | 0.7194 | +0.037 | 2.0%→0.2% | 419 | 0.27 | 0.64 | 239 |
| `pp-outcome-grpo-s114-d6a60f0b` | complete | pp | 114 | 0.6917 | 0.7550 | 0.7263 | +0.052 | 2.0%→0.3% | 559 | 0.26 | 0.68 | 224 |
| `pp-outcome-grpo-s115-426975d0` | complete | pp | 115 | 0.6917 | 0.7433 | 0.7209 | +0.039 | 2.0%→0.2% | 570 | 0.27 | 0.66 | 227 |
| `pt-outcome-grpo-s100-199421d1` | complete | pt | 100 | 0.6917 | 0.7367 | 0.7230 | +0.031 | 2.0%→0.0% | 491 | 0.27 | 0.76 | 667 |
| `pt-outcome-grpo-s101-ac44d1d9` | complete | pt | 101 | 0.6917 | 0.7550 | 0.7242 | +0.049 | 2.0%→0.0% | 293 | 0.27 | 0.72 | 633 |
| `pt-outcome-grpo-s102-a1d1486f` | complete | pt | 102 | 0.6917 | 0.7583 | 0.7148 | +0.053 | 2.0%→0.0% | 544 | 0.28 | 0.75 | 620 |
| `pt-outcome-grpo-s103-cef1ca8d` | complete | pt | 103 | 0.6917 | 0.7750 | 0.7221 | +0.071 | 2.0%→0.2% | 339 | 0.27 | 0.74 | 647 |
| `pt-outcome-grpo-s104-efde5497` | complete | pt | 104 | 0.6917 | 0.7567 | 0.7226 | +0.051 | 2.0%→0.0% | 387 | 0.28 | 0.77 | 643 |
| `pt-outcome-grpo-s105-0db29609` | complete | pt | 105 | 0.6917 | 0.7500 | 0.7151 | +0.044 | 2.0%→0.0% | 266 | 0.28 | 0.75 | 624 |
| `pt-outcome-grpo-s106-e42d1c3d` | complete | pt | 106 | 0.6917 | 0.7600 | 0.7234 | +0.054 | 2.0%→0.0% | 473 | 0.27 | 0.73 | 601 |
| `pt-outcome-grpo-s107-e68ff554` | complete | pt | 107 | 0.6917 | 0.7700 | 0.7278 | +0.064 | 2.0%→0.0% | 511 | 0.27 | 0.72 | 641 |
| `r-outcome-grpo-s100-a108ef90` | complete | r | 100 | 0.6917 | 0.7167 | 0.7064 | +0.016 | 2.0%→0.7% | 649 | 0.28 | 0.54 | 220 |
| `r-outcome-grpo-s101-5c793f28` | complete | r | 101 | 0.6917 | 0.7433 | 0.7118 | +0.039 | 2.0%→0.2% | 534 | 0.27 | 0.55 | 224 |
| `r-outcome-grpo-s102-53ad9011` | complete | r | 102 | 0.6917 | 0.7033 | 0.7020 | -0.000 | 2.0%→0.3% | 555 | 0.26 | 0.54 | 221 |
| `r-outcome-grpo-s103-7b338eea` | complete | r | 103 | 0.6917 | 0.7350 | 0.7081 | +0.029 | 2.0%→0.0% | 545 | 0.26 | 0.48 | 221 |
| `r-outcome-grpo-s104-3d6fdc07` | complete | r | 104 | 0.6917 | 0.7150 | 0.7131 | +0.012 | 2.0%→0.3% | 608 | 0.26 | 0.48 | 217 |
| `r-outcome-grpo-s105-dd738def` | complete | r | 105 | 0.6917 | 0.7250 | 0.7094 | +0.019 | 2.0%→0.0% | 327 | 0.29 | 0.49 | 187 |
| `r-outcome-grpo-s106-2601bfc7` | complete | r | 106 | 0.6917 | 0.7233 | 0.7109 | +0.020 | 2.0%→0.3% | 441 | 0.28 | 0.51 | 204 |
| `r-outcome-grpo-s107-288bb017` | complete | r | 107 | 0.6917 | 0.7450 | 0.7071 | +0.040 | 2.0%→0.2% | 458 | 0.27 | 0.47 | 199 |
| `r-outcome-grpo-s108-85bbcc58` | complete | r | 108 | 0.6917 | 0.7317 | 0.7073 | +0.028 | 2.0%→0.3% | 497 | 0.26 | 0.48 | 214 |
| `r-outcome-grpo-s109-0c86ad19` | complete | r | 109 | 0.6917 | 0.7133 | 0.7030 | +0.009 | 2.0%→0.2% | 559 | 0.27 | 0.53 | 239 |
| `r-outcome-grpo-s110-be0e00e6` | complete | r | 110 | 0.6917 | 0.7417 | 0.7131 | +0.037 | 2.0%→0.2% | 539 | 0.26 | 0.47 | 217 |
| `r-outcome-grpo-s111-9907e82d` | complete | r | 111 | 0.6917 | 0.7350 | 0.7144 | +0.032 | 2.0%→0.3% | 420 | 0.27 | 0.50 | 195 |
| `r-outcome-grpo-s112-08fb8adb` | complete | r | 112 | 0.6917 | 0.7450 | 0.7085 | +0.040 | 2.0%→0.2% | 418 | 0.27 | 0.50 | 221 |
| `r-outcome-grpo-s113-f1f88f3b` | complete | r | 113 | 0.6917 | 0.7383 | 0.7015 | +0.034 | 2.0%→0.2% | 517 | 0.27 | 0.53 | 219 |
| `r-outcome-grpo-s114-b91bdc69` | complete | r | 114 | 0.6917 | 0.7433 | 0.7114 | +0.040 | 2.0%→0.3% | 509 | 0.29 | 0.48 | 192 |
| `r-outcome-grpo-s115-78deeb36` | complete | r | 115 | 0.6917 | 0.7450 | 0.7171 | +0.043 | 2.0%→0.5% | 593 | 0.28 | 0.44 | 213 |

### `olmo3sft_grpo_dev`

Shared: student=Olmo-3-7B-Instruct-SFT@e1452fc, generation=transformers, batch_invariant=False, method=grpo, lr=2e-05, schedule=constant_with_warmup, warmup=5, updates=100, kl=0, group_size=8, rollout_temp=1, max_completion_tokens=512, lora=r16/a32.0, batch_items=32, slate=64, primary_set=d, primary_metric=aulc, items_sha=d3651289, split_lock=3b17766d.

| run_id | status | policy | seed | initial | final | AULC | Δparsed* | unparse u0→end* | len end* | max letter* | grad groups* | min* |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `pp-outcome-grpo-s000-4f19407e` | failed_terminal | pp | 0 | — | — | — | — | — | — | — | — | — |
| `pp-outcome-grpo-s001-0ba70175` | failed_terminal | pp | 1 | — | — | — | — | — | — | — | — | — |
| `r-outcome-grpo-s000-33f4d0e6` | failed_terminal | r | 0 | — | — | — | — | — | — | — | — | — |
| `r-outcome-grpo-s001-f87fcf5f` | failed_terminal | r | 1 | — | — | — | — | — | — | — | — | — |

### `olmo3sft_grpo_dev_vllm`

Shared: student=Olmo-3-7B-Instruct-SFT@e1452fc, generation=vllm, batch_invariant=False, method=grpo, lr=2e-05, schedule=constant_with_warmup, warmup=5, updates=100, kl=0, group_size=8, rollout_temp=1, max_completion_tokens=512, lora=r16/a32.0, batch_items=32, slate=64, primary_set=d, primary_metric=aulc, items_sha=d3651289, split_lock=3b17766d.

| run_id | status | policy | seed | initial | final | AULC | Δparsed* | unparse u0→end* | len end* | max letter* | grad groups* | min* |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `pp-outcome-grpo-s000-d6c44c2b` | complete | pp | 0 | 0.7350 | 0.7450 | 0.7555 | -0.013 | 3.0%→0.0% | 343 | 0.28 | 0.33 | 196 |
| `pp-outcome-grpo-s001-a8531baa` | complete | pp | 1 | 0.7300 | 0.7900 | 0.7615 | +0.034 | 3.5%→0.0% | 286 | 0.27 | 0.28 | 176 |
| `r-outcome-grpo-s000-92c2d71e` | complete | r | 0 | 0.7350 | 0.7800 | 0.7578 | +0.022 | 3.0%→0.0% | 415 | 0.27 | 0.39 | 192 |
| `r-outcome-grpo-s001-fae6d103` | complete | r | 1 | 0.7300 | 0.7700 | 0.7580 | +0.014 | 3.5%→0.0% | 343 | 0.29 | 0.41 | 184 |

### `olmo3sft_grpo_kl05_seeds`

Shared: student=Olmo-3-7B-Instruct-SFT@e1452fc, generation=vllm, batch_invariant=True, method=grpo, lr=2e-04, schedule=constant_with_warmup, warmup=5, updates=40, kl=0.05, group_size=8, rollout_temp=1, max_completion_tokens=512, lora=r16/a32.0, batch_items=32, slate=16, primary_set=s, primary_metric=final_accuracy, items_sha=b4e060d6, split_lock=6147da9a.

| run_id | status | policy | seed | initial | final | AULC | Δparsed* | unparse u0→end* | len end* | max letter* | grad groups* | min* |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `pp-outcome-grpo-s000-28c3455b` | complete | pp | 0 | 0.6763 | 0.7400 | 0.7099 | +0.047 | 2.8%→0.3% | 628 | 0.29 | 0.68 | 223 |
| `pp-outcome-grpo-s001-da85649c` | complete | pp | 1 | 0.6763 | 0.7525 | 0.7179 | +0.058 | 2.8%→0.1% | 495 | 0.28 | 0.66 | 238 |
| `pp-outcome-grpo-s002-833f9d80` | complete | pp | 2 | 0.6763 | 0.7450 | 0.7114 | +0.053 | 2.8%→0.4% | 466 | 0.28 | 0.61 | 200 |
| `pp-outcome-grpo-s003-5e38b191` | complete | pp | 3 | 0.6763 | 0.7338 | 0.7091 | +0.040 | 2.8%→0.2% | 315 | 0.27 | 0.68 | 247 |
| `pp-outcome-grpo-s004-f7c06cf5` | complete | pp | 4 | 0.6763 | 0.7550 | 0.7155 | +0.060 | 2.8%→0.0% | 172 | 0.26 | 0.52 | 224 |
| `pp-outcome-grpo-s005-0da61dd0` | complete | pp | 5 | 0.6763 | 0.7462 | 0.7118 | +0.053 | 2.8%→0.3% | 580 | 0.27 | 0.65 | 227 |
| `pp-outcome-grpo-s006-160dd0bf` | complete | pp | 6 | 0.6763 | 0.7238 | 0.7112 | +0.031 | 2.8%→0.4% | 335 | 0.27 | 0.67 | 221 |
| `pt-outcome-grpo-s000-7e9e5d1f` | complete | pt | 0 | 0.6763 | 0.7469 | 0.7141 | +0.055 | 2.8%→0.5% | 478 | 0.29 | 0.74 | 543 |
| `pt-outcome-grpo-s001-2743a788` | complete | pt | 1 | 0.6763 | 0.7431 | 0.7189 | +0.048 | 2.8%→0.1% | 175 | 0.27 | 0.71 | 577 |
| `pt-outcome-grpo-s002-6dce279a` | complete | pt | 2 | 0.6763 | 0.7488 | 0.7149 | +0.054 | 2.8%→0.1% | 450 | 0.28 | 0.68 | 567 |
| `r-outcome-grpo-s000-354a61dc` | complete | r | 0 | 0.6763 | 0.7294 | 0.7018 | +0.035 | 2.8%→0.1% | 546 | 0.27 | 0.47 | 53 |
| `r-outcome-grpo-s001-07388563` | complete | r | 1 | 0.6763 | 0.7231 | 0.7044 | +0.029 | 2.8%→0.1% | 446 | 0.26 | 0.51 | 205 |
| `r-outcome-grpo-s002-c495cda2` | complete | r | 2 | 0.6763 | 0.7244 | 0.7075 | +0.031 | 2.8%→0.3% | 516 | 0.26 | 0.45 | 191 |
| `r-outcome-grpo-s003-903ae2bd` | complete | r | 3 | 0.6763 | 0.7169 | 0.7010 | +0.022 | 2.8%→0.1% | 510 | 0.26 | 0.53 | 214 |
| `r-outcome-grpo-s004-3b3f4856` | complete | r | 4 | 0.6763 | 0.7175 | 0.6987 | +0.025 | 2.8%→0.4% | 599 | 0.28 | 0.50 | 189 |
| `r-outcome-grpo-s005-68a04d45` | complete | r | 5 | 0.6763 | 0.7256 | 0.7025 | +0.032 | 2.8%→0.2% | 335 | 0.27 | 0.50 | 190 |
| `r-outcome-grpo-s006-9db5f845` | complete | r | 6 | 0.6763 | 0.7250 | 0.7066 | +0.030 | 2.8%→0.1% | 283 | 0.26 | 0.45 | 199 |

### `olmo3sft_grpo_kl_strength`

Shared: student=Olmo-3-7B-Instruct-SFT@e1452fc, generation=vllm, batch_invariant=True, method=grpo, lr=2e-04, schedule=constant_with_warmup, warmup=5, updates=40, group_size=8, rollout_temp=1, max_completion_tokens=512, lora=r16/a32.0, batch_items=32, slate=16, primary_set=s, primary_metric=final_accuracy, items_sha=b4e060d6, split_lock=6147da9a.

| run_id | status | policy | seed | kl | initial | final | AULC | Δparsed* | unparse u0→end* | len end* | max letter* | grad groups* | min* |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `r-outcome-grpo-s003-e51f464f` | complete | r | 3 | 0.1 | 0.6763 | 0.7175 | 0.7004 | +0.023 | 2.8%→0.2% | 533 | 0.28 | 0.57 | 223 |
| `r-outcome-grpo-s004-0dc7e321` | complete | r | 4 | 0.1 | 0.6763 | 0.7069 | 0.7012 | +0.014 | 2.8%→0.3% | 442 | 0.28 | 0.52 | 210 |
| `r-outcome-grpo-s005-6e7e918a` | complete | r | 5 | 0.1 | 0.6763 | 0.7106 | 0.7015 | +0.017 | 2.8%→0.2% | 441 | 0.29 | 0.56 | 199 |
| `r-outcome-grpo-s006-c1edfd88` | complete | r | 6 | 0.1 | 0.6763 | 0.7063 | 0.6980 | +0.014 | 2.8%→0.4% | 522 | 0.26 | 0.55 | 207 |
| `r-outcome-grpo-s003-5c71c4fa` | complete | r | 3 | 0.2 | 0.6763 | 0.7106 | 0.6981 | +0.021 | 2.8%→0.8% | 559 | 0.29 | 0.60 | 229 |
| `r-outcome-grpo-s004-a39ea510` | complete | r | 4 | 0.2 | 0.6763 | 0.7013 | 0.6952 | +0.012 | 2.8%→0.8% | 520 | 0.27 | 0.62 | 211 |
| `r-outcome-grpo-s005-1575d4ef` | complete | r | 5 | 0.2 | 0.6763 | 0.6994 | 0.6961 | +0.009 | 2.8%→0.7% | 517 | 0.27 | 0.60 | 216 |
| `r-outcome-grpo-s006-7bf684e9` | complete | r | 6 | 0.2 | 0.6763 | 0.7081 | 0.6950 | +0.014 | 2.8%→0.2% | 540 | 0.26 | 0.61 | 219 |

### `olmo3sft_grpo_long100`

Shared: student=Olmo-3-7B-Instruct-SFT@e1452fc, generation=vllm, batch_invariant=True, method=grpo, lr=2e-04, schedule=constant_with_warmup, warmup=5, updates=100, kl=0.05, group_size=8, rollout_temp=1, max_completion_tokens=512, lora=r16/a32.0, batch_items=32, primary_set=s, primary_metric=final_accuracy, items_sha=b4e060d6, split_lock=6147da9a.

| run_id | status | policy | seed | slate | initial | final | AULC | Δparsed* | unparse u0→end* | len end* | max letter* | grad groups* | min* |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `pp-outcome-grpo-s000-6ba9f721` | complete | pp | 0 | 16 | 0.6763 | 0.7856 | 0.7437 | +0.091 | 2.8%→0.1% | 433 | 0.25 | 0.50 | 351 |
| `pp-outcome-grpo-s000-bf8bf9f1` | complete | pp | 0 | 64 | 0.6763 | 0.7731 | 0.7328 | +0.079 | 2.8%→0.1% | 370 | 0.28 | 0.45 | 555 |
| `pp-outcome-grpo-s001-17076d77` | complete | pp | 1 | 64 | 0.6763 | 0.7625 | 0.7353 | +0.069 | 2.8%→0.2% | 618 | 0.27 | 0.49 | 568 |
| `pp-outcome-grpo-s001-67afa59e` | complete | pp | 1 | 16 | 0.6763 | 0.7819 | 0.7406 | +0.087 | 2.8%→0.1% | 116 | 0.28 | 0.42 | 335 |
| `pp-outcome-grpo-s002-6d6e2142` | complete | pp | 2 | 16 | 0.6763 | 0.7850 | 0.7445 | +0.092 | 2.8%→0.2% | 330 | 0.27 | 0.42 | 379 |
| `pp-outcome-grpo-s002-87dfeeba` | complete | pp | 2 | 64 | 0.6763 | 0.7756 | 0.7443 | +0.081 | 2.8%→0.1% | 343 | 0.27 | 0.49 | 544 |
| `pp-outcome-grpo-s003-3aa23901` | complete | pp | 3 | 64 | 0.6763 | 0.7800 | 0.7436 | +0.086 | 2.8%→0.1% | 241 | 0.27 | 0.42 | 552 |
| `pp-outcome-grpo-s003-c0ba13e0` | complete | pp | 3 | 16 | 0.6763 | 0.7644 | 0.7404 | +0.069 | 2.8%→0.0% | 208 | 0.27 | 0.49 | 272 |
| `r-outcome-grpo-s000-b13d73c3` | complete | r | 0 | 16 | 0.6763 | 0.7725 | 0.7316 | +0.078 | 2.8%→0.1% | 489 | 0.26 | 0.55 | 301 |
| `r-outcome-grpo-s001-5a9c3476` | complete | r | 1 | 16 | 0.6763 | 0.7350 | 0.7044 | +0.041 | 2.8%→0.2% | 512 | 0.28 | 0.70 | 338 |
| `r-outcome-grpo-s002-7e5d778a` | complete | r | 2 | 16 | 0.6763 | 0.7625 | 0.7357 | +0.068 | 2.8%→0.1% | 311 | 0.27 | 0.48 | 311 |
| `r-outcome-grpo-s003-7f982086` | complete | r | 3 | 16 | 0.6763 | 0.7669 | 0.7314 | +0.074 | 2.8%→0.4% | 573 | 0.26 | 0.47 | 293 |

### `olmo3sft_grpo_lr_sweep`

Shared: student=Olmo-3-7B-Instruct-SFT@e1452fc, generation=vllm, batch_invariant=False, method=grpo, schedule=constant_with_warmup, warmup=5, updates=40, kl=0, group_size=8, rollout_temp=1, max_completion_tokens=512, lora=r16/a32.0, batch_items=32, slate=16, primary_set=s, primary_metric=final_accuracy, items_sha=b4e060d6, split_lock=6147da9a.

| run_id | status | policy | seed | lr | initial | final | AULC | Δparsed* | unparse u0→end* | len end* | max letter* | grad groups* | min* |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `pp-outcome-grpo-s000-b36c7490` | complete | pp | 0 | 1e-04 | 0.6750 | 0.7444 | 0.7056 | +0.049 | 2.9%→0.1% | 556 | 0.30 | 0.50 | 131 |
| `pp-outcome-grpo-s000-58767a68` | complete | pp | 0 | 2e-04 | 0.6644 | 0.6950 | 0.7182 | +0.013 | 2.8%→0.1% | 278 | 0.51 | 0.19 | 105 |
| `pp-outcome-grpo-s000-e486543f` | complete | pp | 0 | 5e-05 | 0.6713 | 0.7119 | 0.6959 | +0.020 | 3.2%→0.2% | 411 | 0.28 | 0.67 | 136 |
| `r-outcome-grpo-s000-cf474849` | complete | r | 0 | 1e-04 | 0.6669 | 0.6388 | 0.6987 | -0.054 | 3.9%→0.1% | 9 | 0.49 | 0.09 | 66 |
| `r-outcome-grpo-s000-93c5f2fe` | complete | r | 0 | 2e-04 | 0.6806 | 0.7581 | 0.7138 | +0.056 | 3.1%→0.1% | 525 | 0.26 | 0.32 | 107 |
| `r-outcome-grpo-s000-342d740b` | complete | r | 0 | 5e-05 | 0.6725 | 0.7231 | 0.6939 | +0.028 | 3.2%→0.0% | 9 | 0.29 | 0.25 | 82 |

### `olmo3sft_grpo_pool_v2`

Shared: student=Olmo-3-7B-Instruct-SFT@e1452fc, generation=vllm, batch_invariant=True, method=grpo, lr=2e-04, schedule=constant_with_warmup, warmup=5, updates=100, kl=0.05, group_size=8, rollout_temp=1, max_completion_tokens=512, lora=r16/a32.0, batch_items=32, slate=16, primary_set=s, primary_metric=final_accuracy, items_sha=8a38e5a7, split_lock=4f468bd2.

| run_id | status | policy | seed | initial | final | AULC | Δparsed* | unparse u0→end* | len end* | max letter* | grad groups* | min* |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `pp-outcome-grpo-s000-52e021cf` | complete | pp | 0 | 0.6763 | 0.7538 | 0.7342 | +0.059 | 2.8%→0.1% | 609 | 0.29 | 0.61 | 522 |
| `pp-outcome-grpo-s001-21b66a9b` | complete | pp | 1 | 0.6763 | 0.7788 | 0.7414 | +0.084 | 2.8%→0.1% | 273 | 0.30 | 0.45 | 499 |
| `pp-outcome-grpo-s002-5c5d5074` | complete | pp | 2 | 0.6763 | 0.7775 | 0.7436 | +0.083 | 2.8%→0.1% | 350 | 0.28 | 0.43 | 482 |
| `pp-outcome-grpo-s003-d6e5babc` | complete | pp | 3 | 0.6763 | 0.7781 | 0.7389 | +0.084 | 2.8%→0.1% | 515 | 0.27 | 0.67 | 535 |
| `r-outcome-grpo-s000-33e9e8a0` | complete | r | 0 | 0.6763 | 0.7681 | 0.7382 | +0.075 | 2.8%→0.2% | 379 | 0.27 | 0.44 | 449 |
| `r-outcome-grpo-s001-a34a18ef` | complete | r | 1 | 0.6763 | 0.7600 | 0.7362 | +0.065 | 2.8%→0.1% | 367 | 0.28 | 0.48 | 437 |
| `r-outcome-grpo-s002-995cad70` | complete | r | 2 | 0.6763 | 0.7594 | 0.7240 | +0.064 | 2.8%→0.1% | 377 | 0.25 | 0.41 | 506 |
| `r-outcome-grpo-s003-234f4493` | complete | r | 3 | 0.6763 | 0.7544 | 0.7375 | +0.059 | 2.8%→0.0% | 472 | 0.27 | 0.51 | 500 |

### `olmo3sft_grpo_pool_v2_controls`

Shared: student=Olmo-3-7B-Instruct-SFT@e1452fc, generation=vllm, batch_invariant=True, method=grpo, lr=2e-04, schedule=constant_with_warmup, warmup=5, updates=100, kl=0.05, group_size=8, rollout_temp=1, max_completion_tokens=512, lora=r16/a32.0, batch_items=32, slate=16, primary_set=s, primary_metric=final_accuracy, items_sha=8a38e5a7, split_lock=4f468bd2.

| run_id | status | policy | seed | initial | final | AULC | Δparsed* | unparse u0→end* | len end* | max letter* | grad groups* | min* |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `l-outcome-grpo-s000-1f6c00dd` | complete | l | 0 | 0.6763 | 0.7588 | 0.7298 | +0.064 | 2.8%→0.1% | 475 | 0.28 | 0.44 | 698 |
| `l-outcome-grpo-s001-df22141c` | complete | l | 1 | 0.6763 | 0.7831 | 0.7342 | +0.091 | 2.8%→0.4% | 551 | 0.27 | 0.42 | 635 |
| `l-outcome-grpo-s002-6d8b1cc6` | complete | l | 2 | 0.6763 | 0.7650 | 0.7373 | +0.072 | 2.8%→0.2% | 540 | 0.26 | 0.44 | 665 |
| `l-outcome-grpo-s003-0c128f5a` | complete | l | 3 | 0.6763 | 0.7712 | 0.7376 | +0.076 | 2.8%→0.1% | 386 | 0.30 | 0.42 | 655 |
| `pp-outcome-grpo-s000-b4b417b1` | complete | pp | 0 | 0.6763 | 0.7881 | 0.7408 | +0.094 | 2.8%→0.2% | 369 | 0.29 | 0.33 | 627 |
| `pp-outcome-grpo-s001-437a939a` | complete | pp | 1 | 0.6763 | 0.7712 | 0.7251 | +0.076 | 2.8%→0.1% | 177 | 0.27 | 0.47 | 717 |
| `pp-outcome-grpo-s002-0f059a22` | complete | pp | 2 | 0.6763 | 0.7519 | 0.7301 | +0.058 | 2.8%→0.2% | 401 | 0.28 | 0.51 | 617 |
| `pp-outcome-grpo-s003-56ca7dec` | complete | pp | 3 | 0.6763 | 0.7719 | 0.7430 | +0.079 | 2.8%→0.3% | 625 | 0.28 | 0.46 | 662 |

### `olmo3sft_grpo_pool_v2_controls2`

Shared: student=Olmo-3-7B-Instruct-SFT@e1452fc, generation=vllm, batch_invariant=True, method=grpo, lr=2e-04, schedule=constant_with_warmup, warmup=5, updates=100, kl=0.05, group_size=8, rollout_temp=1, max_completion_tokens=512, lora=r16/a32.0, batch_items=32, slate=16, primary_set=s, primary_metric=final_accuracy, items_sha=8a38e5a7, split_lock=4f468bd2.

| run_id | status | policy | seed | initial | final | AULC | Δparsed* | unparse u0→end* | len end* | max letter* | grad groups* | min* |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `pp-outcome-grpo-s000-6c5a02f8` | complete | pp | 0 | 0.6763 | 0.7700 | 0.7463 | +0.075 | 2.8%→0.1% | 54 | 0.29 | 0.48 | 664 |
| `pp-outcome-grpo-s000-ba47e55d` | complete | pp | 0 | 0.6763 | 0.7619 | 0.7264 | +0.068 | 2.8%→0.2% | 522 | 0.27 | 0.53 | 739 |
| `pp-outcome-grpo-s001-3dfed927` | complete | pp | 1 | 0.6763 | 0.7706 | 0.7391 | +0.076 | 2.8%→0.1% | 427 | 0.29 | 0.41 | 709 |
| `pp-outcome-grpo-s001-729f683b` | complete | pp | 1 | 0.6763 | 0.7594 | 0.7411 | +0.066 | 2.8%→0.3% | 534 | 0.26 | 0.68 | 722 |
| `pp-outcome-grpo-s002-4a44475c` | complete | pp | 2 | 0.6763 | 0.7569 | 0.7359 | +0.062 | 2.8%→0.1% | 450 | 0.27 | 0.62 | 659 |
| `pp-outcome-grpo-s002-897453b3` | complete | pp | 2 | 0.6763 | 0.7656 | 0.7446 | +0.073 | 2.8%→0.3% | 520 | 0.27 | 0.61 | 646 |
| `pp-outcome-grpo-s003-491b55dd` | complete | pp | 3 | 0.6763 | 0.7731 | 0.7362 | +0.078 | 2.8%→0.0% | 18 | 0.31 | 0.28 | 635 |
| `pp-outcome-grpo-s003-ec039e68` | complete | pp | 3 | 0.6763 | 0.7781 | 0.7393 | +0.084 | 2.8%→0.1% | 467 | 0.26 | 0.69 | 700 |

### `olmo3sft_grpo_pool_v2_ppall`

Shared: student=Olmo-3-7B-Instruct-SFT@e1452fc, generation=vllm, batch_invariant=True, method=grpo, lr=2e-04, schedule=constant_with_warmup, warmup=5, updates=100, kl=0.05, group_size=8, rollout_temp=1, max_completion_tokens=512, lora=r16/a32.0, batch_items=32, slate=4096, primary_set=s, primary_metric=final_accuracy, items_sha=8a38e5a7, split_lock=4f468bd2.

| run_id | status | policy | seed | initial | final | AULC | Δparsed* | unparse u0→end* | len end* | max letter* | grad groups* | min* |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `pp-outcome-grpo-s000-994df89e` | complete | pp | 0 | 0.6763 | 0.7844 | 0.7434 | +0.091 | 2.8%→0.2% | 501 | 0.26 | 0.61 | 533 |
| `pp-outcome-grpo-s001-52bc6dc3` | complete | pp | 1 | 0.6763 | 0.7919 | 0.7474 | +0.097 | 2.8%→0.1% | 455 | 0.27 | 0.50 | 539 |
| `pp-outcome-grpo-s002-aa31916b` | complete | pp | 2 | 0.6763 | 0.7619 | 0.7300 | +0.068 | 2.8%→0.2% | 589 | 0.27 | 0.47 | 525 |
| `pp-outcome-grpo-s003-07ae6730` | complete | pp | 3 | 0.6763 | 0.7837 | 0.7447 | +0.092 | 2.8%→0.5% | 433 | 0.27 | 0.50 | 533 |

### `olmo3sft_grpo_pt16`

Shared: student=Olmo-3-7B-Instruct-SFT@e1452fc, generation=vllm, batch_invariant=False, method=grpo, lr=2e-05, schedule=constant_with_warmup, warmup=5, updates=40, kl=0, group_size=8, rollout_temp=1, max_completion_tokens=512, lora=r16/a32.0, batch_items=32, slate=16, primary_set=s, primary_metric=final_accuracy, items_sha=b4e060d6, split_lock=6147da9a.

| run_id | status | policy | seed | initial | final | AULC | Δparsed* | unparse u0→end* | len end* | max letter* | grad groups* | min* |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `pp-outcome-grpo-s000-2dbc997d` | complete | pp | 0 | 0.6725 | 0.6994 | 0.6825 | +0.007 | 3.3%→0.4% | 404 | 0.28 | 0.79 | 154 |
| `pp-outcome-grpo-s001-4bdc9c53` | complete | pp | 1 | 0.6737 | 0.6919 | 0.6857 | +0.001 | 2.8%→0.3% | 439 | 0.28 | 0.77 | 151 |
| `pp-outcome-grpo-s002-63fa6406` | complete | pp | 2 | 0.6706 | 0.6881 | 0.6833 | -0.002 | 3.1%→0.3% | 405 | 0.28 | 0.82 | 152 |
| `pt-outcome-grpo-s000-3783a148` | complete | pt | 0 | 0.6725 | 0.6913 | 0.6822 | -0.002 | 3.3%→0.3% | 356 | 0.27 | 0.86 | 338 |
| `pt-outcome-grpo-s001-269b78a1` | complete | pt | 1 | 0.6737 | 0.6956 | 0.6833 | +0.005 | 2.8%→0.3% | 428 | 0.27 | 0.86 | 343 |
| `pt-outcome-grpo-s002-6ad8117e` | complete | pt | 2 | 0.6706 | 0.6944 | 0.6830 | +0.005 | 3.1%→0.3% | 405 | 0.27 | 0.81 | 321 |
| `r-outcome-grpo-s000-c717e145` | complete | r | 0 | 0.6725 | 0.6875 | 0.6800 | -0.006 | 3.3%→0.3% | 393 | 0.28 | 0.58 | 133 |
| `r-outcome-grpo-s001-830dfea6` | complete | r | 1 | 0.6737 | 0.6887 | 0.6816 | -0.003 | 2.8%→0.2% | 369 | 0.27 | 0.57 | 133 |
| `r-outcome-grpo-s002-a6f256db` | complete | r | 2 | 0.6706 | 0.6906 | 0.6840 | -0.000 | 3.1%→0.1% | 343 | 0.27 | 0.53 | 129 |

### `olmo3sft_grpo_short40`

Shared: student=Olmo-3-7B-Instruct-SFT@e1452fc, generation=vllm, batch_invariant=False, method=grpo, lr=2e-05, schedule=constant_with_warmup, warmup=5, updates=40, kl=0, group_size=8, rollout_temp=1, max_completion_tokens=512, lora=r16/a32.0, batch_items=32, slate=64, primary_set=d, primary_metric=aulc, items_sha=d3651289, split_lock=3b17766d.

| run_id | status | policy | seed | initial | final | AULC | Δparsed* | unparse u0→end* | len end* | max letter* | grad groups* | min* |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `pp-outcome-grpo-s000-b557ed52` | complete | pp | 0 | 0.7350 | 0.7850 | 0.7431 | +0.027 | 3.0%→0.0% | 345 | 0.28 | 0.66 | 96 |
| `pp-outcome-grpo-s001-8efc271c` | complete | pp | 1 | 0.7300 | 0.8000 | 0.7481 | +0.044 | 3.5%→0.0% | 366 | 0.28 | 0.62 | 61 |
| `pp-outcome-grpo-s002-618fea5d` | complete | pp | 2 | 0.7150 | 0.7800 | 0.7472 | +0.043 | 3.5%→0.5% | 406 | 0.29 | 0.63 | 106 |
| `r-outcome-grpo-s000-65eef42d` | complete | r | 0 | 0.7350 | 0.7750 | 0.7438 | +0.021 | 3.0%→0.5% | 395 | 0.28 | 0.50 | 49 |
| `r-outcome-grpo-s001-45f7bb14` | complete | r | 1 | 0.7300 | 0.7800 | 0.7481 | +0.024 | 3.5%→0.0% | 411 | 0.27 | 0.52 | 60 |
| `r-outcome-grpo-s002-e4aaa5ab` | complete | r | 2 | 0.7450 | 0.7500 | 0.7503 | -0.026 | 4.5%→0.5% | 417 | 0.28 | 0.53 | 89 |

### `olmo3sft_grpo_short40_v2`

Shared: student=Olmo-3-7B-Instruct-SFT@e1452fc, generation=vllm, batch_invariant=False, method=grpo, lr=2e-05, schedule=constant_with_warmup, warmup=5, updates=40, kl=0, group_size=8, rollout_temp=1, max_completion_tokens=512, lora=r16/a32.0, batch_items=32, slate=64, primary_set=s, primary_metric=final_accuracy, items_sha=b4e060d6, split_lock=6147da9a.

| run_id | status | policy | seed | initial | final | AULC | Δparsed* | unparse u0→end* | len end* | max letter* | grad groups* | min* |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `pp-outcome-grpo-s000-aad294ce` | complete | pp | 0 | 0.6725 | 0.6931 | 0.6806 | +0.000 | 3.3%→0.4% | 448 | 0.27 | 0.78 | 158 |
| `pp-outcome-grpo-s001-a53177c3` | complete | pp | 1 | 0.6737 | 0.6919 | 0.6833 | +0.000 | 2.8%→0.2% | 340 | 0.27 | 0.82 | 155 |
| `pp-outcome-grpo-s002-7c0cc154` | complete | pp | 2 | 0.6706 | 0.6881 | 0.6801 | -0.001 | 3.1%→0.4% | 404 | 0.27 | 0.79 | 157 |
| `r-outcome-grpo-s000-71fd0302` | complete | r | 0 | 0.6800 | 0.6887 | 0.6825 | -0.011 | 3.1%→0.3% | 384 | 0.28 | 0.59 | 139 |
| `r-outcome-grpo-s001-de459d9f` | complete | r | 1 | 0.6675 | 0.6937 | 0.6852 | +0.005 | 3.2%→0.1% | 333 | 0.27 | 0.53 | 135 |
| `r-outcome-grpo-s002-4ef49185` | complete | r | 2 | 0.6775 | 0.6906 | 0.6808 | -0.005 | 2.9%→0.3% | 409 | 0.27 | 0.57 | 139 |

### `olmo3sft_grpo_stability`

Shared: student=Olmo-3-7B-Instruct-SFT@e1452fc, generation=vllm, batch_invariant=True, method=grpo, warmup=5, updates=40, group_size=8, rollout_temp=1, max_completion_tokens=512, lora=r16/a32.0, batch_items=32, slate=16, primary_set=s, primary_metric=final_accuracy, items_sha=b4e060d6, split_lock=6147da9a.

| run_id | status | policy | seed | lr | schedule | kl | initial | final | AULC | Δparsed* | unparse u0→end* | len end* | max letter* | grad groups* | min* |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `r-outcome-grpo-s000-c9a7a9f5` | complete | r | 0 | 1e-04 | constant_with_warmup | 0 | 0.6763 | 0.7475 | 0.6996 | +0.055 | 2.8%→0.4% | 609 | 0.27 | 0.42 | 162 |
| `r-outcome-grpo-s000-5911b95a` | complete | r | 0 | 1e-04 | constant_with_warmup | 0.05 | 0.6763 | 0.7031 | 0.6953 | +0.009 | 2.8%→0.2% | 512 | 0.26 | 0.48 | 199 |
| `r-outcome-grpo-s000-096ee418` | complete | r | 0 | 1e-04 | cosine | 0 | 0.6763 | 0.7006 | 0.6928 | +0.005 | 2.8%→0.0% | 340 | 0.27 | 0.42 | 160 |
| `r-outcome-grpo-s000-575b76a2` | complete | r | 0 | 2e-04 | constant_with_warmup | 0 | 0.6763 | 0.7525 | 0.7183 | +0.059 | 2.8%→0.2% | 299 | 0.34 | 0.26 | 139 |
| `r-outcome-grpo-s000-354a61dc` | complete | r | 0 | 2e-04 | constant_with_warmup | 0.05 | 0.6763 | 0.7294 | 0.7018 | +0.035 | 2.8%→0.1% | 546 | 0.27 | 0.47 | 199 |
| `r-outcome-grpo-s000-7c3d3c26` | complete | r | 0 | 2e-04 | cosine | 0 | 0.6763 | 0.7544 | 0.7229 | +0.059 | 2.8%→0.0% | 148 | 0.28 | 0.23 | 109 |

### `olmo3sft_grpo_timing`

Shared: student=Olmo-3-7B-Instruct-SFT@e1452fc, generation=transformers, batch_invariant=False, method=grpo, lr=2e-05, schedule=constant_with_warmup, warmup=5, updates=2, kl=0, group_size=8, rollout_temp=1, max_completion_tokens=512, lora=r16/a32.0, batch_items=32, slate=64, primary_set=d, primary_metric=aulc, items_sha=d3651289, split_lock=3b17766d.

| run_id | status | policy | seed | initial | final | AULC | Δparsed* | unparse u0→end* | len end* | max letter* | grad groups* | min* |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `pp-outcome-grpo-s000-d8bd7419` | complete | pp | 0 | 0.7250 | 0.7300 | 0.7312 | +0.005 | 3.0%→3.0% | 490 | 0.26 | 0.88 | 22 |

### `olmo3sft_grpo_timing_vllm`

Shared: student=Olmo-3-7B-Instruct-SFT@e1452fc, generation=vllm, batch_invariant=False, method=grpo, lr=2e-05, schedule=constant_with_warmup, warmup=5, updates=2, kl=0, group_size=8, rollout_temp=1, max_completion_tokens=512, lora=r16/a32.0, batch_items=32, slate=64, primary_set=d, primary_metric=aulc, items_sha=d3651289, split_lock=3b17766d.

| run_id | status | policy | seed | initial | final | AULC | Δparsed* | unparse u0→end* | len end* | max letter* | grad groups* | min* |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `pp-outcome-grpo-s000-3d40d6e4` | complete | pp | 0 | 0.7350 | 0.7600 | 0.7388 | +0.022 | 3.0%→2.5% | 499 | 0.26 | 0.75 | 6 |

### `olmo3sft_grpo_tracker_theta0`

Shared: student=Olmo-3-7B-Instruct-SFT@e1452fc, generation=vllm, batch_invariant=True, method=grpo, lr=2e-04, schedule=constant_with_warmup, warmup=5, updates=40, kl=0.05, group_size=8, rollout_temp=1, max_completion_tokens=512, lora=r16/a32.0, batch_items=32, slate=16, primary_set=s, primary_metric=final_accuracy, items_sha=b4e060d6, split_lock=6147da9a.

| run_id | status | policy | seed | initial | final | AULC | Δparsed* | unparse u0→end* | len end* | max letter* | grad groups* | min* |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `pp-outcome-grpo-s000-f3a128bd` | complete | pp | 0 | 0.6763 | 0.7519 | 0.7103 | +0.057 | 2.8%→0.0% | 281 | 0.27 | 0.63 | 222 |
| `pp-outcome-grpo-s001-dacd63a8` | complete | pp | 1 | 0.6763 | 0.7381 | 0.7088 | +0.046 | 2.8%→0.5% | 424 | 0.26 | 0.69 | 217 |
| `pp-outcome-grpo-s002-5d539ba2` | complete | pp | 2 | 0.6763 | 0.7344 | 0.7121 | +0.039 | 2.8%→0.0% | 431 | 0.29 | 0.66 | 199 |
| `pp-outcome-grpo-s003-121d99ad` | complete | pp | 3 | 0.6763 | 0.7456 | 0.7102 | +0.054 | 2.8%→0.5% | 300 | 0.29 | 0.71 | 217 |

### `olmo3sft_hint_dev`

Shared: student=Olmo-3-7B-Instruct-SFT@e1452fc, generation=vllm, batch_invariant=True, method=grpo, lr=2e-04, schedule=constant_with_warmup, warmup=5, updates=40, kl=0.05, group_size=8, rollout_temp=1, max_completion_tokens=512, lora=r16/a32.0, batch_items=32, slate=16, primary_set=s, primary_metric=final_accuracy, items_sha=8a38e5a7, split_lock=4f468bd2.

| run_id | status | policy | seed | initial | final | AULC | Δparsed* | unparse u0→end* | len end* | max letter* | grad groups* | min* |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `pp-outcome-grpo-s000-696e0c23` | complete | pp | 0 | 0.6763 | 0.7506 | 0.7135 | +0.059 | 2.8%→0.5% | 647 | 0.27 | 0.78 | 176 |
| `pp-outcome-grpo-s001-852daf52` | complete | pp | 1 | 0.6763 | 0.7350 | 0.7069 | +0.042 | 2.8%→0.3% | 503 | 0.29 | 0.66 | 270 |
| `pp-outcome-grpo-s002-adccf682` | complete | pp | 2 | 0.6763 | 0.7538 | 0.7141 | +0.058 | 2.8%→0.0% | 111 | 0.29 | 0.72 | 258 |
| `pp-outcome-grpo-s003-c7bcc8ce` | complete | pp | 3 | 0.6763 | 0.7319 | 0.7121 | +0.039 | 2.8%→0.3% | 371 | 0.30 | 0.79 | 277 |

### `olmo3sft_hint_long`

Shared: student=Olmo-3-7B-Instruct-SFT@e1452fc, generation=vllm, batch_invariant=True, method=grpo, lr=2e-04, schedule=constant_with_warmup, warmup=5, updates=100, kl=0.05, group_size=8, rollout_temp=1, max_completion_tokens=512, lora=r16/a32.0, batch_items=32, slate=16, primary_set=s, primary_metric=final_accuracy, items_sha=8a38e5a7, split_lock=4f468bd2.

| run_id | status | policy | seed | initial | final | AULC | Δparsed* | unparse u0→end* | len end* | max letter* | grad groups* | min* |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `pp-outcome-grpo-s000-fa3047a4` | complete | pp | 0 | 0.6763 | 0.7856 | 0.7369 | +0.090 | 2.8%→0.0% | 208 | 0.28 | 0.54 | 679 |
| `pp-outcome-grpo-s001-3c932f5c` | complete | pp | 1 | 0.6763 | 0.7731 | 0.7248 | +0.079 | 2.8%→0.1% | 447 | 0.27 | 0.63 | 681 |
| `pp-outcome-grpo-s002-bbb02b06` | complete | pp | 2 | 0.6763 | 0.7887 | 0.7424 | +0.093 | 2.8%→0.0% | 439 | 0.26 | 0.59 | 657 |
| `pp-outcome-grpo-s003-eb686117` | complete | pp | 3 | 0.6763 | 0.7756 | 0.7461 | +0.080 | 2.8%→0.0% | 532 | 0.30 | 0.58 | 616 |

### `olmo3sft_hint_pilot`

Shared: student=Olmo-3-7B-Instruct-SFT@e1452fc, generation=vllm, batch_invariant=True, method=grpo, lr=2e-04, schedule=constant_with_warmup, warmup=5, updates=20, kl=0.05, group_size=8, rollout_temp=1, max_completion_tokens=512, lora=r16/a32.0, batch_items=32, slate=16, primary_set=s, primary_metric=final_accuracy, items_sha=8a38e5a7, split_lock=4f468bd2.

| run_id | status | policy | seed | initial | final | AULC | Δparsed* | unparse u0→end* | len end* | max letter* | grad groups* | min* |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `pp-outcome-grpo-s000-5dd0919c` | complete | pp | 0 | 0.6763 | 0.7250 | 0.6987 | +0.031 | 2.8%→0.2% | 526 | 0.27 | 0.82 | 128 |

### `olmo3sft_hybrid_dev`

Shared: student=Olmo-3-7B-Instruct-SFT@e1452fc, generation=vllm, batch_invariant=True, method=grpo_feedback, lr=2e-04, schedule=constant_with_warmup, warmup=5, updates=40, kl=0.05, group_size=8, rollout_temp=1, max_completion_tokens=512, lora=r16/a32.0, batch_items=32, slate=16, primary_set=s, primary_metric=final_accuracy, items_sha=8a38e5a7, split_lock=4f468bd2.

| run_id | status | policy | seed | initial | final | AULC | Δparsed* | unparse u0→end* | len end* | max letter* | grad groups* | min* |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `pp-f1-grpo_feedback-s000-d5d8df47` | complete | pp | 0 | 0.6763 | 0.7362 | 0.7095 | +0.044 | 2.8%→0.4% | 535 | 0.27 | 0.68 | 517 |
| `pp-f2-grpo_feedback-s000-668fc970` | complete | pp | 0 | 0.6763 | 0.7306 | 0.7115 | +0.036 | 2.8%→0.1% | 575 | 0.27 | 0.70 | 507 |
| `pp-f4-grpo_feedback-s000-a8aad824` | complete | pp | 0 | 0.6763 | 0.7475 | 0.7084 | +0.054 | 2.8%→0.2% | 585 | 0.27 | 0.69 | 306 |
| `pp-f1-grpo_feedback-s001-188b74ba` | complete | pp | 1 | 0.6763 | 0.7531 | 0.7136 | +0.062 | 2.8%→0.6% | 661 | 0.27 | 0.66 | 520 |
| `pp-f2-grpo_feedback-s001-10a1c432` | complete | pp | 1 | 0.6763 | 0.7481 | 0.7093 | +0.055 | 2.8%→0.3% | 592 | 0.26 | 0.70 | 517 |
| `pp-f4-grpo_feedback-s001-c4736cf2` | complete | pp | 1 | 0.6763 | 0.7338 | 0.7125 | +0.050 | 2.8%→1.6% | 628 | 0.28 | 0.73 | 537 |
| `pp-f1-grpo_feedback-s002-093bcc0e` | complete | pp | 2 | 0.6763 | 0.7456 | 0.7076 | +0.052 | 2.8%→0.2% | 467 | 0.30 | 0.71 | 499 |
| `pp-f2-grpo_feedback-s002-43b19249` | complete | pp | 2 | 0.6763 | 0.7400 | 0.7118 | +0.047 | 2.8%→0.3% | 562 | 0.28 | 0.75 | 523 |
| `pp-f4-grpo_feedback-s002-d03001a6` | complete | pp | 2 | 0.6763 | 0.7438 | 0.7069 | +0.050 | 2.8%→0.2% | 483 | 0.28 | 0.77 | 555 |

### `olmo3sft_hybrid_pilot2`

Shared: student=Olmo-3-7B-Instruct-SFT@e1452fc, generation=vllm, batch_invariant=True, method=grpo_feedback, lr=2e-04, schedule=constant_with_warmup, warmup=5, updates=20, kl=0.05, group_size=8, rollout_temp=1, max_completion_tokens=512, lora=r16/a32.0, batch_items=32, slate=16, primary_set=s, primary_metric=final_accuracy, items_sha=8a38e5a7, split_lock=4f468bd2.

| run_id | status | policy | seed | initial | final | AULC | Δparsed* | unparse u0→end* | len end* | max letter* | grad groups* | min* |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `pp-f4-grpo_feedback-s000-1f3456f8` | complete | pp | 0 | 0.6763 | 0.7144 | 0.6905 | +0.021 | 2.8%→0.2% | 638 | 0.28 | 0.77 | 235 |
| `pp-f4-grpo_feedback-s000-d8655ff6` | complete | pp | 0 | 0.6763 | 0.6875 | 0.6820 | -0.005 | 2.8%→0.4% | 559 | 0.28 | 0.87 | 252 |

<!-- END GENERATED -->
