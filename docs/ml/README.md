# Machine-learning research

Two distinct research tracks exist. The Pima Model A is the only one served by the FastAPI application. The NHANES 2017-2018 experiments are an isolated offline research tree and are not wired into that service or the authenticated care API.

## Pima Model A service

[`apps/ml-service/app/main.py`](../../apps/ml-service/app/main.py) exposes `GET /health`, `GET /model/info` and `POST /predict`. At startup it loads a generated pipeline from local artifacts. Model/data paths and the eight source features are in [`app/core/config.py`](../../apps/ml-service/app/core/config.py); validation contracts are in [`app/schemas/prediction.py`](../../apps/ml-service/app/schemas/prediction.py).

Dataset downloader [`scripts/download_data.py`](../../apps/ml-service/scripts/download_data.py) fetches a 768-row CSV mirror from Hugging Face and validates shape/schema/target before use. The project README records the dataset provenance and declared license; this mirror's uploader license does not itself settle rights in the upstream historical dataset. No dataset or generated model artifact is committed in this checkout.

[`scripts/train.py`](../../apps/ml-service/scripts/train.py) implements the Pima experiment:

1. Split rows once into stratified 80% train / 20% holdout using seed 42.
2. Replace zero sentinels for Glucose, BloodPressure, SkinThickness, Insulin and BMI with missing values; retain legitimate zero for Pregnancies and DiabetesPedigreeFunction.
3. Keep imputation inside each model pipeline/fold. Compare Logistic Regression with balanced class weights and unweighted XGBoost using five-fold stratified training CV and ROC-AUC.
4. Select by mean training-fold ROC-AUC, fit on all training rows and evaluate the holdout once at fixed threshold 0.5. No threshold selection, calibration or external validation is implemented.

The Pima generated metrics file is absent/ignored in this checkout. Consequently this guide does not repeat numerical Pima scores from secondary summaries; generate the artifact locally to inspect them. Feature importance is model association (gain or absolute standardized coefficients), not causality. Limits: small historical dataset, narrow source population, no clinical calibration or validation.

## NHANES experiments (separate)

The experiment uses CDC public-use NHANES 2017-2018 modules and two non-interchangeable outcomes, described in the existing [experiment README](../../apps/ml-service/experiments/nhanes/README.md), [dataset audit](../../apps/ml-service/experiments/nhanes/reports/DATASET_AUDIT.md), [model comparison](../../apps/ml-service/experiments/nhanes/reports/MODEL_COMPARISON.md) and [final decision](../../apps/ml-service/experiments/nhanes/FINAL_DECISION.md). Those originals are intentionally preserved rather than duplicated here.

- **Primary exploratory target:** adults at least 20 years old who report no prior diagnosis and have both HbA1c and fasting glucose observed. Positive means either lab crosses the operational threshold (HbA1c at least 6.5% or fasting glucose at least 126 mg/dL); controls have both observed below threshold. This is a one-time survey label, not a confirmed diagnosis or future-onset target.
- **Secondary target:** self-reported prior diagnosis versus no prior diagnosis. It is not the undiagnosed target.
- **Provenance and eligibility:** ten CDC modules; the corrected primary cohort requires positive fasting subsample weight. Experiment 1 included 1,939 primary-target rows (129 positive); Experiment 2 excludes 116 lacking positive `WTSAF2YR`, giving 1,823 (115 positive), split into 1,368 train (88 positive) and 455 holdout (27 positive). Raw and participant-level files stay local/ignored.
- **Preprocessing/features:** target labs, diagnosis response, medications, `SEQN`, sampling weights, strata and PSU are not predictors. Three feature sets (demographic, demographic+anthropometric, full non-laboratory) are evaluated. Missing-value handling is fitted inside training pipelines/folds; complete-case totals are reported separately. No pre-split oversampling or SMOTE.
- **Models/imbalance:** baseline Logistic Regression, balanced-subsample Random Forest and unweighted XGBoost; Experiment 2 also tests XGBoost with training-fit `scale_pos_weight`. Repeated stratified five-fold CV is training-only. Calibration is training-only sigmoid; isotonic is omitted due to few positives.
- **Evaluation/thresholds:** Experiment 1 used one stratified 75/25 split, seed 42, five-fold CV and fixed threshold 0.5. Experiment 2 preserves split positions after fasting-weight eligibility, adds repeated CV, and selects thresholds from training out-of-fold predictions (Youden J, F1 or a sensitivity target). Test labels do not tune the threshold. Metrics remain unweighted and are not survey-design-aware.

Experiment 2's corrected full-feature Random Forest reports holdout ROC-AUC 0.799 and average precision 0.178. At its training-OOF Youden threshold 0.15: sensitivity 70.4%, specificity 72.2%, precision 13.8% (19 TP, 119 FP, 8 FN). At the training-OOF threshold 0.05 intended for at least 80% sensitivity: holdout sensitivity 96.3%, specificity 29.7%, precision 8.0% (26 TP, 301 FP, 1 FN). Only 27 holdout positives make estimates unstable. The final research decision promotes no classifier for screening or personal assessment.

Calibration report values and interpretation: holdout raw-to-sigmoid Brier scores are 0.1993 to 0.0545 (Logistic Regression), 0.0585 to 0.0533 (Random Forest), 0.0532 to 0.0542 (unweighted XGBoost) and 0.1339 to 0.0530 (weighted XGBoost). These are small-sample, unweighted estimates, not evidence of nationally representative or clinical probability calibration. See the [original calibration report](../../apps/ml-service/experiments/nhanes/experiment_2/CALIBRATION_ANALYSIS.md).

No NHANES metrics are head-to-head comparable with Pima; outcome and cohort differ. No clinical validation, diagnostic accuracy, future diabetes prediction or clinical effectiveness is claimed.

## Dependencies and commands

Exact Python pins are in [`requirements.txt`](../../apps/ml-service/requirements.txt): FastAPI `0.162.0`, scikit-learn `1.9.1`, XGBoost `3.4.1`, pandas `3.1.0`, NumPy `2.5.4`, matplotlib `3.10.8`, pytest `9.0.2`, plus pinned runtime dependencies. No required environment variables are declared.

```bash
cd apps/ml-service
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python scripts/download_data.py
python scripts/train.py
python -m pytest
python -m uvicorn app.main:app --reload
```

NHANES workflow and artifact locations are documented in its [experiment README](../../apps/ml-service/experiments/nhanes/README.md). Neither the service nor experiments are clinically validated.