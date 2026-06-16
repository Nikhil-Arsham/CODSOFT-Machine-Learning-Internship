# Credit Card Fraud Detection

## Project Overview

This project aims to detect fraudulent credit card transactions using Machine Learning techniques.

The objective is to classify transactions as legitimate or fraudulent based on transaction details and customer information.

## Dataset

The dataset contains transaction records with customer and transaction-related information.

### Target Variable

* is_fraud = 0 (Legitimate Transaction)
* is_fraud = 1 (Fraudulent Transaction)

### Dataset Size

* Training Records: 1,296,675
* Testing Records: 555,719
* Total Features Used: 24

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn

## Machine Learning Workflow

1. Data Cleaning
2. Feature Engineering
3. Label Encoding
4. One Hot Encoding
5. Feature Scaling
6. Model Training
7. Prediction
8. Model Evaluation

## Data Preprocessing

### Removed Columns

* merchant
* city
* job
* state
* cc_num
* first
* last
* street
* trans_num

### Feature Engineering

* Extracted customer age from date of birth
* Extracted transaction hour from transaction timestamp

### Encoding

#### Label Encoding

* Female → 0
* Male → 1

#### One Hot Encoding

* Transaction Category

## Model Used

### Random Forest Classifier

Random Forest combines multiple decision trees and improves prediction performance.

## Dataset Challenge

This dataset is highly imbalanced.

* Legitimate Transactions: 1,289,169
* Fraud Transactions: 7,506

Therefore, Precision, Recall, and F1 Score are more important than Accuracy alone.

## Evaluation Metrics

* Accuracy
* Precision
* Recall
* F1 Score
* Confusion Matrix

## Results

### Random Forest Classifier

* Accuracy: 99.88%
* Precision: 96%
* Recall: 71%
* F1 Score: 82%

### Confusion Matrix

* True Negatives (TN): 553,504
* False Positives (FP): 70
* False Negatives (FN): 613
* True Positives (TP): 1,532

### Conclusion

The Random Forest Classifier achieved 99.88% accuracy with excellent fraud detection capability while maintaining a very low false positive rate.

## Project Structure

Credit_Card_Fraud_Detection/

├── dataset/
│
├── Screenshots/
│   ├── fraud_distribution.png
│   ├── confusion_matrix.png
│   └── model_results.png
│
├── credit_card_fraud_detection.ipynb
│
├── README.md
│
└── requirements.txt

## Future Improvements

* Hyperparameter Tuning
* SMOTE for handling class imbalance
* XGBoost Classifier
* Model Deployment using Flask or Streamlit

## Author

Nikhil Arsham

CODSOFT Machine Learning Internship

