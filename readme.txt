# Twitter Sentiment Analysis using Logistic Regression & XGBoost

## Project Overview

This project performs **Sentiment Analysis on Twitter data** related to different companies and brands. The goal is to classify tweets into sentiment categories such as:

* Positive
* Negative
* Neutral
* Irrelevant

The project demonstrates a complete **Natural Language Processing (NLP) pipeline**, including text preprocessing, visualization, feature extraction, and machine learning modeling.

---

## Objectives

* Understand and preprocess raw text data
* Perform exploratory data analysis (EDA)
* Convert text into numerical features using Bag of Words (BoW)
* Train and evaluate machine learning models
* Compare performance of Logistic Regression and XGBoost

---

## Dataset

The dataset consists of two CSV files:

* `twitter_training.csv` → Used for training and testing
* `twitter_validation.csv` → Used for validation

### Columns:

* `id` → Unique identifier
* `information` → Company/brand name
* `type` → Sentiment label
* `text` → Tweet content

---

## Workflow

### 1. Data Loading & Preparation

* Load CSV files using Pandas
* Assign column names
* Create working copies of datasets

### 2. Text Preprocessing

* Convert text to lowercase
* Convert all entries to string
* Remove special characters using regex

### 3. Data Visualization

* Generate WordClouds for each sentiment category
* Plot distribution of tweets per brand and sentiment

### 4. Text Analysis

* Tokenize text using NLTK
* Count total unique words (vocabulary size ~30k)
* Remove English stopwords

### 5. Feature Engineering (Bag of Words)

* Convert text into numerical format using CountVectorizer
* Apply n-grams (unigrams and up to 4-grams)

---

## Models Used

### 1. Logistic Regression

* Simple and fast baseline model
* Achieved:

  * ~81% accuracy (basic BoW)
  * ~90% accuracy (n-gram enhanced)
  * ~98% validation accuracy

### 2. XGBoost Classifier

* Advanced ensemble model
* Required label encoding
* Achieved:

  * ~84% test accuracy
  * ~95% validation accuracy
* Slower training time due to high number of estimators

---

## Results Summary

| Model                        | Test Accuracy | Validation Accuracy |
| ---------------------------- | ------------- | ------------------- |
| Logistic Regression (basic)  | ~81%          | ~91%                |
| Logistic Regression (n-gram) | ~90%          | ~98%                |
| XGBoost                      | ~84%          | ~95%                |

---

## Observations

* Dataset contains some **label inconsistencies** (e.g., violent words marked as positive)
* Negative and irrelevant tweets share similar vocabulary
* Increasing n-gram range significantly improves performance
* XGBoost requires hyperparameter tuning for optimal results

---

## Future Improvements

* Hyperparameter tuning for XGBoost
* Use TF-IDF instead of BoW
* Apply deep learning models (LSTM, BERT)
* Improve data quality and labeling
* Perform deeper exploratory data analysis (EDA)

---

## Technologies Used

* Python
* Pandas, NumPy
* NLTK
* Scikit-learn
* XGBoost
* Matplotlib & Seaborn
* WordCloud

---

## Conclusion

This project demonstrates a complete NLP pipeline for sentiment analysis. Logistic Regression performed surprisingly well, especially with n-gram features, while XGBoost showed potential but requires tuning for better performance.

---

