# SX-CH-004 — V2.0 evaluation standard for alpha selection

[中文原文](SX-CH-004-evaluation-standard.md) · [Challenge archive](../README.md) · [Status](../STATUS.md)

> English archive summary. The challenge is closed. The original Chinese record contains the full historical criteria.

[Return to the challenge](SX-CH-004-public-alpha-selection.en.md)

The primary historical test used 36 months of rolling validation. All six thresholds had to hold on the same net equity curve. The positive-month concentration ratio divides the best positive month's return by the sum of positive monthly returns, using 1 when there are none.

| Measure | Grade A | Grade S |
|---|---:|---:|
| Net Sharpe ratio | ≥1.2 | ≥1.8 |
| Net compound annual growth | >6% | >8% |
| Maximum drawdown | ≤5% | ≤3% |
| Calmar ratio | ≥1 | ≥2 |
| Positive months | ≥55% | ≥65% |
| Positive-month concentration | ≤40% | ≤30% |
| Net Sharpe improvement over the strongest baseline | ≥0.10 | ≥0.20 |
| Live technical review | ≥12/15 | ≥12/15 |
| Overall score | ≥80 | ≥90 |

The evaluation also required data provenance, a complete trial log, an execution ledger, ablations, random and null controls, uncertainty analysis, stress tests, capacity analysis, transfer tests and independent reproduction. Higher scores could not compensate for missing mandatory evidence.

Grade S required the one-sided 95% block-bootstrap lower bound for Sharpe to reach 0.8 and a successful forward observation spanning at least 60 valid trading days and 90 calendar days. Grade A results awaiting forward observation had to be labeled pending.
