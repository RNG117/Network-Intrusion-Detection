# Network Intrusion Detection System (NIDS)

## Project Overview

This project implements a Machine Learning-based Network Intrusion Detection System (NIDS) using IBM watsonx AutoAI. The system analyzes network traffic features and predicts whether the traffic is Normal or Anomalous. The objective is to assist in identifying potentially malicious network activity using an automated machine learning approach.

---

## Objectives

* Analyze network traffic data using Machine Learning.
* Detect anomalous network behavior.
* Classify network traffic as Normal or Anomalous.
* Train and evaluate models using IBM watsonx AutoAI.
* Deploy the best-performing model on IBM Cloud.

---

## Technology Stack

* IBM watsonx.ai
* IBM watsonx AutoAI
* Snap Decision Tree Classifier
* IBM Watson Machine Learning
* Python
* REST API

---

## Machine Learning Components

### Dataset

Network intrusion detection dataset containing network traffic records and attack labels.

### IBM watsonx AutoAI

Used for:

* Data preprocessing
* Feature engineering
* Model training
* Model evaluation
* Best pipeline selection

### Snap Decision Tree Classifier

Selected as the best-performing model by AutoAI.

**Model Accuracy:** ~99.5%

### IBM Watson Machine Learning Deployment

Hosts the trained model and provides API-based prediction capability.

---

## Workflow

1. User uploads a CSV file or enters network traffic feature values manually.
2. Input data is sent to the deployed machine learning model.
3. The Snap Decision Tree model analyzes the network traffic features.
4. The system generates a prediction.
5. The result is displayed as:

* Normal Traffic
* Anomalous Traffic

---

## Key Features

* High prediction accuracy (~99.5%)
* Automated model development using AutoAI
* Cloud-deployed machine learning model
* CSV-based and manual input support
* Fast network traffic classification

---

## Architecture

User Input (CSV Upload / Manual Entry)
↓
Deployed Machine Learning Model
↓
Prediction Engine
↓
Normal / Anomalous Result

---

## Future Scope

* Real-time network traffic monitoring
* Multi-class attack classification
* Advanced deep learning models (CNN, LSTM, Transformers)
* Automated alert generation
* Integration with SIEM and cybersecurity tools
* Continuous model retraining using new traffic data

---

## Results

* Best Model: Snap Decision Tree Classifier
* Accuracy: ~99.5%
* Output Classes:

  * Normal
  * Anomalous

---

## Author

Rujaal Nikhil Ghate

Electronics & Telecommunication Engineering
Machine Learning Project – Network Intrusion Detection System


# Network-Intrusion-Detection
## 📌 Project Overview
This project focuses on creating a robust Network Intrusion Detection System (NIDS) utilizing machine learning to analyze network traffic data. The primary objective is to identify and classify various types of cyber-attacks (e.g., DoS, Probe, R2L, U2R) and effectively distinguish them from normal network activity, providing an early warning system for malicious activities.

## 🎯 Objectives
* Analyze network traffic data using Machine Learning.
* Detect malicious activities in network communications.
* Differentiate normal traffic from anomalous traffic.
* Train and evaluate machine learning models using IBM watsonx AutoAI.
* Deploy the best-performing model on IBM Cloud.

## 🛠️ Technology Stack
* **IBM watsonx.ai:** The primary platform for model development, training, and testing.
* **IBM AutoAI:** Utilized for automated data preprocessing, feature engineering, and hyperparameter optimization to rank and select the best pipeline.
* **Snap Decision Tree Classifier:** The best-performing model selected by AutoAI, achieving ~99.5% accuracy using 41 network traffic features.
* **IBM Cloud Machine Learning Deployments:** Hosts the trained model to provide highly available REST API endpoints for secure inferencing.
* **CURL / REST APIs:** Used to securely transmit IAM-authenticated data payloads to the deployment endpoint.

## 🚀 Key Features & Benefits
* **High Classification Accuracy:** Achieves ~99.5% accuracy in detecting network anomalies.
* **Fast Intrusion Prediction:** Optimized for quick and reliable traffic inspection.
* **Flexible Input:** Supports both CSV-based bulk uploads and manual feature entry for analysis.
* **Automated Pipeline:** Leverages AutoML to reduce the effort required for preprocessing and feature engineering.

## 🏗️ Architecture Blueprint
1. **Input Interface:** Users can either upload a CSV file of network traffic records or enter values manually.
2. **Data Validation & Preprocessing:** Handles data formatting and missing values.
3. **IBM watsonx AutoAI Pipeline:** Automates feature engineering, model training, evaluation, and selection.
4. **Deployed Model:** The trained Snap Decision Tree Classifier is deployed on IBM Watson Machine Learning (IBM Cloud).
5. **Output Dashboard:** Returns a prediction of "Normal Traffic" or "Anomalous Traffic" along with a confidence score.

## 🔮 Future Scope
* **Real-Time Network Monitoring:** Integrate the model with live network traffic to detect intrusions as they occur.
* **Multi-Class Attack Classification:** Extend the system to identify specific attack types (DoS, Probe, R2L, U2R).
* **Advanced Machine Learning Models:** Explore deep learning techniques such as LSTM, CNN, or Transformer-based models.
* **Automated Alert System:** Generate instant notifications via email, SMS, or dashboards upon threat detection.
* **Enterprise Security Integration:** Seamlessly integrate with firewalls, SIEM platforms, and other network security tools.

## 👨‍💻 Author
**Rujaal Nikhil Ghate** 

Aspiring Cybersecurity Analyst & AI/ML Enthusiast
