# 💳 Fraud Detection Using Machine Learning

A machine learning project focused on detecting fraudulent financial transactions using the **PaySim synthetic mobile money transaction dataset**. The project explores transaction patterns, data preprocessing, class imbalance handling, and machine learning techniques to identify potentially fraudulent activities.

## 📌 Project Overview

Financial fraud detection is an important application of machine learning in banking and digital payments. Since fraudulent transactions represent only a small proportion of total transactions, building a reliable detection model requires careful handling of class imbalance and evaluation using appropriate metrics.

This project uses transaction-level data to analyze suspicious financial activities and develop a machine learning-based fraud detection solution.

## 🎯 Objectives

- Analyze financial transaction patterns and identify potential fraud indicators.
- Perform exploratory data analysis (EDA) and data preprocessing.
- Handle the highly imbalanced target variable.
- Train and evaluate machine learning models for fraud detection.
- Evaluate model performance using suitable classification metrics.
- Prepare the model for potential deployment and real-time transaction prediction.

## 📂 Repository Structure

```text
Fraud-Detection/
│
├── Fraud Detection- Final.ipynb
│   └── Final fraud detection analysis and implementation
│
├── Paysim_project_ip_imbalancednb.ipynb
│   └── PaySim dataset analysis and class imbalance experiments
│
└── README.md
```

## 📊 Dataset

**Dataset:** PaySim — Synthetic Financial Dataset for Fraud Detection

The PaySim dataset simulates mobile money transactions and contains information about transaction types, amounts, account balances, and fraud labels.

Important features include:

| Feature | Description |
|---|---|
| `step` | Time step of the transaction |
| `type` | Transaction type, such as TRANSFER or CASH_OUT |
| `amount` | Transaction amount |
| `oldbalanceOrg` | Sender's balance before the transaction |
| `newbalanceOrig` | Sender's balance after the transaction |
| `oldbalanceDest` | Recipient's balance before the transaction |
| `newbalanceDest` | Recipient's balance after the transaction |
| `isFraud` | Ground-truth fraud label |
| `isFlaggedFraud` | Existing system's fraud flag |

**Target variable:** `isFraud`

- `0` — Legitimate transaction
- `1` — Fraudulent transaction

*Note: The dataset is synthetic and is intended for research, experimentation, and educational purposes.*

## ⚙️ Project Workflow

1. **Data Understanding and EDA** — Explore transaction distributions, fraud patterns, transaction types, and class imbalance.
2. **Data Preprocessing** — Prepare features and handle categorical and numerical variables appropriately.
3. **Feature Engineering** — Analyze transaction balance changes and derive useful fraud-related indicators.
4. **Imbalance Handling** — Evaluate suitable techniques for dealing with the minority fraud class.
5. **Model Training** — Train machine learning models to distinguish fraudulent from legitimate transactions.
6. **Model Evaluation** — Assess performance using precision, recall, F1-score, confusion matrix, and other relevant metrics.
7. **Deployment Preparation** — Prepare the prediction workflow for integration with a frontend or an API.

## 🛠️ Technology Stack

- **Language:** Python
- **Data Analysis:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn
- **Development Environment:** Jupyter Notebook
- **Potential Deployment:** Databricks or another cloud platform, with an API and frontend integration

## 📈 Evaluation Metrics

Fraud detection is an imbalanced classification problem, so accuracy alone is not sufficient.

- **Precision:** How many transactions predicted as fraudulent are actually fraudulent?
- **Recall:** How many actual fraudulent transactions are successfully detected?
- **F1-score:** Balance between precision and recall.
- **Confusion Matrix:** Shows correct and incorrect predictions for both classes.
- **ROC-AUC / PR-AUC:** Measures the model's ability to distinguish between classes; PR-AUC is particularly useful for highly imbalanced data.

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/mohitsharmaa21/Fraud-Detection.git
cd Fraud-Detection
```

### 2. Install dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter imbalanced-learn
```

Install any additional libraries required by the notebooks.

### 3. Run the notebooks

```bash
jupyter notebook
```

Open the notebooks in the repository and execute the cells in order. Ensure the PaySim dataset is available at the file path expected by the notebook.

## 🔮 Future Improvements

- Deploy the trained model as a REST API.
- Build an interactive fraud prediction dashboard.
- Integrate real-time transaction scoring.
- Add explainability techniques to understand why a transaction is flagged.
- Monitor model performance and data drift over time.
- Explore behavioral features and transaction-network patterns for improved fraud detection.

## ⚠️ Disclaimer

This project is developed for educational and research purposes using a synthetic dataset. Predictions should not be treated as definitive evidence of financial fraud. Real-world deployment requires additional validation, security controls, explainability, and continuous monitoring.

## 👨‍💻 Author

**Mohit Sharma**

GitHub: [@mohitsharmaa21](https://github.com/mohitsharmaa21)
