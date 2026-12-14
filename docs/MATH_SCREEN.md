# Math move, step 0a: student screen on the real AMC 12 / AIME items (2026-12-13/14)

**Method.** `scripts/math_screen.py` (`run_math_screen.sh`): vLLM offline, greedy, bf16, one GPU each.
- **Items:** all 2,324 real items (1,259 AMC 12, 1,065 AIME).
- **Prompt:** `prompts/math_student_answer.txt`, which ends with "Answer: X".
- **Budget:** ≤ 8,192 tokens.
- **Scoring:**
  - strict: the last "Answer:" line;
  - lenient: strict, else the last `\boxed{}`.
  - Accuracy below is lenient.

Summaries are in `results/math_screen/`. Responses are in `data/raw/math_screen/` and not committed.

| model | all | AMC | AIME | AMC 1–10 / 11–20 / 21–25 | AIME 1–5 / 6–10 / 11–15 | parse | cut at 8k | median tokens | ≤ 2k tokens | ρ(old irt) |
|---|---|---|---|---|---|---|---|---|---|---|
| Olmo-3-7B-Instruct (`6e5971d`) | **0.691** | 0.797 | 0.565 | 0.91 / 0.78 / 0.59 | 0.79 / 0.58 / 0.33 | 0.67 | 20% | 2,679 | 0.38 | −0.46 |
| Qwen3-8B, no think (`b968826`) | 0.513 | 0.647 | 0.356 | 0.82 / 0.62 / 0.34 | 0.56 / 0.35 / 0.16 | 0.77 | 21% | 1,595 | 0.44 | −0.50 |
| Qwen3-4B, no think (latest) | 0.420 | 0.502 | 0.324 | 0.65 / 0.45 / 0.31 | 0.53 / 0.31 / 0.13 | 0.66 | 20% | 1,605 | 0.35 | −0.40 |
| SmolLM3-3B, no think (`a07cc9a`) | 0.370 | 0.504 | 0.211 | 0.70 / 0.41 / 0.30 | 0.37 / 0.18 / 0.09 | 0.70 | 15% | 838 | 0.37 | −0.45 |
| Olmo-3-7B-Instruct-SFT (`e1452fc`) | 0.344 | 0.501 | 0.159 | 0.72 / 0.43 / 0.22 | 0.31 / 0.12 / 0.05 | 0.70 | 4% | **603** | 0.34 | −0.51 |
| Falcon3-7B-Instruct (`1e57a0e`) | 0.326 | 0.484 | 0.140 | 0.68 / 0.39 / 0.28 | 0.27 / 0.12 / 0.04 | **0.88** | 17% | 1,090 | 0.25 | −0.43 |
| Falcon3-3B-Instruct (`411bb94`) | 0.186 | 0.295 | 0.057 | 0.41 / 0.23 / 0.19 | 0.12 / 0.04 / 0.01 | 0.72 | 6% | 961 | 0.18 | −0.30 |
| Ministral-8B-2410 (`2f494a1`) | 0.164 | 0.237 | 0.076 | 0.37 / 0.17 / 0.11 | 0.16 / 0.05 / 0.03 | 0.28 | 10% | 677 | 0.16 | −0.34 |

AMC chance is 0.20.

## Reading

- **The difficulty range is wide, as hoped.** Every usable candidate goes from about 0.7 on early AMC
  items to about 0.05–0.3 on late AIME items. Many items sit in the middle band.
- **Mid-level candidates (0.33–0.42):**
  - **Olmo-3-7B-Instruct-SFT** has the shortest answers: median 603 tokens, 4% cut. Rollouts are the
    cheapest, and it was the SAT student.
  - **SmolLM3-3B:** median 838 tokens.
  - **Falcon3-7B:** best format, parse rate 0.88.
  - **Qwen3-4B:** but qwen is a panel family.
- **Olmo-3-7B-Instruct** (0.69) is too strong for most AMC items, and its answers are long (2,679 tokens).
- **Format.** 12–72% of answers have no parseable final line; Ministral loses 72%. Most of these are cut
  at 8k or end with `\boxed{}`, which lenient scoring catches. Early training gains will partly be format
  learning, as in SAT (FINDINGS #71: +0.13 on E2 in the first 5 updates).
- **The old 6-model calibration is weak** (5 of 6 members near chance), but it still correlates
  ρ −0.30 to −0.51 with every candidate's correctness.
- **Memorisation cannot be ruled out.** Old AMC/AIME items are all over the web. Accuracy falls with the
  contest year (AIME 1983–99 vs 2022–26, OLMo-3-Instruct 0.67 vs 0.37), but later contests are also
  harder, so this screen cannot separate the two. A held-out set of newly written items would settle it.
