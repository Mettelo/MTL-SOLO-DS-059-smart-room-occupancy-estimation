# MTL-SOLO-DS-059 — Smart Room Occupancy Estimation

**Mettelo Solo Project** | Data Science / Machine Learning | Beginner–Intermediate | 7–10 days | 1 participant

## Challenge
Facilities staff need a privacy-conscious estimate of room occupancy using sensors already installed in meeting space. Camera monitoring is not acceptable. A small experiment should quantify whether available measurements support occupancy estimation.

Predict the recorded number of occupants (or supported occupancy classes) using only available non-image environmental sensor readings, and evaluate errors on a held-out period.

## Business decision
Is a lightweight sensor model sufficiently reliable to warrant a monitored pilot, and what occupancy classes are hardest to distinguish?

## Commissioned decision and success outcomes
Decide if occupancy sensing merits a monitored pilot, retain majority baseline or revise, with classes and temporal conditions where errors remain.

**Bounded delivery:** UCI dataset 864, one room, integer occupancy classes actually observed, strictly chronological 60/20/20 split (adapt boundary to avoid same timestamp across sets), majority baseline + 1 classifier. No camera input.

| Metric | Formula / interpretation | Success target or reporting obligation |
|---|---|---|
| K1 — Macro-F1 | Mean declared supported class F1 on frozen test rows; absent class handling explicit. | Report comparison; proposed pilot ≥0.75 and improvement vs baseline (if class support sufficient). |
| K2 — Accuracy | Correct class predictions / evaluated rows. | Report both methods plus test size. |
| K3 — Count MAE | Mean \|actual occupancy count − predicted count\| in people. | Report both and compare; no invented sensor accuracy. |
| K4 — Per-class recall | Correct predictions for class / actual test records in class. | Report all supported classes and absent classes; caution low support. |

These are assignment-level evidence requirements and illustrative pilot targets, not promised performance. The success of the submission is shown by reproducible results, executed checks and a justified decision even if a prototype does not exceed its target.

## Core objectives
1. Profile readings, timestamps, class counts and missing values. Confirm the actual occupancy label and allowed sensor features.
2. Use chronological train/validation/test split (e.g. 60/20/20); check class coverage; if gaps exist, report rather than shuffle adjacent rows. Establish majority/class-frequency baseline.
3. Fit a lightweight classifier (e.g. logistic regression or random forest) and compare to baseline on validation; fit preprocessing only on training data.
4. Report test macro-F1, accuracy, per-class recall, confusion matrix and count MAE if ordered classes; report when classes are missing. Inspect at least five errors and note temporal correlation.
5. Produce a small model prediction demo using held-out sensor rows and recommendations for a human-monitored pilot.

## Official / published dataset
[UCI Room Occupancy Estimation dataset, ID 864](https://archive.ics.uci.edu/dataset/864/room+occupancy+estimation)

CC BY 4.0: use UCI dataset citation/DOI from card, credit creators and state adaptations. No camera footage/personal identification.

Raw data is sourced from the provider using the acquisition instructions, not bundled in this specification repo. Use the specified manageable subset. Source metadata must be captured before analysis.

## Required artefacts (D1–D6)
- **D1:** `config/time_split.json`, `docs/01-discovery/requirements.md` — time/class inventory, source and input features.
- **D2:** `analysis/occupancy_model.ipynb` or scripts — preprocessing, majority baseline and trained classifier.
- **D3:** `evaluation/predictions.csv`, `outputs/metrics.csv`, `outputs/confusion_matrix.png` — held-out evidence and class support.
- **D4:** `docs/03-validation/test_results.csv` — T1–T5 and five error examples.
- **D5:** `docs/04-handover/recommendation.md` — pilot/rework decision and generalisation limitations.
- **D6:** `submission/FINAL_SUBMISSION.md` and `CONTRIBUTIONS.md` — final commit/tag, all D/AC/T/K evidence, setup commands, reviewer access and assistance declaration.

See [deliverable evidence requirements](project/DELIVERABLES.md).

## Recommended stack
Python, pandas, scikit-learn, matplotlib, Jupyter.

The core solution must be achievable without a required paid API, cloud subscription or production deployment. A local/free equivalent is acceptable. Timebox optional extensions; do not expand the scope.

## Start here
- [Business case study](project/BUSINESS_CONTEXT.md)
- [Project brief](project/PROJECT_BRIEF.md)
- [Required deliverables](project/DELIVERABLES.md)
- [Acceptance criteria](project/ACCEPTANCE_CRITERIA.md)
- [Repository structure](project/REPOSITORY_STRUCTURE.md)
- [Data acquisition and source licence](data/README.md)
- [Solo contribution standard](CONTRIBUTIONS.md)
- [Submission guide](submission/SUBMISSION_GUIDE.md)
- [Final submission template](submission/FINAL_SUBMISSION.md)

- [Requirements and traceability](project/REQUIREMENTS_TRACEABILITY.md)
- [Success metrics](project/SUCCESS_METRICS.md)
- [Assessment rubric](project/ASSESSMENT_RUBRIC.md)
- [Local build guide](project/LOCAL_BUILD_GUIDE.md)
- [Data source register](data/SOURCE_REGISTER.md)

## Repository identity

Catalogue ID: `MTL-SOLO-DS-059`. Intended canonical repository name: `MTL-SOLO-DS-059-smart-room-occupancy-estimation`. Until the GitHub repository is renamed, its current URL remains valid.

## Solo submission
This repository is the challenge specification. Create your own delivery repository named `MTL-SOLO-DS-059-<your-handle>` (or equivalent), invite your designated Mettelo reviewer, follow the repository structure, complete the final submission template, tag `v1.0-mettelo-submission`, and submit its URL. Work independently and declare external or AI-assisted contributions. Do not submit credentials or large raw files.

## Scope boundary
No cameras, personal identification, building control automation, full deployment or generalisation to other rooms.

---
**Mettelo — Built for What’s Next**
