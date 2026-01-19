# Heart Disease Prediction using Machine Learning

This project builds and evaluates multiple machine learning models to predict the presence of heart disease using clinical and demographic features.  
The emphasis is on correct preprocessing, regularization, model comparison, and robust evaluation using cross-validation and ROC-AUC.

---

## Project Overview

Cardiovascular diseases are one of the leading causes of mortality worldwide.  
Early prediction can help in timely diagnosis and preventive care.

This project explores classical machine learning models with a strong focus on:
- Proper data preprocessing
- Regularization techniques
- Hyperparameter tuning
- Fair model comparison using cross-validation

---

## Dataset

The dataset contains patient-level medical attributes such as:
- Age
- Sex
- Chest pain type
- Resting blood pressure
- Cholesterol
- Fasting blood sugar
- ECG results
- Maximum heart rate
- Exercise-induced angina
- ST depression
- Target variable indicating presence or absence of heart disease

---

## Models Implemented

The following models were trained and evaluated:

### Logistic Regression
- Ridge (L2 Regularization)
- Lasso (L1 Regularization)
- ElasticNet (L1 + L2)

### Naive Bayes
- Gaussian Naive Bayes
- Bernoulli Naive Bayes
- Multinomial Naive Bayes (used only where feature constraints allow)

### K-Nearest Neighbors
- Distance-based weighting
- Multiple distance metrics

---

## Preprocessing

- Train-test split performed before any transformation
- Feature scaling applied using StandardScaler where required
- Stratified cross-validation used to preserve class distribution
- Care taken to avoid data leakage

---

## Hyperparameter Tuning

- GridSearchCV used for systematic hyperparameter optimization
- Stratified 5-fold cross-validation
- ROC-AUC used as the primary scoring metric
- Best models selected based on mean cross-validated ROC-AUC

---

## Evaluation Metrics

Models were evaluated using:
- Accuracy
- ROC-AUC
- Cross-validation mean and standard deviation

ROC-AUC was prioritized to handle potential class imbalance and provide a threshold-independent evaluation.

---

## Results Summary

- Regularized Logistic Regression provided strong and stable performance
- L1 regularization produced sparse and interpretable models
- ElasticNet balanced sparsity and stability
- Naive Bayes models performed competitively under appropriate assumptions
- KNN performance was sensitive to feature scaling and choice of neighbors

Detailed results and comparisons are available in the notebook.

---

## Project Structure

Heart_disease_Prediction/
│
├── Logistic_Reg_Practice.ipynb
├── README.md
└── requirements.txt



---

## Technologies Used

- Python
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Jupyter Notebook

---

## Key Learnings

- Importance of regularization in controlling model complexity
- Impact of hyperparameter tuning on generalization performance
- Proper use of ROC-AUC for classification problems
- Risks of data leakage and how to prevent it
- Strengths and limitations of different classifiers

---

## Future Work

- Threshold optimization based on cost-sensitive learning
- ROC curve and calibration curve visualization
- Feature importance and coefficient interpretation
- Pipeline-based implementation for stricter leakage prevention
- Extension to ensemble methods

---

## Author

Sahil

This project is intended for educational and portfolio purposes.
