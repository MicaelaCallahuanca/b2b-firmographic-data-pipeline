# 🚀 B2B Firmographic Data Pipeline

## 📌 Business Case
Modern B2B companies need to centralize, transform, and analyze **firmographic data** (industry, company size, location, etc.) to design sales strategies, segment potential customers, and optimize digital marketing campaigns.  

The role of the **Data Engineer** is to build a **scalable data pipeline** that ingests, transforms, and makes this data available for business analysis — ensuring quality, security, and performance.

---

## 🎯 Project Objectives
- Ingest firmographic data from **Kaggle API**.  
- Automate extraction and initial loading into a file system.  
- Transform raw data into optimized formats (CSV → Parquet).  
- Load structured data into a **relational database** (PostgreSQL / MySQL).  
- Orchestrate tasks with **Apache Airflow**.  
- Prepare the pipeline for future integrations with a **Cloud Data Warehouse**.  

---

## 🛠️ Tech Stack
- **Language**: Python 3.10+  
- **Relational Database**: PostgreSQL  
- **Orchestration**: Apache Airflow  
- **Transformations**: dbt (Data Build Tool)  
- **File Formats**: CSV, JSON, Parquet  
- **Data Ingestion**: Kaggle API  
- **Cloud Ready**: GCP (BigQuery + GCS) / AWS (Redshift + S3)  

---

## 🔑 Connecting to Kaggle API
To automate dataset ingestion:

### 1. Get your API credentials
1. Go to [Kaggle → Account Settings](https://www.kaggle.com/account).  
2. Create a new API Token → this downloads a `kaggle.json` file.  

### 2. Install the Kaggle library
```bash
pip install kaggle
```

---

### 3. Configure Credentials
- Local setup:
```bash
mkdir ~/.kaggle
mv kaggle.json ~/.kaggle/
chmod 600 ~/.kaggle/kaggle.json
```

- Or as environment variables:
```bash
export KAGGLE_USERNAME=your_username
export KAGGLE_KEY=your_api_key
```

---

### 4. Download dataset
```python
from kaggle.api.kaggle_api_extended import KaggleApi

api = KaggleApi()
api.authenticate()

api.dataset_download_files('author/dataset-name', path='./data', unzip=True)
```

---

### 5. Airflow DAG example
```python
from airflow import DAG
from airflow.operators.python_operator import PythonOperator
from kaggle.api.kaggle_api_extended import KaggleApi
from datetime import datetime

def download_data():
    api = KaggleApi()
    api.authenticate()
    api.dataset_download_files('author/dataset-name', path='/tmp/data', unzip=True)

with DAG('kaggle_ingestion',
         start_date=datetime(2023,1,1),
         schedule_interval='@daily',
         catchup=False) as dag:

    download = PythonOperator(
        task_id='download_kaggle_dataset',
        python_callable=download_data
    )
```

---

## 📂 Project Structure
```bash
├── dags/                # Airflow DAGs
├── data/                # Raw & transformed data
├── dbt/                 # Models & transformations
├── notebooks/           # Initial exploration
├── scripts/             # Python helper scripts
├── README.md            # Documentation
```

---

## 📊 Business Impact
This pipeline simulates how a Data Engineering team would solve a business need for centralized and reliable firmographic data.

- **Problem**: Firmographic data was dispersed and unstructured.

- **Solution**: Centralize, clean, and load into a relational system.

- **Impact**: Sales and marketing teams can better segment leads and prioritize high-value clients.

---

## ✅ Next Steps

- Add a data quality layer.

- Migrate storage to a Data Lake (S3/GCS).

- Connect to a Data Warehouse (BigQuery/Redshift).

- Build dashboards in Power BI / Tableau for stakeholders.

---

## 📢 Disclaimer

This is a academic project. It uses public Kaggle datasets, simulated as an external data source.
