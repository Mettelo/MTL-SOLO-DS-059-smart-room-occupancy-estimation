# Project Brief — MTL-IND-DS-009

## 1. Business context
Facilities staff need a privacy-conscious estimate of room occupancy using sensors already installed in meeting space. Camera monitoring is not acceptable. A small experiment should quantify whether available measurements support occupancy estimation.

## 2. Problem statement
Predict the recorded number of occupants (or supported occupancy classes) using only available non-image environmental sensor readings, and evaluate errors on a held-out period.

## 3. Primary user and decision
Facilities analyst at a fictional office building.

Is a lightweight sensor model sufficiently reliable to warrant a monitored pilot, and what occupancy classes are hardest to distinguish?

## 4. Data scope and grain
UCI Room Occupancy Estimation dataset, ID 864 — [source](https://archive.ics.uci.edu/dataset/864/room+occupancy+estimation).

Download Occupancy_Estimation.csv using dataset Files tab or `ucimlrepo.fetch_ucirepo(id=864)`. Preserve date and time columns from original CSV; inspect actual feature and target names. Use recorded occupancy count, not derived proxy. Keep chronological order.

Date/time; temperature, light, sound, CO2 and other sensor measurements as documented; Room_Occupancy_Count or actual target name. Exclude any field derived from occupancy labels or unavailable at inference.

## 5. Required work
### 1. Work package 1
Profile readings, timestamps, class counts and missing values. Confirm the actual occupancy label and allowed sensor features.

### 2. Work package 2
Use chronological train/validation/test split (e.g. 60/20/20); check class coverage; if gaps exist, report rather than shuffle adjacent rows. Establish majority/class-frequency baseline.

### 3. Work package 3
Fit a lightweight classifier (e.g. logistic regression or random forest) and compare to baseline on validation; fit preprocessing only on training data.

### 4. Work package 4
Report test macro-F1, accuracy, per-class recall, confusion matrix and count MAE if ordered classes; report when classes are missing. Inspect at least five errors and note temporal correlation.

### 5. Work package 5
Produce a small model prediction demo using held-out sensor rows and recommendations for a human-monitored pilot.

## 6. Technology and delivery constraints
Python, pandas, scikit-learn, matplotlib, Jupyter. Use free/local tooling for the core. Record versions and local setup instructions, keep raw inputs unchanged, make configuration portable and limit data to the specified scope. Explain any deviations before interpreting results.

## 7. Out of scope
No cameras, personal identification, building control automation, full deployment or generalisation to other rooms.

## 8. Definition of success
- Time split and feature availability documented; no leakage from future data or label-derived features.
- Baseline and one model evaluated with same fixed test set; class coverage explicit.
- At least five misclassifications investigated, or all if fewer exist.
- No claim that dataset generalises to other buildings without validation.
A new reviewer can follow your instructions to obtain the same permitted data/subset, reproduce the evidence and understand its relevance to the decision. See [acceptance criteria](ACCEPTANCE_CRITERIA.md).

## 9. Suggested timeline
Days 1–2: source and discovery; days 3–5: implementation; days 6–8: validation and analysis; remaining time: documentation and submission. Keep total effort within 7–10 days.
