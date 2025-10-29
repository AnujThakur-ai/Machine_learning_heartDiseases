# machine_learning_heartDiseases

This repository contains a project for predicting heart diseases using **Logistic Regression**. The project includes exploratory data analysis, preprocessing, and model training performed in a single notebook file.

## File

* `heart_disease.ipynb` — complete notebook containing EDA, preprocessing, model training, and evaluation.

## Dataset Information

* **Total Rows:** 1025
* **Total Columns:** 14
* **Missing Values:** None
* **Sex Encoding:** 0 = Female, 1 = Male
* **Target:** 0 = No Heart Disease, 1 = Heart Disease Present

## Model Used

* **Model:** Logistic Regression
* **Scaling:** StandardScaler used before training

## Evaluation Metrics

| Metric    | Score |
| --------- | ----- |
| Accuracy  | 0.88  |
| Precision | 0.89  |
| Recall    | 0.91  |
| F1-Score  | 0.90  |

## Observations

* **Gender Distribution:** 69.5% male and 30.4% female.
* **Risk by Gender:** Females show higher probability of heart disease despite being fewer in dataset.
* **Correlation Highlights:**

  * `cp`, `thalach`, `slope` → positive relation with target (increase increases heart disease risk).
  * `exang`, `oldpeak`, `ca`, `thal` → negative relation with target.
* **Feature Insights:**

  * `oldpeak`: 0–1 low risk, 1–2 mild risk, >2 high risk.
  * `ca`: higher number of vessels visible → higher blockage → higher risk.
  * `exang`: ~69% no issue during exercise; 30% experience chest pain.

## Steps Performed

1. Data loading and inspection.
2. Null value check and type verification.
3. Exploratory Data Analysis (EDA) with charts and correlation.
4. Feature scaling using StandardScaler.
5. Model training using Logistic Regression.
6. Model evaluation using accuracy, precision, recall, and F1-score.

## Results Summary

The Logistic Regression model achieved strong performance with balanced precision and recall, showing good predictive capability for heart disease classification.

## How to Run

1. Open `heart_disease.ipynb` in Jupyter Notebook or VS Code.
2. Run all cells sequentially to reproduce analysis and results.

## Conclusion

This notebook demonstrates an end-to-end process for analyzing heart disease data and building a Logistic Regression model with an accuracy of 0.88.
