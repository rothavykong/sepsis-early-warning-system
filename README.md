# Early Sepsis Prediction Using Machine Learning for Transplant ICU Patients

**Rothavy Kong | Data Science Capstone (DSC 500) | Centre College | December 2026**

## Project Overview

This project investigates whether routinely collected vital signs and laboratory measurements can predict early sepsis onset in transplant intensive care unit (ICU) patients. Rather than focusing only on predictive accuracy, I evaluated whether machine learning predictions could translate into timely, clinically meaningful alerts without creating excessive alert burden.

## Dataset

The study used retrospective clinical data collected between 2021 and 2024, consisting of 238,877 observations and 1,182 unique patients. The dataset contained repeated measurements throughout each patient's admission.

The prediction target was the first recorded Gold Standard 2 (GS2) event, defined by systemic inflammatory response syndrome (SIRS), a positive blood culture, and a Sequential Organ Failure Assessment (SOFA) score of at least 2. GS2 is a research reference definition, not a clinically confirmed sepsis diagnosis.

| Prediction horizon | Eligible observations | Positive-class prevalence |
| --- | ---: | ---: |
| 6 hours | 159,104 | 1.25% |
| 12 hours | 152,482 | 2.30% |
| 24 hours | 139,371 | 4.07% |

The low prevalence of positive observations made class imbalance a central challenge.

## Methodology

1. **Data preparation:** Constructed prediction targets for 6-, 12-, and 24-hour windows, examined missingness, and excluded predictors directly related to the outcome definition to reduce leakage.
2. **Preprocessing:** Evaluated median imputation, missingness indicators, standard and robust scaling, and alternative temperature forward-fill windows.
3. **Model development:** Compared unweighted and class-weighted logistic regression, Random Forest, and XGBoost.
4. **Validation:** Used an 80/20 patient-level development/test split and five-fold stratified group cross-validation to keep observations from the same patient together.
5. **Probability calibration:** Applied sigmoid calibration using separate patient groups for training, calibration, and evaluation.
6. **Alert simulation:** Evaluated event detection, warning lead time, and alert burden across prediction thresholds using an eight-hour alert cooldown.
7. **Temporal feature exploration:** Investigated whether recent changes in clinical measurements improved prediction performance.

## Results

The selected model was a sigmoid-calibrated, class-weighted logistic regression model (M4) with a 24-hour prediction horizon, a 1% probability threshold, and an eight-hour alert cooldown.

### Held-out test performance

The final evaluation included 210 patients and 27,989 eligible observations.

| Metric | Result |
| --- | ---: |
| ROC-AUC | 0.6194 |
| Average precision (PR-AUC) | 0.1407 |
| Positive-class prevalence | 4.17% |
| Observation-level sensitivity | 92.72% |
| Observation-level specificity | 28.65% |
| Positive predictive value | 5.36% |
| Brier score | 0.0418 |

### Simulated early-warning performance

| Metric | Result |
| --- | ---: |
| GS2 events detected | 38/38 (100%) |
| Median warning lead time | 17 hours |
| Timely alerts | 87/1,915 (4.54%) |
| Non-GS2 admissions receiving an alert | 148/172 (86.05%) |

**Key takeaway:** Detecting every recorded GS2 event did not necessarily make the model an effective early-warning system. Most simulated alerts occurred outside the intended prediction window, highlighting the importance of balancing sensitivity with alert burden and clinical usefulness.

More complex models and exploratory temporal features did not demonstrate consistent, meaningful improvements over the selected logistic regression approach. Calibration improved probability estimates during development, but the final held-out Brier score remained slightly worse than the prevalence-based baseline.

## Limitations and Future Work

- The retrospective, single-health-system dataset limits generalizability.
- GS2 is a proxy outcome rather than a clinically confirmed diagnosis.
- The held-out cohort contained only 38 GS2 events.
- Substantial missingness and limited visibility into prior data processing affected the analysis.
- Future work could explore additional clinical predictors, survival analysis, external validation, and more selective alert strategies developed with clinician input.

## Tools and Technologies

- Python
- Jupyter Notebook
- pandas and NumPy
- scikit-learn
- XGBoost

## Repository Contents

- **Analysis code:** Data preparation, exploratory analysis, model development, evaluation, and simulated alert analysis.
- **Final report (PDF):** Detailed research background, methodology, results, visualizations, and discussion.
- **README:** Project overview and key findings.

## Data Availability and Reproducibility

The original clinical dataset is not included because of confidentiality and data-access restrictions. Reproducing the reported results requires authorized access to the underlying data and any applicable preprocessing information.

This project is intended for academic research and portfolio demonstration. The model has not been validated for clinical deployment and should not be used for clinical decision-making.

## Author

**Rothavy Kong**  
Data Science Major | Mathematics and Statistics Minors  
Centre College
