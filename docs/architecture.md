Banking Transactions Lakehouse — Architecture

1. Project Objective

Build a production-style Banking Data Engineering pipeline using PySpark, Databricks, and Delta Lake to process synthetic banking data and generate trusted analytics datasets.

2. Source Datasets

The pipeline processes six datasets:

Customers

Accounts

Transactions

Cards

Branches

Merchants

3. Data Architecture

Source → Bronze → Silver → Gold

Bronze Layer

Ingest raw source data.

Apply defined ingestion schemas.

Preserve source information.

Maintain ingestion metadata such as source file, batch ID, and ingestion timestamp.

Store data in Delta format.

Silver Layer

Clean and standardize records.

Validate mandatory fields and business rules.

Identify duplicate records.

Validate foreign-key relationships.

Separate invalid records with rejection reasons.

Produce trusted, cleaned datasets.

Gold Layer

Build analytics-ready datasets:

Customer transaction summary

Account transaction summary

Daily transaction summary

Merchant performance

Branch performance

Financial metrics will follow defined transaction-status and debit/credit business rules.

4. Data Quality

The pipeline will implement:

Null and duplicate checks

Referential integrity validation

Business-rule validation

Raw-to-valid/rejected row-count reconciliation

Financial aggregation reconciliation

Pipeline failure handling

5. Development Workflow

Git workflow:

Feature Branch → Pull Request → Develop → Testing → Release → Main

Code will be structured into reusable Python modules, configuration files, Databricks notebooks, and automated tests.

6. Production-Style Features

Planned engineering capabilities include:

Delta Lake storage

Incremental ingestion and MERGE

Idempotent processing

Data quality and audit logging

PySpark performance analysis

Job orchestration

CI/CD concepts and implementation

Environment-specific configuration

7. Development Environment

The initial implementation uses Databricks Free Edition and GitHub with synthetic banking data.

Separate enterprise DEV, QA, and PROD workspaces will be represented conceptually or simulated where platform limitations apply.

AWS, Airflow, and Kafka integration are planned future extensions.