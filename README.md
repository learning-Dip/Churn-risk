# Customer Churn Risk Prediction

### (Using Machine Learning)

*Machine Learning – Project Based Learning (PBL)*

A Machine Learning project focused on predicting customer churn in the telecommunications industry using customer information, subscription details, and the Random Forest classification algorithm.

The system analyzes customer behavior, predicts churn probability, identifies important churn factors, and provides interactive customer risk assessment with retention suggestions.

---

## Academic Information

| ***Field*** | ***Details*** |
| :--- | :--- |
| University | Brainware University |
| Course | BCA (MAWT) |
| Semester | 5th |
| Student Name | Dip Kumar Bera |
| Student Code | BWU/BCM/24/019 |
| Subject | Machine Learning |
| Project Type | Project Based Learning (PBL) |
| Project Topic | Customer Churn Risk Prediction |

---

## Project Overview

Customer churn refers to customers discontinuing or unsubscribing from a company's services.

In the telecommunications industry, retaining existing customers is important for maintaining business growth and reducing customer loss.

This project uses Machine Learning techniques to analyze customer information and predict whether a customer is likely to leave a telecommunications service.

The system trains a Random Forest classification model using customer-related features and generates churn probability predictions.

It also provides an interactive prediction interface where users can enter customer details, evaluate churn risk, and receive basic customer retention suggestions.

---

## Objectives

- Analyze customer data related to telecommunications services.
- Understand factors influencing customer churn.
- Perform data cleaning and preprocessing.
- Handle missing and invalid values.
- Prepare numerical and categorical features.
- Train a Random Forest classification model.
- Predict customer churn probability.
- Evaluate model performance using classification metrics.
- Identify important churn-related features.
- Develop an interactive customer churn prediction interface.
- Generate customer retention suggestions.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- KaggleHub
- Jupyter Notebook / Kaggle Notebook
- IPyWidgets
- IPython

---

## Dataset

*Telco Customer Churn Dataset*

Source: [Kaggle – Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

The dataset contains 7,043 customer records and 21 columns, including customer demographics, subscription information, service details, payment information, and the target variable.

The dataset is downloaded automatically using KaggleHub.

### Dataset Features

- Gender
- Senior Citizen
- Partner
- Dependents
- Tenure
- Phone Service
- Multiple Lines
- Internet Service
- Online Security
- Online Backup
- Device Protection
- Tech Support
- Streaming TV
- Streaming Movies
- Contract
- Paperless Billing
- Payment Method
- Monthly Charges
- Total Charges
- Customer ID
- Churn (Target Variable)

### Target Variable

**Churn**

- `0` – Customer Retained
- `1` – Customer Churned

---

## Data Preprocessing

The following preprocessing techniques are implemented:

- Load the dataset using Pandas.
- Remove duplicate records.
- Remove the Customer ID column.
- Convert Total Charges into numerical format.
- Handle missing and invalid values.
- Convert the Churn target into binary values (0 and 1).
- Separate input features and target variable.
- Identify numerical and categorical features.
- Split the dataset into training and testing sets (80:20).
- Apply stratified sampling to maintain class distribution.

### Numerical Feature Processing

- Median-based missing-value imputation.
- StandardScaler for feature scaling.

### Categorical Feature Processing

- Most-frequent missing-value imputation.
- OneHotEncoder for categorical feature encoding.
- Handling unseen categories using `handle_unknown="ignore"`.

The preprocessing operations are integrated using Scikit-learn Pipeline and ColumnTransformer.

---

## Machine Learning Algorithm

### Random Forest Classifier

This project implements the Random Forest classification algorithm to predict customer churn.

**Model Configuration:**

- Number of Estimators: 200
- Maximum Depth: 10
- Class Weight: Balanced
- Random State: 42
- Number of Jobs: -1

### Why Random Forest?

Random Forest is an ensemble learning algorithm that combines multiple decision trees to generate predictions.

It is used in this project because:

- It can capture complex relationships between customer features.
- It handles numerical and encoded categorical data.
- It reduces overfitting compared to relying on a single decision tree.
- It provides feature importance scores.
- It supports probability-based predictions.

---

## Model Training

The dataset is divided into two parts:

- Training Data: 80%
- Testing Data: 20%

The training dataset is used to train the Random Forest model.

The testing dataset is used to evaluate how well the trained model predicts customer churn on unseen data.

The model is trained using a Scikit-learn Pipeline that combines preprocessing and classification into a single workflow.

---

## Model Evaluation

The trained model is evaluated using:

- Classification Report
- ROC-AUC Score
- PR-AUC Score
- Confusion Matrix

### Confusion Matrix

A confusion matrix is generated using Seaborn to visualize the classification results.

It helps identify:

- Correctly predicted retained customers.
- Correctly predicted churned customers.
- Retained customers incorrectly classified as churned.
- Churned customers incorrectly classified as retained.

### ROC-AUC

ROC-AUC measures how effectively the model distinguishes between retained and churned customers.

### PR-AUC

Precision-Recall AUC evaluates the trade-off between precision and recall.

---

## Feature Importance Analysis

The project identifies the top 8 important features influencing customer churn predictions.

Feature importance is extracted from the trained Random Forest model.

### Top 8 Churn Drivers

The executed notebook reports the following feature importance values:

| ***Feature*** | ***Importance*** |
| :--- | :--- |
| Tenure | 0.1271 |
| Contract (Month-to-month) | 0.1071 |
| Total Charges | 0.1023 |
| Monthly Charges | 0.0771 |
| Contract (Two year) | 0.0591 |
| Online Security (No) | 0.0498 |
| Tech Support (No) | 0.0466 |
| Internet Service (Fiber optic) | 0.0395 |

These values represent the relative feature importance calculated by the trained Random Forest model.

---

## Interactive Customer Churn Prediction System

The project includes an interactive prediction interface developed using IPyWidgets.

Users can enter customer information through sliders, dropdown menus, and interactive controls.

### Input Parameters

- Tenure (Months)
- Monthly Charges
- Total Charges
- Contract Type
- Internet Service
- Tech Support
- Online Security
- Paperless Billing
- Payment Method
- Risk Cutoff

### Prediction Output

The system generates:

- Customer Churn Probability.
- Risk Alert Threshold.
- Customer Risk Status.
- Recommended Retention Action.

### Risk Classification

**High Churn Risk:**

When the predicted churn probability is greater than or equal to the selected risk threshold, the system displays a high-risk alert and recommends priority retention outreach.

**Low Churn Risk:**

When the predicted probability is below the selected threshold, the system identifies the customer as relatively low-risk.

---

## Customer Retention Suggestions

The system provides rule-based retention suggestions based on customer information.

Examples include:

- Offering discounts for one-year contracts.
- Providing complimentary technical support trials.
- Offering online security packages.
- Encouraging automatic payment methods.
- Maintaining standard customer engagement for low-risk customers.

These recommendations are generated using predefined conditions rather than a separate Machine Learning recommendation model.

---

## Project Workflow

1. Automatic dataset download using KaggleHub.
2. Dataset loading and exploration.
3. Data cleaning and duplicate removal.
4. Handling missing and invalid values.
5. Target variable encoding.
6. Numerical and categorical feature identification.
7. Data preprocessing using ColumnTransformer.
8. Training and testing split (80:20).
9. Random Forest model training.
10. Churn probability prediction.
11. Model performance evaluation.
12. Confusion matrix visualization.
13. Feature importance analysis.
14. Interactive customer churn risk prediction.
15. Rule-based retention suggestions.

---

## How to Run

1. Clone or download this repository.
2. Open `churn-risk-pbl.ipynb` using Kaggle Notebook, Google Colab, or Jupyter Notebook.
3. Install the required dependencies.
4. Ensure KaggleHub can access the dataset.
5. Execute the notebook cells sequentially.
6. Review the dataset analysis and preprocessing results.
7. Explore the model evaluation metrics.
8. Use the interactive customer churn prediction interface.

### Install Required Dependencies

```bash
pip install kagglehub pandas numpy scikit-learn matplotlib seaborn ipywidgets
