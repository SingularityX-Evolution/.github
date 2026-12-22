# SX-CH-003 — A common runtime contract for backtesting published strategies

[中文原文](SX-CH-003-paper-strategy-runtime-contract.md) · [Challenge archive](../README.md) · [Status](../STATUS.md)

> English archive summary. The challenge is closed. The original Chinese record contains the full historical criteria.

**Hard · Closed October 28, 2026 · Cap CNY 9,500**

The task called for a Python prototype and a common interface for training, inference and backtesting across rule-based, supervised learning and reinforcement learning strategies. Reviewers inspected automated tests, run reports, failure handling and the audit trail for compatibility behavior.

**Grade S · CNY 9,500** — At least 18 strategies, six per family, with a reproducible end-to-end run. Structured errors had to cover missing fields, frequency mismatches, missing model files, invalid orders, training failures and backtest failures. The compatibility layer had to be traceable and optional, with sandbox restrictions.

**Grade A · CNY 5,600** — At least 12 strategies spanning all three families, runnable interfaces, tests, reports and structured handling of major errors. Hidden fallbacks were disallowed. Some gaps in sandboxing, extensibility or test coverage were permitted.
