# Benchmarks and evaluation

There are no load, latency, throughput or cross-service performance benchmark results in the repository. The tables here summarize statistical model evaluations only; the original research reports remain authoritative and are linked rather than reproduced in full.

## Pima

The model training script uses a single stratified 80/20 split (seed 42), training-only five-fold stratified ROC-AUC comparison, and one fixed-threshold (`0.5`) holdout evaluation. Logistic Regression uses balanced class weights; XGBoost does not. Generated `artifacts/` are not present in this checkout, so no Pima numeric results are asserted here. See [`scripts/train.py`](../../apps/ml-service/scripts/train.py) and [Pima documentation](../ml/README.md#pima-model-a-service).

## NHANES

Reported metrics below are from the original reports under [`experiments/nhanes`](../../apps/ml-service/experiments/nhanes/README.md), not a rerun in this documentation task.

| Experiment / result | Cohort / holdout | Metric or operating point | Interpretation |
| --- | --- | --- | --- |
| Experiment 1, primary target, full features, CV-selected XGBoost | Holdout 485; 32 positives | ROC-AUC `0.799`; average precision `0.173`; at 0.5 sensitivity `0%` (0/32) | Ranking score did not yield positive calls at fixed threshold |
| Experiment 1, full-feature Random Forest | Same holdout | ROC-AUC `0.812`; average precision `0.184`; sensitivity `3.1%` (1/32) at 0.5 | Best observed ranking metric is not a useful fixed operating point |
| Experiment 2 corrected cohort, Random Forest | Holdout 455; 27 positives | ROC-AUC `0.799`; average precision `0.178` | Corrected fasting-eligibility cohort; small positive count |
| Experiment 2 Random Forest, training-OOF Youden threshold 0.15 | Same holdout | Sensitivity `70.4%`, specificity `72.2%`, precision `13.8%`; 19 TP, 119 FP, 8 FN | Threshold selected on training OOF only; holdout is descriptive |
| Experiment 2 Random Forest, training-OOF threshold 0.05 targeting >=80% sensitivity | Same holdout | Sensitivity `96.3%`, specificity `29.7%`, precision `8.0%`; 26 TP, 301 FP, 1 FN | High sensitivity came with many false positives |

Experiment 2 corrected the cohort by excluding 116 participants without positive fasting subsample weight; primary total is 1,823 (115 positive), train 1,368 (88 positive), holdout 455 (27 positive). The source is [`FINAL_DECISION.md`](../../apps/ml-service/experiments/nhanes/FINAL_DECISION.md) and [`experiment_2/UPDATED_MODEL_COMPARISON.md`](../../apps/ml-service/experiments/nhanes/experiment_2/UPDATED_MODEL_COMPARISON.md).

## Calibration and caveats

Experiment 2 reports raw-to-sigmoid holdout Brier values: Logistic Regression `0.1993 to 0.0545`, Random Forest `0.0585 to 0.0533`, unweighted XGBoost `0.0532 to 0.0542`, and weighted XGBoost `0.1339 to 0.0530`. Only 27 holdout positives; unweighted single-cycle results, no external cohort, no survey-design-aware evaluation, and sparse subgroups. Calibration does not establish personal risk calibration.

The primary outcome is an exploratory cross-sectional lab label, not future diabetes onset or a confirmed diagnosis. The final research decision promotes no classifier for user-facing assessment. Pima and NHANES target different populations/outcomes and must not be ranked head-to-head. No clinical validation, diagnostic accuracy or effectiveness claim is supported.