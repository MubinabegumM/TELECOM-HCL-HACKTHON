# 📊 Telecom Data Engineering Pipeline

## 🚀 Overview
This project showcases an end-to-end data engineering solution built using:
- Informatica IICS (ETL)
- Snowflake (Data Warehouse)
- Power BI (Visualization)

The solution processes telecom datasets including Customer, Tower, and Call Detail Records (CDR) to generate meaningful business insights.

---

## 🏗️ Architecture
- Source Files (CSV)
- ETL Processing (Informatica IICS)
- Data Warehouse (Snowflake - Star Schema)
- Visualization (Power BI Dashboard)

---

## 🔄 ETL Workflow

### Mapping 1: Customer Load
- Source: CUSTOMER_MASTER
- Target: DIM_CUSTOMER
- Logic: Data extraction, transformation, surrogate key generation

### Mapping 2: Tower Load
- Source: TOWER_MASTER
- Target: DIM_TOWER
- Logic: Data cleansing and key generation

### Mapping 3: Call Data Processing
- Source: CDR_RAW
- Target: FACT_CALLS
- Logic:
  - Data transformation
  - Revenue calculation
  - Lookup integration (Customer & Tower)
  - KPI generation

---

## 📌 Data Model
Star Schema:
- DIM_CUSTOMER
- DIM_TOWER
- FACT_CALLS

---

## 📊 Key Metrics
- Total Revenue
- Call Duration Analysis
- Call Type Distribution
- Tower Usage Trends

---

## ⚙️ Taskflow
- Sequential execution of mappings
- Dependency handling
- Automated workflow execution

---

## 🎯 Outcome
This pipeline enables efficient telecom data analysis and supports business decision-making through structured data and interactive dashboards.

---

## 👩‍💻 Author
Rakshana
