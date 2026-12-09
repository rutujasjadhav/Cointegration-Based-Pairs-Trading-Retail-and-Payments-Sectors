# Notebook 01 — Data exploration: results

Figures from `01_data_exploration.ipynb` (data: 19 Nov 2015 – 31 Dec 2025, 20 stocks).

| Figure | What it shows | What to say statistically | Slide |
|---|---|---|---|
| `fig01_raw_prices_all_stocks.png` | Raw price of each of the 20 stocks | Prices trend and wander: they are **non-stationary**, so we test spreads, not prices | Backup |
| `fig02_normalized_prices_by_sector.png` | Prices rescaled to start at 100, by sector | Payments is far more dispersed (driven by XYZ); Retail is steadier | **4 — Data** |
| `fig03_wmt_vs_ma.png` | Walmart vs. Mastercard, normalized | Two stocks can look linked by eye; a test is needed to tell real links from luck | **2 — Problem** |
| `fig04_wmt_vs_ma_covid_marked.png` | Same, with the March 2020 crash shaded | The crash is the largest outlier; all stocks fell together | Backup |
| `fig05_wmt_return_diagnostics.png` | WMT return histogram, 20-day rolling volatility, autocorrelation | Heavy tails (not normal), volatility clustering, small but non-zero autocorrelation → **i.i.d. assumption fails** | **5 — Independence** |
| `fig06_return_correlation_heatmap.png` | Correlation of daily returns, all 20 stocks | Same-sector stocks are most correlated; correlation measures co-movement of returns, not whether the price gap is stable | 4 (optional) |
