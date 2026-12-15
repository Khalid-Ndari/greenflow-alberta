# Methodology and Limits

## Scope

- **Source:** AER ST60 monthly battery-level reporting, January 2020 – September 2026.
- **Early-warning window:** the latest six months (April – September 2026).
- **Historical view:** complete calendar years 2020 – 2025.
- **Grain:** one row per battery per month (689K rows loaded).

## Measures

### Methane-weighted volume (MAV)

```
MAV = 0.90 × vented m³ + 0.018 × flared m³
```

| Factor | Meaning |
|---|---|
| 0.90 | Assumed methane fraction of vented gas |
| 0.018 | 2% of flared gas left unburned (98% flare efficiency) × 0.90 methane |

### Methane intensity (MAGDI)

```
MAGDI = MAV ÷ production BOE × 1,000      (m³ MAV per 1,000 BOE)
BOE   = oil m³ × 6.29 + gas 10³m³ × 5.89
```

### Gas disposal intensity (context only)

```
(vented m³ + flared m³) ÷ BOE
```

## Flags, score and tiers

| Flag | Rule |
|---|---|
| F1 — High intensity | Six-month MAGDI above the median of eligible operators |
| F2 — Rising trend | MAGDI in the last 3 months more than 10% above the previous 3 months |
| F3 — High volume | Top 25% of eligible operators by MAV |

**Score = F1 + F2 + F3**

| Score | Tier |
|---|---|
| 0 | Low signal |
| 1 | Watch |
| 2 | Review |
| 3 | Priority |

Benchmarks are calculated province-wide (no separate peer groups).

## Eligibility

An operator is scored when it reported production greater than zero in all six months of the window.

| Status | Operators | Share |
|---|---|---|
| Eligible, scored | 315 | 86.5% |
| Excluded — missing months (1–5 of 6) | 36 | 9.9% |
| Excluded — no production | 13 | 3.6% |
| **Total reporting** | **364** | **100%** |

## Sensitivity tests

### Flare efficiency

| Flare efficiency | Priority | Review | Watch |
|---|---|---|---|
| 98% — 2% unburned (default) | 8 | 80 | 142 |
| 91% — 9% unburned (field-measured) | 7 | 77 | 153 |

### Rising-trend threshold (Flag 2)

| Threshold | Flagged as rising | Priority | Review | Watch | Low signal |
|---|---|---|---|---|---|
| 5% | 109 | 10 | 87 | 141 | 77 |
| **10% (default)** | **90** | **8** | **80** | **142** | **85** |
| 15% | 77 | 7 | 72 | 148 | 88 |
| 20% | 63 | 5 | 66 | 152 | 92 |

The Priority and Review tiers stay fairly stable across both tests, which supports using the defaults.

## Data quality checks

- Totals reconcile to the published AER ST60 figures
- No duplicate battery-months
- No orphan keys between fact and dimension tables
- No negative volumes
- Operators matched by operator code, so 46 renamed operators keep a single history

## Refresh

Monthly, automated through an Azure Data Factory trigger:
`PL_Load_Monthly → PL_Load_Staging → Power BI refresh`

## Limits

- MAGDI is an index of **reported** venting and flaring, not measured emissions. Leaks, pneumatic devices, tanks and compressors are not covered.
- The 0.90 methane fraction and 98% flare efficiency are assumptions.
- Thresholds are analytical choices, not AER rules.
- Tiers are review priorities, **not compliance findings**.
- Battery locations on the map are approximate (± 2 km).
