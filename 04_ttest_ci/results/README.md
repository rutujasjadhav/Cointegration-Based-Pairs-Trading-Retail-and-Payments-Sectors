# Notebook 04 — Significance of V–MA's returns: results

Figures from `04_test_ci.ipynb`. Test: H₀: μ = 0 vs. H₁: μ ≠ 0 on n = 752 daily returns.

| Figure | What it shows | What to say statistically | Slide |
|---|---|---|---|
| `fig01_vma_return_histogram_qq_acf.png` | V–MA daily returns: histogram, QQ plot vs. normal, autocorrelation | QQ points bend away from the line at the ends → **heavy tails**; autocorrelation is mild → plain t-test assumptions are doubtful, favour Newey–West and bootstrap | **11 — Significance** |
| `fig02_vma_bootstrap_mean_return.png` | 2,000 block-bootstrap resampled means with the 95% interval | The middle 95% of resampled means, [−0.00015, 0.00031], contains 0 → cannot rule out μ = 0 | **10 — Bootstrap** |
| `fig03_vma_ci_by_method.png` | Mean daily return with 95% CI from t-test, Newey–West, bootstrap | All three intervals contain 0; Newey–West is the primary test | **11 — Significance** |

| Method | Reference distribution under H₀ | Statistic | p-value | 95% CI |
|---|---|---|---|---|
| t-test | t₇₅₁ | 0.64 | 0.525 | [−0.00018, 0.00035] |
| Newey–West (primary, 6 lags) | N(0, 1) | 0.69 | 0.491 | [−0.00016, 0.00033] |
| Block bootstrap | resampled means | — | — | [−0.00015, 0.00031] |

Mean daily return 0.000085; annualized Sharpe ratio 0.37. **Fail to reject H₀.**
