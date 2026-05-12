# Network Traffic Anomaly Detection

## Overview
Identified Botnet attack patterns across 9 IoT devices using 23 behavioral indicators. Engineered time-based features and resolved data quality issues to reduce false positives for real-time security monitoring.

## Problem Statement
Manual inspection of IoT network traffic is not scalable. This project automates anomaly detection to identify Botnet attacks and deliver visual reports that support faster incident response decisions.

## Dataset
- Source: N-BaIoT Dataset — UCI Machine Learning Repository
- Devices: 9 IoT devices (cameras, routers, baby monitors, etc.)
- Indicators: 23 behavioral features per device
- Labels: Botnet / Benign traffic

## Tools & Technologies
- Language: Python
- Libraries: pandas, NumPy, scikit-learn, Matplotlib, Seaborn
- Techniques: Isolation Forest, Random Forest, Time-based Feature Engineering, Anomaly Detection
- Platform: Jupyter Notebook

## Approach

### 1. Data Cleaning & Quality Resolution
- Removed null values, duplicate rows, and infinite values
- Standardized features across all 9 devices

### 2. Time-Based Feature Engineering
- Engineered 23 behavioral indicators
- Created time features: hour, day_of_week, is_night, is_weekend
- Added packet-rate ratios and byte-rate entropy features

### 3. Anomaly Detection & Classification
- Applied Isolation Forest for unsupervised anomaly scoring
- Trained Random Forest classifier on labelled traffic
- Evaluated using Precision, Recall, F1 Score, and ROC-AUC

## Results
| Metric | Score |
|--------|-------|
| Accuracy | 94%+ |
| Precision | High |
| Recall | High |
| Outcome | Reduced false positives via time-based feature engineering |

## Project Structure
network-traffic-anomaly-detection/
├── Network_Traffic_Anomaly_Detection.ipynb
└── README.md

## How to Run
1. Clone the repository
2. Open the notebook in Jupyter Notebook or Google Colab
3. Run all cells

## Course Context
Florida Atlantic University — Internet of Things | Aug – Dec 2025

## Author
Sirisha Gadde
MS Computer Science, Florida Atlantic University
[LinkedIn](https://linkedin.com/in/sirisha-gadde) • [GitHub](https://github.com/sirishaxx)
