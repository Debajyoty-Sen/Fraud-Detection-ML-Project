# 💳 Fraud Detection System using Machine Learning & Streamlit

## 📘 Project Overview

This project presents an **end-to-end Fraud Detection System** that leverages **Exploratory Data Analysis (EDA)**, **Machine Learning modeling**, and an **interactive web application** to detect potentially fraudulent financial transactions.  

The objective is to **analyze transaction data**, uncover patterns of fraudulent behavior, **build a predictive model**, and **deploy it via a Streamlit web interface** for real-time predictions.

---

## 🎯 Problem Statement

Financial institutions process millions of transactions daily, making it difficult to identify fraudulent ones manually. Fraudulent transactions can result in **massive financial losses**, undermine customer trust, and tarnish institutional reputation.

This project aims to build an **automated fraud detection system** that can accurately classify whether a transaction is **legitimate or fraudulent**, based on key transaction-level attributes.

---

## 🧩 Dataset Description

The dataset used for this project contains **financial transaction records**, where each row represents a transaction with specific features.  
Common columns include:

| Feature | Description |
|----------|-------------|
| **type** | Type of transaction (e.g., PAYMENT, TRANSFER, CASH_OUT, DEPOSIT) |
| **amount** | Amount of money involved in the transaction |
| **oldbalanceOrg** | Balance of the origin account before the transaction |
| **newbalanceOrig** | Balance of the origin account after the transaction |
| **oldbalanceDest** | Balance of the destination account before the transaction |
| **newbalanceDest** | Balance of the destination account after the transaction |
| **isFraud** | Target variable (1 = Fraudulent, 0 = Legitimate) |

---

## 🧠 Approach and Methodology

The project is structured into two main components:

### 1. **Exploratory Data Analysis and Modeling (Jupyter Notebook)**

Performed in `analysis_model.ipynb`, this step involves:

#### a. **Data Cleaning & Preprocessing**
- Removal of irrelevant or redundant columns.
- Handling of missing values.
- Encoding of categorical variables (e.g., transaction type).
- Normalization/scaling of numerical attributes.

#### b. **Exploratory Data Analysis (EDA)**
- Distribution analysis of transaction amounts.
- Correlation heatmaps to identify relationships between variables.
- Outlier detection to assess unusual transaction behaviors.
- Fraud vs. non-fraud class imbalance analysis.

#### c. **Feature Engineering**
- Derived ratios such as balance differences and transaction velocity.
- Conversion of transaction type into dummy variables for model compatibility.

#### d. **Model Building**
- Multiple ML algorithms were trained and evaluated:
  - Logistic Regression  
  - Random Forest Classifier  
  - Gradient Boosting / XGBoost  
- Hyperparameter tuning was conducted for optimal accuracy and recall.

#### e. **Model Evaluation**
- Metrics used: **Accuracy, Precision, Recall, F1-Score, ROC-AUC**.
- Confusion matrix visualized to analyze false positives/negatives.
- The best-performing model (based on recall and AUC) was **saved using `joblib`** as:
  ```python
  joblib.dump(model, 'fraud_detection_model.pkl')
  ```

---

### 2. **Deployment as a Web Application (Streamlit App)**

Implemented in `fraud_detection.py`, this module allows **real-time fraud prediction** through a clean user interface.

#### 🔧 App Structure
```python
import streamlit as st
import pandas as pd
import joblib
```

- Loads the trained model:
  ```python
  model = joblib.load("fraud_detection_model.pkl")
  ```

- Collects user inputs for:
  - Transaction type  
  - Amount  
  - Old/New balances of origin and destination accounts

- Constructs an input DataFrame dynamically:
  ```python
  input_data = pd.DataFrame({
      "type": [transaction_type],
      "amount": [amount],
      "oldbalanceOrg": [oldbalanceOrg],
      "newbalanceOrig": [newbalanceOrig],
      "oldbalanceDest": [oldbalanceDest],
      "newbalanceDest": [newbalanceDest]
  })
  ```

- Makes predictions using:
  ```python
  prediction = model.predict(input_data)[0]
  ```

- Displays results using Streamlit UI components:
  ```python
  if prediction == 1:
      st.error("The transaction is predicted to be FRAUDULENT.")
  else:
      st.success("The transaction is predicted to be LEGITIMATE.")
  ```

#### 🖥️ User Interface
- Input fields for transaction parameters.
- “Predict Fraud” button for executing the model.
- Clear and color-coded result visualization (Red for Fraud, Green for Legitimate).

---

## 🧪 Key Insights from EDA

- **Fraudulent transactions** often occur in **TRANSFER** and **CASH_OUT** types.
- Fraud amounts tend to cluster within specific high-value ranges.
- Strong negative correlation between `oldbalanceOrg` and `isFraud`.
- Balance inconsistencies between sender and receiver are major indicators of fraud.

---

## 📈 Model Performance Summary

| Metric | Best Model (Random Forest) |
|---------|-----------------------------|
| Accuracy | ~98% |
| Recall | ~95% |

These results indicate a robust model capable of identifying fraudulent activities with minimal false negatives — critical for financial risk prevention.

---

## 🚀 How to Run Locally

### 1. **Clone the Repository**
```bash
git clone https://github.com/yourusername/fraud-detection-system.git
cd fraud-detection-system
```

### 2. **Install Dependencies**
```bash
pip install -r requirements.txt
```

### 3. **Run the Web Application**
```bash
streamlit run fraud_detection.py
```

### 4. **Upload or Enter Transaction Details**
Use the Streamlit interface to input transaction parameters and obtain real-time fraud predictions.

---

## ⚙️ Technologies Used

- **Python 3.10+**
- **Pandas** — Data manipulation  
- **NumPy** — Numerical operations  
- **Matplotlib / Seaborn** — EDA visualization  
- **Scikit-learn** — Machine Learning modeling  
- **Joblib** — Model persistence  
- **Streamlit** — Web application deployment  

---

## 🔐 Business Impact

This fraud detection system provides:
- **Instant transaction validation**
- **Reduction in financial fraud losses**
- **Scalability** for integration with enterprise banking systems
- **Transparency** for decision-making through interpretable model insights

---

## 🧭 Conclusion

The project successfully demonstrates the **complete lifecycle of a data science solution** — from data exploration and model training to deployment and user interaction.  

By leveraging machine learning, this solution helps detect fraudulent financial activities with high precision, ensuring **financial integrity, customer trust, and operational efficiency**.

---

## 👨‍💻 Author

**Developed by:** Debajyoty Sen  
[Github](https://github.com/Debajyoty-Sen) 
[LinkedIn](https://www.linkedin.com/in/debajyoty-sen/)
---
