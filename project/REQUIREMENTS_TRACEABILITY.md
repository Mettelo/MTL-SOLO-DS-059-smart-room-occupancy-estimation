# Requirements traceability

| Requirement (MUST) | Deliverable | Acceptance gate | Domain test / evidence |
|---|---|---|---|
| R1 Freeze original CSV, timestamp and labels; profile classes and sensor data, preserve actual chronological order. | D1 | AC1 | T1 plus observed result |
| R2 Define train/validation/test boundaries before fitting; check timestamp overlap and class support, exclude label-derived features. | D2 | AC2 | T2 plus observed result |
| R3 Fit baseline and one local classifier; fit preprocessing only on training, choose parameters on validation. | D2 | AC2 | T3 plus observed result |
| R4 Score test predictions on identical rows, macro-F1, accuracy, class recall, confusion and count MAE; report absent classes and uncertainty. | D3 | AC3 | T4 plus observed result |
| R5 Demonstrate three held-out sensor rows, inspect five errors or all if fewer, provide decision with actual outcomes. | D5 | AC5 | T5 plus observed result |

D4 must include all T1–T5 executed evidence, D6 indexes final commit and reviewer access. Add any approved deviation and affected metrics, artefacts and tests.