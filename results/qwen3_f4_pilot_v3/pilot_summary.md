#### Results (valid; distinct checkpoint hashes)

S, seed 1, scored with v3; base: focus 0.466, other 0.894, 654 characters, 0.6% unparseable, 22% of
answers under 40 characters.

| λ | focus u5 / u10 | other u10 | unparseable u10 | bare share u5 → u10 | length u10 | reverse KL per update |
|---|---|---|---|---|---|---|
| 0.05 | 0.475 / 0.447 | 0.892 | 0.0% | **0.85** → 0.00 | 465 | 1.23, 2.00, 2.27, 3.70, 5.56, 4.65, 1.43, 1.34, 1.26, 1.13 |
| 0.3 | 0.487 / 0.478 | 0.872 | 0.9% | **0.99 → 1.00** | 11 | 1.23, 1.63, 2.63, 3.91, 6.59, 8.00, 5.01, 4.26, 4.34, 3.39 |

**Neither λ is stable:** both pass through a bare-answer collapse. Dialogues reached 10–16 of the
11–18 wrong items per update. Cost: $18 (tutor ledger $558).

**This time the collapse is due to F4-dialogue distillation itself.**
- On the same seed under v3, plain GRPO did not collapse (bare 0.23 → 0.13, DEV_RUN20).
- Note distillation on that seed did not collapse either.
- Here the larger λ collapses faster and more completely.

A likely mechanism, not yet checked: a teacher that has just been through a tutoring dialogue that
worked out the answer re-answers tersely, and pulling the student toward it pulls the student toward
bare answers.

