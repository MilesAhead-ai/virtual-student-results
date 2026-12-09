#### Attempt 4 results (valid; distinct checkpoint hashes; 18:07–18:22 UTC after the Xid restart)

| λ | focus u5 / u10 (v3) | other u10 | unparseable u10 | bare u5 / u10 | length u10 | reverse KL u1 → u10 | verdict |
|---|---|---|---|---|---|---|---|
| **0.05** | 0.491 / 0.456 | 0.898 | 0.1% | **0.00 / 0.00** | 668 | 1.63 → 0.99 | **stable** |
| 0.3 | 0.447 / 0.463 | 0.859 (−3.5) | 3.1% | 0.00 / 0.00 | 610 | 1.63 → 0.83 | fails (unparseable > 2%, other −3.5) |

- **The collapse is gone with `brief_reasoned`.** Reverse KL settles near 1.0 instead of rising to 5–8.
- **Dialogue coverage:** 11–18 of 15–19 wrong items per update, about 90% (real retries).
- **Cost:** $18 (tutor ledger $576).
- **λ 0.05 is chosen.** It is the only stable λ.

