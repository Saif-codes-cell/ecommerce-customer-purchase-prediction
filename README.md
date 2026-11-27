# E-Commerce Customer Purchase Prediction Using Logistic Regression

A Machine Learning project that predicts whether an e-commerce customer is likely to make a purchase using Logistic Regression.

## 1. Project Overview

This project focuses on predicting customer purchase behaviour for an e-commerce company named ShopSmart.

The objective is to analyse customer demographics, browsing activities, shopping cart information and previous purchase history to identify potential buyers.

A supervised Machine Learning approach using Logistic Regression is implemented to classify customers into two categories:

- **0 – No Purchase**
- **1 – Purchase**

## 2. Dataset

- **Dataset Size:** 10,000 customer records
- **Total Features:** 19 columns
- **Domain:** E-Commerce
- **Learning Type:** Supervised Learning
- **ML Category:** Binary Classification
- **Algorithm:** Logistic Regression

The dataset contains customer information such as age, gender, device type, traffic source, membership type, session duration, products viewed, cart value, previous orders and purchase behaviour.

## 3. Data Preparation

The following preprocessing steps were performed:

- Checked dataset structure, data types and missing values.
- Examined duplicate records.
- Performed exploratory data analysis (EDA).
- Handled missing numerical values using median imputation.
- Handled missing categorical values using most-frequent imputation.
- Detected and handled outliers using the IQR method.
- Applied One-Hot Encoding to categorical variables.
- Applied StandardScaler for feature scaling.
- Split the dataset into training and testing sets using an 80:20 ratio.

The original dataset was retained separately.

## 4. Model Development

**Algorithm:** Logistic Regression

The dataset was divided into:
- Training data: 8,000 records
- Testing data: 2,000 records

The model was trained using the preprocessed and scaled training data.

## 5. Model Evaluation

The model was evaluated using the following metrics:

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 70.40% |
| Precision | 72.74% |
| Recall | 86.88% |
| F1-Score | 79.18% |
| ROC-AUC | 74.11% |

### Confusion Matrix

![Confusion Matrix](results/confusion_matrix.png)

### ROC Curve

![ROC Curve](results/roc_curve.png)

## 6. Key Findings

1. The dataset contains 10,000 customer records, with a purchase rate of 64.8%.
2. Cart Items showed the strongest positive correlation with purchase behaviour among the individual numerical features examined.
3. Premium members had a higher observed purchase rate (72.13%) than New members (60.99%).
4. The model achieved an 86.88% recall, identifying a large proportion of actual buyers.
5. The model achieved a ROC-AUC score of 0.7411, indicating a fair ability to distinguish between purchasing and non-purchasing customers.

These findings describe observed patterns and associations, not necessarily causal relationships.

## 7. Business Recommendations

1. Use the model to identify potential buyers and support targeted promotional campaigns.
2. Investigate customer engagement and cart activity to understand purchasing behaviour.
3. Explore strategies to improve conversion among new members, whose observed purchase rate was lower than that of premium members.

## 8. New Customer Prediction

The trained model was tested on a sample new customer after applying the same preprocessing steps used during model training.

**Prediction:** Purchase

**Predicted Purchase Probability:** 96.11%

This probability represents the model's estimate for the sample customer and is not a guarantee of purchase.

## 9. Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- GitHub

## 10. Project Structure

```text
ecommerce-customer-purchase-prediction/
│
├── README.md
├── data/
│   └── Ecommerce_Purchase_Prediction_DataSet.csv
│
├── notebooks/
│   └── Ecommerce_Customer_Purchase_Prediction.ipynb
│
├── results/
│   ├── confusion_matrix.png
│   ├── roc_curve.png
│   └── model_evaluation.txt
│
└── requirements.txt
```

## 11. Conclusion

This project demonstrates the application of supervised Machine Learning to predict e-commerce customer purchase behaviour.

Through exploratory data analysis, data preprocessing, Logistic Regression model development and performance evaluation, the project provides a practical approach to identifying potential buyers.

The model can support customer targeting and data-driven marketing decisions, while further improvements may help reduce false-positive predictions and improve overall classification performance.
