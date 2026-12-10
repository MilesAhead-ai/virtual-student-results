# DEV_RUN21: PanelProbe vs random with weaker students (development)

**Status: running since 2026-12-10.** The 2-update smoke runs worked end to end:
- Granite: D unparseable 12% → 0.5%, accuracy 0.47 → 0.53;
- Falcon3: unparseable 30% → 26%.

Early training includes format learning, the same in both arms; lenient scoring is reported alongside.
The servers are LoRA vLLM: Granite on GPUs 0/2 (8130/8131), Falcon3 on GPUs 4/6 (8132/8133).
Trainers run two per GPU, Granite on GPUs 1/3 and Falcon3 on 5/7. Owner's request: try a weaker student, and
run both Granite and Falcon3.

## Why

In confirmatory DC (OLMo-3-7B), PP16's gain over random sits on mid-level skills:
- start accuracy 0.68–0.85: +2 to +4 points;
- near-ceiling skills: about 0;
- the weak rule skills, where the student barely learns: about 0.

OLMo has 4 of 10 skills in the 0.4–0.8 band. The round-3 screen (`STUDENT_SCREEN_3.md`) found two
weaker students outside the panel families with 7 of 10 skills in that band.

## Design

| student | revision | start accuracy (S, lenient) | panel-scale θ (S, v3, mean over skills) | tracker θ₀ |
|---|---|---|---|---|
| Granite-3.3-2B-Instruct | `707f574` | 0.472 | −0.33 | −0.3 |
| Falcon3-3B-Instruct | `411bb94` | 0.482 | −0.47 | −0.5 |

Everything else is as OLMo's development R-vs-PP16 runs (DEV_RUN10 configs):
- LoRA r16 / α32, lr 2e-4, KL 0.05, outcome Dr. GRPO, 8 rollouts;
- **all 10 skills**, PP16 (target success 0.5, slate 16);
- **40 updates × 32 items**, seeds 0–3.

The changes are:
- pool v3 with calibration `pool-v3-small8`;
- parser `answer-line-v3`;
- θ₀ from each student's screen.

Configs: `artifacts/{granite2b,falcon3b}_grpo_pool_v3/configs/`.

Caveat from the screen: both students answer almost without reasoning (about 90% of answers under 40
characters). Training is answer selection, not written reasoning.

## Analysis, fixed before the results

**Per student:**
- **Primary:** PP16 − R in S accuracy at u40 (v3), paired by seed, with a t-interval and an item
  bootstrap.
- **Secondary:**
  - the same on the **mid-band skills**, defined from the screen as start accuracy 0.4–0.8 (lenient);
  - per skill;
  - u10/u20/u30;
  - lenient scoring;
  - unparseable rate;
  - answer length.

**Reading:**
- **PP16 − R clearly larger than OLMo's** (DC S: +1.5 at u40): more skills in the middle band let PP's
  targeting pay more, which supports the "student-difficulty match" explanation.
- **About the same or smaller:** the weaker students do not show a larger PanelProbe gain.

Both students together guard against a result that is particular to one model.
