# Pre-registration: random vs single-model rating vs panel difficulty with a weaker student (confirmatory FC)

**Status: FROZEN 2026-12-12**, signed off by the owner (72 seeds per arm, E2 reused, as drafted). Frozen
configs and hashes: `configs/confirmatory/fc/FROZEN.json`; git tag `confirmatory-fc-frozen`. No Falcon3 run
had read E2 before this point, and no `data/locks/pool_v3_fc/access_log.jsonl` existed.

## 1. Question

With a weaker student (Falcon3-3B-Instruct), does the targeting rule of PanelProbe speed up learning?
The rule picks items whose predicted success is near 0.5. The question is asked for two difficulty
estimates, and for how they compare with each other:
- **R:** random choice, the reference.
- **PJ:** a single strong model's rating of each item. Claude Opus 5.5 is asked what share of SAT test
  takers would answer it correctly.
- **PP16:** the panel's calibrated difficulty, from 8 small open models, a joint IRT fit and 3 passes.

Development evidence comes from DEV_RUN21 (FINDINGS #67, #70). It used pool v3 and was evaluated on S,
never on E2. Seeds 0–11, S accuracy, scored with parser v3:

| | u10 | u20 | u30 | u40 |
|---|---|---|---|---|
| R | 0.607 | 0.644 | 0.672 | 0.692 |
| PJ | 0.618 | 0.678 | 0.680 | 0.678 |
| PP16 | 0.625 | 0.687 | 0.699 | 0.700 |
| PP16 − R | +0.018 | **+0.042** [+0.029, +0.055], 12/12 | +0.027 | +0.008 n.s. |
| PJ − R | +0.011 | **+0.034** [+0.018, +0.050], 12/12 | +0.009 | −0.014 |
| PP16 − PJ | +0.007 | **+0.008** [−0.005, +0.021], 9/12 | +0.019 | +0.022 |

The arms differ mainly in how fast the student learns, not where it ends. **Update 20 was chosen as the
primary checkpoint after seeing these development curves.** That is stated here, and it is why this
study is needed.

## 2. Hypotheses

All three are measured as E2 accuracy at **update 20**, all 600 items, parser `answer-line-v3`. The
estimand is the mean over seeds of the paired difference.

- **H1 (primary): PP16 − PJ > 0.** The panel's difficulty speeds learning more than the single-model
  rating.
- **H2: PP16 − R > 0.**
- **H3: PJ − R > 0.**

**Secondary, not decisive:**
- the item bootstrap of H1;
- H1–H3 at update 40, the end of training.

**Exploratory, no confirmatory claim:**
- S accuracy at u20;
- per skill;
- accuracy among parseable answers;
- answer length;
- gradient-bearing groups;
- panel b of the items each arm selected, by quarter.

## 3. Design

| component | value |
|---|---|
| Student | `tiiuae/Falcon3-3B-Instruct` @ `411bb94318f94f7a5735b77109f456b1e74b42a1` (screen round 3) |
| Data | pool v3 + held-out E2 (§3.1). Data root `data/processed/pool_v3_fc` for every arm; both difficulty tables are in one `item_difficulties.parquet`. Split file `data/splits/pool_v3_fc.json` = `pool_v3_dev.json` + E2 |
| Training pool | P (20,467) and P+ (640), unchanged from development |
| Arms | **R** (random); **PP16** (calibration `pool-v3-small8`); **PJ** (the same rule on Opus 5.5's rating, quantile-mapped per skill onto the P + P+ panel b distribution; calibration `pool-v3-opus55q`) |
| Seeds | root seeds **300–371** (72) for every arm, paired by seed; none used in development (0–11) |
| Training | identical to DEV_RUN21 Falcon3: outcome-only Dr. GRPO, 8 rollouts, LoRA, lr 2e-4, KL 0.05, θ₀ −0.5, 32 items per update, **40 updates** |
| Selection | slate 16, target success 0.5; the tracker uses the arm's own difficulty |
| Evaluation | greedy, every 5 updates, batch-invariant vLLM; dense sets E2 (primary) and S |
| Prompt / parser | `prompts/student_answer.txt`; `answer-line-v3` (strips `*`/`_` from the answer line, FINDINGS #59) |
| Configs | `configs/confirmatory/fc/{r,pp16,pj}_s300…371.yaml` (216), written by `scripts/make_confirmatory_fc_configs.py` from the DEV_RUN21 configs; only the fields this section fixes are changed |

### 3.1 The held-out set E2 (reused)

E2 is the 600-item set built for confirmatory DC (PREREGISTRATION_CONFIRMATORY_DC §3.1). It has 60
items per skill, Opus 5.5 generated them, and both blind verifiers agreed with every key.

- **Earlier use.** DC and NB evaluated OLMo-3 runs on it. No development decision in this project was
  tuned on E2, and no Falcon3 run has read it.
- **Near-duplicate check.** E2 was deduplicated against pool v2. Pool v3 adds 4,397 items, so E2 was
  checked again against them, with the same definition: passage + question cosine ≥ 0.88 with
  bge-small-en-v1.5 @ 5c38ec7c (`scripts/check_e2_vs_pool_v3.py`).
  - **0 twins.** The largest similarity is 0.8795.
  - All 600 items are used.
  - Report: `data/raw/heldout_e2/e2_items_v3.report.json`.

### 3.2 The two difficulty tables

- **Panel b `pool-v3-small8`.** It was rebuilt in the FC data root and is identical to development on
  all 24,213 rows (hash in §7). E2 has no panel responses and needs none.
- **PJ `pool-v3-opus55q`.** It comes from the ratings file `data/raw/difficulty_ratings/opus55_v3.jsonl`
  (prompt `difficulty-rating-v1`, FINDINGS #26, #70). 69 refused items take the skill median. The mapping
  uses `scripts/build_rating_calibration.py`. PJ therefore has exactly PP16's distribution per skill;
  only the order differs. The table is identical to development (24,004 rows).

## 4. Analysis plan

The analysis is `scripts/confirmatory_fc_analysis.py`, adapted from `confirmatory_dc_analysis.py` and
committed before any run. A dry run on the DEV_RUN21 runs, with S standing in for E2, reproduced
§1 exactly: H1 +0.0082, H2 +0.0421, H3 +0.0339.

1. For each seed s and hypothesis, d_s = E2 accuracy(arm A, s, u20) − E2 accuracy(arm B, s, u20).
2. Test {d_s} with a two-sided one-sample t-test, α 0.05, and report the mean, t-interval and p.
   - Holm is applied across H1–H3.
   - A hypothesis is supported if its interval lies above 0 and its Holm p < 0.05.
3. Secondary: the item bootstrap of H1 with seeds fixed, and H1–H3 at u40 without Holm.
4. **No interim look at E2.** Monitoring uses only S, training signals and run health. E2 is read once,
   after every queue logs END.

**Reading.**
- **H2 and H3 supported, H1 supported:** R < PJ < PP16 for this student.
- **H2 and H3 supported, H1 not:** difficulty-targeted selection speeds learning, but a single strong
  model's rating does about as well as the panel.
- **u40 contrasts:** reported, but no claim about the end level is made from them.

## 5. Sample size

The paired seed SD for a 600-item set was estimated from DEV_RUN21 by resampling 60 items per skill
from S, 200 times:
- PP16 − PJ: **0.0237**;
- PP16 − R: 0.0235;
- PJ − R: 0.0279.

With 72 seeds the two-sided paired t-test has:
- **H1: power about 0.80 at δ 0.008** (the development estimate), about 0.95 at δ 0.010.
- **H2 and H3: power about 1.0** at the development estimates.

If H2 and H3 are rejected, as expected, Holm tests H1 at α 0.05. With 48 seeds H1 power would be 0.62;
the owner chose 72.

## 6. Runs, failures and exclusions

As in DC §6:
- **Analysed runs.** Every run that completes 40 updates is analysed; there is no exclusion based on
  outcomes.
- **Technical failures.** A failed run is re-run with the same seed, up to 2 retries. Its directory is
  moved aside, never deleted.
- **Missing seeds.** A seed missing in an arm is reported. Each hypothesis then uses the seeds that are
  complete in both of its arms.
- **No changes in flight.** Neither the code nor the config schema changes while runs are in flight.
- **Server check.** Before launch, every vLLM server must answer a real `/v1/completions` call.
- **Format collapse is not grounds for exclusion.** It is reported (unparseable share at u20 and u40 by
  arm).

## 7. Frozen values

| item | value |
|---|---|
| E2 items `data/raw/heldout_e2/e2_items.jsonl` | sha256 `8e0351f60f1c9c78…` (unchanged since DC) |
| E2 vs pool v3 twin report | `data/raw/heldout_e2/e2_items_v3.report.json` (0 twins) |
| Split file `data/splits/pool_v3_fc.json` | sha256 `3b325127294ef1aa…` |
| Split lock `data/locks/pool_v3_fc/splits_v1.json` | `95a0a4d924c2a933abef45ad78471a40bcad16da098dc315e79ac7762bde3fa0` |
| Panel difficulties `pool-v3-small8` (24,213 rows; identical to development) | `3e42b5f7fba514ae` (sha256 of sorted item_id/b) |
| Opus-rating difficulties `pool-v3-opus55q` (24,004 rows; identical to development) | `d8d55354ce294a3d` |
| Ratings file `data/raw/difficulty_ratings/opus55_v3.jsonl` | sha256 `fcdd5dab71ce27f4…` |
| Configs, code commit, git tag | `configs/confirmatory/fc/FROZEN.json` (written at freezing), tag `confirmatory-fc-frozen` |

## 8. Spec interpretations

1. **The difficulty estimate is a treatment** (as DC §8.2). Preflight is run with
   `--treatment-field experiment.calibration_id`.
2. **Fields that are empty by design.** Preflight rejected 7 empty fields:
   - `grpo.hint_max_correct`, `grpo.hint_group_size`;
   - `grpo.note_file`, `grpo.note_map_file`, `grpo.note_max_correct`, `grpo.note_group_size`;
   - `grpo.distill_coefficient`.

   They are switches added for the tutor line after DC froze, and empty means off. They were added to
   `NULLABLE_BY_DESIGN` (a code change made before freezing; 141 tests pass). No run's behaviour changes.

## 9. Cost and schedule (estimate)

216 runs × 40 updates. Each run takes about 30–35 min. Eight run at once (two per training GPU on four
GPUs, four vLLM servers), so the study takes about 15–16 h. There are no paid API calls; the ratings
($18.26) and E2 are already paid for.

## 10. Known limitations

- **One student and one training method.** The student is Falcon3-3B, trained with outcome-only GRPO.
  It answers almost without reasoning (screen round 3): 95% of answers are under 40 characters.
- **The primary checkpoint was chosen on development curves (§1).** Seeds and E2 are fresh, but the
  hypothesis is about learning speed at a chosen point, not end level.
- **E2 has been read before,** by OLMo runs in DC and NB. It was not used for tuning.
- **One rater with one prompt.** The quantile mapping gives PJ the panel's distribution; if anything,
  that favours PJ.
- **Shared model family.** E2 and the ratings both come from Claude models.

## 11. Changes after freezing

None. Results: CONFIRMATORY_FC_RESULTS.md (2026-12-13).
