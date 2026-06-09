# D2C Customer Churn Intelligence – Part 2

## RFM Segmentation & Retention Strategy

### Project Overview

This repository contains Part 2 of the D2C Customer Churn Intelligence capstone project.

The objective is to identify customer segments using RFM (Recency, Frequency, Monetary) analysis combined with additional behavioral signals such as support-ticket activity and website engagement.

The resulting segments are used to design targeted retention strategies and prioritize retention budget allocation.

---

## Dataset

The analysis uses the datasets provided in the capstone package:

* customers.csv
* orders.csv
* support_tickets.csv
* web_events_snapshot.csv
* churn_labels.csv

---

## Methodology

### 1. RFM Feature Creation

Customer-level RFM metrics were calculated from order history:

* Recency = Days since most recent purchase
* Frequency = Number of orders
* Monetary = Total customer spend

### 2. Additional Behavioral Signals

To improve segmentation quality, additional signals were incorporated:

* Support ticket count
* Average ticket resolution time
* Sessions in the last 30 days
* Email opens
* Campaign clicks

### 3. Customer Segmentation

Customers were assigned to the following segments:

* Champions
* Loyal Customers
* High Value Unhappy
* At Risk
* Low Engagement
* Dormant Customers
* Others

### 4. Retention Strategy

Each segment received a tailored retention recommendation based on customer behavior, value, and churn risk.

---

## Repository Structure

```text
.
├── README.md
├── rfm_segmentation.ipynb
├── retention_strategy.md
├── manual_review_cases.md
├── segments.csv
├── requirements.txt
├── segment_distribution.png
├── segment_churn_rate.png
├── segment_monetary_boxplot.png
└── data/
```

## Key Findings

* Champions generated the highest revenue and showed strong engagement.
* High Value Unhappy customers had high spending but elevated support-ticket activity.
* At Risk customers exhibited long purchase inactivity despite previous value.
* Low Engagement customers showed declining digital activity and elevated churn rates.
* Dormant Customers demonstrated the highest inactivity levels.

Churn analysis validated the effectiveness of the segmentation approach, with At Risk and Low Engagement customers showing substantially higher churn rates.

---

## Generated Outputs

### Notebook

* rfm_segmentation.ipynb

### Reports

* retention_strategy.md
* manual_review_cases.md

### Data Output

* segments.csv

### Visualizations

* segment_distribution.png
* segment_churn_rate.png
* segment_monetary_boxplot.png

---

## Installation

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## Running the Analysis

Open and run:

```bash
jupyter notebook rfm_segmentation.ipynb
```

Run all cells to reproduce the segmentation analysis and exported outputs.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## Author

Capstone Project – D2C Customer Churn Intelligence

Part 2: RFM Segmentation & Retention Strategy
