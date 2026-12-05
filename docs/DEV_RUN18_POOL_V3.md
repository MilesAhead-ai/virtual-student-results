# DEV_RUN18: distillation vs plain GRPO with a larger item pool (development)

**Status: running since 2026-12-05.** Follows FINDINGS #55. On the same 640 items per skill, distillation
and plain GRPO both plateau at about 0.55–0.56. So it is open whether distillation raises the end point
or only speeds learning. The item pool was the suspected limit, so it was grown (PLAN_FOCUS_POOL.md).

## Data: pool v3 (`configs/pool_v3_small8.dev.yaml`)

- **Contents:** pool v2 plus 4,397 new items (boundaries 2,021, transitions 2,376). They were generated
  by Claude Opus 5.5 and key-checked by Sonnet 5.5, at a cost of $201. Topic twins of S, E1, E2 and D
  were removed. Six items with an empty "no punctuation" choice were dropped (schema).
- **Calibration:** `pool-v3-small8`, the 8 small Ollama members, 3 passes each (no failed chunks after
  canary re-runs), with a joint W + P + P+ fit.
  - Old items' difficulty is unchanged: r = 0.996 vs pool-v2-small8, mean shift +0.02.
  - New boundaries items have the same median b as the old ones (−0.02). New transitions items are
    easier (median −0.22 vs +0.42), with 295 at b > 1.
- **Training pool now:** boundaries 2,957 and transitions 3,076, against 936 and 700 before.
- **Routes:** sub-type routes for the new items come from Sonnet 5.5 without the key
  (`artifacts/subtypes/routed_pool_v3.jsonl`, about $13; tutor ledger $514).

## Design

Qwen3-8B, thinking off, full fine-tuning, lr 3e-6, plain answer format, focus skills, PP16 on
`pool-v3-small8`. **80 updates × 32 items**: 1,280 items per skill, twice DEV_RUN17's 640, all of them
fresh. Seeds 0–3. Configs: `artifacts/qwen3_pool3_dev/configs/`; preflight passed.

| arm | training |
|---|---|
| distill | GRPO + on-policy context distillation (routed note, λ 0.3), as DEV_RUN16/17 C |
| grpo | plain GRPO, as DEV_RUN17 D |

## Analysis, fixed before the results

**Primary:** S boundaries + transitions without notes, lenient, at u80; distill − grpo paired by seed,
with a t-interval and an item bootstrap.

**Secondary:**
- u20/u40/u60;
- strict scoring;
- other skills;
- length;
- reverse KL;
- each arm's u80 vs its own u40, to see whether the plateau of about 0.56 is broken.

**Reading:**
- **distill − grpo clearly positive at u80:** with fresh items, distillation reaches a higher level than
  plain training. That is the condition for the F4 study.
- **Both arms rise above about 0.56 and the gap stays near 0:** the item supply was the limit for both
  arms, and distillation mainly speeds learning.
- **Neither arm rises:** the plateau is not about items. Other limits come next, such as student
  capacity or the lr.
