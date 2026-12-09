# Notebook 05 — Corrected vs. naive-only pairs: results

Figures from `05_naive_vs_corrected.ipynb`. Test: H₀: μ_C = μ_N vs. H₁: μ_C > μ_N, comparing
V–MA (corrected) with all 6 naive-only pairs on the Verify period.

| Figure | What it shows | What to say statistically | Slide |
|---|---|---|---|
| `fig01_sharpe_by_pair.png` | Annualized Sharpe ratio of each pair (blue = corrected, red = naive-only) | V–MA (0.37) is higher than all 6 naive-only pairs (−0.30 to 0.24); 3 naive pairs lost money. Sharpe is descriptive, not a test | **12 — Comparison** |
| `fig02_equity_curves_corrected_vs_naive.png` | Cumulative returns, corrected vs. naive-only | V–MA ends higher but gives back gains in 2025; naive pairs scatter around 1 | **13 — Interpretation** |
| `fig03_pvalue_vs_sharpe.png` | Each pair's cointegration p-value vs. its Verify Sharpe ratio | Smallest p-value has the highest Sharpe, but with 7 points this is suggestive only | 13 (optional) |
| `fig04_bootstrap_group_difference.png` | 2,000 block-bootstrap differences D* = r̄*_C − r̄*_N with the 95% CI | Corrected ahead in 76.0% of resamples, but CI [−0.00023, 0.00045] contains 0 → fail to reject | **12 — Comparison** |

| Pair | Group | Sharpe |
|---|---|---|
| V–MA | Corrected | 0.37 |
| WMT–MA | Naive-only | 0.24 |
| ROST–V | Naive-only | 0.15 |
| WMT–HD | Naive-only | 0.07 |
| COST–LOW | Naive-only | −0.01 |
| WMT–V | Naive-only | −0.20 |
| ROST–MA | Naive-only | −0.30 |

**Other numbers:** pooled means r̄_C = 0.000085, r̄_N = −0.000003, D = 0.000088 (≈ 2 points a
year); pooled Welch t = 0.46, p = 0.64 (reference only, assumes independent days); Welch on
Sharpe ratios not computable (only 1 corrected pair). The comparison is observational.
