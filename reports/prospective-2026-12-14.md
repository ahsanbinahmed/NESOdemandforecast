# Prospective forecast evaluation — 14 December 2026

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

## All reporting weeks

### Week starting 2026-11-16

| Forecast | Half-hours | MAE (MW) | Bias (MW) | MAE reduction vs NESO |
|---|---:|---:|---:|---:|
| NESO original | 4 | 137.75 | +137.75 | +0.00% |
| Demand Correction | 4 | 74.03 | +12.71 | +46.26% |
| Demand Lab | 4 | 354.81 | -354.81 | -157.57% |

### Week starting 2026-11-23

| Forecast | Half-hours | MAE (MW) | Bias (MW) | MAE reduction vs NESO |
|---|---:|---:|---:|---:|
| NESO original | 28 | 414.36 | +388.14 | +0.00% |
| Demand Correction | 28 | 323.29 | +263.10 | +21.98% |
| Demand Lab | 28 | 455.78 | +179.86 | -10.00% |

### Week starting 2026-11-30

| Forecast | Half-hours | MAE (MW) | Bias (MW) | MAE reduction vs NESO |
|---|---:|---:|---:|---:|
| NESO original | 28 | 516.14 | -114.00 | +0.00% |
| Demand Correction | 28 | 547.63 | -239.04 | -6.10% |
| Demand Lab | 28 | 469.28 | +124.97 | +9.08% |

### Week starting 2026-12-07

| Forecast | Half-hours | MAE (MW) | Bias (MW) | MAE reduction vs NESO |
|---|---:|---:|---:|---:|
| NESO original | 28 | 293.25 | +37.96 | +0.00% |
| Demand Correction | 28 | 307.85 | -87.08 | -4.98% |
| Demand Lab | 28 | 695.13 | -149.45 | -137.04% |

### Week starting 2026-12-14

| Forecast | Half-hours | MAE (MW) | Bias (MW) | MAE reduction vs NESO |
|---|---:|---:|---:|---:|
| NESO original | 4 | 214.00 | -214.00 | +0.00% |
| Demand Correction | 4 | 339.04 | -339.04 | -58.43% |
| Demand Lab | 4 | 325.56 | -325.56 | -52.13% |


## Method and evidence

All errors were recalculated from the supplied local interval export and reconciled with all 18 weekly and cumulative summary rows. Positive bias means underforecasting (actual minus forecast). Negative MAE reduction means worse accuracy than NESO. The first and current reporting weeks are partial.

The export labels all 92 intervals prospective and uses `november-2026-frozen-v1` throughout. No model, feature or blend-weight changes were made. The original prediction JSON files for every night were not independently re-audited; this export alone does not prove every recording timestamp.

The local status generated 14 December at 12:27 UTC reports 23 scored nights and four predictions for 15 December saved at 09:17:16 UTC, using inputs received at 09:14:03 UTC before the 09:15 input deadline. Saving occurred after the input deadline but before the target night.

The NESO benchmark is the latest previous-day National Demand Forecast by 09:15 UK time. Actuals are Elexon Initial National Demand Outturn. Demand Correction adds fixed per-slot adjustments estimated from January–November 2025 errors. Demand Lab uses past demand, calendar, weather and embedded-wind generation forecasts, without NESO demand forecasts as model inputs.

Historical 2026 results were inspected during model development and are development-influenced backtests, not an untouched independent test. They remain separate from prospective evidence. This short sample does not establish long-term superiority. Reduced forecast error does not demonstrate energy, financial or carbon savings. Only daily aggregates and summary metrics are published; model code and interval records remain private.
