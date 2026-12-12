📌 Project Overview

This project focuses on detecting spam and legitimate (ham) messages using Machine Learning and Natural Language Processing (NLP).

The system analyzes text messages and classifies them into two categories: Spam or Ham using TF-IDF feature extraction and machine learning algorithms.

🎯 Objective

To build a machine learning-based classification system that automatically identifies unwanted spam messages and distinguishes them from legitimate messages.

🛠️ Technologies Used

Python

Jupyter Notebook

Pandas

NumPy

Matplotlib

Seaborn

Scikit-learn

Regular Expressions (re)

WordCloud

📂 Dataset

SMS Spam Collection Dataset

The dataset was obtained from Kaggle and contains SMS messages categorized as:

Spam: Unwanted or promotional messages.

Ham: Genuine or legitimate messages.

Dataset columns used:

v1 – Message category

v2 – Message text

⚙️ Project Workflow

Importing required libraries.

Loading and exploring the dataset.

Checking spam and ham class distribution.

Cleaning and preprocessing text messages.

Converting labels into numerical values.

Extracting text features using TF-IDF Vectorizer.

Splitting data into training and testing sets.

Training two machine learning classifiers.

Evaluating model performance.

Visualizing confusion matrices.

Generating Spam and Ham WordClouds.

🤖 Machine Learning Algorithms

Two classification algorithms were implemented:

1. Multinomial Naive Bayes

A commonly used algorithm for text classification.

Predicts whether a message is spam or ham.

2. Logistic Regression

A supervised machine learning algorithm.

Classifies messages into spam and ham categories.

📊 Evaluation Metrics

The models were evaluated using:

Accuracy

Precision

Recall

F1-Score

Confusion Matrix

Recall is particularly important because it measures how many actual spam messages are correctly identified.

☁️ WordCloud Visualization

WordCloud visualizations were generated to display frequently occurring words in spam and ham messages.

▶️ How to Run the Project

Clone or download this repository.

Install the required Python libraries.

Open Jupyter Notebook.

Ensure spam.csv is in the correct folder.

Open the project notebook.

Run all cells to execute the project.

Install required libraries:

pip install pandas numpy matplotlib seaborn scikit-learn wordcloud

📌 Conclusion

This project demonstrates how Natural Language Processing and Machine Learning can be used for spam detection. By using TF-IDF feature extraction and two classification algorithms, the system can distinguish spam messages from legitimate messages.

👩‍💻 Author

Riya Doke
