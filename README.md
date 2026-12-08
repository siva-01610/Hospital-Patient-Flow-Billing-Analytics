# Hospital Patient Flow & Billing Analytics

An end-to-end healthcare data engineering and analytics project built using Databricks.

## Project Overview
This project analyzes hospital appointments, doctor workload, patient admissions, bed utilization, and billing performance to support data-driven decision-making.

## Technology Stack
- Databricks
- PySpark
- Delta Lake
- Lakeflow Spark Declarative Pipelines
- Databricks Workflows
- Medallion Architecture
- Databricks AI/BI Dashboards

## Architecture

Source CSV Files → Bronze Layer → Silver Layer → Gold Layer → AI/BI Dashboard

## Project Implementation

### Bronze Layer
- Ingested four source datasets: Patients, Appointments, Admissions, and Billing.
- Created four Bronze Delta tables.

### Silver Layer
- Performed data cleaning and validation.
- Handled duplicate and invalid records.
- Created valid and rejected datasets.
- Verified 12 Silver tables.

### Gold Layer
Created four analytical datasets:
- Gold Appointment Performance
- Gold Doctor Workload
- Gold Bed Utilization
- Gold Billing Summary

### Pipeline & Workflow
- Implemented Lakeflow Spark Declarative Pipelines.
- Configured and tested Databricks Workflows.

### Dashboard
Published an interactive dashboard with three pages and 30 visualizations.

1. Appointment Experience
2. Doctor Workload & Bed Utilization
3. Billing & Collections

## Project Status
Bronze, Silver, Gold, pipeline, workflow, and dashboard implementation completed.

## Data Privacy
This project uses synthetic healthcare data for educational and analytical purposes.
