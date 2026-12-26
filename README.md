# Student Pass/Fail Prediction

Predicting whether a student will pass or fail from their study hours, using logistic regression — a supervised classification project by **Rejoice Dergyer Bulus**.

## Overview

This project explores a simple but practical question: how strongly do study hours predict whether a student passes? A logistic regression model learns the relationship between hours studied and the probability of passing, then classifies new students as pass (1) or fail (0).

## Dataset

- **50 students**, no missing values
- Columns: `Student_ID`, `Study_Hours`, `Pass_Fail` (1 = pass, 0 = fail)
- 22 students passed and 28 failed
- Study hours range from 1.2 to 9.7 hours, averaging about 5.0 hours

> The dataset CSV is not included in this repository. To rerun the notebook, place the data file at `data/student_pass_fail.csv`.

## Tools

- Python
- Pandas and NumPy for data handling
- Matplotlib for visualisation
- scikit-learn for modelling and evaluation

## Method

1. Explored the data (summary statistics, data types, missing values, class balance)
2. Used `Study_Hours` as the feature and `Pass_Fail` as the target
3. Split into training and test sets (80/20, stratified, `random_state=42`)
4. Trained a `LogisticRegression` model
5. Evaluated predictions on the test set and examined predicted probabilities
6. Predicted the outcome for a new student studying 7 hours
7. Plotted study hours against the modelled probability of passing, with the 50% decision threshold

## Results

On the 10-student held-out test set, the model classified every student correctly:

| Metric | Score |
| --- | --- |
| Accuracy | 1.00 |
| Precision | 1.00 |
| Recall | 1.00 |
| F1 score | 1.00 |

Confusion matrix: 6 true negatives, 0 false positives, 0 false negatives, 4 true positives.

For a new student studying **7 hours**, the model predicts **pass**, with an estimated pass probability of about **82%**.

> Note: this is a small dataset (50 students, 10 in the test set), so these scores show the pattern in this data rather than guaranteeing performance on a larger, more varied group of students.

## Key Finding

Study hours are a strong signal in this dataset: students who study more hours have a markedly higher modelled probability of passing, which the logistic curve in the notebook visualises clearly.

## How to Run

```bash
pip install pandas numpy matplotlib scikit-learn
jupyter notebook student_pass_fail_prediction.ipynb
```

Place the dataset at `data/student_pass_fail.csv` before running all cells.

## Author

**Rejoice Dergyer Bulus** — Machine Learning & Data Analyst  
[LinkedIn](https://www.linkedin.com/in/rejoice-bulus-41696a377/) · [GitHub](https://github.com/rejoice-bulus)
