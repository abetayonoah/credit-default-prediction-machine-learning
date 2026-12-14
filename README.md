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
- Compare demographic, behavioral, and credit-related predictors.
- Develop and evaluate predictive classification models.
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
| Logistic Regression Accuracy | 73% |
| Logistic Regression ROC-AUC | 0.74 |
| Full-Feature Model Recall | 62% |
| Behavior + Credit Model Recall | 61% |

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
| Version Control | Git, GitHub |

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
    C --> F[Tableau Visualization]
    D --> G[Feature Preparation]
    E --> G
    G --> H[Predictive Modeling]
    H --> I[Model Evaluation]
    I --> J[Business Recommendations]
    F --> J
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

### 1. Credit Default Distribution

![Credit Default Distribution](default-distribution.png)

The dataset contains a substantially higher proportion of non-defaulting customers, making class imbalance an important consideration during model development.

### 2. Credit Limit Distribution

![Credit Limit Distribution](credit-limit-distribution.png)

Analysis of credit limit distributions across defaulting and non-defaulting customers to investigate the relationship between credit exposure and default risk.

### 3. Default Rate by Age Group

![Default Rate by Age](default-rate-by-age.png)

Exploration of differences in default risk across customer age groups.

### 4. Default Rate by Education Level

![Default Rate by Education](default-rate-by-education.png)

Analysis of the relationship between educational background and credit default rates.

### 5. Correlation Analysis

![Correlation Heatmap](correlation-heatmap.png)

Correlation analysis was used to explore relationships among financial variables, credit limits, repayment behavior, and default status.

---

## 📊 Tableau Business Intelligence Dashboard

![Tableau Dashboard](tableau-dashboard.png)

The Tableau dashboard communicates credit risk patterns, customer characteristics, and financial behavior through visual analytics.

It complements the Python and SQL analysis by presenting findings in a format accessible to business stakeholders.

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

Three feature configurations were evaluated:

- All available predictive features.
- Demographic features only.
- Behavioral and credit-related features.

### 2. Random Forest

Random Forest was explored as a comparison model to capture nonlinear relationships and interactions between customer characteristics.

The quantitative results presented below focus on the Logistic Regression configurations documented in the project report.

---

## 📈 Model Performance

### Logistic Regression Model Comparison

![Model Performance Comparison](model-performance-comparison.png)

| Feature Configuration | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| All Features | 73% | 43% | 62% | 51% | 0.74 |
| Demographics Only | 54% | 24% | 50% | 32% | 0.54 |
| Behavior + Credit | 73% | 43% | 61% | 50% | 0.74 |

### Model Selection

The Behavior + Credit Logistic Regression model was recommended because it achieved comparable predictive performance to the full-feature model while using fewer predictors.

The results demonstrate that repayment behavior and credit-related information provide substantially greater predictive value than demographic characteristics alone.

Although the model achieved 73% accuracy, the imbalanced dataset makes accuracy alone insufficient for evaluating its effectiveness.

Recall, precision, ROC-AUC, and the financial consequences of classification errors are particularly important in credit risk management.

### Confusion Matrix

![Confusion Matrix](behavior-credit-confusion-matrix.png)

The confusion matrix evaluates the model's ability to distinguish between defaulting and non-defaulting customers.

False negatives are particularly important because they represent potentially high-risk customers who were not identified by the model.

### ROC Curve

![ROC Curve](behavior-credit-roc-curve.png)

The Behavior + Credit model achieved a ROC-AUC of 0.74, indicating useful discriminatory ability between defaulting and non-defaulting customers.

### Feature Importance

![Feature Importance](feature-importance.png)

Analysis of Logistic Regression coefficients provides insights into the relative predictive contributions of financial and behavioral variables.

Recent repayment behavior emerged as an important indicator of credit default risk.

---

## 💡 Key Findings

- Recent repayment behavior was among the strongest predictors of credit default.
- Demographic variables alone provided limited predictive performance, achieving a ROC-AUC of 0.54.
- Behavioral and credit-related variables achieved a ROC-AUC of 0.74.
- The Behavior + Credit model achieved comparable performance to the full-feature model using fewer predictors.
- Logistic Regression provided an interpretable approach to identifying potentially high-risk customers.
- Class imbalance emphasizes the importance of evaluating performance beyond accuracy.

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

The project demonstrates how statistical analysis, predictive modeling, and business intelligence can be combined to support financial decision-making.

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
- The model's precision and recall indicate that classification errors remain an important consideration.
- Model performance should be validated on more recent and independent datasets before operational use.
- Additional fairness, regulatory, and business-cost assessments would be required before deployment.
- The project represents an academic analytical solution rather than a production-ready credit scoring system.

---

## 🚀 Future Improvements

- Perform additional hyperparameter optimization.
- Investigate alternative class imbalance handling techniques.
- Optimize classification thresholds based on business costs.
- Evaluate model calibration and probability estimates.
- Conduct fairness assessments across demographic groups.
- Develop an interactive credit risk prediction application.
- Validate the models using independent financial datasets.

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
