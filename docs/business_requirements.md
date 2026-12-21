# Banking Transactions Lakehouse — Business Requirements

## 1. Business Problem

ABC Bank receives daily data from multiple banking systems. The bank needs a centralized, reliable data platform to process transaction information and provide trusted datasets for analytics and reporting.

## 2. Source Systems

The platform will process six datasets:

- Customers
- Accounts
- Transactions
- Cards
- Branches
- Merchants

We will use synthetic banking data for development and testing.

## 3. Functional Requirements

The pipeline must:

1. Ingest raw banking data into the Bronze layer.
2. Clean and standardize records in the Silver layer.
3. Validate mandatory fields, dates, amounts, and accepted business values.
4. Identify duplicate records and invalid foreign-key references.
5. Quarantine invalid records with rejection reasons.
6. Build banking analytics datasets in the Gold layer.
7. Perform reconciliation and data-quality checks.
8. Support incremental processing and safe reruns in later stages.

## 4. Expected Gold Datasets

- Customer transaction summary
- Account transaction summary
- Daily transaction summary
- Merchant performance
- Branch performance

## 5. Technical Requirements

- Python and PySpark
- Databricks and Delta Lake
- Git-based development workflow
- Reusable code and automated tests
- Configuration-driven environments
- Logging, monitoring, and failure handling

## 6. Success Criteria

- Valid records are processed correctly.
- Invalid records are traceable.
- No unintended duplicate transactions are introduced.
- Reconciliation checks pass.
- Analytics datasets match approved business calculations.
- Code is version-controlled, tested, and documented.