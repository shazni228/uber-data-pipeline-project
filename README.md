# 🚕 Uber Data Analytics | Modern Data Engineering Pipeline on GCP

## 📌 Overview

This project demonstrates an end-to-end **modern data engineering pipeline** for analyzing Uber trip data using **Google Cloud Platform (GCP)** services and data engineering best practices.

The project implements an ETL workflow to extract raw Uber trip data, transform it into an analytical format, load it into a cloud data warehouse, and perform analytics using SQL.

The pipeline uses **Python, SQL, Mage AI, Google Cloud Storage, BigQuery, and Looker Studio** to build a scalable data analytics solution.

---

## 🏗️ Data Pipeline Architecture

```
Raw Uber Data (CSV)
        |
        ↓
Extract Pipeline (Python)
        |
        ↓
Google Cloud Storage
        |
        ↓
Transform Pipeline (Python)
        |
        ↓
BigQuery Data Warehouse
        |
        ↓
SQL Analytics
        |
        ↓
Looker Studio Dashboard
```

---

## 🛠️ Technologies Used

### Programming & Query Languages

* 🐍 Python
* 🗄️ SQL

### Google Cloud Platform

* ☁️ Google Cloud Storage
* 📊 BigQuery
* 💻 Compute Engine

### Data Engineering Tools

* ⚙️ Mage AI (ETL Pipeline Orchestration)
* 📈 Looker Studio (Data Visualization)

---

## 📂 Project Structure

```
uber-data-pipeline-project/
│
├── Uber Data Pipeline.ipynb     # Data analysis notebook
├── extract.py                   # Extract data from source
├── transform.py                 # Data cleaning and transformation
├── load.py                      # Load processed data into warehouse
├── analytics_query.sql          # Analytical SQL queries
├── uber_data.csv                # Source dataset
└── README.md
```

---

# 🔄 ETL Pipeline Workflow

## 1️⃣ Extract

The extraction process reads raw Uber trip data and prepares it for processing.

**File:**

```
extract.py
```

Tasks performed:

* Read source CSV data
* Validate incoming data
* Prepare data for transformation

---

## 2️⃣ Transform

The transformation step cleans and prepares data for analytics.

**File:**

```
transform.py
```

Operations include:

* Data cleaning
* Handling missing values
* Data type conversion
* Creating analytical fields
* Preparing structured datasets

---

## 3️⃣ Load

The loading process stores transformed data into Google BigQuery.

**File:**

```
load.py
```

Tasks performed:

* Upload processed data
* Create warehouse tables
* Enable analytical queries

---

# 📊 Analytics

The project includes SQL-based analysis using BigQuery.

**File:**

```
analytics_query.sql
```

Examples of analysis:

* Trip volume analysis
* Revenue insights
* Distance analysis
* Location-based trends
* Time-based trip patterns

---

# 📁 Dataset

The project uses Uber trip record data containing information such as:

* Pickup and drop-off locations
* Trip distance
* Trip duration
* Passenger count
* Fare information
* Payment details
* Trip timestamps

---

# 🚀 How to Run the Project

## 1. Clone Repository

```bash
git clone https://github.com/shazni228/uber-data-pipeline-project.git
```

## 2. Install Dependencies

```bash
pip install -r requirements.txt
```

## 3. Configure Google Cloud

Set up:

* Google Cloud Project
* Cloud Storage Bucket
* BigQuery Dataset
* Service Account Credentials

---

## 4. Run Pipeline

Execute pipeline steps:

```bash
python extract.py

python transform.py

python load.py
```

---

# 🎯 Key Learning Outcomes

Through this project, I gained hands-on experience with:

✅ Building ETL pipelines
✅ Cloud-based data engineering workflows
✅ Google BigQuery data warehousing
✅ Data transformation using Python
✅ SQL analytics
✅ Data pipeline orchestration with Mage AI
✅ Designing modern data architectures

---

# 🔮 Future Improvements

* Implement real-time streaming pipelines using Pub/Sub
* Add Apache Airflow orchestration
* Automate pipeline deployment using CI/CD
* Create advanced dashboards with Looker Studio
* Add data quality monitoring

---

## 👩‍💻 Author

**Shazni Ahamed**

Data Engineer | Data Analyst | Python | SQL | GCP | BigQuery | Apache Spark

GitHub: https://github.com/shazni228
