# Building a Loan Status Prediction Model

## 1. Project Overview

This project focuses on developing a machine learning model to predict home loan approval outcomes for new customers of a financial institution (Company X).

Company X aims to streamline its loan approval process by leveraging historical customer data to evaluate loan applications more efficiently. The project analyzes customer demographics, financial information, and credit history to identify key factors influencing loan approval decisions and build predictive models.

**Business Problem:** How can Company X use historical customer data to predict loan approval outcomes and improve the efficiency of its loan assessment process?

## 2. Project Objectives

- Identify key factors influencing home loan approval decisions.
- Explore relationships between customer characteristics and loan approval outcomes.
- Develop classification models to predict loan approval status.
- Evaluate model performance and recommend the most suitable approach for supporting the loan approval process.

## 3. Dataset

The project uses a historical home loan dataset containing **614 customer records and 13 variables**.

The dataset includes the following information:

| Category | Variables |
|---|---|
| Demographics | Gender, Married, Dependents, Education |
| Employment | Self_Employed |
| Financial Information | ApplicantIncome, CoapplicantIncome, LoanAmount |
| Loan Information | Loan_Amount_Term, Credit_History |
| Property Information | Property_Area |
| Target Variable | Loan_Status |

**Target Variable:**
- `Y`: Loan approved
- `N`: Loan rejected

## 4. Tools & Technologies

- **Python:** Primary programming language.
- **Pandas & NumPy:** Data manipulation and preprocessing.
- **Matplotlib & Seaborn:** Data visualization and exploratory analysis.
- **SciPy:** Statistical correlation analysis.
- **Scikit-learn:** Data preprocessing, model development, and evaluation.

## 5. Project Workflow

### 5.1. Data Preparation

- Inspected dataset structure, data types, and missing values.
- Identified missing observations across numerical and categorical variables.
- Imputed missing numerical values using the mean.
- Imputed missing categorical and discrete values using the mode.
- Standardized selected numerical variables.
- Encoded categorical variables using one-hot encoding.

### 5.2. Exploratory Data Analysis (EDA)

- Examined distributions of customer characteristics and loan-related variables.
- Visualized relationships between independent variables and loan approval status.
- Investigated correlations between variables.
- Applied Pearson and Spearman correlation tests to identify statistically significant relationships.

### 5.3. Variable Selection

Combined findings from previous academic studies and statistical correlation testing to select relevant predictors.

**Selected independent variables:**
- ApplicantIncome
- CoapplicantIncome
- LoanAmount
- Married
- Education
- Property_Area
- Credit_History
- Loan_Amount_Term

Gender, Self_Employed, and Dependents were excluded from the final models.

### 5.4. Model Development

Two classification algorithms were implemented:

**1. Logistic Regression**

Three model configurations were evaluated:
- Model 1: All selected variables with numerical variables in their original scale.
- Model 2: Categorical variables only.
- Model 3: All selected variables with standardized numerical variables.

**2. Decision Tree Classifier**

- Developed a Decision Tree model with a maximum depth of 4 to limit overfitting.
- Visualized the decision tree to interpret its classification rules.

### 5.5. Model Evaluation

Models were evaluated using:
- Confusion Matrix
- Accuracy Score

A 70:30 train-test split was applied, with a random state of 42.

## 6. Results & Key Findings

### Model Performance Comparison

| Model | Accuracy |
|---|---:|
| Logistic Regression – Model 1 | 76.22% |
| Logistic Regression – Model 2 | 78.92% |
| Logistic Regression – Model 3 | **79.46%** |
| Decision Tree | 75.68% |

<ins>Best-performing model: Logistic Regression – Model 3 (79.46% accuracy).</ins>

**Key Findings:**

- Logistic Regression outperformed the Decision Tree model in terms of prediction accuracy.
- Including both numerical and categorical variables with standardized numerical features produced the best result among the tested configurations.
- Credit history, marital status, education, and property area were identified as statistically significant categorical variables through correlation testing.
- Model 3 was selected as the final model based on its performance on the test dataset.

## 7. Business Recommendations

Based on the analysis, the following recommendations were proposed for Company X:

- **Support loan assessment:** Apply the Logistic Regression model to estimate loan approval probabilities for new applicants.
- **Improve operational efficiency:** Integrate predictive modeling into the loan assessment workflow to reduce manual processing time.
- **Maintain human oversight:** Use model predictions as decision-support information rather than replacing the final assessment by loan officers.
- **Improve data quality:** Build more comprehensive historical datasets and regularly review predictor variables to maintain model relevance and reliability.

## 8. Limitations

- The dataset contains only 614 observations, which may limit the model's ability to generalize to a broader customer population.
- The analysis is based on a limited set of available customer attributes.
- Accuracy alone does not capture all aspects of classification performance, particularly the potential financial impact of false approvals and rejections.
- Further validation using larger and more representative datasets is necessary before practical deployment.

## 9. Repository Structure

```text
loan-status-prediction/
│
├── data/
│   └── company-x-loan.csv
│
├── notebooks/
│   └── loan-status-prediction.ipynb
│
├── README.md
└── requirements.txt
```

*Note: Adjust the folder and file names above to match the actual repository structure.*

## 10. Conclusion

This project demonstrates how statistical analysis and machine learning can be applied to support home loan approval decisions. Through data preparation, exploratory analysis, variable selection, and classification modeling, Logistic Regression – Model 3 achieved the highest accuracy of **79.46%** among the evaluated models.

The findings highlight the potential of predictive analytics to improve loan assessment efficiency while emphasizing the importance of data quality, model validation, and human oversight in financial decision-making.
