# Retail Sales ETL & Data Analytics

## Project Overview

Retail businesses generate large volumes of sales data, but raw data often contains missing values, duplicate records, inconsistent formats, and invalid entries.

This project builds a batch ETL pipeline to process raw retail sales data, improve data quality, and transform it into structured analytical datasets.

Using AWS S3, Databricks, PySpark, and Delta Lake, the pipeline performs data ingestion, data profiling, cleaning, validation, and aggregation to produce reliable datasets for business analysis.


## 🎯 Problem Statement

Raw retail sales data may contain several data quality issues that make reliable analysis difficult.

Some common challenges include:

- 🔁 Duplicate order records.
- ❌ Missing or invalid values.
- 🏷️ Inconsistent product, category, city, and state names.
- 📅 Incorrect date and numerical formats.
- 📊 Difficulty generating reliable sales reports from raw data.

**🎯 Project Goal**

Build a structured ETL pipeline that addresses these issues and produces clean, validated, and analysis-ready sales data.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| 🐍 Python | Data processing and pipeline development |
| 🧮 SQL | Querying and data analysis |
| ⚡ PySpark | Distributed data processing and transformations |
| 🔥 Apache Spark | Large-scale data processing engine |
| 🧱 Databricks | Cloud-based data engineering platform |
| 🗄️ Delta Lake | Reliable storage and analytical tables |
| ☁️ AWS S3 | Raw data and cloud storage |



## 🏗️ Project Architecture & Data Flow

The project follows a batch ETL architecture where raw retail sales data is stored in AWS S3 and processed using Databricks and PySpark.

### 🔄 Data Flow

```mermaid
flowchart TD
    A["☁️ AWS S3<br/>Raw Sales CSV"] --> B["📥 Databricks<br/>Data Ingestion"]
    B --> C["🔍 Data Profiling"]
    C --> D["🧹 Data Cleaning & Validation"]
    D --> E["🗄️ Delta Lake<br/>cleaned_sales"]
    E --> F["⚙️ PySpark Aggregations"]
    F --> G["🥇 Gold Delta Tables"]

    G --> H["📊 daily_sales"]
    G --> I["📦 product_performance"]
    G --> J["🌍 geo_sales"]
    G --> K["📍 product_region"]
```

### 📌 Pipeline Stages

1. **Data Ingestion:** Load raw retail sales data from AWS S3 into Databricks.
2. **Data Profiling:** Examine the dataset to identify data quality issues.
3. **Data Cleaning:** Handle duplicates, missing values, inconsistent formats, and invalid records.
4. **Data Validation:** Verify the quality and consistency of cleaned data.
5. **Data Storage:** Store cleaned data in Delta Lake.
6. **Data Aggregation:** Generate Gold-level analytical tables using PySpark.
7. **Revenue Reconciliation:** Validate revenue consistency across analytical tables.



## 📊 Analytical Tables

The pipeline creates one cleaned dataset and four Gold-layer analytical tables using Delta Lake.

| Table Name | Description |
|---|---|
| 🧹 `cleaned_sales` | Stores cleaned and validated retail sales records. |
| 📅 `daily_sales` | Provides daily sales metrics, order counts, units sold, and cancellation rates. |
| 📦 `product_performance` | Tracks product-wise sales, revenue, and quantity performance. |
| 🌍 `geo_sales` | Provides sales insights across different states and cities. |
| 📍 `product_region` | Analyzes product performance across different regions. |

### ✅ Data Quality & Validation

- Removed duplicate records.
- Handled missing and invalid values.
- Standardized inconsistent text fields.
- Validated dates and numerical columns.
- Performed revenue reconciliation across analytical tables.



## 📁 Project Structure

```text
Retail-Sales-ETL-Data-Analytics/
│
├── 00_config.ipynb
├── 01_data_ingestion_&_data_profiling.ipynb
├── 02_data_cleaning.ipynb
├── 03_aggregation_delta_tables.ipynb
│
└── README.md
```


### 📝 Notebook Description

| Notebook | Purpose |
|---|---|
| `00_config.ipynb` | Stores project configurations and reusable helper functions. |
| `01_data_ingestion_&_data_profiling.ipynb` | Loads raw retail sales data from AWS S3 and performs data profiling. |
| `02_data_cleaning.ipynb` | Performs data profiling, cleaning, and validation. |
| `03_aggregation_delta_tables.ipynb` | Creates Gold analytical tables and performs revenue reconciliation. |



## ✨ Key Features

- ☁️ **Cloud Data Storage:** Raw retail sales data stored in AWS S3.
- ⚡ **Distributed Processing:** Data transformations performed using PySpark.
- 🔍 **Data Profiling:** Identifies duplicates, missing values, and inconsistencies.
- 🧹 **Data Quality:** Cleans and validates raw sales records.
- 🗄️ **Delta Lake Storage:** Stores cleaned data and analytical tables in Delta format.
- 📊 **Business Analytics:** Generates daily, product-wise, and geographical sales insights.
- ✅ **Revenue Reconciliation:** Checks revenue consistency across analytical tables.



## 🎯 Project Outcome

Successfully developed a batch ETL pipeline that transforms raw retail sales data into clean, validated, and analysis-ready datasets.

### 🏆 Key Achievements

- Processed raw retail sales data using Databricks and PySpark.
- Improved data quality through profiling, cleaning, and validation.
- Created four Gold-layer analytical Delta tables.
- Implemented revenue reconciliation to verify consistency across analytical datasets.
- Organized the complete project workflow and notebooks in GitHub.

### 📚 Learning Outcomes

- Hands-on experience with batch ETL pipeline development.
- Practical understanding of PySpark and Apache Spark.
- Experience working with AWS S3 and Databricks.
- Understanding of Delta Lake and analytical data modeling.
- Experience with data quality checks and revenue validation.