# CMP6202---coursework

# Predicting Student Exam Performance Using Machine Learning

This project uses study, family, school and personal factors to predict a student's final exam score. The aim is to compare linear and tree-based machine learning models and evaluate their regression performance.

## Dataset

The original CSV (`StudentPerformanceFactors.csv`) contains 6,607 records and 20 columns. The models predict `Exam_Score`, a continuous score out of 100. One impossible score of 101 was removed before modelling, leaving 6,606 records.

- Source: Kaggle, Student Performance Factors (lainguyn123)
- Licence: Creative Commons CC0

## Results

The dataset was split into 5,284 training samples and 1,322 test samples, stratified on five score bands. Five-fold cross-validation was used to evaluate and tune the models.

| Model | Validation RMSE | Validation MAE |
|---|---|---|
| Mean Baseline | 3.875 | 2.843 |
| Linear Regression | 2.010 | 0.475 |
| Tuned Ridge | 2.010 | 0.476 |
| Tuned Huber | 2.010 | 0.435 |
| Random Forest | 2.335 | 1.124 |
| Tuned Random Forest | 2.272 | 1.066 |
| Gradient Boosting | 2.145 | 0.825 |
| Tuned Gradient Boosting | 2.094 | 0.717 |

Linear Regression was selected for final testing because it achieved the lowest validation of RMSE. It was matched only by Ridge, which provided identical results. The tree-based models which were used performed worse, showing that the relationships in the data are largely linear.

The final Linear Regression model achieved an RMSE of 1.99, an MAE of 0.49 and an R² of 0.73 on the test set, a 48% lower RMSE than the mean baseline. Attendance and hours studied were the strongest predictors.

## How to Run

### Google Colab

1. Open `CMP6202_Student_Performance_MAG_24173160.ipynb` in Google Colab.
2. Select **Runtime > Run all**.
3. When prompted, click **Browse** and upload `StudentPerformanceFactors.csv`. The file must keep this exact name.

### Locally

From the project folder, install the dependencies:

```
python -m pip install -r requirements.txt
```

Open `CMP6202_Student_Performance_MAG_24173160.ipynb` in VS Code or Jupyter, with `StudentPerformanceFactors.csv` in the same folder, and run all cells in order.

