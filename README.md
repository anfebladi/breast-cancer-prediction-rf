# 🧬 Breast Cancer Diagnostic Classification 

This project implements a machine learning pipeline to classify breast cancer tumors as **Malignant** or **Benign** using the Breast Cancer dataset. 

## 🚀 Project Overview
The goal of this project was to build a classification model using a **Random Forest** algorithm. To ensure the highest accuracy, I implemented feature scaling and automated hyperparameter tuning to find the optimal model configuration.

## 🛠️ Technical Stack
* **Language:** Python
* **Library:** `scikit-learn`
* **Algorithm:** Random Forest Classifier
* **Optimization:** GridSearchCV (Cross-Validation)

## 📊 The Pipeline
1.  **Data Loading:** Utilized the Scikit-Learn built-in breast cancer dataset.
2.  **Preprocessing:** Applied `StandardScaler` to normalize feature scales, ensuring the model treats all medical measurements with equal importance.
3.  **Modeling:** Initialized a `RandomForestClassifier` ensemble.
4.  **Hyperparameter Tuning:** Used `GridSearchCV` to test multiple combinations of:
    * `n_estimators` (Number of trees in the forest)
    * `max_depth` (Maximum depth of each tree)
5.  **Evaluation:** Evaluated model performance on a dedicated test set (20% of the data).

## 📈 Key Results
The model utilizes an ensemble approach to minimize variance and prevent overfitting. By tuning the `n_estimators` and `max_depth`, the final model identifies the most important features (such as mean radius and texture) to make accurate predictions.

## ⚙️ How to Run
1. Clone this repository:
   ```bash
   git clone [https://github.com/anfebladi/breast-cancer-prediction-rf.git](https://github.com/YOUR_USERNAME/breast-cancer-prediction-rf.git)