# DEV_RUN20: distillation vs plain GRPO, redone with the format-tolerant parser (development)

**Status: running since 2026-12-07.** Redoes the DEV_RUN18 comparison after the audit
(`AUDIT_TUTOR_LINE_2026-12-07.md`, FINDINGS #59/#60). The strict parser had penalised Qwen's bold answer
lines, which pushed plain GRPO into bare-answer collapses and confounded #53/#55/#56.

## Design

Same as DEV_RUN18 except:
- parser `answer-line-v3`, used for reward, tutoring trigger, tracker and evaluation;
- **40 updates × 32 items**;
- no final weights saved: the disk had 62 GB free, and evaluation records are kept.

The rest is unchanged:
- Qwen3-8B, thinking off, full fine-tuning, lr 3e-6;
- pool v3 (`pool-v3-small8`), focus skills, PP16;
- seeds 0–3.

Configs: `artifacts/qwen3_v3_dev/configs/`; preflight passed.

| arm | training |
|---|---|
| distill | GRPO + on-policy context distillation (routed note, λ 0.3) |
| grpo | plain GRPO |

## Analysis, fixed before the results

**Primary:** S boundaries + transitions without notes, at u20 and u40; distill − grpo paired by seed,
with a t-interval and an item bootstrap. Scored with **v3, the training parser**; lenient as secondary.

**Secondary:**
- u10, u30;
- bare-answer share (< 40 characters) per arm and seed;
- other skills;
- length;
- reverse KL;
- the same contrast restricted to S items **not** in the taxonomy's induction sample (audit point 6).

**Reading:**
- **distill − grpo > 0 at u20 or u40, with GRPO not collapsing:** distillation's faster learning holds
  under clean scoring. Then DEV_RUN19 (F4) is re-piloted with the new parser.
- **About 0:** the earlier lead came from the format artifact. Then tutor-informed distillation offers
  no measurable efficiency gain on these skills.
