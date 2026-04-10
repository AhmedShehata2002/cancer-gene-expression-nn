# 🧬 Cancer Gene Expression Classification — Neural Networks

A deep learning project using neural networks to classify cancer types from gene expression data. Trained and evaluated across five tumour types from the UCI Machine Learning Repository.

---

## Objective

Develop a multi-class neural network classifier that accurately identifies cancer type from gene expression profiles — contributing to the broader goal of AI-assisted early cancer detection and personalised treatment planning.

---

## Cancer Types Classified

| Code | Cancer Type |
|------|-------------|
| BRCA | Breast Cancer |
| KIRC | Kidney Clear Cell Carcinoma |
| COAD | Colon Adenocarcinoma |
| LUAD | Lung Adenocarcinoma |
| PRAD | Prostate Adenocarcinoma |

---

## Repository Structure

- /notebook — Jupyter notebooks and Python scripts for data preprocessing, model training and evaluation
- README.md — Project overview and documentation

---

## Approach

Data Preprocessing
- Gene expression normalisation
- Dimensionality reduction across high-dimensional feature space
- Train, validation, and test split

Model Architecture
- Input layer — gene expression features
- Hidden layers — dense with dropout regularisation
- Output layer — softmax for 5-class classification
- Optimiser: Adam | Loss: Categorical Crossentropy

Evaluation
- Accuracy per class
- Confusion matrix
- Feature importance analysis

---

## Key Results

- Multi-class classification across 5 cancer types
- Analysis of which gene expression patterns are most predictive per tumour type
- Explored overfitting mitigation strategies given high-dimensional, low-sample data

---

## Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat)

---

## Why This Matters

Gene expression-based cancer classification is a real clinical problem. Models like this form the foundation of precision oncology tools that help clinicians match patients to targeted therapies. This project gave me hands-on experience with high-dimensional biological data — a core skill in health data science.

---

## What I'd Do Next

- Implement PCA or UMAP for dimensionality reduction before modelling
- Experiment with attention mechanisms to improve interpretability
- Benchmark against traditional ML classifiers (SVM, Random Forest)
- Add SHAP values to explain which genes drive each classification

---

## Dataset

UCI Machine Learning Repository — RNA-Seq gene expression dataset across 5 cancer types.
