# Notebook 03 — Trading rule and backtest: results

Figures from `03_trading_rule_backtest.ipynb` (Verify period: 3 Jan 2023 – 31 Dec 2025, 752 days).

| Figure | What it shows | What to say statistically | Slide |
|---|---|---|---|
| `fig01_vma_price_zscore_equity.png` | V–MA: normalized prices (top), spread z-score with entries/exits (middle), cumulative return (bottom) | z_t ≈ N(0, 1) if the spread is stationary, so \|z\| > 2 flags roughly the most extreme 5% of days. Point to one entry at \|z\| > 2 and its exit near 0. Note the 2025 drawdown | **9 — Backtest** |
| `fig02_vma_trade_returns.png` | Histogram of the 14 trade returns | 10 of 14 trades won; one large loss (−6.7%, Nov 2024 – Apr 2025) dominates; a small sample of trades | Backup |

**Key numbers:** β = 0.79 (fixed from Train); 14 trades, 10 profitable (71%); total return
6.6%, average 0.48% per trade; by year +3.1% (2023), +7.9% (2024), −4.2% (2025).
