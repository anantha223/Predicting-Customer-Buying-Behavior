# British Airways — Customer Booking Completion Prediction

## Overview
This project analyzes customer booking attributes and builds a binary classifier to predict whether a customer completes a booking. It includes exploratory analysis, feature engineering, a Random Forest baseline, and a separate leakage-conscious pipeline.

## Notebooks
- [Original booking behavior notebook](BA_Task2_Predicting_Customer_Buying_Behaviour_1.ipynb) — exploratory analysis, feature engineering, Random Forest baseline, and saved evaluation outputs.
- [Professional booking prediction workflow](British_Airways_Booking_Prediction.ipynb) — separates the target before training, uses a stratified split, fits preprocessing within a pipeline, and reports ROC-AUC, average precision, precision, recall, F1, and a confusion matrix.

## Dataset
Place the British Airways booking dataset as `customer_booking.csv` beside the notebook. It must contain the `booking_complete` target column. The dataset is not included in this repository.

The saved original analysis contains 50,000 rows and 14 columns. It reports no missing values in the loaded dataset.

## Baseline Results
The following metrics are from the **original notebook's saved holdout evaluation**, using a 20% test split (10,000 records). They are not results from the professional pipeline notebook.

| Metric | Baseline score |
|---|---:|
| Accuracy | 0.7343 |
| Precision | 0.3130 |
| Recall | 0.6497 |
| F1-score | 0.4225 |
| ROC-AUC | 0.7699 |

The positive class (completed booking) is less common than the negative class, so accuracy alone does not describe model performance. The baseline's recall is higher than its precision, meaning it identifies a portion of completed bookings while also producing false positives.

The professional pipeline notebook calculates its own metrics when run; those results should be recorded separately after execution.

## Run
1. Download the dataset and save it as `customer_booking.csv` in the same folder as the notebook.
2. Open the professional notebook in Jupyter or Google Colab.
3. Install the listed dependencies and run all cells from top to bottom.

## Limitations
The baseline uses a single random holdout split. Time-based validation, probability calibration, drift monitoring, and controlled campaign experiments are needed before operational use. Model probabilities do not establish causal customer behavior.
