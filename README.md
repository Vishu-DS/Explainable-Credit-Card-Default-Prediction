# Explainable and Fair Credit Card Default Prediction

This project focuses on predicting credit card default risk using machine learning.

It compares multiple classification models and also studies whether their predictions are explainable, stable, calibrated and fair across recorded demographic groups.

The project reproduces selected results from an original thesis study and extends the analysis using SHAP, LIME, fairness metrics and threshold analysis.

---

## 📌 Project Workflow

1. Install required Python libraries
2. Import data science and machine learning libraries
3. Upload the credit card dataset
4. Load and inspect the Excel dataset
5. Identify missing values and duplicate records
6. Clean education and marriage categories
7. Perform Exploratory Data Analysis
8. Analyse class distribution and default rates
9. Investigate feature correlations and possible data leakage
10. Prepare features `X` and target variable `y`
11. Split the dataset using stratified train-test splitting
12. Apply one-hot encoding and feature scaling
13. Train four machine learning models
14. Tune hyperparameters using random search
15. Evaluate models using five-fold cross-validation
16. Select model-specific classification thresholds
17. Evaluate final predictions on the test set
18. Generate confusion matrices, ROC curves and precision-recall curves
19. Analyse probability calibration
20. Explain predictions using SHAP
21. Explain predictions using LIME
22. Compare SHAP and LIME explanations
23. Perform fairness analysis across recorded sex groups
24. Analyse threshold sensitivity and error costs
25. Compare reproduced results with the original thesis results
26. Save models, predictions, explanations and experiment results

---

## 🧹 Data Cleaning Summary

- Column names were cleaned and standardised
- `PAY_0` was renamed to `PAY_1`
- The default target column was renamed to `DEFAULT`
- Missing values were checked
- Duplicate records were identified and removed
- Invalid education codes were grouped into a common category
- Invalid marriage codes were cleaned
- The target variable was converted into a binary integer format
- The final dataset was checked before model training

The target variable is:

- `0` – Non-default
- `1` – Default

---

## 📊 Exploratory Data Analysis

The project includes:

- Default and non-default class distribution
- Default rate by recorded sex
- Default rate by education level
- Default rate by marital status
- Age distribution by default status
- Credit-limit distribution by default status
- Repayment-status analysis
- Spearman correlation heatmap
- Single-feature ROC-AUC analysis
- Feature-to-target correlation analysis
- Bill-amount correlation analysis
- Recorded sex proxy analysis

The exploratory analysis helps identify important patterns in customer repayment behaviour and credit-default risk.

---

## 🤖 Machine Learning Models

The following classification models are trained and compared:

### Logistic Regression

Used as an interpretable linear baseline model.

### Decision Tree

Used to represent risk patterns through rule-based decision paths.

### Random Forest

Used to capture non-linear relationships through multiple decision trees.

### XGBoost

Used as a powerful gradient-boosting model for credit-default classification.

---

## ⚙️ Model Training and Tuning

The models are trained using:

- Stratified train-test split
- Five-fold stratified cross-validation
- Randomized hyperparameter search
- Twenty-five parameter combinations per model
- Average Precision as the tuning metric
- Fixed random seed for reproducibility

The hyperparameters include:

- Regularisation strength
- Tree depth
- Minimum samples per leaf
- Learning rate
- Subsampling
- Feature sampling
- Minimum child weight
- Regularisation parameters

---

## 📈 Model Evaluation

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- PR-AUC
- Brier score
- Confusion matrix

The notebook also includes:

- ROC curve comparison
- Precision-recall curve comparison
- Classification performance chart
- Confusion matrix visualisations
- Majority-class baseline comparison

The final performance values are calculated and displayed directly in the notebook.

---

## 🎯 Threshold Selection

Instead of using a fixed probability threshold of `0.50` for every model, the project selects a separate threshold for each model.

The thresholds are selected using:

- Out-of-fold predictions
- A predefined threshold grid
- F1-score optimisation

This allows each model to use a decision threshold that better matches its behaviour and performance.

---

## 🔍 Explainable AI Analysis

The project uses two popular explainability methods.

### SHAP

SHAP is used to calculate:

- Global feature importance
- Local feature contributions
- Feature rankings
- Explanation stability
- Cross-model explanation agreement

SHAP helps explain which features increase or decrease the predicted default risk.

### LIME

LIME is used to generate local explanations for individual customers.

The analysis includes:

- Local feature contributions
- Local model R²
- Explanation stability
- SHAP-LIME consistency

The project compares SHAP and LIME to determine whether both methods identify similar reasons behind individual predictions.

---

## 📊 Explanation Quality Analysis

The explanations are evaluated using:

- Spearman correlation
- Top-five feature overlap
- Top-feature agreement
- Sign agreement
- LIME weighted R²
- SHAP additivity error
- Cross-model explanation consistency

The project also studies:

- Explanation compactness
- Explanation plausibility
- Explanation actionability

This helps determine whether the explanations are useful for understanding and reviewing model decisions.

---

## ⚖️ Fairness Analysis

The project evaluates model behaviour across recorded sex groups.

The fairness analysis includes:

- False-positive rate
- True-positive rate
- Error rate
- Selection rate
- Group-specific confidence intervals
- Fairness gaps
- Bootstrap confidence intervals
- Threshold sensitivity analysis

The fairness gap is calculated as:

```text
Female rate − Male rate
