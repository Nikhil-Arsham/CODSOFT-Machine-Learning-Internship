# Customer Churn Prediction

## Project Overview

Customer Churn Prediction is a Machine Learning project that predicts whether a customer is likely to leave a bank or continue using its services.

The objective is to identify customers at risk of leaving and improve customer retention strategies.

## Dataset

The dataset contains customer information such as:

* Credit Score
* Geography
* Gender
* Age
* Tenure
* Balance
* Number of Products
* Credit Card Status
* Active Member Status
* Estimated Salary

### Target Variable

* Exited = 0 (Customer Stays)
* Exited = 1 (Customer Leaves)

### Dataset Size

* Total Records: 10,000
* Features Used: 11

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn

## Machine Learning Workflow

1. Data Cleaning
2. Feature Selection
3. Label Encoding
4. One Hot Encoding
5. Train-Test Split
6. Feature Scaling
7. Model Training
8. Model Evaluation

## Data Preprocessing

### Removed Columns

* RowNumber
* CustomerId
* Surname

### Encoding

#### Label Encoding

* Female → 0
* Male → 1

#### One Hot Encoding

* Geography_Germany
* Geography_Spain

## Models Used

### Logistic Regression

Baseline classification model.

### Random Forest Classifier

Final model used for prediction.

## Evaluation Metrics

* Accuracy
* Precision
* Recall
* F1 Score
* Confusion Matrix

## Results

### Logistic Regression

* Accuracy: 81.1%

### Random Forest Classifier

* Accuracy: 86.65%
* Precision: 76%
* Recall: 46%
* F1 Score: 58%

### Conclusion

Random Forest outperformed Logistic Regression and was selected as the final model.

## Project Structure

Customer_Churn_Prediction/

├── dataset/
│
├── Screenshots/
│   ├── churn_distribution.png
│   ├── logistic_regression_heatmap.png
│   ├── logistic_regression_results.png
│   ├── random_forest_heatmap.png
│   ├── random_forest_results.png
│   └── model_comparison.png
│
├── customer_churn_prediction.ipynb
│
├── README.md
│
└── requirements.txt

## Future Improvements

* Hyperparameter Tuning
* Cross Validation
* Feature Engineering
* Model Deployment

## Author

Nikhil Arsham

CODSOFT Machine Learning Internship

