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
**Rujaal Nikhil Ghate** 
Aspiring Cybersecurity Analyst & AI/ML Enthusiast
