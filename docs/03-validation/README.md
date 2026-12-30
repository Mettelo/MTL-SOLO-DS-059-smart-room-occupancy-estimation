# Validation and assurance

Run all tests in [acceptance criteria](../../project/ACCEPTANCE_CRITERIA.md), complete `test_results.csv` with actual results, and attach independently calculated evidence. Record evaluator, timestamp, environment, defects and retests. Do not convert NOT RUN to PASS without proof.

| Test ID | Procedure | Expected observable result |
|---|---|---|
| T1 Time leakage | Compare min/max times and overlaps between sets. | Strict chronological boundaries; no shared timestamp groups. |
| T2 Feature check | Inspect model input and fitted transformer provenance. | No target/target-derived or future observations; training-only fit. |
| T3 Baseline | Manually verify majority class calculated on train. | Matches baseline predictions across test. |
| T4 Metric check | Independently score 5 test predictions/aggregate confusion totals. | Correct absolute errors and counts; denominators match. |
| T5 Rerun | Reproduce predictions with frozen split, seed and dependency versions. | Identical rows/metrics or documented variation. |

Report K1–K4 per [success metrics](../../project/SUCCESS_METRICS.md).