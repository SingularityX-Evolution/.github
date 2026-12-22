# SX-CH-001 — Quantifying uncertainty in multi-hop causal chains

[中文原文](SX-CH-001-causal-chain-uncertainty.md) · [Challenge archive](../README.md) · [Status](../STATUS.md)

> English archive summary. The challenge is closed. The original Chinese record contains the full historical criteria.

**Advanced · Closed December 18, 2026 · Cap CNY 7,000**

The challenge asked how to combine uncertainty across successive links of a causal chain and when to stop extending it. The deliverables included a runnable model, confidence estimates and intervals, a stopping rule, calibration evidence, a baseline comparison and an explanation of major errors.

**Grade S · CNY 7,000** — Derive the aggregation model and stopping rule, document the validation set and calibrate on at least 50 labeled historical chains. Required evidence included a Brier score below 0.15, calibration close to the diagonal and an observed decline in success rates from one to two to three hops.

**Grade A · CNY 4,000** — Implement the model and stopping rule with a reproducible calibration framework. The standard allowed fewer than 50 verifiable chains or a Brier score in the 0.15–0.20 range.

[Phase 1 results](../results/SX-CH-001-phase-1-results.md) · [Final results](../results/SX-CH-001-results.md)
