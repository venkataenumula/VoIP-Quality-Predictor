# VoIP-Quality-Predictor

VoIP-Quality-Predictor is a machine learning project designed to predict the quality of voice calls using **Call Detail Record (CDR)** datasets.  
It evaluates key parameters such as **jitter**, **MOS (Mean Opinion Score)**, **packet loss**, **latency**, and other QoS/QoE metrics to estimate the overall call quality.

---

## 🚀 Features

- Extracts call quality metrics from CDR datasets  
- Machine Learning model for predicting **MOS** and overall quality  
- Supports supervised learning (e.g., logistic regression, linear regression, etc.)  
- Provides prediction insights for **pass/fail call quality classification**  
- Scalable design to add more features and datasets  

---

## 📊 Dataset

The predictor is based on **CDR (Call Detail Record) data**, containing fields such as:

- `jitter`  
- `packet_loss`  
- `latency`  
- `mos` (Mean Opinion Score)  
- `call_duration`  
- `codec`  
- `timestamp`  

> ⚠️ Due to privacy concerns, raw datasets are not included. Sample synthetic datasets are provided under the `data/` directory for testing.

---

## 🧠 Model

Currently implemented models:
- Logistic Regression (classification: Good vs Bad call)  
- Linear Regression (predicting MOS score)  

Planned models:
- Random Forest Classifier  
- Neural Network-based QoE predictor  

---

## 📂 Project Structure

```
  VoIP-Quality-Predictor/
  │── data/ # Sample/synthetic datasets
  │── notebooks/ # Jupyter notebooks for experiments
  │── src/ # Source code
  │ ├── preprocess.py # Data preprocessing scripts
  │ ├── model.py # ML models
  │ ├── evaluate.py # Evaluation metrics
  │ └── utils.py # Utility functions
  │── tests/ # Unit tests  
  │── requirements.txt # Python dependencies
  │── README.md # Project documentation
