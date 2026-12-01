
# CreditLens : Credit Risk Classification

A Machine Learning project focused on predicting credit risk by classifying applicants into **Good Risk** and **Bad Risk** categories using financial and demographic attributes.

## Project Overview

Credit risk assessment is an important problem in the financial industry. Financial institutions need to evaluate the potential risk associated with lending money to applicants.

The objective of this project is to perform exploratory data analysis, engineer meaningful features, and develop machine learning classification models to identify credit risk patterns using the German Credit dataset.

The project explores multiple classification algorithms and compares their performance using cross-validation and various evaluation metrics.

## Objectives

- Perform Exploratory Data Analysis (EDA) to understand applicant characteristics and credit risk patterns.
- Identify relationships between demographic attributes and credit-related variables.
- Handle missing values and encode categorical variables.
- Perform feature engineering and correlation analysis.
- Build and compare multiple machine learning classification models.
- Optimize model hyperparameters using GridSearchCV.
- Evaluate models using classification metrics and ROC analysis.

## Dataset

The project uses the **German Credit Dataset**, containing 1,000 observations of credit applicants.

Important features include:

| Feature | Description |
|---|---|
| Age | Applicant's age |
| Sex | Applicant's sex category |
| Job | Job category |
| Housing | Housing status |
| Saving accounts | Savings account category |
| Checking account | Checking account category |
| Credit amount | Requested credit amount |
| Duration | Loan duration in months |
| Purpose | Purpose of the loan |
| Risk | Target variable (Good / Bad) |

The target variable is `Risk`, which represents the creditworthiness category.

## Technologies Used

- **Programming Language:** Python
- **Data Manipulation:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn, Plotly
- **Machine Learning:** Scikit-learn
- **Gradient Boosting:** XGBoost
- **Development Environment:** Jupyter Notebook

## Machine Learning Models

The following algorithms are explored and evaluated:

1. Logistic Regression
2. Linear Discriminant Analysis
3. K-Nearest Neighbors (KNN)
4. Decision Tree Classifier
5. Gaussian Naive Bayes
6. Random Forest Classifier
7. XGBoost Classifier

Additional techniques include:

- Principal Component Analysis (PCA)
- Feature Selection using SelectKBest
- Hyperparameter Optimization using GridSearchCV
- Cross-validation for model comparison

## Project Workflow

### 1. Data Loading and Understanding
- Import the dataset.
- Inspect data types, dimensions, and missing values.
- Understand feature distributions and target classes.

### 2. Exploratory Data Analysis
- Analyze credit risk distribution.
- Explore relationships between age, employment, housing, and credit amount.
- Visualize categorical and numerical variables.
- Identify patterns across good-risk and bad-risk applicants.

### 3. Feature Engineering
- Handle missing categorical values.
- Apply one-hot encoding.
- Transform numerical features where appropriate.
- Prepare the dataset for machine learning.

### 4. Model Development
- Split the dataset into training and testing sets.
- Train multiple classification algorithms.
- Compare models using cross-validation.
- Tune selected models using GridSearchCV.

### 5. Model Evaluation
Evaluate model performance using:

- Accuracy
- Precision
- Recall
- F-beta Score
- Confusion Matrix
- Classification Report
- ROC Curve

Recall is emphasized in parts of the modelling workflow because identifying bad-risk applicants is an important objective.

## Key Learning Outcomes

- Practical implementation of an end-to-end machine learning classification workflow.
- Understanding of exploratory data analysis and feature engineering.
- Experience with multiple supervised learning algorithms.
- Application of cross-validation and hyperparameter optimization.
- Understanding of classification evaluation metrics in an imbalanced classification problem.

## Author

Lavanya Yogendra Lahane |
2023epb1271@iitrpr.ac.in |
Indian Institute of Technology Ropar

