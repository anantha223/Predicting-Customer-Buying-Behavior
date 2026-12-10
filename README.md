# British Airways — Customer Booking Completion Prediction

## Overview
This project analyzes customer booking attributes and builds a binary classifier for booking completion. The original notebook includes exploratory analysis, feature engineering, Random Forest, and model evaluation. The improved notebook uses a pipeline to keep preprocessing inside the training split.

## Notebooks
- [Original booking behavior notebook](BA_Task2_Predicting_Customer_Buying_Behaviour_1.ipynb)
- [Professional booking prediction workflow](British_Airways_Booking_Prediction.ipynb) — validates the target, splits data stratified, imputes numeric/categorical values, encodes categorical features, and reports ROC-AUC, average precision, precision, recall, F1, and a confusion matrix.

## Dataset
Place the British Airways booking dataset as `customer_booking.csv` beside the notebook. It expects the `booking_complete` target. The notebook does not contain the source dataset.

## Run
Open the improved notebook in Jupyter or Colab and run all cells after installing the dependencies.

## Limitations
A single random split is an initial benchmark. Time-based validation, probability calibration, drift monitoring, and controlled campaign experiments are needed before operational use. Model probabilities do not establish causal customer behavior.
