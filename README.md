# SQL Data Warehouse & Analytics

A SQL Server data warehouse project implementing a Bronze–Silver–Gold (Medallion) architecture using CRM and ERP source datasets.

## Project structure

- `00_setup/` — SQL Server setup and Docker helper files
- `01_datasets/` — CRM and ERP CSV source data
- `02_docs/` — requirements, data catalogue, architecture and data-flow documentation
- `03_scripts/` — database initialization and Bronze, Silver and Gold SQL scripts
- `04_tests/` — data-quality checks for Silver and Gold layers

## Architecture

1. **Bronze:** raw ingestion from CSV files.
2. **Silver:** cleansing, standardization, validation and integration.
3. **Gold:** analytical views arranged as customer/product dimensions and a sales fact.

## Getting started

1. Install Microsoft SQL Server and SQL Server Management Studio (SSMS).
2. Review the setup material in `00_setup/`.
3. Update CSV paths in `03_scripts/bronze/proc_load_bronze.sql` to match your local dataset folder.
4. Execute `03_scripts/init_database.sql`.
5. Run the DDL scripts for Bronze and Silver.
6. Run the Bronze loading procedure, followed by the Silver loading procedure.
7. Create Gold views and run the quality checks in `04_tests/`.

**Caution:** `init_database.sql` drops and recreates the `DataWarehouse` database if it already exists. Back up any data before running it.

## Technologies

- Microsoft SQL Server
- T-SQL / Stored Procedures / Views
- CSV source data
- Medallion architecture
- Data modelling and data-quality validation

## Project scope

The implementation consolidates CRM and ERP sales-related data, performs ETL transformations, and exposes business-ready analytical views. Review the scripts and documentation before running them in a production environment.

## Source and licence notice

This repository is a personal learning/portfolio copy of an existing educational SQL data-warehouse project and its supplied datasets and materials. The original project materials and copyright notices are retained where applicable. See `LICENSE` for the MIT licence and copyright notice.

