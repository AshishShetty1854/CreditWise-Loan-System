# 💳 CreditWise – Intelligent Loan Approval Prediction System

CreditWise is a Machine Learning-based system that predicts whether a loan application should be **Approved or Rejected** using applicant financial, demographic, and credit-related information.

This project demonstrates a complete **end-to-end ML pipeline**, from data understanding to model comparison and final model selection.

---

## 📌 Problem Statement

Traditional loan approval systems rely heavily on manual verification, which leads to:

* Time-consuming processing
* Human bias and inconsistency
* Rejection of eligible customers
* Approval of high-risk applicants

To address this, CreditWise introduces a **data-driven intelligent system** that assists financial institutions in making faster, fairer, and more accurate loan decisions.

---

## 🎯 Objective

Build a predictive model that can:

✔ Analyze applicant financial data
✔ Detect hidden risk patterns
✔ Automate loan approval prediction
✔ Compare multiple ML models
✔ Select the best-performing model

---

## 📊 Dataset Overview

Each row represents a loan applicant with attributes such as:

* Applicant & Co-applicant Income
* Employment Status
* Age, Marital Status, Dependents
* Credit Score
* Existing Loans
* Debt-to-Income (DTI) Ratio
* Savings & Collateral Value
* Loan Amount & Loan Term
* Property Area
* Education Level
* Employer Category

**Target Variable:**
`Loan_Approved` → **1 = Approved, 0 = Rejected**

---

## ⚙️ Machine Learning Workflow

### 🔹 1. Data Cleaning & Preprocessing

* Handling missing values using `SimpleImputer`
* Encoding categorical variables
* Scaling numerical features using `StandardScaler`

---

### 🔹 2. Exploratory Data Analysis (EDA)

EDA was performed to understand:

* Financial behavior patterns
* Income vs Loan relationships
* Credit Score impact on approvals
* Distribution of risk indicators
* Feature correlations affecting loan decisions

EDA helped identify meaningful transformations required for modeling.

---

### 🔹 3. Feature Engineering

Based on insights from EDA, new structured inputs were created, including:

* Derived financial indicators
* Income–loan relationship metrics
* Risk-based numerical transformations
* Scaled features to improve model learning

This step improved model interpretability and predictive performance.

---

### 🔹 4. Model Development

Multiple Machine Learning models were implemented and compared:

| Model                     | Description                        |
| ------------------------- | ---------------------------------- |
| Logistic Regression       | Baseline linear classifier         |
| K-Nearest Neighbors (KNN) | Distance-based pattern learner     |
| Naive Bayes               | Probabilistic classification model |

---

### 🔹 5. Model Evaluation

Models were evaluated using:

* Accuracy Score
* Confusion Matrix
* Comparative Performance Analysis

---

### 🔹 6. Best Model Selection

The model with the best predictive performance was selected as the final solution for intelligent loan approval recommendations.

---

## 🛠️ Technologies Used

* Python
* Pandas & NumPy
* Matplotlib & Seaborn
* Scikit-learn
* Jupyter Notebook

---

## 📁 Project Structure

```
CreditWise-Loan-System/
│
├── Credit_wise.ipynb        # Main implementation notebook
├── README.md                # Project documentation
├── .gitignore               # Excludes dataset from repository
└── requirements.txt         # Dependencies (optional)
```

---

## 🚫 Dataset Notice

The dataset is intentionally **excluded from this repository** using `.gitignore` to:

* Maintain repository size
* Ensure data privacy
* Allow users to plug in their own dataset

To run the project:
1️⃣ Place your dataset file inside the project directory
2️⃣ Update the dataset path in the notebook if required

---

## ▶️ How to Run the Project

### 1️⃣ Clone the Repository

```
git clone https://github.com/AshishShetty1854/CreditWise-Loan-System.git
cd CreditWise-Loan-System
```

### 2️⃣ Install Dependencies

```
pip install -r requirements.txt
```

### 3️⃣ Launch Jupyter

```
jupyter lab
```

Open `Credit_wise.ipynb` and run all cells.

---

## 📈 Output

The system predicts:

```
Loan Status: Approved / Rejected
```

based on the applicant’s financial profile.

---

## 💡 Key Learnings

* Real-world ML pipeline implementation
* Importance of EDA before Feature Engineering
* Comparing multiple classification algorithms
* Model evaluation and selection strategy
* Applying Machine Learning to financial risk assessment

---

## 🔮 Future Enhancements

* Add ensemble models (Random Forest / XGBoost)
* Deploy using Flask / Streamlit
* Integrate Explainable AI (SHAP/LIME)
* Build real-time loan scoring API

---

## 👤 Author

**Ashish Shetty**
Machine Learning & Data Analytics Enthusiast

GitHub: https://github.com/AshishShetty1854

---

## 📜 License

This project is for academic and learning purposes.
