# KTZh Railway Operations — Risk & Refund Analytics

**Astana IT University** | Big Data Analysis | Internship 2026  
**Student:** Bakdaulet Dagystanov, BDA-2409  
**Organization:** JSC "Passenger Transportation" (АО «Пассажирские перевозки»), Department of Information Technology  
**Period:** June 8 – July 4, 2026

---

## Project Overview

Operational risk analytics pipeline focused on refunds, ticket voids, and anomalous transactions in the KTZh railway ticketing system. The goal was to quantify carrier-level refund exposure, identify timing patterns of problematic operations, and build predictive models for risk detection.

## Notebook

[`notebooks/Bakdaulet_Operations_Risk_Analysis.ipynb`](notebooks/Bakdaulet_Operations_Risk_Analysis.ipynb)

**Contents:**
1. Setup
2. Data Loading
3. ETL — Cleaning & Risk-Flag Engineering (refund flag, void flag, problem-operation flag, price anomaly flag)
4. Feature Engineering & Load (label encoding, high-value threshold at 90th percentile)
5. Exploratory & Statistical Analysis
   - Transaction mix & refund exposure by carrier
   - Timing of problematic operations (hourly)
   - Route-level refund losses
6. Predictive Modeling
   - Logistic Regression (refund baseline, ROC-AUC ≈ 0.61)
   - Gradient Boosting (best refund model — ROC-AUC ≈ 0.83, Accuracy ≈ 0.91)
   - Random Forest (high-value detection — ROC-AUC ≈ 0.97, F1 ≈ 0.81)
   - Decision Tree (problem-operation classifier — ROC-AUC ≈ 0.70)
   - DBSCAN (unsupervised anomaly detection)
7. Results & Risk-Control Recommendations

## Repository Structure

```
ktzh-risk-refund-analysis/
├── data/
│   └── ktzh_operations_dataset.csv   # Operational ticketing export (17,590 records × 24 fields)
├── notebooks/
│   └── Bakdaulet_Operations_Risk_Analysis.ipynb
├── reports/                           # Internship report (DOCX/PDF)
├── requirements.txt
└── README.md
```

## Dataset

File: `data/ktzh_operations_dataset.csv`  
Records: 17,590 rows × 24 columns  
Source: Operational ticketing system, JSC "Passenger Transportation", 2025

Key fields: `operation_type`, `amount (price)`, `fare_type`, `service_class`, `payment_type`, `sales_channel`, `carrier`, `departure_station`, `arrival_station`, `aggregator`, `op_hour`, `lead_days`

> The dataset is provided for academic internship purposes only.

## How to Run

```bash
git clone https://github.com/<your-username>/ktzh-risk-refund-analysis.git
cd ktzh-risk-refund-analysis
pip install -r requirements.txt
jupyter notebook notebooks/Bakdaulet_Operations_Risk_Analysis.ipynb
```

Run all cells in order to reproduce every figure, metric, and table from the internship report.

## Supervisor

**Workplace advisor:** Aziz Kanatuly, System Administrator, Department of Information Technology  
**AITU advisor:** Moldir Toleubek
