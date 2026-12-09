# Student-model screen, round 3: weaker students (2026-12-09)

**Why.** The per-skill DC analysis showed that PP's gain over random sits on mid-level skills (start
0.68–0.85: +2 to +4 points). There is none where the student is near ceiling, and none where it barely
learns. The owner asked to try a weaker student, so that more skills fall in the middle band.

**Method.** `scripts/screen_students.py`, greedy, bf16, on pool v3's S (1,600), D and W, with the
study's answer prompt. Scored here with the format-tolerant parser v3 and with lenient scoring.
Candidates are outside the panel's model families, as in rounds 1–2. Summaries:
`results/student_screen/screen3_*.summary.json`; responses in `data/raw/student_screen_3/`
(not committed).

| model (revision) | S lenient | S v3 | v3 unparseable | median length (characters) | answers < 40 characters | skills in 0.4–0.8 | ρ(panel b, correct) |
|---|---|---|---|---|---|---|---|
| **Granite-3.3-2B-Instruct** (`707f574`) | **0.472** | 0.445 | **12%** | 9 | 90% | **7 / 10** | −0.27 |
| Falcon3-3B-Instruct (`411bb94`) | 0.482 | 0.422 | 29% | 9 | 95% | 7 / 10 | −0.27 |
| SmolLM2-1.7B-Instruct (`31b70e2`) | 0.370 | 0.307 | 38% | 9 | 91% | 4 / 10 | −0.19 |
| OLMoE-1B-7B-0125-Instruct (`b89a7c4`) | 0.186 | 0.121 | 74% | 32 | 51% | 1 / 10 | −0.14 |
| *reference: Olmo-3-7B-Instruct-SFT* | *0.69* | | | *about 650* | | *4 / 10* | *−0.39 (D/W)* |

Per-skill accuracy, lenient, lowest first:
- **Granite:** boundaries 0.23, form_structure 0.25, transitions 0.26, cross_text 0.46,
  command_of_evidence 0.50, text_structure 0.54, words_in_context 0.54, inferences 0.61,
  rhetorical_synthesis 0.65, central_ideas 0.69.
- **Falcon3:** form_structure 0.21, transitions 0.25, boundaries 0.30, cross_text 0.43, words 0.45,
  inferences 0.49, text_structure 0.57, command_of_evidence 0.59, central_ideas 0.72, rhetorical 0.79.

## Reading

- **Granite-3.3-2B is the best candidate.**
  - It is clearly weaker than OLMo (0.47 vs 0.69).
  - 7 of 10 skills are mid-range, against 4 for OLMo.
  - Most of its answers parse under v3 (88%).
  - Panel difficulty still predicts its errors, though less well than OLMo's (ρ −0.27 vs −0.39).
- **The catch: it answers almost without reasoning.** 90% of answers are under 40 characters, a bare
  "Answer: X". Training on it is answer selection without written reasoning; the study's earlier
  students reasoned. Falcon3 is similar but less parseable.
- SmolLM2 and OLMoE are too weak or too badly formatted.
