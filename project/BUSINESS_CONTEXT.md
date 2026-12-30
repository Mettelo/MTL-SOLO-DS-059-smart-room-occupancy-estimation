# Business Case Study — Smart Room Occupancy Estimation

## Simulated commission
Facilities analyst at a fictional office building.

Facilities staff need a privacy-conscious estimate of room occupancy using sensors already installed in meeting space. Camera monitoring is not acceptable. A small experiment should quantify whether available measurements support occupancy estimation.

**Problem:** Predict the recorded number of occupants (or supported occupancy classes) using only available non-image environmental sensor readings, and evaluate errors on a held-out period.

**Sponsor decision:** Decide if occupancy sensing merits a monitored pilot, retain majority baseline or revise, with classes and temporal conditions where errors remain.

## How the finished work will be used
The sponsor needs evidence to decide, not a generic dashboard, model or prototype demonstration. The project must produce uci dataset 864, one room, integer occupancy classes actually observed, strictly chronological 60/20/20 split (adapt boundary to avoid same timestamp across sets), majority baseline + 1 classifier. no camera input. The reviewer should be able to trace a reported figure or recommendation to an artefact and specific observed data. The case is fictional; the source data is separately identified as public or synthetic by its provider.

## Stakeholder needs and decision boundaries
| Stakeholder (simulated role) | Need | Evidence / guardrail |
|---|---|---|
| Primary user | Clear answer to commissioned problem | D3 outputs and K1–K4 with units, scope and denominators |
| Delivery practitioner (solo participant) | Manageable reproducible workflow | D1–D2 frozen inputs, model/data/code and documented choices |
| Operational sponsor | Actionable evidence and uncertainty | D5 recommendation, one next step and one condition preventing roll-out |
| Mettelo reviewer | Verify quality without relying on screenshots | D4 executed tests and D6 final-commit evidence index |

## Scenario / interpretation example
Actual counts [0,1,2], predictions [0,2,2]: accuracy=2/3, MAE=(0+1+0)/3=0.333 people. Evaluate same timestamp set for both methods.

Illustrative values are not findings and must not enter production data or final results. Use the existing source dataset for analysis; lightweight test fixtures are permitted only to test logic and must be labelled.

## Scope and limits
UCI dataset 864, one room, integer occupancy classes actually observed, strictly chronological 60/20/20 split (adapt boundary to avoid same timestamp across sets), majority baseline + 1 classifier. No camera input.

No cameras, personal identification, building control automation, full deployment or generalisation to other rooms.

No invented client value, financial benefits, deployed impact or business testimonials. State what remains unknown and what evidence would be needed next.