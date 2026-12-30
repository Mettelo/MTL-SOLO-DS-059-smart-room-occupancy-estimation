# Discovery and requirements

Predict the recorded number of occupants (or supported occupancy classes) using only available non-image environmental sensor readings, and evaluate errors on a held-out period.

Decide if occupancy sensing merits a monitored pilot, retain majority baseline or revise, with classes and temporal conditions where errors remain.

Record source freeze, exact fields and data grain, declared scope: UCI dataset 864, one room, integer occupancy classes actually observed, strictly chronological 60/20/20 split (adapt boundary to avoid same timestamp across sets), majority baseline + 1 classifier. No camera input.

- R1 Freeze original CSV, timestamp and labels; profile classes and sensor data, preserve actual chronological order.
- R2 Define train/validation/test boundaries before fitting; check timestamp overlap and class support, exclude label-derived features.
- R3 Fit baseline and one local classifier; fit preprocessing only on training, choose parameters on validation.
- R4 Score test predictions on identical rows, macro-F1, accuracy, class recall, confusion and count MAE; report absent classes and uncertainty.
- R5 Demonstrate three held-out sensor rows, inspect five errors or all if fewer, provide decision with actual outcomes.

Deliver D1 with source manifest, requirements and documented assumptions before model or implementation selection.