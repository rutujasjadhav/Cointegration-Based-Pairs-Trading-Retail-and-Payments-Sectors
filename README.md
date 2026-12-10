# Cointegration-Based Pairs Trading: Retail and Payments Sectors

CS7200 Statistical Methods for Computer Science · Ardhra Ann Denny and Rutuja Jadhav

**Question.** After correcting for multiple testing, how many of 190 stock pairs remain
cointegrated, and do the pairs that survive the correction perform better on unseen data
than pairs that pass only the uncorrected test?

**Short answer.** Only 7 of 190 pairs passed the naive test (at most 9.5 are expected by
chance), and only Visa–Mastercard (V–MA) survived Bonferroni and Benjamini–Hochberg. On the
2023–2025 hold-out data, V–MA earned 6.6% and beat all six naive-only pairs (Sharpe ratio
0.37 vs. a naive-group mean of −0.01), but neither its return nor its advantage is
significant at the 5% level.

---

## Folder structure

```
CS7200 Stats Project/
├── README.md                      ← this file
├── 01_data_exploration.ipynb      Exploring the data
├── 02_pair_selection.ipynb        Phases 1–2: cointegration tests + multiple-testing correction
├── 03_trading_rule_backtest.ipynb Phase 3: trading rule + backtest on Verify data
├── 04_ttest_ci.ipynb              Phase 4: is V–MA's return significant?
├── 05_naive_vs_corrected.ipynb    Phase 5: corrected vs. naive-only pairs
├── 06_anova.ipynb                 Optional: ANOVA on rule settings (not in the report)
│
├── 01_data_exploration/      data outputs (CSV) + results/ (figures)
├── 02_pair_selection/        data outputs (CSV) + results/ (figures)
├── 03_trading_rule_backtest/ data outputs (CSV) + results/ (figures)
├── 04_ttest_ci/              data outputs (CSV) + results/ (figures)
├── 05_naive_vs_corrected/    data outputs (CSV) + results/ (figures)
└── _working_files/           temporary copies the notebooks use while running (safe to delete)
```

## How to run

1. Open a terminal in this folder and run `jupyter notebook`.
2. Run the notebooks **in order, 01 → 05** (Kernel → Restart & Run All for each).
   Each notebook reads the CSV files saved by the previous one.
3. Notebook 01 downloads prices from Yahoo Finance with `yfinance`, so it needs internet.

## Data

| Item | Value |
|---|---|
| Source | Yahoo Finance via `yfinance`, daily adjusted closing prices |
| Stocks | 20: 10 Retail (WMT, COST, TGT, KR, DG, HD, LOW, TJX, ROST, DLTR), 10 Payments (V, MA, AXP, PYPL, COF, GPN, XYZ, FIS, WU, EEFT) |
| Pairs | 190 (20 choose 2) |
| Train period | 19 Nov 2015 – 30 Dec 2022, 1,791 trading days (pair selection only) |
| Verify period | 3 Jan 2023 – 31 Dec 2025, 752 trading days (testing only) |

The sample starts on 19 Nov 2015 because Block (XYZ) began trading then.

## Methods in brief

| Phase | Method | Hypotheses / rule |
|---|---|---|
| 1 Pair selection | OLS on log prices, then augmented Dickey–Fuller test on the spread; both regression orderings, larger p-value kept | H₀: ρ = 0 (not cointegrated) vs. H₁: ρ < 0. The statistic follows a Dickey–Fuller-type distribution, not t |
| 2 Correction | Naive (p < 0.05), Bonferroni (p < 0.05/190 ≈ 0.00026, controls FWER), Benjamini–Hochberg (controls FDR) | False positives under the global null: V ~ Binomial(190, 0.05), E[V] = 9.5 |
| 3 Backtest | 60-day rolling z-score of the spread; enter at \|z\| > 2, exit at \|z\| < 0.5, stop out at \|z\| > 4; trade at next day's close | β fixed from Train; no look-ahead; no transaction costs |
| 4 Significance | One-sample t-test, Newey–West t-test (primary, 6 lags), moving block bootstrap (20-day blocks, 2,000 resamples) | H₀: μ = 0 vs. H₁: μ ≠ 0 |
| 5 Comparison | Block bootstrap of the difference in mean daily return; pooled Welch t-test as reference | H₀: μ_C = μ_N vs. H₁: μ_C > μ_N |

## Results and figures

Each phase folder has a `results/` folder with the figures from that notebook.

### Data exploration (`01_data_exploration/results/`)

| Figure | What it shows | Interpretation |
|---|---|---|
| `fig01_raw_prices_all_stocks.png` | Raw price of each of the 20 stocks | Prices trend and wander: they are non-stationary, so we test spreads, not prices |
| `fig02_normalized_prices_by_sector.png` | Prices rescaled to start at 100, by sector | Payments is far more dispersed (driven by XYZ); Retail is steadier |
| `fig03_wmt_vs_ma.png` | Walmart vs. Mastercard, normalized | Two stocks can look linked by eye; a test is needed to tell real links from luck |
| `fig04_wmt_vs_ma_covid_marked.png` | Same, with the March 2020 crash shaded | The crash is the largest outlier; all stocks fell together |
| `fig05_wmt_return_diagnostics.png` | WMT return histogram, 20-day rolling volatility, autocorrelation | Heavy tails, volatility clustering and small but non-zero autocorrelation, so the i.i.d. assumption fails |
| `fig06_return_correlation_heatmap.png` | Correlation of daily returns across the 20 stocks | Same-sector stocks are most correlated; correlation measures co-movement of returns, not whether the price gap is stable |

![Normalized prices by sector](01_data_exploration/results/fig02_normalized_prices_by_sector.png)

### Phases 1–2: Pair selection and correction (`02_pair_selection/results/`)

| Figure | What it shows | Interpretation |
|---|---|---|
| `fig01_price_vs_return_autocorrelation.png` | Autocorrelation of WMT prices vs. daily returns | Prices: autocorrelation ≈ 1 for 30 lags (unit root). Returns: near zero but not exactly, so some dependence remains, handled by ADF lags, Newey–West and the block bootstrap |
| `fig02_regression_ordering_pvalues.png` | p-value of A-on-B vs. B-on-A for all 190 pairs | The two orderings disagree for many pairs, so we keep the larger (more conservative) p-value |
| `fig03_pvalue_histogram_190_pairs.png` | Histogram of the 190 p-values with both cutoffs | No excess of small p-values; skewed toward 1 (partly from taking the max of two p-values), consistent with little true cointegration |
| `fig04_naive_vs_bonferroni_vs_fdr.png` | Number of pairs passing each rule | Naive 7, below the 9.5 expected by chance; Bonferroni 1; FDR 1 (both V–MA) |

- **Naive passes (7):** V–MA, WMT–V, WMT–MA, WMT–HD, COST–LOW, ROST–V, ROST–MA.
  Under Binomial(190, 0.05), P(V ≤ 7) = 0.26, so 7 passes is consistent with chance.
- **Corrected:** only V–MA survives Bonferroni (p = 0.000203 < 0.00026) and Benjamini–Hochberg (adjusted p = 0.0385).
- **Sensitivity:** the top three pairs sit near the cutoff. With raw instead of log prices
  (same regression direction), WMT–MA and WMT–V passed instead: WMT–MA 0.00011 → 0.0016,
  WMT–V 0.00024 → 0.00061, V–MA 0.00088 → 0.00019.

![p-value histogram](02_pair_selection/results/fig03_pvalue_histogram_190_pairs.png)

### Phase 3: Backtest of V–MA (`03_trading_rule_backtest/results/`)

| Figure | What it shows | Interpretation |
|---|---|---|
| `fig01_vma_price_zscore_equity.png` | Normalized prices, spread z-score with entries and exits, cumulative return | If the spread is stationary, z ≈ N(0, 1), so \|z\| > 2 flags roughly the most extreme 5% of days; the strategy gives back gains in 2025 |
| `fig02_vma_trade_returns.png` | Histogram of the 14 trade returns | 10 of 14 trades won; one large loss (−6.7%, Nov 2024 – Apr 2025) dominates |

- β = 0.79 (fixed from Train); 14 trades, 10 profitable (71%).
- Total return 6.6%, average 0.48% per trade.
- By year: +3.1% (2023), +7.9% (2024), −4.2% (2025).

![V–MA backtest](03_trading_rule_backtest/results/fig01_vma_price_zscore_equity.png)

### Phase 4: Significance of V–MA's returns (`04_ttest_ci/results/`)

| Figure | What it shows | Interpretation |
|---|---|---|
| `fig01_vma_return_histogram_qq_acf.png` | Histogram, QQ plot vs. normal, autocorrelation of daily returns | QQ points bend away at the ends (heavy tails) and autocorrelation is mild, so plain t-test assumptions are doubtful |
| `fig02_vma_bootstrap_mean_return.png` | 2,000 block-bootstrap resampled means with the 95% interval | The interval contains 0, so μ = 0 cannot be ruled out |
| `fig03_vma_ci_by_method.png` | Mean daily return with 95% CI from each method | All three intervals contain 0 |

| Method | Reference distribution under H₀ | Statistic | p-value | 95% CI |
|---|---|---|---|---|
| t-test | t₇₅₁ | 0.64 | 0.525 | [−0.00018, 0.00035] |
| Newey–West (primary, 6 lags) | N(0, 1) | 0.69 | 0.491 | [−0.00016, 0.00033] |
| Block bootstrap | resampled means | — | — | [−0.00015, 0.00031] |

Mean daily return 0.000085; annualized Sharpe ratio 0.37. Based on the primary Newey–West
test we **fail to reject H₀: μ = 0**, and both robustness checks agree.

![Confidence interval by method](04_ttest_ci/results/fig03_vma_ci_by_method.png)

### Phase 5: Corrected vs. naive-only (`05_naive_vs_corrected/results/`)

| Figure | What it shows | Interpretation |
|---|---|---|
| `fig01_sharpe_by_pair.png` | Annualized Sharpe ratio of each pair | V–MA is higher than all six naive-only pairs; three naive pairs lost money. Sharpe is descriptive, not a test |
| `fig02_equity_curves_corrected_vs_naive.png` | Cumulative returns, corrected vs. naive-only | V–MA ends higher but gives back gains in 2025; naive pairs scatter around 1 |
| `fig03_pvalue_vs_sharpe.png` | Each pair's cointegration p-value vs. its Verify Sharpe ratio | The smallest p-value has the highest Sharpe, but with 7 points this is only suggestive |
| `fig04_bootstrap_group_difference.png` | 2,000 bootstrap differences D* = r̄*_C − r̄*_N with the 95% CI | Corrected ahead in 76.0% of resamples, but the interval contains 0 |

| Pair | Group | Sharpe |
|---|---|---|
| V–MA | Corrected | 0.37 |
| WMT–MA | Naive-only | 0.24 |
| ROST–V | Naive-only | 0.15 |
| WMT–HD | Naive-only | 0.07 |
| COST–LOW | Naive-only | −0.01 |
| WMT–V | Naive-only | −0.20 |
| ROST–MA | Naive-only | −0.30 |

- Pooled mean daily returns: r̄_C = 0.000085, r̄_N = −0.000003, difference 0.000088 (about 2 percentage points a year).
- Bootstrap 95% CI for the difference: [−0.00023, 0.00045], so we **fail to reject H₀: μ_C = μ_N**.
- Pooled Welch t = 0.46, p = 0.64 (reference only, since it treats days as independent).
- Welch's test on per-pair Sharpe ratios cannot be computed with only one corrected pair.
- The comparison is observational: groups are formed by the data, not randomly assigned.

![Bootstrap of the group difference](05_naive_vs_corrected/results/fig04_bootstrap_group_difference.png)

## Interpretation

- **Power.** The smallest true mean daily return the primary test could detect with 80% power
  at α = 0.05 is about (1.96 + 0.84) × 0.000123 ≈ 0.0003, roughly 9% a year. The observed mean
  is about 2% a year, so non-significance is expected even if the effect is real.
- **Stability.** Extending Verify from 2024 to 2025 weakened the result: V–MA's Sharpe ratio fell
  from 0.96 to 0.37 and the bootstrap share favouring it fell from 86% to 76%, suggesting the
  relationship changes over time.

## Limitations and future work

- One corrected pair and 14 trades limit statistical power.
- The group bootstrap resamples each pair separately, so dependence from shared stocks is not preserved.
- No transaction costs; stocks are today's large companies (survivorship bias).
- **Future work:** resample all pairs jointly in the group bootstrap; a two-factor ANOVA on the
  rule's lookback window and entry threshold (Notebook 06, Train data only); repeat pair
  selection with 2020 removed.
