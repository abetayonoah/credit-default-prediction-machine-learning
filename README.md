
# 💳 Credit Default Prediction Using Machine Learning

![Python](https://img.shields.io/badge/Python-Data%20Analytics-blue)
![SQL](https://img.shields.io/badge/SQL-Data%20Analysis-orange)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Classification-green)
![Tableau](https://img.shields.io/badge/Tableau-Visualization-blueviolet)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Predictive%20Modeling-orange)

## 📌 Project Overview

This project applies statistical analysis and machine learning to predict credit card default risk using historical financial and behavioral data from 30,000 Taiwanese credit card clients.

The objective is to identify the key drivers of credit default, evaluate predictive classification models, and translate analytical findings into actionable recommendations for financial risk management.

The project combines Python, SQL, Tableau, statistical hypothesis testing, and machine learning to address a practical financial analytics problem.

---

## 🎯 Business Objectives

- Identify customers with a higher probability of credit default.
- Understand the relationship between repayment behavior and default risk.
- Compare demographic and behavioral predictors.
- Evaluate Logistic Regression and Random Forest classification models.
- Support data-driven credit risk monitoring and lending decisions.
- Minimize the risk of failing to identify potential defaulters.

---

## 📊 Project Highlights

| Metric | Result |
|---|---:|
| Total Customers Analyzed | 30,000 |
| Non-Default Customers | 23,364 |
| Default Customers | 6,636 |
| Default Rate | 22.12% |
| Random Forest Accuracy | 81% |
| Random Forest ROC-AUC | 0.76 |
| Logistic Regression Accuracy | 73% |
| Logistic Regression ROC-AUC | 0.74 |

---

## 🛠️ Tools & Technologies

| Category | Technologies |
|---|---|
| Programming | Python, SQL |
| Data Analysis | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn, Tableau |
| Machine Learning | Scikit-learn |
| Classification Models | Logistic Regression, Random Forest |
| Statistical Analysis | Independent t-tests, Chi-square tests |
| Development Environment | Jupyter Notebook |

---

## 📁 Dataset

The project uses the **Default of Credit Card Clients** dataset from the UCI Machine Learning Repository.

**Dataset Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients)

The dataset contains 30,000 credit card clients with demographic, financial, and repayment information.

### Feature Categories

| Category | Description |
|---|---|
| Demographics | Age, gender, education, marital status |
| Credit Information | Credit limit |
| Repayment History | Historical payment status |
| Bill Statements | Monthly outstanding bill amounts |
| Previous Payments | Historical payment amounts |
| Target Variable | Default payment in the following month |

### Target Distribution

| Class | Customers | Percentage |
|---|---:|---:|
| Non-Default | 23,364 | 77.88% |
| Default | 6,636 | 22.12% |

The imbalanced target distribution highlights the importance of evaluating models beyond accuracy, particularly through recall, precision, F1-score, and ROC-AUC.

---

## 🔄 Analytical Workflow

```mermaid
flowchart TD
    A[Data Collection] --> B[Data Cleaning and Preprocessing]
    B --> C[Exploratory Data Analysis]
    C --> D[SQL Analysis]
    C --> E[Statistical Hypothesis Testing]
    D --> F[Feature Preparation]
    E --> F
    F --> G[Logistic Regression]
    F --> H[Random Forest]
    G --> I[Model Evaluation]
    H --> I
    I --> J[Business Recommendations]
```

---

## 🔍 Exploratory Data Analysis

The exploratory analysis focused on:

- Data quality assessment.
- Target class distribution.
- Customer demographic characteristics.
- Credit limit distribution.
- Historical repayment behavior.
- Bill and payment amount patterns.
- Relationships between financial variables and credit default.

---

## 📐 Statistical Hypothesis Testing

Statistical tests were conducted to investigate relationships between customer characteristics and default risk.

### Independent t-tests

Used to examine differences in continuous variables, including:

- Credit limits.
- Bill amounts.
- Previous payment amounts.

### Chi-square Tests

Used to evaluate associations between categorical variables and credit default, including:

- Gender.
- Education.
- Marital status.

### Statistical Findings

- Higher credit limits were associated with lower default risk.
- Historical late payments were strongly associated with default.
- Demographic variables showed statistical significance but provided less predictive value than behavioral variables.

---

## 🤖 Machine Learning Models

### 1. Logistic Regression

Logistic Regression was implemented as an interpretable binary classification model.

The modeling process included:

- Feature preparation.
- 70/30 train-test split.
- Feature scaling.
- Class balancing.
- Classification performance evaluation.

### 2. Random Forest

Random Forest was implemented as a comparison model to capture nonlinear relationships and interactions between customer characteristics.

The model also supported feature importance analysis.

---

## 📈 Model Performance

| Model | Accuracy | ROC-AUC |
|---|---:|---:|
| Logistic Regression | 73% | 0.74 |
| Random Forest | 81% | 0.76 |

### Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix

### Model Selection

Although Random Forest achieved higher accuracy and ROC-AUC, Logistic Regression was preferred for the proposed business application because of its stronger recall for identifying potential defaulters.

In credit risk management, failing to identify a high-risk customer can have significant financial consequences.

Logistic Regression also provides greater interpretability, which is valuable when explaining credit risk predictions to business stakeholders.

---

## 💡 Key Findings

- Recent repayment behavior was the strongest predictor of credit default.
- Demographic variables alone provided limited predictive performance.
- Behavioral and credit-related variables contributed the most predictive value.
- Random Forest achieved the highest overall accuracy and ROC-AUC among the evaluated models.
- Logistic Regression provided a favorable balance between interpretability and default detection.

---

## 💼 Business Recommendations

- Prioritize repayment history when assessing customer credit risk.
- Develop early-warning indicators for customers with repeated late payments.
- Use predictive risk scores to support proactive customer monitoring.
- Evaluate classification thresholds based on the financial costs of missed defaults and false positives.
- Avoid relying exclusively on demographic characteristics for lending decisions.
- Assess model fairness and performance across customer groups before operational use.

---

## 🏦 Potential Business Impact

The analytical framework demonstrates how financial institutions could use machine learning to support:

- Credit risk assessment.
- Early identification of high-risk customers.
- Proactive customer engagement.
- Data-driven lending decisions.
- Potential reduction in credit default losses.
- Improved financial risk monitoring.

---

## 📂 Project Notebooks

| Notebook | Description |
|---|---|
| [01 - Exploratory Data Analysis](notebooks/01_credit_default_eda.ipynb) | Data quality checks, descriptive statistics, class imbalance, and exploratory visualizations |
| [02 - Predictive Modeling](notebooks/02_credit_default_modeling.ipynb) | Statistical testing, feature preparation, classification models, and performance evaluation |

---

## ⚠️ Project Limitations

- The dataset represents customers from a specific historical banking environment.
- Class imbalance may influence classification performance.
- Model performance should be validated on more recent and independent datasets before operational use.
- Additional fairness, regulatory, and business-cost assessments would be required before deployment.

---

## 👨‍💻 My Contributions

This project was completed as a collaborative academic assignment.

My individual contributions included:

- Sourcing and proposing the credit default dataset.
- Developing the research questions, hypotheses, and methodology.
- Contributing to Python-based data preprocessing.
- Participating in statistical hypothesis testing.
- Assisting with Logistic Regression and Random Forest implementation.
- Contributing to model evaluation and interpretation.
- Supporting report development and refinement.

---

## 🎓 Academic Context

Completed as part of the Master of Data Analytics (MDA) program at the University of Niagara Falls Canada.

---

## 👤 Author

**Abe Tayo Noah**

Master of Data Analytics (MDA)

Data Analytics | Business Intelligence | Machine Learning

- [GitHub](https://github.com/abetayonoah)
- [LinkedIn](https://www.linkedin.com/in/tayo-abe-4b0ab4389/)

---

⭐ Feel free to explore this project and connect with me to discuss data analytics, machine learning, and financial risk management.
