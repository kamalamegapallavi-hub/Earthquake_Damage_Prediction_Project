# Earthquake Damage Prediction (PRCP-1015)

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.7.2-orange?logo=scikit-learn)
![XGBoost](https://img.shields.io/badge/XGBoost-3.2.0-red)
![LightGBM](https://img.shields.io/badge/LightGBM-4.7.0-green)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## Project Overview
Following the Gorkha earthquake, assessing structural vulnerability across hundreds of thousands of buildings is critical for disaster preparedness and seismic retrofitting.

This project develops an end-to-end Machine Learning classification pipeline to predict the ordinal structural **`damage_grade`** of buildings using geographic, structural, construction material, and secondary-use attributes:
* **Grade 1:** Low damage
* **Grade 2:** Medium damage
* **Grade 3:** Almost complete destruction

> **Disclaimer:** Predictions from this project are intended for analytical and educational purposes only. They must not be treated as certified structural-safety assessments.

---

## Dataset Summary
* **Source:** DrivenData — *Richter's Predictor: Modeling Earthquake Damage* (`PRCP-1015-EquakeDamagePred`)
* **Total Records:** `260,601` unique buildings (`0` missing values, `0` duplicate records)
* **Feature Composition (38 Predictors + `building_id` + `damage_grade`):**
  * **Geographic Identifiers (3):** `geo_level_1_id` (31 regions), `geo_level_2_id` (1,414 sub-regions), `geo_level_3_id` (11,595 local wards)
  * **Numerical Features (5):** `count_floors_pre_eq`, `age`, `area_percentage`, `height_percentage`, `count_families`
  * **Categorical Features (8):** `land_surface_condition`, `foundation_type`, `roof_type`, `ground_floor_type`, `other_floor_type`, `position`, `plan_configuration`, `legal_ownership_status`
  * **Binary Indicators (22):** 11 superstructure material flags (`has_superstructure_*`) and 11 secondary-use flags (`has_secondary_use_*`)
* **Target Distribution (Imbalanced):**
  * **Grade 1 (Low):** `25,124` (`9.64%`)
  * **Grade 2 (Medium):** `148,259` (`56.89%`)
  * **Grade 3 (Severe):** `87,218` (`33.47%`)

---

## Project Workflow
1. **Data Integration & Integrity Check:** One-to-one inner join of `train_values.csv` and `train_labels.csv` on `building_id`, confirming zero duplicates and zero missing values.
2. **Leakage-Free Split:** Stratified `80/20` train-validation split (`208,480` training / `52,121` validation, `random_state=41`) preserving exact class proportions.
3. **Exploratory Data Analysis (EDA):** Distribution profiling, right-skew/outlier inspection (`age` up to `995` years), high-cardinality geographic analysis, and correlation checks on training data only.
4. **Feature Engineering & Preprocessing:** Structural ratio creation, out-of-fold geographic encodings, and Scikit-learn `ColumnTransformer` pipelines (`OneHotEncoder`, `StandardScaler`).
5. **Class-Imbalance Handling:** Stratified cross-validation (`StratifiedKFold`) and class-weighted optimization to protect minority-class recall.
6. **Model Development & Hyperparameter Tuning:** Benchmarked Dummy Baseline, Logistic Regression, Decision Tree, Random Forest, XGBoost, and LightGBM using `RandomizedSearchCV`.
7. **Evaluation & Interpretation:** Evaluated with **Macro F1-Score**, **Micro F1-Score**, **Quadratic Weighted Kappa (QWK)**, confusion matrices, and feature-importance rankings.

---

## Model Comparison Summary
*(Replace `[0.XXXX]` with your final validation scores from Section 12 of the notebook)*

| Model | Micro F1 (Accuracy) | Macro F1 | Quadratic Weighted Kappa | Notes |
| :--- | :---: | :---: | :---: | :--- |
| Dummy Classifier (Baseline) | `0.5689` | `0.2417` | `0.0000` | Majority-class benchmark |
| Logistic Regression | `[0.XXXX]` | `[0.XXXX]` | `[0.XXXX]` | Linear baseline |
| Decision Tree | `[0.XXXX]` | `[0.XXXX]` | `[0.XXXX]` | Single-tree non-linear baseline |
| Random Forest | `[0.XXXX]` | `[0.XXXX]` | `[0.XXXX]` | Bagged tree ensemble |
| XGBoost (Tuned) | `[0.XXXX]` | `[0.XXXX]` | `[0.XXXX]` | Gradient boosted decision trees |
| **LightGBM (Tuned — Recommended)** | **`[0.XXXX]`** | **`[0.XXXX]`** | **`[0.XXXX]`** | **Best balance of Macro F1, QWK & speed** |

---

## Key Insights & Recommendations for Seismologists
* **Retrofit Unreinforced Masonry First:** Over `76.19%` of buildings rely on mud-mortar stone (`has_superstructure_mud_mortar_stone`), which shows the strongest association with severe collapse (Grade 3). Prioritize seismic ring-beams and wall-to-roof anchoring for these structures.
* **Enforce Reinforced Concrete Standards in High-Risk Wards:** Buildings with `rc_engineered` and `cement_mortar_brick` superstructures overwhelmingly sustained Grade 1 damage. Mandate ductile detailing in vulnerable `geo_level_2` and `geo_level_3` zones, especially for multi-story (`3+` floors) structures.
* **Micro-Zonation Risk Mapping:** Geographic hierarchy (`geo_level_1/2/3`) is a primary predictor of damage severity; combine ward-level risk scores with local soil and slope assessments (`land_surface_condition`) to guide disaster preparedness.

---

## Repository Structure
```text
earthquake-damage-prediction/
├── data/
│   ├── train_values.csv
│   └── train_labels.csv
├── notebooks/
│   └── Earthquake_Damage_Prediction.ipynb
├── reports/
│   ├── Earthquake_Damage_Prediction_Report.md
│   └── Earthquake_Damage_Prediction_Presentation.pptx
├── models/
│   └── best_model.joblib
├── .gitignore
├── requirements.txt
└── README.md
