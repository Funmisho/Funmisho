# Hey, I'm Bukunmi 👋

I'm a data engineer based in Lagos, Nigeria. I enjoy working on the systems behind useful data: getting data out of different sources, building pipelines, modelling it properly, and making it ready for analysis.

My path has taken me through analytics, database design and BI, and increasingly toward the engineering work that makes those things possible. These days, I'm spending most of my time building data platforms and getting better at the tools and practices behind them.

## What I'm working with

- **Languages:** Python, SQL
- **Data Engineering:** Apache Airflow, PySpark, dbt, ETL/ELT, data modelling, data quality
- **Platforms:** Databricks, Microsoft Fabric, Snowflake, Azure Data Factory
- **Databases & Storage:** PostgreSQL, MySQL, SQLite, SQL Server, Azure Data Lake Storage
- **Tools:** Docker, Terraform, Git, GitHub Actions
- **Analytics & Visualisation:** Tableau, Streamlit

## Projects

### 🏆 [KoboPay Lakehouse](https://github.com/Funmisho/kobopay-lakehouse)

**Databricks · PySpark · Delta Lake · Unity Catalog · Lakeflow · Databricks SQL**

A lakehouse built for analysing payment transactions and uncovering operational and risk patterns.

I built a medallion architecture with automated ingestion, data cleaning, standardisation, deduplication, reference enrichment and analytical modelling. The Gold layer supports analysis of bank performance, payment failures, transfer corridors, suspicious accounts and potential duplicate transactions.

**Winner of the Lagos Databricks User Group HackDecember 2026.**

### [CDEBite Unified Data Platform](https://github.com/Funmisho/cdebite-data-platform)

**Python · Airflow 3 · Azure Data Lake Storage · Snowflake · dbt · Docker · Terraform**

An end-to-end data platform built for a food delivery business. It brings data from PostgreSQL, S3 and Google Sheets into Snowflake for reporting and analysis.

I worked on incremental extraction, Parquet storage in ADLS Gen2, warehouse loading, dbt transformations and Airflow orchestration. The platform also includes infrastructure provisioning with Terraform and automated checks through GitHub Actions.

This was my capstone project after four months of the Core Data Engineers Bootcamp, delivered by CoreDataEngineers in partnership with the Data Engineering Community (DEC).

### [FleetPulse](https://github.com/Funmisho/fleetpulse)

**Python · PostgreSQL · SQLAlchemy · scikit-learn · Streamlit · n8n**

An operational intelligence tool for logistics teams, built to monitor delivery SLAs, understand fleet costs and support better pre-dispatch decisions.

I led a four-person team during the DaAI Community Build Lab 1.0. We built a dashboard for tracking delivery performance and examining cost patterns. We also built a pre-dispatch risk check, based on rolling 60-day breach rates by corridor and fleet ownership (ROC AUC 0.9240 on 16,384 held-out shipments), and automated SLA alerts.

[Live dashboard](https://fleetpulse-dashboard.streamlit.app/) · [Project walkthrough](https://www.youtube.com/watch?v=0gMYiA8kkYg)

### [PayNaija Data Platform](https://github.com/Funmisho/paynaija-data-platform)

**Python · Apache Airflow · PostgreSQL**

An Airflow data platform for a fictional Nigerian fintech, covering customer signup ingestion, daily FX rate processing, settlement file monitoring and weekly reconciliation.

The workflows use staging, validation, retries, audit handling and cross-DAG dependencies. The project explores practical pipeline concerns such as idempotency and handling unreliable upstream data.

### Other projects

- **[Weather Data ETL/ELT Pipeline](https://github.com/Funmisho/weather-pipeline):** Ingesting weather data from Open-Meteo, transforming it into a dimensional model and orchestrating the workflow with Airflow.
- **[Movie Recommendation ETL Pipeline](https://github.com/Funmisho/movie-etl-pipeline):** Loading MovieLens data into PostgreSQL and organising it with a star schema.
- **[General Hospital Keffi Database](https://github.com/Funmisho/general-hospital-keffi-db):** Designing a relational database with normalised tables, bridge tables and analytical SQL queries.
- **[Cloud Kitchen BI System](https://github.com/Funmisho/cloud-kitchen-analytics-system):** Using MySQL views and Tableau to explore operational performance.
- **[Google Fiber Repeat Call Analysis](https://github.com/Funmisho/google-fiber-bi-capstone):** Analysing repeat customer calls with BigQuery and Tableau.
- **[Sales Pipeline & Lead Conversion Analysis](https://github.com/Funmisho/sales-pipeline-analysis):** Modelling sales stage history and analysing lead conversion with SQL and Tableau.

## Experience

Leadway | NYSC, Data Management & Analytics

**August 2026 – Present**

- Monitor Azure Data Factory pipelines and identify issues.
- Rebuild manual processes as PySpark scripts that can be automated.
- Wrote an implementation guide for monitoring and reducing Data Factory costs.
- Wrote an implementation guide for Self hosted Integration runtime monitoring.

## Certifications

- Microsoft Certified: Fabric Data Engineer Associate (DP-700)
- Microsoft Certified: Azure Data Fundamentals (DP-900)
- DataCamp Associate Data Engineer in SQL
- Google Business Intelligence Professional Certificate
- Google Data Analytics Professional Certificate

## A little more about me

BSc Biochemistry, University of Lagos. Outside work, I enjoy reading, history, films, chess and journaling.

I'm currently reading *Fundamentals of Data Engineering* and continuing to build, experiment and learn.

## Find me around the web

- [LinkedIn](https://linkedin.com/in/akinmi)
- [Medium](https://medium.com/@oluwabukunmi_)
- [Email](mailto:akinmioluwabukunmi109@gmail.com)

Lagos, Nigeria 🇳🇬
