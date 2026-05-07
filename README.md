# NLP Sequence Modeling using Customer Support Dataset

This project implements Natural Language Processing (NLP) techniques for customer support text classification using Machine Learning and Deep Learning models.

The project covers:

- Dataset Understanding
- Text Preprocessing
- Text Vectorization
- Baseline Machine Learning Model
- LSTM Sequence Modeling
- Attention and Transformer Concepts

---

# Dataset

Dataset Used:

- `customer_support_text_classification.csv`

The dataset contains customer support messages and their corresponding sentiment labels/categories.

---

# Project Structure

```plaintext
part-3-nlp-sequence-modeling/
│
├── README.md
├── notebook.ipynb
├── requirements.txt
├── customer_support_text_classification.csv
│
├── results/
│   ├── class_distribution.png
│   ├── model_evaluation.png
│   ├── sample_predictions.txt
│   ├── classification_report.txt
│   ├── lstm_architecture.txt
│   └── theory.txt
```

---

# Tasks Implemented

## Task 1: Dataset Understanding

Performed:

- Number of records
- Target classes
- Sample text records
- Average text length
- Class distribution visualization

---

## Task 2: Text Preprocessing

Performed preprocessing steps:

- Lowercasing
- Removing special characters
- Tokenization
- Stopword removal

---

## Task 3: Text Vectorization

Used:

- TF-IDF Vectorization

Reason:

Machine Learning models cannot process raw text directly.
Text must be converted into numerical vectors for training.

---

## Task 4: Baseline Model

Implemented:

- Logistic Regression with TF-IDF

Evaluation Metrics:

- Accuracy
- Classification Report
- Confusion Matrix

---

## Task 5: Sequence Model

Implemented:

- LSTM (Long Short-Term Memory)

Architecture Includes:

- Embedding Layer
- LSTM Layer
- Dense Output Layer

---

## Task 6: Attention and Transformers

Covered concepts:

- Long-term dependency problem in RNNs
- How LSTMs solve memory issues
- Attention mechanism
- Importance of Transformers in NLP

---

# Technologies Used

- Python 3.10
- Pandas
- NumPy
- Matplotlib
- Seaborn
- NLTK
- Scikit-learn
- TensorFlow / Keras
- Jupyter Notebook

---

# Installation

## Create Virtual Environment

```powershell
py -3.10 -m venv venv
```

## Activate Virtual Environment

```powershell
venv\Scripts\activate
```

## Install Dependencies

```powershell
pip install -r requirements.txt
```

---

# Run Project

Open Jupyter Notebook:

```powershell
jupyter notebook
```

Run:

```plaintext
notebook.ipynb
```

---

# Output Files

Generated outputs are stored inside:

```plaintext
results/
```

Includes:

- Model evaluation graphs
- Classification reports
- Sample predictions
- Theory explanations

---

# Google Drive Submission Link

Project Drive Link:

https://drive.google.com/drive/folders/16lHceA9Y0e3BMD6Ru3sOl7PP7yO2_s50

---

