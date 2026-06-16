# Movie Genre Classification

## Project Overview

Movie Genre Classification is a Machine Learning project that predicts the genre of a movie based on its plot description.

The objective is to automatically classify movies into genres such as Drama, Comedy, Horror, Thriller, Action, Documentary, and others using Natural Language Processing (NLP) techniques.

## Dataset

The dataset contains:

- Movie ID
- Movie Title
- Genre
- Movie Description

### Dataset Size

- Total Movies: 54,214
- Total Genres: 27

### Target Variable

- Genre

Examples:

- Drama
- Comedy
- Horror
- Thriller
- Documentary
- Action

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn

## Machine Learning Workflow

1. Data Loading
2. Data Cleaning
3. Text Feature Extraction
4. TF-IDF Vectorization
5. Train-Test Split
6. Model Training
7. Genre Prediction
8. Model Evaluation

## Data Preprocessing

### Input Feature

- Movie Description

### Target Feature

- Genre

### TF-IDF Vectorization

TF-IDF (Term Frequency - Inverse Document Frequency) was used to convert movie descriptions into numerical features that can be processed by machine learning algorithms.

## Model Used

### Multinomial Naive Bayes

Multinomial Naive Bayes is a probabilistic machine learning algorithm commonly used for text classification tasks.

It is widely used in:

- Spam Detection
- Sentiment Analysis
- Document Classification
- Movie Genre Classification

## Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

## Results

### Multinomial Naive Bayes

- Accuracy: 52.32%

### Observations

- The dataset contains 27 different movie genres.
- Multi-class classification is more challenging than binary classification.
- The model successfully learned genre-related patterns from movie descriptions.
- TF-IDF and Naive Bayes provided a strong baseline performance for this task.

## Example Prediction

### Input

A detective investigates a series of mysterious murders in a city.

### Predicted Genre

Thriller

## Visualizations

The following visualizations were created:

- Top 10 Movie Genres Distribution
- Confusion Matrix Heatmap
- Classification Report and Accuracy
- Sample Genre Prediction

## Project Structure

Movie_Genre_Classification/

├── dataset/
│
├── Screenshots/
│   ├── genre_distribution.png
│   ├── confusion_matrix.png
│   ├── model_results.png
│   └── prediction_example.png
│
├── movie_genre.ipynb
│
├── README.md
│
└── requirements.txt

## Future Improvements

- Hyperparameter Tuning
- Logistic Regression Classifier
- Support Vector Machine (SVM)
- Deep Learning Models
- Word Embeddings (Word2Vec, GloVe)
- Transformer-based Models (BERT)

## Conclusion

The Movie Genre Classification model successfully predicts movie genres from plot descriptions using Natural Language Processing techniques. Although the dataset contains 27 different genres, the model achieved an accuracy of 52.32%, demonstrating the effectiveness of TF-IDF and Multinomial Naive Bayes for multi-class text classification.

## Author

Nikhil Arsham

CODSOFT Machine Learning Internship
