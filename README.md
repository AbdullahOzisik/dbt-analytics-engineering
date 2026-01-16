# dbt Analytics Engineering

This repository contains analytics engineering use cases built with **dbt**.
The focus is on applying dbt best practices using **real-world datasets**, modeled from raw source data to analytics-ready marts.

The project is intentionally dataset-agnostic. Different public and real-world data sources can be added over time to demonstrate scalable data modeling patterns.

## 🎯 Project goals

- Apply **dbt best practices** in a realistic setup
- Design scalable and maintainable data models
- Demonstrate analytics engineering concepts
- Serve as a portfolio project

## 🏗️ Architecture overview

```text
Raw source data
      ↓
Staging models
      ↓
Intermediate models
      ↓
Mart models
📁 Project structure
text
Code kopiëren
models/
├── staging/
├── intermediate/
└── marts/
Each dataset is organized in its own subfolder to support scalability and clear domain separation.

🧱 Modeling approach
Staging
Standardized naming

Type casting

Basic cleaning

Minimal transformations

Intermediate
Business logic

Derived fields

Reusable transformations

Marts
Analytics-ready tables

Optimized for reporting and analysis

✅ Testing & documentation
dbt tests:

not_null

unique

accepted values

Model and column documentation via schema.yml

dbt docs for lineage and metadata

🚀 Usage
bash
Code kopiëren
dbt run
dbt test
dbt docs generate
dbt docs serve
🔧 Tech stack
dbt

SQL

Cloud data warehouse (depending on setup)

📌 Roadmap
 Add additional datasets

 Incremental models

 Advanced tests

 dbt exposures

 Downstream BI examples

👤 Author
Abdullah Ozisik
Freelance Data Engineer
Analytics Engineering • dbt • Cloud Data Platforms

