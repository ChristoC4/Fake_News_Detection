# 📰 Fake News Detection System

A machine learning-based Natural Language Processing (NLP) project that classifies news articles as **Fake** or **Real** using deep learning techniques. This project demonstrates an end-to-end ML pipeline, from data preprocessing to model evaluation and prediction.

---

## 🚀 Overview

With the rapid spread of misinformation online, detecting fake news has become a critical challenge. This project uses NLP and neural networks to automatically classify news articles based on their content.

The model is trained on a large real-world dataset and achieves strong performance, making it a practical example of applied machine learning.

---

## 📊 Dataset

- **Dataset:** ISOT Fake and Real News Dataset  
- **Size:** ~44,000 news articles  
- **Classes:** Fake / Real  
- **Format:** CSV files  

The dataset contains labelled news articles used to train and evaluate the classification model.

---

## 🛠️ Tech Stack

- **Programming Language:** Python  
- **Libraries & Frameworks:**  
  - PyTorch  
  - NumPy  
  - Pandas  
  - Scikit-learn  
- **NLP Techniques:**  
  - Tokenisation  
  - Text preprocessing  
  - Word2Vec embeddings  

---

## ⚙️ Features

- End-to-end NLP pipeline  
- Text preprocessing and feature extraction  
- Custom Word2Vec embedding training  
- Neural network-based classification  
- Model evaluation using standard metrics  
- Real-time prediction for user input  

---

## 🧠 Model Details

- **Architecture:** Feedforward Neural Network  
- **Input:** Processed text embeddings  
- **Output:** Binary classification (Fake / Real)  

### 📈 Performance:
- **Accuracy:** 99%  
- **F1 Score:** 0.99

These results indicate balanced performance across both classes.

---

## 🔄 Workflow

1. Data loading and cleaning  
2. Text preprocessing (tokenisation, normalization)  
3. Feature extraction using Word2Vec  
4. Model training using PyTorch  
5. Evaluation using accuracy, precision, recall, and F1-score  
6. Prediction on new/unseen data  

---

## ▶️ How to Run

1. Clone the repository:
```bash
git clone https://github.com/ChristoC4/Fake_News_Detection.git
cd Fake_News_Detection
