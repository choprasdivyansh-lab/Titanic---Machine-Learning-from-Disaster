# Titanic---Machine-Learning-from-Disaster

# Titanic - Machine Learning from Disaster

A machine learning classification project built to predict passenger survival on the RMS Titanic using data from the [Kaggle Titanic Competition](https://kaggle.com).

## Overview
Using passenger demographics and ticket details (such as age, sex, passenger class, fare, and family size), this notebook explores key survival patterns and trains a **Random Forest Classifier** to predict whether a passenger survived (`1`) or did not survive (`0`).

## Tech Stack
* **Language:** Python 3
* **Data Manipulation:** NumPy, Pandas
* **Data Visualization:** Matplotlib, Seaborn
* **Machine Learning:** Scikit-Learn (`RandomForestClassifier`, `train_test_split`, `cross_val_score`, `accuracy_score`, `classification_report`)

## Repository Structure
```text
├── Titanic-Machine-Learning-from-Disaster.ipynb   # Main Jupyter Notebook (EDA, preprocessing, modeling, evaluation)
└── README.md                                      # Project documentation
```

## Workflow
1. **Exploratory Data Analysis (EDA):** Inspected dataset structure, summary statistics, and missing values (`Age`, `Cabin`, `Embarked`).
2. **Data Cleaning & Feature Engineering:** Handled missing values, encoded categorical variables (`Sex`, `Embarked`), and prepared features for modeling.
3. **Model Training:** Split the dataset into training and validation sets and trained a `RandomForestClassifier`.
4. **Evaluation:** Validated model performance using cross-validation (`cross_val_score`), accuracy score, and a classification report.

## Results
* **Model:** Random Forest Classifier
* **Validation Accuracy:** `[Add your accuracy score here, e.g., 82.5%]`
* **Kaggle Leaderboard Score:** `[Add your Kaggle score here if submitted]`

