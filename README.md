# ECG-Wavelet-Attention
Wavelet–Attention-Based ECG Abnormality Detection using multi-resolution fixed and learnable wavelet filters, lightweight self-attention encoder, and classical classifiers (Logistic Regression, SVM). Includes full preprocessing pipeline, model implementation, and evaluation scripts with clinically focused metrics.
# Wavelet–Attention-Based ECG Abnormality Detection

This repository contains the official implementation of the **Wavelet–Attention ECG Classification** framework using fixed and learnable wavelet filters, a lightweight self-attention encoder, and classical classifiers (Logistic Regression, SVM). The method is designed for efficient and interpretable ECG abnormality detection.

## 📌 Overview

The proposed architecture extracts time–frequency features using multi-resolution wavelet decomposition, then models temporal dependencies via a lightweight attention mechanism. Final classification is performed using well-calibrated classical models. Evaluation includes standard metrics, calibration scores, ROC/PR curves, and threshold-dependent confusion matrices.

## 🧠 Key Features

- Fixed + Learnable Wavelet Transforms (scales: 7, 15, 31, 63)
- Lightweight Self-Attention Encoder
- Classical Classifiers: Logistic Regression, SVM
- Metrics: Accuracy, Precision, Recall, F1, AUC, Brier Score
- Clinically Relevant Analysis: Sensitivity@90% specificity, confusion matrices at thresholds

