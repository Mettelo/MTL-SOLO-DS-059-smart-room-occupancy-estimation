# MTL-IND-DS-009 — Smart Room Occupancy Estimation

**Mettelo Individual Project** | Data Science / Machine Learning | Beginner–Intermediate | 7–10 days | 1 participant

## Challenge
Facilities staff need a privacy-conscious estimate of room occupancy using sensors already installed in meeting space. Camera monitoring is not acceptable. A small experiment should quantify whether available measurements support occupancy estimation.

Predict the recorded number of occupants (or supported occupancy classes) using only available non-image environmental sensor readings, and evaluate errors on a held-out period.

## Business decision
Is a lightweight sensor model sufficiently reliable to warrant a monitored pilot, and what occupancy classes are hardest to distinguish?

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

## Core deliverables
- Reproducible preprocessing, baseline and trained model notebook/code.
- Held-out evaluation charts, confusion matrix and limitations.
- One-page facilities pilot recommendation.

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
- [Individual contribution standard](CONTRIBUTIONS.md)
- [Submission guide](submission/SUBMISSION_GUIDE.md)
- [Final submission template](submission/FINAL_SUBMISSION.md)

## Individual submission
This repository is the challenge specification. Create your own delivery repository named `MTL-IND-DS-009-<your-handle>` (or equivalent), invite your designated Mettelo reviewer, follow the repository structure, complete the final submission template, tag `v1.0-mettelo-submission`, and submit its URL. Work independently and declare external or AI-assisted contributions. Do not submit credentials or large raw files.

## Scope boundary
No cameras, personal identification, building control automation, full deployment or generalisation to other rooms.

---
**Mettelo — Built for What’s Next**
