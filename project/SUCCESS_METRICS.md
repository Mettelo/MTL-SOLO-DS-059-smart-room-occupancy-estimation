# Success outcomes and measurement contract

**Business decision:** Decide if occupancy sensing merits a monitored pilot, retain majority baseline or revise, with classes and temporal conditions where errors remain.

**Tested scope:** UCI dataset 864, one room, integer occupancy classes actually observed, strictly chronological 60/20/20 split (adapt boundary to avoid same timestamp across sets), majority baseline + 1 classifier. No camera input.

| Metric | Formula / interpretation | Success target or reporting obligation |
|---|---|---|
| K1 — Macro-F1 | Mean declared supported class F1 on frozen test rows; absent class handling explicit. | Report comparison; proposed pilot ≥0.75 and improvement vs baseline (if class support sufficient). |
| K2 — Accuracy | Correct class predictions / evaluated rows. | Report both methods plus test size. |
| K3 — Count MAE | Mean \|actual occupancy count − predicted count\| in people. | Report both and compare; no invented sensor accuracy. |
| K4 — Per-class recall | Correct predictions for class / actual test records in class. | Report all supported classes and absent classes; caution low support. |

## Worked calculation (illustrative only)
Actual counts [0,1,2], predictions [0,2,2]: accuracy=2/3, MAE=(0+1+0)/3=0.333 people. Evaluate same timestamp set for both methods.

## Completion versus usefulness
Hard gates: source rights/provenance, required outputs, no fabricated results, test integrity, correct calculations, reproducibility and business recommendation. Proposed prototype performance targets (accuracy, coverage, forecast improvement) test a hypothesis; a miss requires a candid documented outcome, not a manipulated result. No claim of production performance or savings without measured evidence.

Record each K1–K4 in `outputs/metrics.csv` or equivalent with metric_id, scope, method, numerator, denominator, value, unit, target, status, evidence_path. Use blank/NA only where a ratio is undefined or a metric unsupported; state reason. Do not count unavailable data as zero.