# Physics-Guided-Neuro-Symbolic-Causal-Transformer
Physics-Guided Neuro-Symbolic Causal Transformer for Explainable Air Quality Health-Risk Forecasting

# 🌍 Physics-Guided Neuro-Symbolic Causal Transformer for Explainable Air Quality Health-Risk Forecasting

> A Hybrid AI framework that combines **Physics-Guided Deep Learning**, **Causal Discovery**, **Neuro-Symbolic Reasoning**, and **Explainable AI** to accurately forecast PM2.5 air pollution and provide transparent predictions.

![Python](https://img.shields.io/badge/Python-3.10-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-DeepLearning-red)
![Transformer](https://img.shields.io/badge/Model-Transformer-success)
![Explainable AI](https://img.shields.io/badge/XAI-SHAP-orange)
![License](https://img.shields.io/badge/License-MIT-green)

---

# 📖 Overview

Air pollution is one of the leading environmental threats affecting human health worldwide. Fine particulate matter (**PM2.5**) can penetrate deep into the lungs and bloodstream, causing respiratory and cardiovascular diseases.

Traditional machine learning models often struggle to capture long-term temporal dependencies and rarely provide explanations for their predictions.

This project proposes a **Hybrid AI Framework** that integrates:

- 📊 Causal Discovery
- 🌦 Physics-Guided Feature Engineering
- 🤖 Transformer-based Deep Learning
- 🧠 Neuro-Symbolic Rule Engine
- 🔍 Explainable AI (SHAP)

The result is an accurate, interpretable, and scalable air quality forecasting system.

---

# 🚀 Key Features

✅ Advanced Data Preprocessing

✅ Physics-Based Feature Engineering

✅ Causal Feature Selection

✅ Transformer-based Time Series Forecasting

✅ Neuro-Symbolic Rule Generation

✅ SHAP Explainability

✅ Interactive Prediction Dashboard

---

# 🏗 Project Architecture

```
                    Air Quality Dataset
                           │
                           ▼
             Data Collection & Preprocessing
                           │
                           ▼
                Causal Discovery Engine
                           │
                           ▼
            Physics-Guided Transformer
                           │
                           ▼
             Neuro-Symbolic Rule Engine
                           │
                           ▼
                 Explainability Module
                           │
                           ▼
                 Prediction Dashboard
```

---

# 📂 Project Structure

```
Physics-Guided-Neuro-Symbolic-Causal-Transformer/

│
├── data/
│     ├── PRSA_Data.csv
│
├── notebooks/
│     ├── Module1_Preprocessing.ipynb
│     ├── Module2_Causal_Discovery.ipynb
│     ├── Module3_Physics_Guided_Transformer.ipynb
│     ├── Module4_Neuro_Symbolic.ipynb
│     ├── Module5_Explainability.ipynb
│     └── Module6_Dashboard.ipynb
│
├── models/
│     └── Physics_Guided_Transformer.pth
│
├── images/
│
├── requirements.txt
│
├── README.md
│
└── LICENSE
```

---

# 📊 Dataset

Dataset Used:

**PRSA Beijing Multi-Site Air Quality Dataset**

Features include:

- PM2.5
- PM10
- SO₂
- NO₂
- CO
- O₃
- Temperature
- Pressure
- Dew Point
- Wind Speed
- Rainfall
- Time Features

---

# ⚙ Module Description

## Module 1 – Data Collection & Preprocessing

Performed

- Missing Value Handling
- Feature Scaling
- Time Feature Extraction
- Lag Feature Engineering
- Rolling Window Features
- Physics-based Feature Creation

Generated Features

- PM2.5_lag1
- PM2.5_lag6
- PM2.5_lag12
- PM2.5_lag24
- PM2.5_24hr_avg
- PM10_24hr_avg
- wind_x
- wind_y
- pressure_change
- temp_change
- humidity_change

---

## Module 2 – Causal Discovery Engine

Applied

- Correlation Analysis
- Granger Causality Test

Purpose

- Identify variables influencing PM2.5
- Remove irrelevant features
- Build a robust feature set for the Transformer

---

## Module 3 – Physics-Guided Transformer

Implemented

- Transformer Encoder
- Multi-Head Attention
- Position Encoding
- Regression Output Layer

Physics-Guided Inputs

- Wind Components
- Pressure Change
- Temperature Change
- Weather Variables
- Pollution Variables

---

## Module 4 – Neuro-Symbolic Rule Engine

Generated human-readable rules such as

```
IF PM2.5 > 150
AND Wind Speed < Threshold

THEN

High Pollution Risk
```

Benefits

- Improves Interpretability
- Human-understandable Decisions
- Supports Decision Making

---

## Module 5 – Explainability

Used

- SHAP (SHapley Additive Explanations)

Provides

- Global Feature Importance
- Local Feature Importance
- Category-wise Importance

---

## Module 6 – Dashboard

Displays

- PM2.5 Prediction
- Pollution Level
- Health Risk
- Feature Importance
- SHAP Explanation

---

# 🤖 Technologies Used

## Programming

- Python

## Deep Learning

- PyTorch
- Transformer

## Machine Learning

- Scikit-learn
- Statsmodels

## Data Processing

- Pandas
- NumPy

## Visualization

- Matplotlib
- Plotly

## Explainability

- SHAP

---

# 📈 Model Performance

| Metric | Value |
|----------|-------|
| MAE | **0.1382** |
| RMSE | **0.2123** |
| R² Score | **0.9548** |

The model explains approximately **95.48%** of the variation in PM2.5 concentration, demonstrating strong predictive performance.

---

# 💡 Why This Project?

Unlike conventional forecasting models, this framework combines multiple AI paradigms:

- Statistical Analysis
- Physics Knowledge
- Deep Learning
- Symbolic AI
- Explainable AI

This makes the system both **accurate** and **interpretable**.

---


---

# 🔮 Future Improvements

- Multi-city Forecasting
- Real-time IoT Integration
- Satellite Data Integration
- Traffic Data Analysis
- Autoformer/Informer Models
- Cloud Deployment

---


---

# 📚 Requirements

```
Python >= 3.10

PyTorch

Pandas

NumPy

Scikit-learn

Matplotlib

SHAP

Statsmodels

Plotly
```

-
