# Required Deliverables — D1–D6

## Mandatory data readiness gate (part of acquisition/discovery deliverable)

Before analysis, include the actual file name(s), source URL/edition, access date, byte size/hash, field mapping, five-row/cell inspection and scope/filter counts in `data/metadata/SOURCE_MANIFEST.md`. Demonstrate the approved source was opened and the required fields exist. Follow [download and access guide](../data/DOWNLOAD_GUIDE.md). If blocked, log the URL, problem and attempted equivalent route and obtain reviewer approval before using a different dataset. No screenshot-only deliverable or fabricated result.


Every output must have an executable or editable artefact where relevant, evidence of the result, date and status. Equivalent formats/paths are accepted only with an explicit mapping in the final evidence index. This is a solo assignment; do not add enterprise or team-sized requirements. No completed values in this master are claimed.

| ID | Required output and minimum contents | Requirement / gate |
|---|---|---|
| D1 | `config/time_split.json`, `docs/01-discovery/requirements.md` — time/class inventory, source and input features. | R1, AC1 |
| D2 | `analysis/occupancy_model.ipynb` or scripts — preprocessing, majority baseline and trained classifier. | R2–R3, AC2 |
| D3 | `evaluation/predictions.csv`, `outputs/metrics.csv`, `outputs/confusion_matrix.png` — held-out evidence and class support. | R3–R4, AC3 |
| D4 | `docs/03-validation/test_results.csv` — T1–T5 and five error examples. | R4, AC4 |
| D5 | `docs/04-handover/recommendation.md` — pilot/rework decision and generalisation limitations. | R5, AC5 |
| D6 | `submission/FINAL_SUBMISSION.md` and `CONTRIBUTIONS.md` — final commit/tag, all D/AC/T/K evidence, setup commands, reviewer access and assistance declaration. | AC6 |

## D1 — Discovery and source freeze
Before implementing, record the problem, R1–R5, decision, exact source/file/version, licence/credit, rights exceptions, scope, grain, data types, missing/suppressed rules, original SHA-256 and count/period, selected fields and predeclared metric or evaluation rules. Provide a source manifest and explain deviations. Do not use undocumented alternative data.

## D2 — Core implementation
`analysis/occupancy_model.ipynb` or scripts — preprocessing, majority baseline and trained classifier.

`evaluation/predictions.csv`: timestamp, split, actual_count, majority_prediction, model_prediction, correct, abs_count_error. `outputs/metrics.csv`: method, metric, value, numerator_if_applicable, denominator, units.

Document actual commands, exact dependency versions, configuration and critical implementation decisions. Keep raw data unchanged. The deliverable must work on normal local equipment and not require paid infrastructure. Include open/refresh instructions for reports.

## D3 — Measurable outputs
`evaluation/predictions.csv`, `outputs/metrics.csv`, `outputs/confusion_matrix.png` — held-out evidence and class support.

| Metric | Formula / interpretation | Success target or reporting obligation |
|---|---|---|
| K1 — Macro-F1 | Mean declared supported class F1 on frozen test rows; absent class handling explicit. | Report comparison; proposed pilot ≥0.75 and improvement vs baseline (if class support sufficient). |
| K2 — Accuracy | Correct class predictions / evaluated rows. | Report both methods plus test size. |
| K3 — Count MAE | Mean \|actual occupancy count − predicted count\| in people. | Report both and compare; no invented sensor accuracy. |
| K4 — Per-class recall | Correct predictions for class / actual test records in class. | Report all supported classes and absent classes; caution low support. |

Every reported metric must include observed result, unit, scope, denominator where applicable, source/implementation evidence and target status. A screenshot without data lineage and a file with no observed output are insufficient.

## D4 — Validation
Execute T1–T5 in [acceptance criteria](ACCEPTANCE_CRITERIA.md). Use `docs/03-validation/test_results.csv`; fill actual observations, evidence path, status, defect and retest. Include the independent reconciliation specified by the project. Illustrative fixture: Actual counts [0,1,2], predictions [0,2,2]: accuracy=2/3, MAE=(0+1+0)/3=0.333 people. Evaluate same timestamp set for both methods.

## D5 — Sponsor handover
Provide a one-page recommendation (approximately 300–500 words) and runbook: 3 concrete findings with numbers/denominators or verified outputs, decision (Decide if occupancy sensing merits a monitored pilot, retain majority baseline or revise, with classes and temporal conditions where errors remain.), at least 2 next steps, at least 1 risk/unknown preventing a stronger claim, and actual target achievement/miss. If a target fails, recommend rework or retaining the existing process. Optional 3–5 minute walkthrough; not a prerequisite.

## D6 — Submission
Complete the final template with Git commit/tag, exact artefact paths, evidence for each D/AC/T/K identifier, cost, actual contribution and any external/AI assistance. Mettelo reviewer access required. No forced perfection or invented results.
