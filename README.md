# 🍽️ Restaurant Review Sentiment Classification using Naive Bayes

## 📌 Project Overview

This project focuses on **Sentiment Analysis of Restaurant Reviews** using Natural Language Processing (NLP) and Machine Learning.

The objective is to build a model that analyzes a customer's restaurant review and predicts whether the sentiment is **Positive** or **Negative**.

The project explores two text feature extraction techniques, CountVectorizer and TF-IDF, and uses the Multinomial Naive Bayes algorithm for sentiment classification.

An interactive Gradio interface is also created to allow users to enter a restaurant review and receive a sentiment prediction.

---

## 🎯 Project Objectives

- Explore and understand restaurant review data.
- Perform Exploratory Data Analysis (EDA).
- Clean and preprocess review text.
- Convert text into numerical features.
- Build a sentiment classification model using Naive Bayes.
- Compare CountVectorizer and TF-IDF approaches.
- Evaluate model performance using different metrics.
- Apply 5-fold Stratified Cross-Validation.
- Create an interactive sentiment prediction interface.

---

## 📊 Dataset

The project uses a restaurant review dataset containing customer reviews and sentiment labels.

**Features used:**

| Column | Description |
|---|---|
| `Review` | Text written by the customer |
| `Liked` | Sentiment label: 1 for Positive and 0 for Negative |

The dataset is loaded using Pandas.

---

## 🔍 Exploratory Data Analysis (EDA)

The following exploratory analysis was performed:

- Checked dataset shape and column information.
- Examined descriptive statistics.
- Analyzed positive and negative review distribution.
- Checked missing values.
- Identified and removed duplicate records.
- Examined review length.
- Compared average review length across sentiment classes.
- Visualized sentiment distribution using a count plot.

EDA helped understand the structure of the dataset and the distribution of customer sentiments.

---

## 🧹 Text Preprocessing

The review text was cleaned before applying the machine learning models.

The preprocessing steps included:

1. Converting text to lowercase.
2. Removing non-alphabetic characters.
3. Keeping spaces between words.

A custom `clean_text()` function was created using Python's regular expressions.

---

## 🧠 Machine Learning Workflow

The project follows this workflow:

**Restaurant Reviews → EDA → Text Cleaning → Feature Extraction → Naive Bayes Model → Evaluation → Sentiment Prediction**

### 1. Train-Test Split

The dataset was divided into training and testing sets using:

- Test size: 20%
- Random state: 42
- Stratified splitting

Stratification helps maintain the sentiment class distribution in both training and testing data.

### 2. Feature Extraction

Two text vectorization techniques were explored.

#### CountVectorizer (Bag of Words)

CountVectorizer converts text into numerical features based on the frequency of words in the reviews.

#### TF-IDF Vectorization

TF-IDF converts text into numerical features by considering the importance of words within the review collection.

### 3. Model Building

The **Multinomial Naive Bayes** algorithm was used for sentiment classification.

Two pipelines were created:

- CountVectorizer + Multinomial Naive Bayes
- TF-IDF + Multinomial Naive Bayes

Using pipelines helps combine the vectorization and classification steps into a single workflow.

---

## 📈 Model Evaluation

The models were evaluated using the following techniques and metrics:

- Accuracy
- Precision
- Classification Report
- Confusion Matrix
- 5-fold Stratified Cross-Validation

The cross-validation process was performed using `StratifiedKFold` with:

- Number of splits: 5
- Shuffle: True
- Random state: 42

The mean cross-validation accuracy and standard deviation were calculated for both approaches.

A comparison was also performed between CountVectorizer and TF-IDF based on their evaluation results.

---

## 🚀 Model Deployment

The trained CountVectorizer and Multinomial Naive Bayes pipeline was saved using Python's Pickle module.

The saved model was then loaded for reuse.

An interactive interface was created using **Gradio**.

### Application Features

- Enter a restaurant review.
- Analyze the review using the trained model.
- Display the predicted sentiment.
- Identify the review as Positive or Negative.

The application provides a simple way to interact with the sentiment classification model.

---

## 🛠️ Technologies Used

| Category | Tools |
|---|---|
| Programming Language | Python |
| Data Analysis | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Natural Language Processing | CountVectorizer, TF-IDF |
| Machine Learning | Multinomial Naive Bayes |
| Model Evaluation | Scikit-learn |
| Model Saving | Pickle |
| Deployment Interface | Gradio |
| Development Environment | Jupyter Notebook |

---

## 📂 Project Structure

```text
Restaurant-Review-Sentiment-Classification/
│
├── Naive Bayes Model Building – Restaurant Review Sentiment Classification.ipynb
├── Restaurent_review.csv
├── naive_bayes_model.pkl
└── README.md
```

*Note: The file names above reflect the notebook and dataset names used in the project. Update the structure if your GitHub repository uses different names.*

---

## 💡 Key Learnings

Through this project, I gained practical experience in:

- Understanding and analyzing text data.
- Applying basic text preprocessing techniques.
- Converting text into numerical representations.
- Building classification pipelines.
- Understanding the working of Multinomial Naive Bayes.
- Applying Stratified Cross-Validation.
- Evaluating classification models.
- Comparing CountVectorizer and TF-IDF.
- Saving and loading machine learning models.
- Creating an interactive Gradio application.

---

## 🔮 Future Improvements

- Improve text preprocessing and feature engineering.
- Explore additional NLP techniques.
- Experiment with other classification algorithms.
- Optimize model parameters.
- Enhance the user interface.
- Evaluate the model on additional restaurant review datasets.


