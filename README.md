# Financial Fraud Detection using Machine Learning

## Overview
This project focuses on detecting fraudulent financial transactions using Machine Learning.  
The model is trained on a large-scale dataset containing **6M+ transaction records**, where fraud cases are extremely rare.  
The goal is to build a model that can effectively identify fraudulent activities while handling severe class imbalance.

---

## Dataset
- Total Transactions: **6,000,000+**
- Features include:
  - transaction type
  - transaction amount
  - sender & receiver balances
  - time step of transaction
- Target variable:
  - **isFraud (0 = Normal, 1 = Fraud)**

Due to the imbalance in fraud cases, model evaluation focuses on **precision, recall, and ROC-AUC** instead of accuracy.

---

## Feature Engineering
To capture suspicious balance behavior, the following features were created:

- **balanceDiffOrig** = oldbalanceOrg - newbalanceOrig  
- **balanceDiffDest** = newbalanceDest - oldbalanceDest  

These features help identify inconsistencies between transaction amount and balance updates.

---

## Machine Learning Model
Algorithm Used:
- **Random Forest Classifier**

Why Random Forest:
- Handles nonlinear relationships well
- Robust to noisy data
- Performs well on large datasets

---

## Threshold Optimization
Instead of using the default probability threshold (0.5), multiple thresholds were tested:

- **0.05**
- **0.10**
- **0.15**

This helped balance:
- Fraud detection rate (Recall)
- False alarm rate (Precision)

---

## Model Evaluation
Evaluation metrics used:

- Confusion Matrix
- Precision
- Recall
- F1-score
- ROC-AUC Score

### Final Performance
- **ROC-AUC Score:** 0.995  
- High recall for fraud detection with controlled false positives.

---

## Key Fraud Indicators
Top features influencing the model:

- balanceDiffOrig
- oldbalanceOrg
- amount
- newbalanceOrig
- balanceDiffDest

These indicate that **balance inconsistencies are strong fraud signals**.

---

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Project Structure
```
fraud-detection-ml/
│
├── fraud_detection.ipynb
├── dataset/
│   └── fraud_data.csv
├── images/
│   └── confusion_matrix.png
└── README.md
```

---

## Future Improvements
- Implement real-time fraud detection API
- Test advanced models (XGBoost / LightGBM)
- Deploy model using Streamlit or FastAPI

---

## Author
**Saran Babu**

LinkedIn:  
https://www.linkedin.com/in/saran-babu-s

GitHub:  
https://github.com/Saran-1992
