# Notebook 02 — Pair selection: results

Figures from `02_pair_selection.ipynb` (Train period only: 19 Nov 2015 – 30 Dec 2022, 1,791 days).

| Figure | What it shows | What to say statistically | Slide |
|---|---|---|---|
| `fig01_price_vs_return_autocorrelation.png` | Autocorrelation of WMT prices (left) vs. daily returns (right) | Prices: autocorrelation ≈ 1 for 30 lags (unit root, non-stationary). Returns: near zero but not exactly → dependence remains, handled by ADF lags, Newey–West, block bootstrap | **5 — Independence** |
| `fig02_regression_ordering_pvalues.png` | p-value of A-on-B vs. B-on-A for all 190 pairs | The two orderings disagree for many pairs, so we keep the larger (more conservative) p-value | 6 (optional) |
| `fig03_pvalue_histogram_190_pairs.png` | Histogram of the 190 p-values with naive (0.05) and Bonferroni (0.00026) cutoffs | Under H₀, p ~ Uniform(0, 1). There is no excess of small p-values; the histogram is skewed toward 1 (partly because we take the max of two p-values) → little true cointegration | **7 — Correction** |
| `fig04_naive_vs_bonferroni_vs_fdr.png` | Number of pairs passing each rule; dotted line at 9.5 | Naive 7 < 9.5 expected by chance (V ~ Binomial(190, 0.05), P(V ≤ 7) = 0.26); Bonferroni 1; FDR 1 (both V–MA) | **7 — Correction** |

**Key numbers:** 7 naive passes (V–MA, WMT–V, WMT–MA, WMT–HD, COST–LOW, ROST–V, ROST–MA);
V–MA p = 0.000203 (< 0.00026); BH adjusted p = 0.0385.
