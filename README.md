# Parkinsons-Disease-Detection
Parkinson’s Disease Detection Using Machine Learning
📌 Overview

Parkinson’s disease is a neurodegenerative disorder affecting motor and speech functions. This project uses machine learning to detect Parkinson’s disease based on biomedical voice measurements.

The dataset is sourced from the UCI Machine Learning Repository (Telemonitoring Parkinson’s Dataset).

📊 Dataset

195 voice samples from 31 subjects

22 biomedical voice features (jitter, shimmer, pitch, nonlinear dynamics)

Target variable:

1 → Parkinson’s disease

0 → Healthy

⚙️ Methodology

Data Preprocessing

Loaded .data file into pandas

Converted to structured dataframe

Split into training and testing sets

Model Training

Random Forest Classifier

Train-test split (80/20)

Evaluation Metrics

Accuracy

Precision, Recall, F1-score

Confusion Matrix

Interpretability

Feature Importance Analysis

Top biomarkers visualization

✅ Results
Metric	Value
Accuracy	94.87%
Recall (PD Patients)	100%
Precision	94%
F1-score	97%

Confusion Matrix shows high detection of Parkinson’s patients with minimal false negatives.

📈 Key Important Features

PPE (Pitch Period Entropy)

MDVP:Fo(Hz) – fundamental frequency

spread1, spread2

Jitter and Shimmer measures

NHR (Noise-to-Harmonic Ratio)

These features are known clinical biomarkers for Parkinson’s speech impairment.

🛠 Tech Stack

Python

Pandas, NumPy

Scikit-learn

Matplotlib

Machine Learning

▶️ How to Run
pip install -r requirements.txt
python parkinsons_detection.py

📌 Future Work

Deep learning models (LSTM on speech signals)

Web-based prediction dashboard

Real-time voice recording and diagnosis

Explainable AI (SHAP values)

📚 References

UCI Machine Learning Repository: Parkinson’s Telemonitoring Dataset

Biomedical voice feature research papers
