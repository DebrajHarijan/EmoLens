# 🔍 EmoLens — Customer Sentiment & Emotion Analyzer

> An ML-based NLP project that analyzes the sentiment and detects
> the emotion behind any customer review or user-written text.

![Python](https://img.shields.io/badge/Python-3.8+-blue?style=flat&logo=python)
![Streamlit](https://img.shields.io/badge/Streamlit-App-red?style=flat&logo=streamlit)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange?style=flat&logo=scikit-learn)
![NLP](https://img.shields.io/badge/NLP-Sentiment%20Analysis-green?style=flat)

---

## 📌 About The Project

**EmoLens** is a Machine Learning based Natural Language Processing (NLP)
project that analyzes the **sentiment and emotion** behind any text —
whether it is a customer review, product feedback, or personal opinion.

The model classifies text into **6 emotion categories:**

😄 Joy &nbsp;|&nbsp; 😠 Anger &nbsp;|&nbsp; 😢 Sadness &nbsp;|&nbsp; 😨 Fear &nbsp;|&nbsp; ❤️ Love &nbsp;|&nbsp; 😲 Surprise

---

## 🎯 ML Approach

Two NLP vectorization techniques convert raw text into numerical features:

| Technique | How it works |
|-----------|-------------|
| **BoW (Bag of Words)** | Counts word frequency in the text |
| **TF-IDF** | Weighs words by importance across all documents |

Both feed into a **Logistic Regression** classifier trained on the
Kaggle Emotion Detection Dataset.

---

## 📊 Model Performance

| Model | Vectorizer | Accuracy |
|-------|-----------|----------|
| Logistic Regression | TF-IDF | 86.28% |
| Logistic Regression | BoW | **88.97%** ✅ Best |

> BoW outperforms TF-IDF on this dataset because emotion words
> like "love", "angry", "scared" carry strong frequency signals
> that BoW captures effectively.

---

## 🚀 Features

- 🔍 **Single Review Analyzer**
  Paste any text and get predicted emotion with confidence score and chart

- 📊 **Bulk Review Dashboard**
  Upload a CSV of reviews and visualize full emotion distribution

- ⚖️ **Model Comparison**
  Compare TF-IDF vs BoW predictions side by side on the same text

- 📥 **Export Results**
  Download analyzed results as a CSV file

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Web App | Streamlit |
| ML Algorithm | Logistic Regression |
| NLP Vectorization | TF-IDF, Bag of Words |
| Visualization | Plotly |
| Model Saving | Pickle |
| Language | Python 3.8+ |
| Dataset | Kaggle Emotion Detection Dataset |

---

## 🧠 How It Works