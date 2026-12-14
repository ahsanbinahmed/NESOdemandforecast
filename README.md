# GB Overnight Demand Correction

A fixed adjustment to NESO's day-ahead national demand forecast, evaluated against Elexon Initial National Demand Outturn for midnight to 02:00 UK time.

Developed by **Ahsan bin Ahmed** as part of an energy forecasting portfolio.

## Latest prospective results — 14 December 2026

### Completed week: 7–13 December

Seven nights, 28 matched half-hours.

| Forecast | Half-hours | MAE (MW) | Bias (MW) | MAE reduction vs NESO |
|---|---:|---:|---:|---:|
| NESO original | 28 | 293.25 | +37.96 | +0.00% |
| Demand Correction | 28 | 307.85 | -87.08 | -4.98% |
| Demand Lab | 28 | 695.13 | -149.45 | -137.04% |

### Cumulative prospective results: 22 November–14 December

23 nights, 92 matched half-hours; four intervals per night with no missing dates.

| Forecast | Half-hours | MAE (MW) | Bias (MW) | MAE reduction vs NESO |
|---|---:|---:|---:|---:|
| NESO original | 92 | 387.74 | +91.67 | +0.00% |
| Demand Correction | 92 | 376.72 | -33.37 | +2.84% |
| Demand Lab | 92 | 522.68 | +17.71 | -34.80% |

### New week: 14 December only

One night, four half-hours; this is not a completed week.

| Forecast | Half-hours | MAE (MW) | Bias (MW) | MAE reduction vs NESO |
|---|---:|---:|---:|---:|
| NESO original | 4 | 214.00 | -214.00 | +0.00% |
| Demand Correction | 4 | 339.04 | -339.04 | -58.43% |
| Demand Lab | 4 | 325.56 | -325.56 | -52.13% |

NESO has the lowest MAE for the completed week. Demand Lab nightly MAE reached 1,268.39 MW on 12 December and 1,677.24 MW on 13 December, versus NESO MAE of 435.00 MW and 153.50 MW respectively. The causes of these misses have not yet been established. Cumulative Demand Lab bias is close to zero, but its MAE is higher than NESO: opposing errors cancel in bias. The model remains `november-2026-frozen-v1`, with no retuning in this update. Historical development backtests remain separate from prospective results.

[Full report and evidence limitations](reports/prospective-2026-12-14.md) · [Daily summaries](data/prospective_daily_summary.csv) · [MAE and bias CSV](data/prospective_mae_bias.csv)

## Historical evaluation through 18 November 2026

| Forecast | Matched half-hours | MAE MW | Bias MW |
|---|---:|---:|---:|
| NESO original | 1,248 | 509.0 | +215.8 |
| NESO plus fixed correction | 1,248 | 483.5 | +90.8 |

The fixed correction reduced average absolute forecast error by **25.5 MW, or 5.0%**, across these matched intervals.

The adjustment was estimated separately for the four overnight slots using January–November 2025 forecast errors. Its settings remain fixed during the 2026 comparison.

## November 2026 reconstruction

| Scope | Half-hours | Original MAE MW | Corrected MAE MW | Original bias MW | Corrected bias MW |
|---|---:|---:|---:|---:|---:|
| All nights from 1–18 November | 72 | 547.3 | 489.1 | +336.4 | +211.3 |
| Dates matched to Demand Lab | 64 | 556.8 | 487.7 | +416.1 | +291.1 |

The all-night correction comparison includes every overnight half-hour from 1–18 November. The 64-interval subset supports comparison with the separate Demand Lab model.

These corrected forecasts were reconstructed from archived issues after delivery. Prospective recording and historical reconstruction have different evidential status.

[Daily November results](reports/november-2026.md)

## Interpretation

MAE measures the average size of the miss. Bias averages actual demand minus forecast, so a positive value indicates underforecasting on average. Individual nights can worsen after applying the correction.

The figures describe forecast accuracy. Electricity, financial and carbon savings would require evidence of changed operational decisions and outcomes.

## Method

The benchmark selects the latest NESO National Demand Forecast issued by 09:15 UK time on the previous day. A fixed slot-specific adjustment is added to it. Actual demand is Elexon's Initial National Demand Outturn. Comparison periods and matched coverage are stated alongside every summary.

The wider [Demand Lab](https://github.com/ahsanbinahmed/GB-Demand-Forecast-Lab) project develops a separate demand forecast using historical demand, weather, calendar information and public embedded-generation forecasts.

## Sources

[Elexon National Demand Forecast](https://bmrs.elexon.co.uk/api-documentation/endpoint/datasets/NDF) · [Elexon demand outturn](https://bmrs.elexon.co.uk/demand-forecast)
