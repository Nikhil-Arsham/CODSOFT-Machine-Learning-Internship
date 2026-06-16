# Spam SMS Detection

## Project Overview

Spam SMS Detection is a Machine Learning project that classifies SMS messages as Spam or Ham (Not Spam). The goal is to automatically identify unwanted messages and improve communication security.

## Dataset

The dataset contains SMS messages labeled as:

* Ham (0) – Legitimate Message
* Spam (1) – Unwanted Message

### Dataset Size

* Total Messages: 5,572
* Ham Messages: 4,825
* Spam Messages: 747

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn

## Machine Learning Workflow

1. Data Cleaning
2. Label Encoding
3. Train-Test Split
4. TF-IDF Vectorization
5. Model Training
6. Prediction
7. Model Evaluation

## Data Preprocessing

* Removed unnecessary columns
* Renamed dataset columns
* Label Encoding:

  * Ham → 0
  * Spam → 1
* Applied TF-IDF Vectorization

## Model Used

### Multinomial Naive Bayes

A probabilistic machine learning algorithm commonly used for text classification problems.

## Evaluation Metrics

* Accuracy
* Precision
* Recall
* F1 Score
* Confusion Matrix

## Results

### Multinomial Naive Bayes

* Accuracy: 96.23%
* Precision: 100%
* Recall: 72%
* F1 Score: 84%

### Conclusion

The model successfully classified spam and legitimate messages with high accuracy and precision.

## Project Structure

Spam_SMS_Detection/

├── dataset/
│
├── Screenshots/
│   ├── spam_distribution.png
│   ├── confusion_matrix.png
│   ├── model_results.png
│   └── prediction_example.png
│
├── spam_detection.ipynb
│
├── README.md
│
└── requirements.txt

## Future Improvements

* Hyperparameter Tuning
* Deep Learning Models
* Real-Time SMS Classification

## Author

Nikhil Arsham

CODSOFT Machine Learning Internship

