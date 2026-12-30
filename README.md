
# E-Commerce Payment Data Engineering Pipeline

An end-to-end batch data engineering pipeline for processing, transforming, validating, and analyzing large-scale e-commerce transactional data using Apache Spark, Python, SQL, and Parquet.

## Project Highlights

| Metric | Value |
|---|---:|
| Total Input Records After Scaling | 3,027,680 |
| Data Scaling | 10x |
| Processed Orders | 994,410 |
| Processed Payment Records | 1,038,860 |
| Dimension Tables | 4 |
| Fact Tables | 2 |
| Business Visualizations | 14 |
| Automated Pipeline Stages | 8 |
| Successful Execution Stages | 8/8 |
| Observed Pipeline Execution Time | 14.98 minutes |

## Project Overview

This project implements a complete data engineering workflow using the Brazilian E-Commerce Public Dataset by Olist.

The pipeline converts raw transactional data into structured, analytics-ready datasets through scalable data processing, dimensional modeling, automated data quality validation, and business intelligence reporting.

Synthetic data generation is used to simulate larger workloads, while business insights are calculated using original records to avoid artificial distortion.

## Technology Stack

| Technology | Application |
|---|---|
| Python | Pipeline development |
| Apache Spark / PySpark | Large-scale data processing |
| Spark SQL | Business analytics |
| Pandas | Reporting and analysis |
| NumPy | Numerical operations |
| Apache Parquet | Columnar data storage |
| PyArrow | Schema-preserving Parquet serialization |
| Matplotlib | Business visualization |
| NBClient | Automated notebook execution |
| Python Logging | Pipeline monitoring |
| Jupyter Notebook | Development environment |
| Git and GitHub | Version control |

## Pipeline Architecture

```mermaid
```mermaid
graph TD
    A["Raw Olist CSV Datasets"] --> B["Data Ingestion and Profiling"]
    B --> C["Synthetic Data Generation"]
    C --> D["Data Cleaning and Transformation"]
    D --> E["Data Integration"]
    E --> F["Dimensional Data Warehouse"]
    F --> G["Spark SQL Business Analytics"]
    G --> H["Data Quality and Validation"]
    H --> I["Business Dashboards and Visualization"]
    J["Pipeline Automation"] -.-> B
    J -.-> I
    J --> K["Execution Reports"]
```
```

## Dataset

Source: Brazilian E-Commerce Public Dataset by Olist

https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

The primary datasets used are:

- olist_customers_dataset.csv
- olist_orders_dataset.csv
- olist_order_payments_dataset.csv

### Data Scaling

| Dataset | Original Records | Scaled Records |
|---|---:|---:|
| Customers | 99,441 | 994,410 |
| Orders | 99,441 | 994,410 |
| Payments | 103,886 | 1,038,860 |
| Total | 302,768 | 3,027,680 |

Synthetic records preserve relationships between customers, orders, and payments. Batch identifiers and synthetic-data flags maintain data lineage.

## Pipeline Stages

### 1. Data Ingestion and Profiling

- Raw CSV ingestion
- Schema inspection
- Missing-value analysis
- Duplicate detection
- Dataset profiling

### 2. Synthetic Data Generation

- 10x dataset expansion
- Unique identifier generation
- Referential integrity preservation
- Controlled payment-value variation
- Synthetic timestamp generation
- Parquet storage

### 3. Data Cleaning and Transformation

- Schema standardization
- Missing-value identification
- Data quality flags
- Timestamp transformations
- Payment feature engineering
- Delivery performance classification

### 4. Data Integration

- Order and customer integration
- Payment aggregation at order level
- Missing-payment identification
- Record-count reconciliation
- Payment-value reconciliation

### 5. Data Warehouse and Modeling

A local Parquet-based dimensional warehouse containing two fact tables and four shared dimension tables.

| Table | Type | Records |
|---|---|---:|
| dim_customer | Dimension | 994,410 |
| dim_date | Dimension | 937 |
| dim_order_status | Dimension | 8 |
| dim_payment_method | Dimension | 5 |
| fact_orders | Fact | 994,410 |
| fact_payments | Fact | 1,038,860 |

### Dimensional Model

```mermaid
graph TD
    DC["dim_customer"] --> FO["fact_orders"]
    DD["dim_date"] --> FO
    DS["dim_order_status"] --> FO
    DC --> FP["fact_payments"]
    DD --> FP
    DS --> FP
    DP["dim_payment_method"] --> FP
```mermaid

```
```

Fact table granularity:

- fact_orders: One record per order.
- fact_payments: One record per order payment sequence.

### 6. SQL Business Analytics

Spark SQL is used to analyze:

- Business KPIs
- Monthly order trends
- Monthly payment trends
- Payment growth
- Cumulative payments
- Geographical performance
- Payment methods
- Installment behavior
- Customer segmentation
- Repeat customers
- Order fulfillment
- Delivery performance

### 7. Data Quality and Validation

The pipeline performs multiple validation checks, including:

- Primary key uniqueness
- Foreign key integrity
- Missing-value checks
- Schema validation
- Record-count reconciliation
- Payment amount reconciliation
- Data quality flag monitoring

Data quality reports are available in the outputs/reports directory.

### 8. Dashboard and Visualization

The project generates 14 business and data quality visualizations.

## Business Insights

The following metrics are calculated using original, non-synthetic records.

| Business Metric | Value |
|---|---:|
| Total Orders | 99,441 |
| Total Payment Records | 103,886 |
| Total Payment Amount | R$16,008,872.12 |
| Average Order Payment | R$160.99 |
| Orders Without Payment | 1 |

Payment amounts represent recorded transactions and should not be interpreted as net revenue or profit.

### Business KPI Dashboard

![Business KPI Dashboard](outputs/visualizations/01_business_kpi_dashboard.png)

### Monthly Order Trends

![Monthly Order Trends](outputs/visualizations/02_monthly_order_trends.png)

### Monthly Payment Trends

![Monthly Payment Trends](outputs/visualizations/03_monthly_payment_trends.png)

### Payment Methods

![Payment Methods](outputs/visualizations/08_payment_methods.png)

### Delivery Performance

![Delivery Performance](outputs/visualizations/11_delivery_performance.png)

### Data Quality Dashboard

![Data Quality Dashboard](outputs/visualizations/14_data_quality_dashboard.png)

[View all visualizations](outputs/visualizations/)

[View data quality reports](outputs/reports/)

## Pipeline Automation

The complete pipeline is orchestrated using NBClient and Python.

Automation features include:

- Sequential notebook execution
- Dependency-based execution order
- Execution logging
- Stage-level runtime tracking
- Error handling
- Fail-fast execution
- Skipped-stage tracking
- Unique pipeline run identifiers
- CSV execution reports

### Execution Results

| Pipeline Stage | Duration (seconds) |
|---|---:|
| Data Ingestion | 39.19 |
| Synthetic Data Generation | 91.22 |
| Data Cleaning | 173.04 |
| Data Integration | 186.56 |
| Data Warehouse | 254.10 |
| SQL Analytics | 93.73 |
| Data Quality Validation | 50.47 |
| Visualization | 10.63 |
| Total Pipeline Duration | 899.02 |

Pipeline Status: SUCCESS

All eight automated stages completed successfully in the recorded local execution.

## Project Structure

```text
ECommerce_Payment_Pipeline/
|
|-- notebooks/
|   |-- 00_Environment_Setup.ipynb
|   |-- 01_Data_Ingestion_and_Profiling.ipynb
|   |-- 02_Synthetic_Data_Generation.ipynb
|   |-- 03_Data_Cleaning_and_Transformation.ipynb
|   |-- 04_Data_Integration.ipynb
|   |-- 05_Data_Warehouse_and_Modeling.ipynb
|   |-- 06_SQL_Business_Analytics.ipynb
|   |-- 07_Data_Quality_and_Validation.ipynb
|   |-- 08_Dashboard_and_Visualization.ipynb
|   |-- 09_Pipeline_Automation.ipynb
|
|-- data/                 # Local datasets and generated data
|-- logs/                 # Local execution logs
|-- outputs/
|   |-- visualizations/
|   |-- reports/
|
|-- requirements.txt
|-- .gitignore
|-- README.md
```

Raw datasets, generated Parquet files, virtual environments, and execution logs are excluded from version control.

## Installation and Setup

### Prerequisites

- Python 3.11
- Java compatible with Apache Spark 3.5
- Git
- Jupyter Notebook

### 1. Create a Virtual Environment

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

### 2. Install Dependencies

```powershell
python -m pip install -r requirements.txt
```

### 3. Register the Jupyter Kernel

```powershell
python -m ipykernel install --user --name ecommerce_de --display-name "Python (ECommerce DE)"
```

### 4. Download the Dataset

Download the Olist dataset from Kaggle and extract the CSV files into:

```text
data/raw/
```

### 5. Launch Jupyter Notebook

```powershell
python -m notebook
```

### 6. Execute the Pipeline

- Open the notebooks directory.
- Select the Python (ECommerce DE) kernel.
- Review and run 00_Environment_Setup.ipynb.
- Open 09_Pipeline_Automation.ipynb.
- Execute the automation notebook to run the eight pipeline stages.

The pipeline generates processed datasets, analytical reports, visualizations, and execution logs locally.

## Future Enhancements

- Apache Airflow orchestration
- Incremental data processing
- Cloud-based storage using Amazon S3
- Cloud data warehouse integration
- Interactive Power BI dashboards
- Containerized deployment
- CI/CD integration

## Author

**Kaushiki Seth**

B.Tech in Computer Science and Engineering

Interests: Data Engineering, Software Engineering, SQL, and Machine Learning.
