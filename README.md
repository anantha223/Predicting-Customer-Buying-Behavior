# Predicting-Customer-Buying-Behavior
# ✈️ Predicting Customer Buying Behaviour - British Airways Data Science Project

## 📌 Project Overview

This project was completed as part of the **British Airways Data Science Virtual Experience Program**.

The objective of this project is to analyze customer booking behavior and develop a machine learning model that predicts whether a customer is likely to complete an airline booking.

Understanding customer purchasing patterns helps airlines improve marketing strategies, increase booking conversions, and provide better customer experiences.

This project focuses on:
- Customer behavior analysis
- Data preprocessing
- Exploratory Data Analysis (EDA)
- Feature engineering
- Machine learning classification
- Business insights generation

---

# 🎯 Problem Statement

British Airways wants to understand the factors that influence customer booking decisions.

The challenge is to predict whether a customer will complete a flight booking based on historical customer booking data.

The model predicts:

- **1 → Booking Completed**
- **0 → Booking Not Completed**

This is a **Binary Classification Problem**.

---

# 🚀 Project Objectives

The main objectives of this project are:

- Analyze customer booking patterns.
- Identify important factors influencing customer purchases.
- Clean and prepare customer booking data.
- Perform exploratory data analysis.
- Build machine learning classification models.
- Evaluate model performance.
- Provide actionable business recommendations.

---

# 📂 Dataset Description

The dataset contains customer flight booking information.

## Features:

| Feature | Description |
|---|---|
| Number of Passengers | Number of passengers in booking |
| Sales Channel | Platform used for booking |
| Trip Type | Type of journey |
| Purchase Lead | Days before travel when booking was made |
| Length of Stay | Number of days at destination |
| Flight Duration | Duration of flight |
| Route | Flight route information |
| Booking Origin | Customer location |
| Flight Date | Scheduled travel date |
| Booking Complete | Target variable |

### Target Variable

```
Booking Complete

0 = Customer did not complete booking
1 = Customer completed booking
```

---

# 🛠️ Technologies Used

## Programming Language
- Python

## Libraries

- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Tools

- Jupyter Notebook
- Google Colab
- GitHub

---

# 🔄 Project Workflow

```
Dataset Collection
        |
        ↓
Data Understanding
        |
        ↓
Data Cleaning
        |
        ↓
Exploratory Data Analysis
        |
        ↓
Feature Engineering
        |
        ↓
Data Transformation
        |
        ↓
Model Training
        |
        ↓
Model Evaluation
        |
        ↓
Business Insights
```

---

# 🧹 Data Preprocessing

## Handling Missing Values

The dataset was checked for missing values and inconsistent records.

Techniques used:

- Removing unnecessary columns
- Handling missing values
- Correcting data types

---

## Encoding Categorical Variables

Machine learning algorithms require numerical inputs.

Categorical features were transformed using:

- Label Encoding
- One Hot Encoding

Examples:

```
Sales Channel
Internet → 1
Mobile → 0
```

---

## Feature Scaling

Numerical features were scaled to improve model performance.

Scaling helps machine learning algorithms handle different feature ranges effectively.

---

# 📊 Exploratory Data Analysis (EDA)

EDA was performed to understand customer booking patterns.

Analysis included:

### Customer Booking Distribution

- Number of completed bookings
- Number of unsuccessful bookings

### Customer Behaviour Analysis

- Booking trends by sales channel
- Impact of purchase lead time
- Relationship between travel duration and booking completion

### Correlation Analysis

Identified important features affecting customer purchase decisions.

---

# ⚙️ Feature Engineering

New meaningful features were created from existing data.

Examples:

### Booking Lead Category

Customers were categorized based on booking time:

- Short-term bookings
- Medium-term bookings
- Long-term bookings

### Travel Duration Category

Flight duration was grouped to identify travel behavior patterns.

---

# 🤖 Machine Learning Models

Different classification algorithms were trained and compared.

## 1. Logistic Regression

A statistical classification algorithm used as a baseline model.

---

## 2. Decision Tree Classifier

Creates decision rules based on customer booking patterns.

Example:

```
If purchase lead is high
        |
        ↓
Higher booking probability
```

---

## 3. Random Forest Classifier

An ensemble learning algorithm that combines multiple decision trees.

Advantages:

- Better accuracy
- Handles complex relationships
- Reduces overfitting
- Provides feature importance

---

# 📈 Model Evaluation

Models were evaluated using:

## Accuracy

Measures overall correct predictions.

## Precision

Measures how many predicted bookings were actually completed.

## Recall

Measures how many actual bookings were identified correctly.

## F1 Score

Provides a balance between precision and recall.

## Confusion Matrix

Used to analyze correct and incorrect predictions.

---

# 📌 Results

Model performance comparison:

| Model | Accuracy |
|---|---|
| Logistic Regression | XX% |
| Decision Tree | XX% |
| Random Forest | XX% |

The best-performing model was selected based on evaluation metrics.

---

# 💡 Business Insights

The analysis provided important insights into customer purchasing behavior:

- Booking patterns vary depending on sales channels.
- Purchase lead time affects booking completion probability.
- Customer travel characteristics influence purchasing decisions.
- Machine learning can identify customers with higher purchase probability.

---

# 📈 Business Impact

This solution can help British Airways:

✅ Improve targeted marketing campaigns  
✅ Increase customer conversion rates  
✅ Identify potential buyers  
✅ Personalize customer offers  
✅ Optimize promotional strategies  

---

# 📁 Project Structure

```
Predicting-Customer-Buying-Behaviour/

│
├── README.md
│
├── Dataset/
│   └── customer_booking.csv
│
├── Notebook/
│   └── Customer_Behaviour_Prediction.ipynb
│
├── Images/
│   └── EDA_Charts.png
│
├── Models/
│   └── trained_model.pkl
│
└── requirements.txt
```

---

# ▶️ Installation & Execution

Clone the repository:

```bash
git clone https://github.com/yourusername/Predicting-Customer-Buying-Behaviour.git
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```
Customer_Behaviour_Prediction.ipynb
```

---

# 🔮 Future Improvements

- Deploy model using Flask/FastAPI.
- Create interactive Power BI dashboard.
- Build real-time customer prediction system.
- Apply advanced ML algorithms like XGBoost.
- Add customer segmentation analysis.

---

# 🧑‍💻 Skills Demonstrated

- Python
- SQL
- Data Analysis
- Data Cleaning
- Exploratory Data Analysis
- Feature Engineering
- Machine Learning
- Classification Algorithms
- Data Visualization
- Business Analytics

---

# 👤 Author

Anantha Reddy Gorla

Data Analyst | Python | SQL | Machine Learning
