# Ransomware Detection using XGBoost

![Python](https://img.shields.io/badge/Python-3.10-blue)
![XGBoost](https://img.shields.io/badge/Model-XGBoost-orange)
![Flask](https://img.shields.io/badge/Backend-Flask-black) ![Machine
Learning](https://img.shields.io/badge/Domain-Cybersecurity-red)

------------------------------------------------------------------------

## Project Overview

This project implements a Machine Learning-based Ransomware Detection
System using XGBoost. It analyzes system-level behavioral features to
classify whether a machine is under a ransomware attack.

The trained model is deployed using Flask and supports: - Web-based
prediction interface - REST API endpoint - Authentication system -
Attack alert messaging

This project demonstrates: - End-to-end ML pipeline - Model deployment -
Cybersecurity analytics - API development

------------------------------------------------------------------------

## Model Performance

  Metric      Score
  ----------- -----------
  Accuracy    \~95%
  Precision   High
  Recall      High
  F1-Score    Optimized

XGBoost was selected for its robustness, handling of structured data,
and strong performance in classification tasks.

------------------------------------------------------------------------

## Dataset Explanation

The dataset consists of system behavior and activity-based features that
help identify ransomware patterns.

Feature categories include: - File system activity indicators - Process
behavior metrics - Registry modification indicators - Encryption-related
behavioral flags

Target Variable: - 1 → Ransomware Detected - 0 → No Ransomware Detected

Data preprocessing steps: - Handling missing values - Feature
selection - Encoding categorical variables (if applicable) - Train-test
split - Model evaluation using classification metrics

------------------------------------------------------------------------

## System Architecture

User Input (Web / API) ↓ Flask Backend (server.py) ↓ Load Serialized
Model (model1.pkl) ↓ Prediction using XGBoost ↓ Alert / Safe Message
Response

Deployment Components: - Model serialized using Joblib - Feature list
stored separately - Flask handles routing and prediction logic

------------------------------------------------------------------------

## Project Structure

Ransomware_Detection/ │ ├── models/ │ ├── model1.pkl │ └── features.pkl
│ ├── templates/ │ ├── home.html │ ├── login.html │ └── dashboard.html │
├── server.py ├── requirements.txt ├── Ransomware_Detection.ipynb └──
README.md

------------------------------------------------------------------------

## Installation & Setup

Clone the repository:

git clone
https://github.com/yourusername/Ransomware-Detection-XGBoost.git cd
Ransomware-Detection-XGBoost

Install dependencies:

pip install -r requirements.txt

Run the application:

python server.py

Access at: http://127.0.0.1:5000/

------------------------------------------------------------------------

## API Endpoint

POST /api/predict

Sample Response (Attack Detected):

{ "value": 1, "output": "Attack Detected", "message": "Warning:
Ransomware attack detected..." }

------------------------------------------------------------------------

## Recruiter-Focused Highlights

-   End-to-end ML lifecycle implementation
-   Production-ready Flask deployment
-   Cybersecurity-focused classification model
-   Real-world alerting mechanism
-   API-based prediction support
-   Structured project architecture

------------------------------------------------------------------------

## Author

Manoj Kommoju\
B.Tech -- Computer Science & Engineering\
AI & ML \| Cybersecurity Enthusiast

------------------------------------------------------------------------

If you found this project useful, consider giving it a star.
