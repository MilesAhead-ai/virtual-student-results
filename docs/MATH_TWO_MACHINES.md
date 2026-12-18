# Math line: splitting the work between two machines (from 2026-12-18)

The owner agreed (2026-12-18) that Qiang Zhou's second machine takes two jobs that do not overlap with the
main machine's next step.

| machine | hardware | role |
|---|---|---|
| **main** | 8 × A100 40 GB (this repo's working copy) | the selection study's pool and panel; the rewrites; publishing |
| **p4de** | 8 × A100 80 GB (Qiang Zhou) | two learning checks that need more memory or are independent |

## Jobs

| job | machine | status |
|---|---|---|
| M1. Longer outcome GRPO on OLMo-3-SFT: R, reference settings, **55 updates** (1,760 picks, no repeats), seeds 0–1; pass if the mean S+D accuracy over u45/u50/u55 minus u0 is ≥ +0.05 on both seeds, with unparseable not up | main | running since 2026-12-18 05:03 |
| M2. A larger pool at the student's level: NuminaMath-1.5 (Apache-2.0) items with an AMC choice or an integer 0–999 answer, deduplicated against all 2,324 real items and S/D, checked for overlap with OLMo-3's SFT data; then the 13-member panel on about 3,000 of them | main | started |
| M3. Style-matched rewrites of the official solutions (`scripts/rewrite_math_solutions.py`, Sonnet 5.5, P items only) → `data/processed/math_v0/rewrite_targets.jsonl` for P1 | main | running; about $35 (above the $10–20 first estimate) |
| M4. About 600 newly written problems as the held-out test set | main | after a dev effect |
| **P1. Learning check on Olmo-3-7B-Instruct** (OLMo family, not in the panel): R only, reference settings, 2 seeds, a longer token cap with 8k context, 20 updates; same window rule (mean S+D over u10/u15/u20 minus u0 ≥ +0.05 on every seed, unparseable not up) | p4de | to start |
| **P2. Solution SFT on the style-matched rewrites** (M3): OLMo-3-SFT, `training.method sft`, `feedback.condition solution`, `solution_file rewrite_targets.jsonl`, **`training.sft_normalization batch_tokens`**, lr 2e-4 (D2's stable setting; add 5e-5 if there is room), R order, seeds 0–1, 20 updates; same window rule | p4de | waits for M3 |

## What p4de needs

- **Code:** `MilesAhead-ai/virtual-student` main at or after the commit that adds this file. Work on a branch
  `p4de/<topic>`. Do not change shared code on that branch without telling the main machine; merges go
  through main.
- **Data (not on GitHub, MAA-derived): copy machine to machine** (scp or S3). Check these hashes on arrival:

  | file | sha256 |
  |---|---|
  | `data/processed/math_v0/items.parquet` | `73842c581919dd95…` |
  | `data/processed/math_v0/item_difficulties.parquet` (calibration `math-v0-p13`) | `51f5509c623b4933…` |
  | `data/processed/math_v0/panel_abilities.parquet` | `f15e002dab32725f…` |
  | `data/splits/math_v0_dev.json` | `6a00dbc5f4052c7a…` |
  | `data/locks/math_v0/splits_v1.json` (lock body hash `f1bcc6d9ac755362…`) | `1ad8638c162ebcef…` |
  | `data/processed/math_v0/rewrite_targets.jsonl` (P2) | in `results/math_solutions/rewrite_report.json` once M3 finishes |

  The model weights come from Hugging Face at the pinned revisions in the configs.
- **Configs:** start from `scripts/make_math_configs.py` (R arm) and change only what the job needs.
  - **P1:** `student.model_id allenai/Olmo-3-7B-Instruct`, revision `6e5971d9eba42665f5bd5a0fcf047f299ce1dccc`;
    `student.max_context_tokens` 8192; `grpo` / `evaluation` `max_completion_tokens` (the cap);
    `tracker.theta_initial +1.12` (its MAP θ on `math-v0-p13`, MATH_SCREEN.md); `chat_template_hash` of
    that model.
  - **P2:** the `d2_own_lr2e4` configs in `artifacts/olmo3sft_math_v0_sol/configs` with `solution_file` changed.
  - **Experiment ids** end in `_p4de` (e.g. `olmo3inst_math_v0_lr_p4de`, `olmo3sft_math_v0_rw_p4de`), so run
    directories, caches and adapter names cannot collide with the main machine's.
- **Facts for P1's token cap** (screen, greedy, OLMo-3-Instruct):
  - accuracy within 1k / 2k / 4k / 8k tokens: 0.208 / 0.380 / 0.559 / 0.691;
  - median 2,679 tokens; 20% cut at 8k.

  So a 4,096 cap keeps about 0.56, and 6,144–8,192 keeps nearly all of its accuracy, at two to three times
  the rollout cost. One prompt in the bank is 2,652 tokens, so cap + 2,652 must fit in the context
  (`student.max_context_tokens` and the vLLM `--max-model-len`). `scripts/start_vllm.sh` hard-codes 4,096,
  so P1 needs a local change there or a flag.
- **Lessons that apply:**
  - **SFT normalisation:** use `batch_tokens` for SFT. `per_example` made 3-token targets dominate (FINDINGS #74).
  - **Context check:** check every prompt plus the cap against the context before launch (step 2b′).
  - **OLMo-3 on vLLM:** it needs the yarn rope override (`start_vllm.sh` olmo3sft case; `math_screen.py --olmo3-rope`).
  - **Shared GPUs:** two trainers on one 40 GB GPU ran out of memory with 2,048-token rollouts. 80 GB is more
    forgiving, but watch it.
  - **Killing processes:** kill by port or pid, never with `pkill -f` patterns, which also kill your own shell (CLAUDE.md).

## Recording and publishing

- Each p4de run gets a registry row marked **"machine: p4de"**, its own PLAN_MATH line, and, if it decides
  something, a FINDINGS entry.
- Run-level summaries go under `results/<experiment>/` on the `p4de/` branch.
- **Publishing stays on the main machine.** After a p4de branch is merged into main there,
  `scripts/publish_results.sh` runs as usual. Nobody commits to the public mirror by hand.
