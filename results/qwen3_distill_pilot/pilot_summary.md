### Pilot results (S, seed 0, lenient; base: focus 0.463, other 0.870, 654 characters, 21.4% strict-unparseable)

| arm | focus u5 / u10 / u15 / u20 | other u20 | strict unparseable u20 | length u20 | reverse KL to teacher u1 → u20 |
|---|---|---|---|---|---|
| **routed λ 0.3** | 0.497 / 0.478 / 0.494 / **0.556** | 0.900 | 11.7% | 948 | 0.295 → 0.210 |
| routed λ 1.0 | 0.516 / 0.497 / 0.484 / 0.544 | 0.903 | 25.8% (fails) | 1,019 | 0.295 → 0.184 |
| placebo λ 1.0 | 0.512 / 0.503 / 0.481 / 0.484 | 0.901 | 28.0% | 1,039 | 0.217 → 0.148 |
| reference: DEV_RUN15 grpo s0 | 0.456 at u10, 0.497 at u20 | | | | |

**Passed with λ 0.3.** At u20 its focus accuracy is 0.556:
- +0.059 over the reference (criterion +0.03);
- +0.072 over the placebo (criterion +0.03).

It is stable: strict-unparseable is below u0's, length is 1.45× base, and the other skills are at 0.900.
λ 1.0 reaches the accuracy criteria but fails stability (strict-unparseable above u0's).

Caveats: one seed and 320 items, so a single difference has an SD of about 0.04. Both routed arms dip
at u15 below the reference trajectory. This is the first design in the tutor line with a gain without the note,
and the placebo shows none, but it needs the development comparison.

