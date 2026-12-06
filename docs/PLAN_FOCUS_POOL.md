# Plan: more practice items for boundaries and transitions (pool v3)

Written 2026-12-04. **Why:** distillation and plain GRPO both plateau at about 0.55–0.56 on the same 640
items per skill (FINDINGS #55). To tell whether distillation raises the end point, and not only the
speed, training needs fresh items. Owner decisions (2026-12-04):
- grow each skill to **about 2,500 items**;
- calibrate new items with the **8 small-model panel only** (no API members);
- dedup against the **evaluation sets only** (S, E1, E2, D).

## Status

| step | status | record |
|---|---|---|
| 0. Smoke (5 items) | done 12-04: 5/5 verified, about $0.06 per item | `data/raw/pool_v3/F0smoke/` |
| 1. Generate + verify | done 12-04: 4,855 generated in about 1.5 h, **$201**; 39 failed the key check | `data/raw/pool_v3/F1/` |
| 2. Dedup vs evaluation sets, select | done 12-04: 413 twins of S/E1/E2/D dropped, **4,403 kept**: boundaries 2,027, transitions 2,376, about 400–485 per level. With the existing items: boundaries about 2,960, transitions about 3,080 | `results/pool_v3/f1_selection_report.json`, `scripts/select_focus_pool.py` |
| 3. Panel: 8 Ollama models × 3 passes on GPU (Qwen vLLM servers stopped) | done 12-05 02:43 UTC (about 19 h). Three chunks failed their first attempt (24–74% unparseable) and were re-run clean; no failed chunks remain | `data/raw/pool_v3/F1/eval_r{1,2,3}` |
| 4. Calibrate (small-8 joint fit with the existing pool), import as pool v3 | done 12-05: `pool-v3-small8`, all converged; old items r = 0.996 vs pool-v2-small8; 6 empty-choice items dropped (4,397 new) | `configs/pool_v3_small8.dev.yaml`, `data/processed/pool_v3_small8` |
| 5. Experiment: distillation vs plain GRPO with the larger pool | done 12-06 (FINDINGS #56): more items did not lift the plateau; distillation's lead is early only | `DEV_RUN18_POOL_V3.md` |

## Step 1: generation

- **Script:** `scripts/run_focus_stream.sh`, a copy of the E2 stream: Claude Opus 5.5, standard prompt
  (PROMPT_VERSION 6), D1–D5 evenly, keys balanced, blind key check by Sonnet 5.5 (2 samples). This is
  the same verification as the existing standard items of these skills.
- **Topics:** topics of every earlier batch, the bank and E2 are avoided in the prompt.
- **Streams:** 6 per skill, on disjoint subject areas.
  - boundaries: 75 per level per stream, 2,250 in all;
  - transitions: 87 per level per stream, 2,610 in all;
  - about 4,860 generated.
- **Cost:** each stream is capped at $30 for generation and $8 for verification (hard cap $456);
  expected about $265.

Subject areas:
1. biology, ecology, zoology, botany
2. physics, chemistry, astronomy, earth science
3. history, archaeology, anthropology
4. literature, poetry, theater, visual art, music
5. economics, psychology, sociology, linguistics
6. technology, engineering, medicine, architecture

## Step 2: selection

- Keep items whose key the verifier agrees with.
- Drop topic twins against S, E1, E2 and D: bge-small cosine ≥ 0.88, the confirmatory-v1 definition.
- Twins among training items are allowed (owner decision).

## Step 3: panel

The 8 panel-v1 Ollama members × 3 passes, on GPU, with `scripts/rescore_with_canary.py` (restarts and
canaries; FINDINGS on silent failures). The 4 Qwen full-mode vLLM servers are paused for this.
