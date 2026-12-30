# Getting started — Smart Room Occupancy Estimation

This guide is designed for a participant who has completed a course or bootcamp and is starting their first independently delivered professional project. It provides a path, not a completed solution.

## Before you start

- Read the [main README](../README.md) and [business case](BUSINESS_CONTEXT.md).
- Basic prerequisites: familiarity with files, Git/GitHub, and the tools named below. It is fine to learn one unfamiliar tool during the assignment.
- Create your own delivery repository; preserve the specification and document the master commit you used. Keep data local and never publish secrets.
- Python, pandas, scikit-learn, matplotlib and optional Jupyter; no physical sensors or cameras required.
- For Python work, create an isolated environment (`python -m venv .venv`); activate it on your OS, install the packages your chosen method requires and record tested versions in `requirements.txt` or equivalent. For GUI tools, record product/version and save an editable project file.
- Learning references: [Scikit-learn model evaluation](https://scikit-learn.org/stable/modules/model_evaluation.html) · [Time series cross-validation](https://scikit-learn.org/stable/modules/cross_validation.html#time-series-split).

## Milestone 1 — First working session (30–90 minutes, excluding large downloads/installation)

1. Open the [UCI Room Occupancy Estimation dataset](https://archive.ics.uci.edu/dataset/864/room+occupancy+estimation). Read the variables and collection setting.
2. Select **Download** or use the publisher-listed [ZIP](https://archive.ics.uci.edu/static/public/864/room%2Boccupancy%2Bestimation.zip). Extract `Occupancy_Estimation.csv` (inspect archive names if changed).
3. Inspect the Date/Time columns, sensor columns (temperature, light, sound, CO₂ and motion) and target `Room_Occupancy_Count`. Check actual classes and timestamps before choosing features.

1. Confirm your file can be opened (or queried) and inspect the first few rows or records.
2. Write down the field names, units, source date, data grain and apparent quality issues. Record source provenance in the [data source documentation](../data/README.md).
3. Confirm your first checkpoint: **You can open the CSV, construct a timestamp, display observed occupancy classes and inspect the sensor values.** If this fails, resolve it before building.

## Milestone 2 — Decide the scope and success measures (day 1–2)

Write `docs/01-discovery/requirements.md` in your own repository. In plain language, record the decision, stakeholder, scope, inputs, outputs and how you will verify them.

- Decision: Decide if occupancy sensing merits a monitored pilot, retain majority baseline or revise, with classes and temporal conditions where errors remain.
- Bounded scope: UCI dataset 864, one room, integer occupancy classes actually observed, strictly chronological 60/20/20 split (adapt boundary to avoid same timestamp across sets), majority baseline + 1 classifier. No camera input.
- Required questions:
  - How well can sensor readings estimate the number of people in the room?
  - Does a classifier outperform predicting the most common occupancy count?
  - Which occupancy levels cause the most mistakes, and how large are count errors?
- Record KPI definitions before analysis, using [success metrics](SUCCESS_METRICS.md). Freeze sample/split choices before scoring where applicable.

## Milestone 3 — Build and investigate (days 2–5, extend within timebox if needed)

### Step 1: Explore and split
Combine Date and Time, sort chronologically, inspect missingness, class counts and duplicate timestamps. Freeze chronological 60/20/20 train/validation/test boundaries without dividing equal timestamps.

### Step 2: Build baseline
Predict the most frequent training count; score the held-out timestamps using the required metrics.

### Step 3: Train one classifier
Use a simple model such as random forest or logistic regression, fit preprocessing only on training and tune via validation.

Save reproducible code, queries or editable report files and intermediate evidence. Keep a short log of decisions and issues; don't copy an existing fully completed solution.

## Milestone 4 — Validate the result (days 5–7)

Compare both on identical test rows; report macro-F1, accuracy, count MAE, per-class recall and class supports; plot the confusion matrix and examine five errors.

Run and record these project-specific checks:

- **T1 Time leakage:** Compare min/max times and overlaps between sets. Expected: Strict chronological boundaries; no shared timestamp groups.
- **T2 Feature check:** Inspect model input and fitted transformer provenance. Expected: No target/target-derived or future observations; training-only fit.
- **T3 Baseline:** Manually verify majority class calculated on train. Expected: Matches baseline predictions across test.
- **T4 Metric check:** Independently score 5 test predictions/aggregate confusion totals. Expected: Correct absolute errors and counts; denominators match.
- **T5 Rerun:** Reproduce predictions with frozen split, seed and dependency versions. Expected: Identical rows/metrics or documented variation.

A failure is a finding, not something to hide. Record exact observations, remediation and retest or mark the check blocked with an explanation. Keep source facts, fixtures and assumptions visibly separate.

## Milestone 5 — Communicate and submit (final days)

Explain if a small trial is justified and why one experimental room cannot establish accuracy in other buildings.

- D1: `config/time_split.json`, `docs/01-discovery/requirements.md` — time/class inventory, source and input features.
- D2: `analysis/occupancy_model.ipynb` or scripts — preprocessing, majority baseline and trained classifier.
- D3: `evaluation/predictions.csv`, `outputs/metrics.csv`, `outputs/confusion_matrix.png` — held-out evidence and class support.
- D4: `docs/03-validation/test_results.csv` — T1–T5 and five error examples.
- D5: `docs/04-handover/recommendation.md` — pilot/rework decision and generalisation limitations.
- D6: complete the final submission and contribution record, with reviewer access.

Re-run from your documented setup, confirm links open, and apply the [assessment rubric](ASSESSMENT_RUBRIC.md). Submit following the [submission guide](../submission/SUBMISSION_GUIDE.md).

## Common difficulties

A class absent from train/test must be disclosed. Do not shuffle chronological samples or fill labels. Fit transformation parameters on training only.

If a publisher changes a download, document the original link, observed change and approved alternative before continuing. The source links are provider pointers, not a guarantee that every environment can download or restore the data. Do not manufacture missing source records.

## Worked interpretation (illustrative, not project output)

Actual counts [0,1,2], predictions [0,2,2]: accuracy=2/3, MAE=(0+1+0)/3=0.333 people. Evaluate same timestamp set for both methods.

Your submission should contain your own observed values and a clear decision based on them.
