# 🏗️ Data Warehouse and Analytics Project

![SQL Server](https://img.shields.io/badge/SQL%20Server-2022-CC2927?logo=microsoftsqlserver&logoColor=white)
![T-SQL](https://img.shields.io/badge/Language-T--SQL-blue)
![Docker](https://img.shields.io/badge/Runs%20on-Docker-2496ED?logo=docker&logoColor=white)
![VS Code](https://img.shields.io/badge/Editor-VS%20Code-007ACC?logo=visualstudiocode&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

An end-to-end **data warehouse** built with **SQL Server**, from loading raw CSV files to delivering a clean, business-ready **star schema** for analytics.

This portfolio project follows industry best practices in data engineering: **Medallion Architecture**, **ETL pipelines**, **data cleansing**, **data modeling**, and **data quality testing**.

---

## 📌 Table of Contents
- [Data Architecture](#-data-architecture)
- [Project Requirements](#-project-requirements)
- [Tech Stack](#-tech-stack)
- [Repository Structure](#-repository-structure)
- [How to Run](#-how-to-run)
- [Data Quality Checks](#-data-quality-checks)
- [Challenges & Lessons Learned](#-challenges--lessons-learned)
- [Documentation](#-documentation)
- [Acknowledgements](#-acknowledgements)
- [License](#-license)

---

## 🏛️ Data Architecture

The warehouse follows the **Medallion Architecture** with three layers:

![Data Architecture](docs/data_architecture.png)

| Layer | Purpose | Object Type | Load Method | Transformations |
|---|---|---|---|---|
| 🥉 **Bronze** | Store raw data exactly as received from source systems | Tables | Full load (truncate & insert) via `BULK INSERT` | None |
| 🥈 **Silver** | Clean, standardize and normalize data | Tables | Full load (truncate & insert) via stored procedure | Cleansing, standardization, derived columns, data enrichment |
| 🥇 **Gold** | Business-ready data for reporting and analytics | Views | No load (virtual layer) | Data integration, aggregation, business logic, star schema |

### Data Flow
![Data Flow](docs/data_flow.png)

### Data Integration
![Data Integration](docs/data_integration.png)

### Data Model (Star Schema)
![Data Model](docs/data_model.png)

---

## 🚀 Project Requirements

### Building the Data Warehouse (Data Engineering)

**Objective:** Develop a modern data warehouse using **SQL Server** to consolidate sales data, enabling analytical reporting and informed decision-making.

**Specifications**
- **Data Sources:** Import data from **two source systems (ERP and CRM)** provided as CSV files.
- **Data Quality:** Cleanse and resolve data quality issues prior to analysis.
- **Integration:** Combine both sources into a single, user-friendly data model designed for analytical queries.
- **Scope:** Focus on the latest dataset only; historization of data is not required.
- **Documentation:** Provide clear documentation of the data model to support both business stakeholders and analytics teams.

### BI: Analytics & Reporting (Data Analysis)

**Objective:** Develop SQL-based analytics to deliver detailed insights into:
- **Customer Behavior**
- **Product Performance**
- **Sales Trends**

These insights empower stakeholders with key business metrics, enabling strategic decision-making.

---

## 🛠️ Tech Stack

| Tool | Usage |
|---|---|
| **SQL Server 2022** | Database engine (running in a Docker container) |
| **T-SQL** | DDL, ETL stored procedures, transformations, quality checks |
| **Docker Desktop** | Runs SQL Server on macOS |
| **VS Code + SQL Server (mssql) extension** | Writing and executing queries |
| **Draw.io** | Architecture, data flow and data model diagrams |
| **Git & GitHub** | Version control |

---

## 📂 Repository Structure

```
sql-data-warehouse-project/
│
├── datasets/                      # Raw CSV files from source systems (ERP & CRM)
│
├── docs/                          # Project documentation and diagrams
│   ├── data_architecture.png      # Overall Medallion architecture
│   ├── data_flow.png              # Data lineage from sources to Gold layer
│   ├── data_integration.png       # How CRM & ERP tables relate to each other
│   ├── data_model.png             # Star schema of the Gold layer
│   ├── ETL.png                    # ETL techniques and methods
│   ├── data_layers.pdf            # Description of each layer
│   ├── data_catalog.md            # Field-level descriptions of Gold layer objects
│   ├── naming_conventions.md      # Naming rules for tables, columns and objects
│   └── Project_Notes_Sketches.pdf # Planning notes and sketches
│
├── scripts/                       # SQL scripts for ETL and transformations
│   ├── init_database.sql          # Creates the DataWarehouse database and schemas
│   ├── bronze/
│   │   ├── ddl_bronze.sql         # Creates Bronze tables
│   │   └── proc_load_bronze.sql   # Stored procedure: loads CSV files into Bronze
│   ├── silver/
│   │   ├── ddl_silver.sql         # Creates Silver tables
│   │   └── proc_load_silver.sql   # Stored procedure: cleans Bronze → Silver
│   └── gold/
│       └── ddl_gold.sql           # Creates Gold views (star schema)
│
├── test/                          # Data quality checks
│   ├── quality_checks_silver.sql
│   └── quality_checks_gold.sql
│
├── LICENSE
└── README.md
```

---

## ▶️ How to Run

> This project was built on **macOS**, where SQL Server runs inside **Docker**. On Windows you can install SQL Server directly and skip step 1.

### 1. Start SQL Server in Docker
```bash
docker run -e 'ACCEPT_EULA=Y' -e 'MSSQL_SA_PASSWORD=YourStrong@Passw0rd' \
  -p 1433:1433 --name sqlserver --platform linux/amd64 \
  --restart unless-stopped \
  -d mcr.microsoft.com/mssql/server:2022-latest
```

### 2. Copy the datasets into the container
SQL Server inside Docker cannot read files from your Mac directly, so the CSV files must be copied into the container:
```bash
docker cp ./datasets sqlserver:/var/opt/mssql/datasets
docker exec -u 0 sqlserver chmod -R 755 /var/opt/mssql/datasets
```

### 3. Run the scripts in order
| Step | Script | What it does |
|---|---|---|
| 1 | `scripts/init_database.sql` | Creates the `DataWarehouse` database and the `bronze`, `silver`, `gold` schemas |
| 2 | `scripts/bronze/ddl_bronze.sql` | Creates Bronze tables |
| 3 | `scripts/bronze/proc_load_bronze.sql` | Creates the Bronze load procedure |
| 4 | `scripts/silver/ddl_silver.sql` | Creates Silver tables |
| 5 | `scripts/silver/proc_load_silver.sql` | Creates the Silver load procedure |
| 6 | `scripts/gold/ddl_gold.sql` | Creates Gold views |

### 4. Execute the ETL pipeline
```sql
EXEC bronze.load_bronze;
EXEC silver.load_silver;
```

> ⚠️ `init_database.sql` drops and recreates the `DataWarehouse` database if it already exists. All data in it will be lost.

---

## ✅ Data Quality Checks

The `test/` folder contains scripts that validate data after each layer is loaded:

- **Silver checks:** nulls or duplicates in primary keys, unwanted spaces, data standardization, invalid date ranges and orders, consistency between related fields (e.g. `sales = quantity × price`).
- **Gold checks:** uniqueness of surrogate keys in dimensions, and referential integrity between the fact table and its dimensions.

Every query in these scripts should return **no rows** when the data is clean.

---

## 🧠 Challenges & Lessons Learned

Running SQL Server **on macOS via Docker** brought a few problems that the original Windows-based setup does not have:

| Problem | Cause | Fix |
|---|---|---|
| `BULK INSERT` could not find the CSV files | SQL Server runs inside a Linux container and cannot see the Mac file system | Copied the files into the container with `docker cp` and used Linux paths (`/var/opt/mssql/datasets/...`) |
| Values in the last CSV column did not match (e.g. `'Male'` became `'n/a'`) | The CSV files use Windows line endings (`\r\n`). The leftover `\r` stuck to the last column, and `TRIM()` does not remove it | Set `ROWTERMINATOR = '0x0d0a'` in `BULK INSERT` |
| Empty dates were loaded as `1900-01-01` instead of `NULL` | Same hidden `\r` character, converted into SQL Server's "zero date" | Fixed by the row terminator, plus `NULLIF()` as a safety net |
| `Operand type clash: date is incompatible with int` | Subtracting an integer from a `DATE` column (`date - 1`) is not allowed | Used `DATEADD(day, -1, ...)` instead |
| File and path errors on Linux | Linux file paths are case-sensitive | Matched file names exactly (e.g. `CUST_AZ12.csv`) |

---

## 📖 Documentation

- [Data Catalog](docs/data_catalog.md): descriptions of every table and column in the Gold layer
- [Naming Conventions](docs/naming_conventions.md): rules used for schemas, tables, columns and procedures
- [Data Layers](docs/data_layers.pdf): purpose and rules of each Medallion layer

---

## 🙏 Acknowledgements

This project was built by following the **SQL Data Warehouse** course by **Baraa Khatib Salkini ([Data With Baraa](https://www.youtube.com/@DataWithBaraa))**. I adapted the setup to run on macOS with Docker and VS Code, and documented the issues I solved along the way.

---

## 🛡️ License

This project is licensed under the [MIT License](LICENSE). You are free to use, modify, and share this project with proper attribution.
