# Customer Intelligence & Churn Prediction Platform

## Project Overview

The Customer Intelligence & Churn Prediction Platform is an end-to-end Data Science project designed to analyze customer purchasing behavior, segment customers based on business value, and predict customer churn using Machine Learning.

The project leverages customer transaction data to generate actionable business insights through Exploratory Data Analysis (EDA), RFM Analysis, Customer Segmentation, and Churn Prediction models.

This project demonstrates practical skills in data cleaning, feature engineering, machine learning, customer analytics, and business intelligence.

---

## Business Problem

Customer retention is one of the most critical factors affecting business profitability.

Organizations often struggle to:

* Identify valuable customers
* Understand purchasing patterns
* Detect customers at risk of churn
* Design targeted retention strategies

This project aims to solve these challenges by transforming raw transaction data into actionable business intelligence.

---

## Objectives

* Clean and preprocess customer transaction data
* Perform Exploratory Data Analysis (EDA)
* Generate RFM (Recency, Frequency, Monetary) metrics
* Segment customers using K-Means Clustering
* Identify high-value and at-risk customers
* Build a Machine Learning churn prediction model
* Generate business insights and recommendations
* Create a professional portfolio-ready project

---

## Dataset

### Source

Online Retail Dataset (UCI Machine Learning Repository)

### Dataset Features

| Feature     | Description         |
| ----------- | ------------------- |
| InvoiceNo   | Invoice Number      |
| StockCode   | Product Identifier  |
| Description | Product Description |
| Quantity    | Quantity Purchased  |
| InvoiceDate | Purchase Date       |
| UnitPrice   | Price per Unit      |
| CustomerID  | Customer Identifier |
| Country     | Customer Country    |

---

## Tech Stack

### Programming Language

* Python

### Libraries

* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

### Tools

* Jupyter Notebook
* VS Code
* Git
* GitHub

---

## Project Structure

```text
customer-intelligence-churn-prediction/

│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   ├── 02_eda.ipynb
│   ├── 03_rfm_analysis.ipynb
│   ├── 04_customer_segmentation.ipynb
│   └── 05_churn_prediction.ipynb
│
├── visuals/
│
├── reports/
│
├── requirements.txt
│
├── README.md
│
└── .gitignore
```

---

## Project Workflow

### 1. Data Cleaning

Tasks:

* Handle missing values
* Remove duplicate records
* Fix data types
* Remove invalid transactions
* Create clean dataset

Output:

* Cleaned transaction dataset

---

### 2. Exploratory Data Analysis (EDA)

Analysis includes:

* Revenue trends
* Customer distribution
* Purchase frequency
* Country-wise sales
* Top customers

Visualizations:

* Histograms
* Boxplots
* Correlation Heatmaps
* Bar Charts
* Time-Series Analysis

---

### 3. RFM Analysis

RFM Metrics:

#### Recency

Days since customer's last purchase.

#### Frequency

Number of purchases made by a customer.

#### Monetary

Total spending by a customer.

Customer Segments:

* Champions
* Loyal Customers
* Potential Loyalists
* At Risk
* Lost Customers

---

### 4. Customer Segmentation

Technique:

* K-Means Clustering

Steps:

* Feature Scaling
* Elbow Method
* Cluster Creation
* Cluster Visualization

Deliverables:

* Customer Profiles
* Segment Insights
* Business Recommendations

---

### 5. Churn Prediction

Definition:

Customers inactive for a specified period are classified as churned.

Models:

* Logistic Regression
* Random Forest Classifier

Evaluation Metrics:

* Accuracy
* Precision
* Recall
* F1 Score
* Confusion Matrix

---

## Results

### Model Performance

| Metric    | Logistic Regression | Random Forest |
| --------- | ------------------- | ------------- |
| Accuracy  | TBD                 | TBD           |
| Precision | TBD                 | TBD           |
| Recall    | TBD                 | TBD           |
| F1 Score  | TBD                 | TBD           |

---

## Key Business Insights

### Customer Segmentation Insights

* To be updated after clustering analysis.

### RFM Insights

* To be updated after RFM analysis.

### Churn Insights

* To be updated after churn prediction.

---

## Visualizations

Project visualizations are stored in the `visuals/` directory.

Examples:

* Revenue Trends
* Customer Segments
* Churn Distribution
* RFM Heatmaps
* Cluster Analysis

---

## Future Improvements

* Customer Lifetime Value (CLV) Prediction
* Streamlit Dashboard Deployment
* Real-Time Churn Monitoring
* Advanced Ensemble Models
* Automated Reporting Pipeline

---

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/customer-intelligence-churn-prediction.git
```

Navigate to the project directory:

```bash
cd customer-intelligence-churn-prediction
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the environment:

### Windows

```bash
venv\Scripts\activate
```

### Mac/Linux

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## How to Run

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Run notebooks sequentially:

1. 01_data_cleaning.ipynb
2. 02_eda.ipynb
3. 03_rfm_analysis.ipynb
4. 04_customer_segmentation.ipynb
5. 05_churn_prediction.ipynb

---

## Skills Demonstrated

* Data Cleaning
* Exploratory Data Analysis
* Feature Engineering
* Customer Analytics
* RFM Analysis
* Customer Segmentation
* Machine Learning
* Churn Prediction
* Data Visualization
* Business Intelligence
* Git & GitHub
* Documentation

---

## Author

Aditya Ingole

GitHub: https://github.com/adityaingole1550

---

## License

This project is licensed under the MIT License - see the LICENSE file for details.
