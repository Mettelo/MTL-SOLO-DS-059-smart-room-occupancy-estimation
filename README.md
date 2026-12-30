# Smart Room Occupancy Estimation

**MTL-SOLO-DS-059 · Mettelo Solo Project · Data Science / Machine Learning · Beginner–Intermediate · 7–10 days · One participant**

## 1. What you are building

Facilities staff need a privacy-conscious estimate of room occupancy using sensors already installed in meeting space. Camera monitoring is not acceptable. A small experiment should quantify whether available measurements support occupancy estimation.

Your task: **Predict the recorded number of occupants (or supported occupancy classes) using only available non-image environmental sensor readings, and evaluate errors on a held-out period.**

**Who needs your work?** Facilities analyst at a fictional office building. At the end, your evidence should help them answer: Is a lightweight sensor model sufficiently reliable to warrant a monitored pilot, and what occupancy classes are hardest to distinguish?

This is a bounded, simulated professional assignment using published data. You are not expected to build a production system, and you do not need a team or a paid service.

## 2. Start here: get the data

**Download first:** [Data download and access guide](data/DOWNLOAD_GUIDE.md) — direct file links, alternate publisher routes, exact file choices, large-file handling and first data check.

- [UCI ZIP](https://archive.ics.uci.edu/static/public/864/room%2Boccupancy%2Bestimation.zip)
- [UCI data card and downloader](https://archive.ics.uci.edu/dataset/864/room+occupancy+estimation)



**Dataset:** [UCI Room Occupancy Estimation dataset, ID 864](https://archive.ics.uci.edu/dataset/864/room+occupancy+estimation).

1. Open the [UCI Room Occupancy Estimation dataset](https://archive.ics.uci.edu/dataset/864/room+occupancy+estimation). Read the variables and collection setting.
2. Select **Download** or use the publisher-listed [ZIP](https://archive.ics.uci.edu/static/public/864/room%2Boccupancy%2Bestimation.zip). Extract `Occupancy_Estimation.csv` (inspect archive names if changed).
3. Inspect the Date/Time columns, sensor columns (temperature, light, sound, CO₂ and motion) and target `Room_Occupancy_Count`. Check actual classes and timestamps before choosing features.

**What to look for:** Date/time; temperature, light, sound, CO2 and other sensor measurements as documented; Room_Occupancy_Count or actual target name. Exclude any field derived from occupancy labels or unavailable at inference.

**Data scope:** UCI dataset 864, one room, integer occupancy classes actually observed, strictly chronological 60/20/20 split (adapt boundary to avoid same timestamp across sets), majority baseline + 1 classifier. No camera input.

**Licence and attribution:** CC BY 4.0: use UCI dataset citation/DOI from card, credit creators and state adaptations. No camera footage/personal identification. Record the exact file, version, acquisition date, licence, hash where applicable and original source in your source manifest. Keep raw files locally; do not automatically publish them. See the [data guide](data/README.md) and [source register](data/SOURCE_REGISTER.md).

## 3. Questions your work must answer

1. How well can sensor readings estimate the number of people in the room?
2. Does a classifier outperform predicting the most common occupancy count?
3. Which occupancy levels cause the most mistakes, and how large are count errors?

These questions guide the analysis or build; the final recommendation should answer each with measured evidence, not assumed results.

## 4. How to complete the project

| Stage | What to do |
|---|---|
| 1. Explore and split | Combine Date and Time, sort chronologically, inspect missingness, class counts and duplicate timestamps. Freeze chronological 60/20/20 train/validation/test boundaries without dividing equal timestamps. |
| 2. Build baseline | Predict the most frequent training count; score the held-out timestamps using the required metrics. |
| 3. Train one classifier | Use a simple model such as random forest or logistic regression, fit preprocessing only on training and tune via validation. |
| 4. Evaluate | Compare both on identical test rows; report macro-F1, accuracy, count MAE, per-class recall and class supports; plot the confusion matrix and examine five errors. |
| 5. Recommend | Explain if a small trial is justified and why one experimental room cannot establish accuracy in other buildings. |

**First checkpoint:** You can open the CSV, construct a timestamp, display observed occupancy classes and inspect the sensor values.

**Tools:** Python, pandas, scikit-learn, matplotlib and optional Jupyter; no physical sensors or cameras required. If you are new to the tools, start with the [guided walkthrough](project/GETTING_STARTED.md), which includes setup, checkpoints and troubleshooting. Learn the relevant concepts using [Scikit-learn model evaluation](https://scikit-learn.org/stable/modules/model_evaluation.html) · [Time series cross-validation](https://scikit-learn.org/stable/modules/cross_validation.html#time-series-split).

## 5. What you must submit

- **D1:** `config/time_split.json`, `docs/01-discovery/requirements.md` — time/class inventory, source and input features.
- **D2:** `analysis/occupancy_model.ipynb` or scripts — preprocessing, majority baseline and trained classifier.
- **D3:** `evaluation/predictions.csv`, `outputs/metrics.csv`, `outputs/confusion_matrix.png` — held-out evidence and class support.
- **D4:** `docs/03-validation/test_results.csv` — T1–T5 and five error examples.
- **D5:** `docs/04-handover/recommendation.md` — pilot/rework decision and generalisation limitations.
- **D6:** `submission/FINAL_SUBMISSION.md` and `CONTRIBUTIONS.md` — final commit/tag, evidence links, run instructions and assistance disclosure.

The [deliverables guide](project/DELIVERABLES.md) specifies the contents and evidence required for each deliverable. An editable report or runnable code is required where specified; screenshots alone are not enough.

## 6. How you know you have finished

- Time split and feature availability documented; no leakage from future data or label-derived features.
- Baseline and one model evaluated with same fixed test set; class coverage explicit.
- At least five misclassifications investigated, or all if fewer exist.
- No claim that dataset generalises to other buildings without validation.
- All five specified validation tests have recorded results (pass, fail or blocked with evidence).
- All required metrics have measured values and denominators, and the recommendation follows the evidence.
- Another person can reproduce the work from your instructions.

**Metrics to report:** Macro-F1; Accuracy; Count MAE; Per-class recall. See [success metrics and targets](project/SUCCESS_METRICS.md) for exact formulas and proposed decision thresholds. A model that misses a proposed target can still be a good submission if evidence is honest and the decision is justified; do not invent results.

**Illustrative example (not actual data):** Actual counts [0,1,2], predictions [0,2,2]: accuracy=2/3, MAE=(0+1+0)/3=0.333 people. Evaluate same timestamp set for both methods.

## 7. Where to find the detailed instructions

| Read when | Document |
|---|---|
| Before you begin | [Guided walkthrough](project/GETTING_STARTED.md) • [Business case study](project/BUSINESS_CONTEXT.md) |
| Planning your work | [Project brief](project/PROJECT_BRIEF.md) • [Requirements and traceability](project/REQUIREMENTS_TRACEABILITY.md) • [Repository structure](project/REPOSITORY_STRUCTURE.md) |
| Building | [Local build guide](project/LOCAL_BUILD_GUIDE.md) • [Deliverables](project/DELIVERABLES.md) |
| Testing your work | [Success metrics](project/SUCCESS_METRICS.md) • [Acceptance criteria](project/ACCEPTANCE_CRITERIA.md) |
| Before submitting | [Assessment rubric](project/ASSESSMENT_RUBRIC.md) • [Submission guide](submission/SUBMISSION_GUIDE.md) |

## 8. Submit your own work

This is the master challenge repository. Create your own delivery repository named `MTL-SOLO-DS-059-<your-handle>` (or equivalent), follow the repository structure, invite your designated Mettelo reviewer, complete the [final submission template](submission/FINAL_SUBMISSION.md), tag `v1.0-mettelo-submission` and submit its URL. Follow the [solo contribution standard](CONTRIBUTIONS.md); declare assistance and do not commit credentials, environments or large raw files.

**Scope boundary:** No cameras, personal identification, building control automation, full deployment or generalisation to other rooms.

---
**Mettelo — Built for What’s Next**
