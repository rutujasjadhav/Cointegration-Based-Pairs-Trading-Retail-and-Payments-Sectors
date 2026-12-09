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
├── README.md                      ← this file (project overview + slide guide)
├── 01_data_exploration.ipynb      Phase 0: explore the data
├── 02_pair_selection.ipynb        Phases 1–2: cointegration tests + multiple-testing correction
├── 03_trading_rule_backtest.ipynb Phase 3: trading rule + backtest on Verify data
├── 04_test_ci.ipynb               Phase 4: is V–MA's return significant?
├── 05_naive_vs_corrected.ipynb    Phase 5: corrected vs. naive-only pairs
├── 06_anova.ipynb                 Optional: ANOVA on rule settings (not in the report)
│
├── 01_data_exploration/      data outputs (CSV) + results/ (figures + README)
├── 02_pair_selection/        data outputs (CSV) + results/ (figures + README)
├── 03_trading_rule_backtest/ data outputs (CSV) + results/ (figures + README)
├── 04_ttest_ci/              data outputs (CSV) + results/ (figures + README)
└── 05_naive_vs_corrected/    data outputs (CSV) + results/ (figures + README)
```

Each `results/` folder has the figures from that notebook and a `README.md` explaining each
figure, what it shows statistically, and which slide it belongs on.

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

## Key results

| Phase | Result |
|---|---|
| 1–2 Pair selection | 7 naive passes (P(V ≤ 7) = 0.26 under Binomial(190, 0.05)); only V–MA passes Bonferroni (p = 0.000203 < 0.00026) and BH (adjusted p = 0.0385) |
| 3 Backtest (V–MA) | 14 trades, 10 profitable, total return 6.6%; by year: +3.1% (2023), +7.9% (2024), −4.2% (2025) |
| 4 Significance | Mean daily return 0.000085, Sharpe 0.37. Newey–West (primary) p = 0.491; t-test p = 0.525; bootstrap 95% CI [−0.00015, 0.00031]. Fail to reject H₀: μ = 0 |
| 5 Corrected vs. naive | V–MA Sharpe 0.37 beats all 6 naive-only pairs (mean −0.01). Bootstrap: corrected ahead in 76.0% of resamples, 95% CI [−0.00023, 0.00045]; pooled Welch p = 0.64. Fail to reject H₀: μ_C = μ_N |

Extending Verify from 2024 to 2025 weakened the result: V–MA's Sharpe ratio fell from 0.96
to 0.37 and the bootstrap share favouring it fell from 86% to 76%.

---

# Final presentation: slide guide

The professor asked for the slides to be explained **statistically**. Every slide below says
what to show, the statistics to state, and which image to use. Image paths are relative to
this folder.

### Slide 1 — Title
Project title, names, course. No image.

### Slide 2 — Problem and scientific question
- Pairs trading: two linked stocks whose price gap keeps returning to normal.
- Statistical name: **cointegration** (each price non-stationary, a linear combination stationary).
- The problem: 190 tests at α = 0.05 → about 9.5 false positives even if no pair is linked.
- State the scientific question (top of this README).
- **Image:** `01_data_exploration/results/fig03_wmt_vs_ma.png` (two stocks that look linked)

### Slide 3 — Pipeline overview
Your existing 5-box pipeline (Data → Selection → Correction → Backtest → Tests → Comparison).
Say: Phases 1–2 use only Train data, Phases 3–5 only Verify data. No image needed.

### Slide 4 — Data
- 20 stocks, 2 sectors, 190 pairs; Train 1,791 days, Verify 752 days.
- **Image:** `01_data_exploration/results/fig02_normalized_prices_by_sector.png`
- Optional: `01_data_exploration/results/fig06_return_correlation_heatmap.png` (same-sector stocks are most correlated; correlation ≠ cointegration)

### Slide 5 — Data properties and the independence problem
- Prices are non-stationary (autocorrelation ≈ 1 for 30 lags); returns are nearly
  uncorrelated but not exactly, have heavy tails and volatility clustering.
- So the i.i.d. assumption of a plain t-test fails → we use ADF lags, Newey–West, block bootstrap.
- **Images:** `02_pair_selection/results/fig01_price_vs_return_autocorrelation.png` and
  `01_data_exploration/results/fig05_wmt_return_diagnostics.png`

### Slide 6 — Model and cointegration test (Phase 1)
- Regression: log P_A,t = a + β log P_B,t + ε_t
- Spread model: ε_t = φ ε_{t−1} + u_t, with u_t ~ iid N(0, σ²_u)
  - cointegrated (|φ| < 1): ε_t ~ N(0, σ²_u / (1 − φ²)), stable
  - not cointegrated (φ = 1): ε_t ~ N(ε₀, t σ²_u), variance grows
- ADF test: H₀: ρ = 0 (unit root, not cointegrated) vs. H₁: ρ < 0
- Statistic τ = ρ̂ / SE(ρ̂); under H₀ it follows a **Dickey–Fuller-type** distribution, not t.
- Both regression orderings tested; keep p_i = max(p_A on B, p_B on A).
- **Image (optional):** `02_pair_selection/results/fig02_regression_ordering_pvalues.png`

### Slide 7 — Multiple-testing correction (Phase 2)
- Rules: naive p < 0.05; Bonferroni p < 0.05/190 ≈ 0.00026 (controls FWER); Benjamini–Hochberg (controls FDR).
- Under H₀, p ~ Uniform(0, 1) per ordering; the max of two is conservative.
- False positives V ~ Binomial(190, 0.05): E[V] = 9.5, SD = 3.0. Observed 7 → P(V ≤ 7) = 0.26.
- Result: only V–MA survives both corrections.
- **Images:** `02_pair_selection/results/fig03_pvalue_histogram_190_pairs.png` and
  `02_pair_selection/results/fig04_naive_vs_bonferroni_vs_fdr.png`

### Slide 8 — The shortlist is fragile
- Table of p-values (raw vs. log prices, same regression direction), cutoff 0.00026:
  WMT–MA 0.00011 → 0.0016; WMT–V 0.00024 → 0.00061; V–MA 0.00088 → 0.00019.
- Pairs near the cutoff flip with one modelling choice. No image; use a table.

### Slide 9 — Trading rule and backtest (Phase 3)
- z_t = (s_t − s̄_t) / σ̂_t over 60 days; if spread stationary, z_t ≈ N(0, 1).
- Enter |z| > 2, exit |z| < 0.5, stop |z| > 4; trade at next day's close (no look-ahead).
- Result: 14 trades, 10 profitable, 6.6% total; 2025 was −4.2%.
- **Image:** `03_trading_rule_backtest/results/fig01_vma_price_zscore_equity.png`

### Slide 10 — Why and how we bootstrap
- Why: heavy tails, autocorrelation, only 14 trades, one corrected pair.
- Moving block bootstrap: blocks of b = 20 days, 733 possible blocks, draw 38, B = 2,000
  resamples, 95% CI = [2.5th, 97.5th percentile].
- Valid if returns are roughly stationary and dependence fades within ~20 days.
- **Image:** `04_ttest_ci/results/fig02_vma_bootstrap_mean_return.png`

### Slide 11 — Is V–MA's return significant? (Phase 4)
- H₀: μ = 0 vs. H₁: μ ≠ 0, n = 752.
- t-test: t ~ t₇₅₁ under H₀; Newey–West (primary, 6 lags): t ≈ N(0, 1).
- Table: t-test t = 0.64, p = 0.525; Newey–West t = 0.69, p = 0.491; bootstrap CI [−0.00015, 0.00031].
- Conclusion based on Newey–West: fail to reject; the other two agree.
- **Images:** `04_ttest_ci/results/fig03_vma_ci_by_method.png` and
  `04_ttest_ci/results/fig01_vma_return_histogram_qq_acf.png` (QQ plot shows heavy tails)

### Slide 12 — Does correction help? (Phase 5)
- H₀: μ_C = μ_N vs. H₁: μ_C > μ_N (one-sided); D = r̄_C − r̄_N ≈ Normal by the CLT.
- Welch on Sharpe ratios needs ≥ 2 pairs per group → not computable (1 corrected pair).
- Sharpe: V–MA 0.37 vs. all six naive pairs (−0.30 to 0.24).
- Bootstrap D*: corrected ahead in 76.0%, 95% CI [−0.00023, 0.00045] → fail to reject.
- Observational comparison: groups are defined by the data, not randomly assigned.
- **Images:** `05_naive_vs_corrected/results/fig01_sharpe_by_pair.png` and
  `05_naive_vs_corrected/results/fig04_bootstrap_group_difference.png`

### Slide 13 — Power and interpretation
- Minimum detectable effect (80% power, α = 0.05): (1.96 + 0.84) × 0.000123 ≈ 0.0003/day ≈ 9%/year.
- Observed 0.000085/day ≈ 2%/year, about a quarter of that → non-significance expected.
- Adding 2025: Sharpe 0.96 → 0.37, bootstrap share 86% → 76% (relationships change; Clegg 2014).
- **Image:** `05_naive_vs_corrected/results/fig02_equity_curves_corrected_vs_naive.png`
- Optional: `05_naive_vs_corrected/results/fig03_pvalue_vs_sharpe.png`

### Slide 14 — Limitations and future work
- One corrected pair; 14 trades; bootstrap resamples pairs separately; no transaction costs; survivorship bias.
- Future: joint resampling across pairs; ANOVA on rule settings; re-run selection without 2020.

### Slide 15 — Thank you / questions
