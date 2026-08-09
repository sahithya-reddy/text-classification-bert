# text-classification-bert
Text classification using BERT

# 📧 Email Spam Classification using BERT

A Natural Language Processing (NLP) project that uses a pre-trained BERT model to classify text messages as **Spam** or **Ham (Not Spam)**, with an application to email spam detection.

---

## 📌 Overview

Email spam is a common problem where unwanted, misleading, or promotional messages are sent to users. Automatically detecting spam can help improve email filtering and reduce unwanted messages.

This project uses a pre-trained **BERT (Bidirectional Encoder Representations from Transformers)** model to perform binary text classification.

The model classifies messages into two categories:

- **Ham (0)** – Legitimate message/email
- **Spam (1)** – Unwanted or spam message/email

The BERT model is implemented using **TensorFlow Hub**.

---

## 🎯 Objective

The objective of this project is to develop a BERT-based binary text classification model capable of identifying whether a message is legitimate or spam.

The project covers:

1. Data preprocessing
2. Exploratory data analysis
3. Class balancing
4. Text preprocessing using BERT
5. BERT-based feature extraction
6. Binary classification
7. Model training
8. Model evaluation
9. Spam prediction

---

## 📊 Dataset

The dataset contains text messages labeled as either `ham` or `spam`.

### Original Dataset Distribution

| Class | Number of Messages |
|-------|-------------------:|
| Ham | 4,825 |
| Spam | 747 |
| **Total** | **5,572** |

The original dataset is imbalanced because there are significantly more ham messages than spam messages.

### Dataset Balancing

To address the class imbalance, the ham class was downsampled to match the number of spam messages.

The resulting balanced dataset contains:

| Class | Number of Messages |
|-------|-------------------:|
| Ham | 747 |
| Spam | 747 |
| **Total** | **1,494** |

---

## 🧠 Model Architecture

This project uses a pre-trained **BERT English Uncased** model through **TensorFlow Hub**.

### Architecture

```text
                    Input Message
                         │
                         ▼
                BERT Preprocessing
                         │
                         ▼
                   BERT Encoder
                         │
                         ▼
              Pooled BERT Output
                 768 Dimensions
                         │
                         ▼
                   Dropout (0.1)
                         │
                         ▼
                Dense Layer (1)
                         │
                         ▼
                Sigmoid Activation
                         │
                         ▼
                  Spam / Ham


