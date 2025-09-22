## Introduction

This repository provides a **complete ELT (Extract–Load–Transform) pipeline template** built with **Python**, **Google Sheets**, **PostgreSQL**, and **Power BI**. It is designed as a **reusable framework** for automating data flows from a cloud source (such as Google Sheets) into a relational database and a visualization tool.

While this example uses a **healthcare dataset** to demonstrate the process, the pipeline can be easily adapted for **any domain**—finance, e-commerce, education, IoT, or custom business operations. The goal is to help data analysts, engineers, and teams quickly set up an **automated, refreshable ELT pipeline** that keeps dashboards and reports up to date with minimal manual effort.

This project demonstrates a full **ETL (Extract, Transform, Load)** workflow:
1. Extracting healthcare data from a raw CSV/Excel source(Google Sheet)
2. Cleaning and transforming the data with **Python (pandas)**.
3. Loading the cleaned dataset into a **PostgreSQL** database.
4. Connecting the database to **Power BI** to build a live, refreshable dashboard.

The pipeline is designed so Power BI can refresh weekly to capture any new or updated records automatically.
📂 Project Structure
```
ELT/
│
├─ data/                 # Raw and cleaned data files (CSV/Excel)(Cloud or Google Sheet)
│   └─ healthcare_data.csv
│
├─ scripts/              # Python ETL scripts
│   └─ etl_healthcare.py
│ 
├─ postgreSQL/              # Database for Storage and Some Cleaning
│   └─ Healthcare_Data
│ 
├─ powerbi/              # Power BI .pbix file (dashboard)
│   └─ healthcare_dashboard.pbix
│
└─ README.md             # Project documentation (this file)
```
🚀 Features

-	Data Cleaning: Handles inconsistent date formats, trims spaces, removes duplicates, and standardizes billing amounts.
-	PostgreSQL Storage: Data is stored in a relational database for scalability and secure access.
-	Automated Refresh: Power BI is set to refresh **once per week** (or on demand) directly from PostgreSQL.
-	Analytics & Insights: Track patient demographics, admission types, medical conditions, and billing trends.
  
🛠️ Technology Stack

| Tool/Library | Purpose |

|--------------|---------|

| **Python (pandas, psycopg2)** | Cleaning, transforming, and loading data |

| **PostgreSQL** | Database to store cleaned data |

| **Power BI** | Visualization and reporting |

| **pgAdmin** | Optional database management UI |

⚙️ Setup Instructions

1️⃣ Prerequisites
- Python 3.x with `pandas` and `psycopg2`
- PostgreSQL (installed locally or on a server)
- Power BI Desktop
  
2️⃣ Database Setup
Create a new PostgreSQL database:
```sql
CREATE DATABASE healthcare;
```
Inside the database, create the table:
```sql
CREATE TABLE healthcare (
    name TEXT,
    age INT,
    gender TEXT,
    blood_type TEXT,
    medical_condition TEXT,
    date_of_admission DATE,
    doctor TEXT,
    hospital TEXT,
    insurance_provider TEXT,
    billing_amount NUMERIC(12,2),
    room_number INT,
    admission_type TEXT,
    discharge_date DATE,
    medication TEXT,
    test_results TEXT
);
```
3️⃣ Python ETL Script
Example `etl_healthcare.py`:
```python
import pandas as pd
import psycopg2

# 1. Load and clean data
df = pd.read_csv("data/healthcare_data.csv")
# Apply cleaning steps here (dates, duplicates, etc.)

# 2. Connect to PostgreSQL
conn = psycopg2.connect(
    host="localhost",
    dbname="healthcare",
    user="postgres",
    password="YOUR_PASSWORD"
)
cur = conn.cursor()

# 3. Insert rows
for _, row in df.iterrows():
    cur.execute("""
        INSERT INTO healthcare (
            name, age, gender, blood_type, medical_condition,
            date_of_admission, doctor, hospital, insurance_provider,
            billing_amount, room_number, admission_type,
            discharge_date, medication, test_results
        ) VALUES (%s,%s,%s,%s,%s,%s,%s,%s,%s,%s,%s,%s,%s,%s,%s)
    """, (
        row['Name'], row['Age'], row['Gender'], row['Blood Type'],
        row['Medical Condition'], row['Date of Admission'],
        row['Doctor'], row['Hospital'], row['Insurance_Provider'],
        float(str(row['Billing_Amount']).replace('$','').replace(',','')),
        row['Room_Number'], row['Admission_Type'],
        row['Discharge_Date'], row['Medication'], row['Test_Results']
    ))

conn.commit()
cur.close()
conn.close()
print("Data successfully loaded into PostgreSQL!")
```
Run the ETL:
```bash
python scripts/etl_healthcare.py
```
📊 Power BI Connection
1. Open Power BI Desktop → Home → Get Data → PostgreSQL database.
2. Enter:
   - Server: `localhost` (or your host)
   - Database: `healthcare`
3. Choose DirectQuery or Import mode.
4. Load the `healthcare` table and build visuals.

Automatic Weekly Refresh:
- Publish the report to Power BI Service.
- Go to Datasets → Settings → Scheduled refresh.
- Set the refresh frequency to **Weekly** and provide database credentials.

  
 Possible Use Cases
 
- Hospital Management: Monitor admissions, room occupancy, and patient outcomes.
- Financial Analysis: Track billing trends, insurance claims, and cost patterns.
- Research: Study correlations between demographics and medical conditions.
- Predictive Analytics: Extend the pipeline to forecast admissions or billing using machine learning.


 Future Improvements
 - Add incremental loading (only new/updated records)
 - Automate the ETL script with Airflow or Cron Jobs.
 - Deploy PostgreSQL on a cloud platform (AWS, Azure, GCP).
 - Integrate ML models for predictive insights.


📜 License

This project is open-source and available under the MIT License.


✍️ Author

Ebenezer Asiedu
