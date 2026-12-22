# SX-CH-002 — Tardis and Binance market data consistency

[中文原文](SX-CH-002-market-data-consistency.md) · [Challenge archive](../README.md) · [Status](../STATUS.md)

> English archive summary. The challenge is closed. The original Chinese record contains the full historical criteria.

**Hard · Closed August 3, 2026 · Cap CNY 8,800**

The task compared Tardis historical data with real-time Binance perpetual futures data for BTCUSDT, ETHUSDT, BNBUSDT and DOTUSDT. It covered trades, quotes, order book snapshots and derivatives tickers. Researchers had to reconstruct the order book, reconcile ten-second features and explain residual differences.

| Historical measure over five consecutive days | Grade A | Grade S |
|---|---:|---:|
| Award in CNY | 5,200 | 8,800 |
| Share of features with IC at least 0.99 | ≥75% | ≥90% |
| Mean IC | ≥0.990 | ≥0.995 |
| Median IC | ≥0.992 | ≥0.997 |

Grade A required runnable work, improvement across core channels and attribution of most discrepancies. Grade S required all four contracts and data categories, reproducible order book reconstruction and full discrepancy attribution.
