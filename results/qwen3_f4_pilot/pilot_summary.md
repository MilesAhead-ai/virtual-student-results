### Pilot attempt 2 (valid; distinct checkpoint hashes)

S, seed 0; base: focus 0.463, other 0.870, 654 characters, 21.4% strict-unparseable.

| λ | focus u5 / u10 | other u10 | strict unparseable u10 | length u5 → u10 | reverse KL per update |
|---|---|---|---|---|---|
| 0.05 | 0.450 / 0.441 | 0.878 | 0.3% | 265 → **10** | 2.08, 1.01, 1.51, 1.74, 5.28, 6.68, 7.27, 7.27, 6.77, 6.63 |
| 0.3 | 0.466 / 0.459 | 0.830 | 6.3% | 181 → **11** | 2.08, 1.23, 1.78, 2.36, 5.73, 7.32, 7.49, 6.88, 4.45, 4.13 |

**Neither λ is stable. Both collapse to bare answers ("Answer: X") by u10**, and the student moves away
from the teacher: reverse KL rises from about 2 to 5–7 from update 5 on. By the pre-set rule the main
comparison is not started.

**A likely factor is seed 0 itself.** DEV_RUN18's plain GRPO on the same seed and pool also collapsed to
bare answers at u10 (FINDINGS #57). Note distillation on that seed did not: its teacher, shown the
note, kept the student writing reasoning. The F4-dialogue teacher does not.

Cost: $14 for both pilot attempts (tutor ledger $536).
