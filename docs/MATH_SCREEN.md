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

# Step 0b/0c: the math panel (2026-12-14/15)

**Members.** There are 13. The six non-OLMo models of the screen are reused (vLLM, results above):
Qwen3-8B, Qwen3-4B, SmolLM3-3B, Falcon3-7B, Falcon3-3B and Ministral-8B. Seven Ollama members were
added (`scripts/math_panel_ollama.py`, `run_math_panel.sh`). They use the same prompt, greedy decoding,
8,192 predicted tokens and lenient scoring; qwen3 runs with thinking off.

| Ollama member | all | AMC | AIME | parse | cut at 8k | median tokens |
|---|---|---|---|---|---|---|
| qwen3:14b | 0.569 | 0.708 | 0.404 | 0.82 | 14% | 1,475 |
| qwen3:32b | 0.538 | 0.643 | 0.414 | 0.77 | 17% | 1,539 |
| deepseek-r1:8b (**excluded**) | 0.108 | 0.071 | 0.152 | 0.04 | **68%** | 8,192 |

The other five members (gemma2:2b, llama3.2:3b, phi3:3.8b, llama3.1:8b, qwen2:7b) are in
`results/math_screen/ollama__*.summary.json`.

**deepseek-r1:8b is excluded.** It reasons past the budget on 68% of items, so its correctness measures
answer length, not ability. Rule: a member cut at the budget on more than half the items is left out.
Including it changes nothing material: the student's AUC is 0.880 against 0.881.

**qwen3:32b needed two attempts.** On one A100 with 8 parallel slots, Ollama put 7 of its 65 layers and
part of the KV cache on CPU, and it answered 95 items in 19 h. It was restarted on a 4-GPU server
(GPUs 0–3, 16 slots, fully on GPU) and resumed; the 95 answers were kept.

**Fit.** `scripts/math_panel_fit.py`: one Rasch scale over all 2,324 items, joint MAP with the study's
calibration code (θ, b ~ N(0, 2)). It converged. Table: `data/processed/math_v0/item_difficulties.jsonl`
(not committed); summary: `results/math_panel/fit_summary.txt`.

- **Member θ** runs from phi3 −3.75 to qwen3:14b +0.41.
- **Mean b by contest band:**

  | AMC 1–10 | AMC 11–20 | AMC 21–25 | AIME 1–5 | AIME 6–10 | AIME 11–15 |
  |---|---|---|---|---|---|
  | −1.27 | −0.28 | +0.27 | +0.05 | +0.77 | +1.25 |

- **450 items are solved by no member,** so their b rests on the prior; 4 are solved by every member.

**Check against held-out models.** The OLMo family is not in the panel.

| held out | accuracy | θ | AUC of b for a wrong answer | AUC of the old 6-member irt | mean predicted vs observed success | items with predicted success 0.3–0.7 |
|---|---|---|---|---|---|---|
| **Olmo-3-7B-Instruct-SFT (student)** | 0.344 | −0.85 | **0.881** | 0.807 | 0.344 / 0.344 | **884** (AMC 1–10 254, 11–20 276, 21–25 85; AIME 1–5 151, 6–10 85, 11–15 33) |
| Olmo-3-7B-Instruct | 0.691 | +1.12 | 0.840 | 0.783 | 0.690 / 0.691 | 964 |

**Reading.**
- **The panel predicts the student well.** The AUC is 0.881; the SAT panel's best was 0.764
  (FINDINGS #26). The premise of PanelProbe holds strongly here.
- **There is room to target.** 884 items are in the student's middle band at the start.
- **The student's budget can be cut.** Olmo-3-SFT keeps 0.338 of its 0.344 within 1,024 tokens, so
  training rollouts can be capped at 1,024 tokens.
- **The weak point is the top.** 450 items are solved by no member. That matters only once the student
  improves past AIME 6–10.
