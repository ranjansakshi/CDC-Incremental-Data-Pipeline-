
# CDC & Incremental Data Pipeline

A Change Data Capture (CDC) and Incremental Data Processing project built using **Python, SQL, Databricks, and Delta Lake**. This project demonstrates how database changes can be processed efficiently using incremental loading, checkpoint management, and automated data transformations.

## Project Overview

The project simulates a CDC-based data pipeline that captures customer data changes such as INSERT, UPDATE, and DELETE operations, processes new events, and maintains an up-to-date customer dataset.

It also includes a monitoring dashboard to track pipeline activity and visualize key metrics.

## Architecture

**CDC Events → Incremental Processing → Silver Layer → Gold Layer → Monitoring Dashboard**

## Technologies Used

- Python
- SQL
- Databricks
- Delta Lake
- Databricks SQL Dashboards

## Key Features

- **CDC Operations:** Handles INSERT, UPDATE, and DELETE events.
- **Incremental Processing:** Processes only newly received CDC events.
- **Checkpoint Management:** Tracks the latest processed event sequence.
- **MERGE Operations:** Applies changes to the Silver customer table.
- **Data Transformation:** Creates aggregated Gold-layer datasets.
- **Pipeline Monitoring:** Tracks customer counts, city distribution, and CDC activity.

## Data Pipeline Layers

| Layer | Description |
|---|---|
| Source | Customer data and simulated CDC events |
| Silver | Updated customer records after CDC processing |
| Gold | Aggregated datasets for reporting and analytics |

## Databricks Tables

- `cdc_project.customers_source`
- `cdc_project.orders_source`
- `cdc_project.cdc_events`
- `cdc_project.customers_silver`
- `cdc_project.cdc_checkpoint`
- `cdc_project.gold_customer_summary`
- `cdc_project.gold_city_summary`
- `cdc_project.gold_cdc_metrics`

## Monitoring Dashboard

The project includes a Databricks dashboard displaying:

- Total customers
- Total cities
- Latest processed event sequence
- CDC operation distribution
- City-wise customer distribution
- Recent CDC events
- Pipeline checkpoint status

**[View Published Dashboard](https://dbc-f5e15416-0223.cloud.databricks.com/dashboardsv3/01f1ff9a148f14818d7f913ada7489a9/published?o=7474650998709038)**

## Project Implementation

The pipeline uses simulated CDC events generated within the Databricks notebook. A processing function identifies new events using the checkpoint, applies the latest changes to the Silver table, and updates the checkpoint after processing.

This is a demonstration of CDC and incremental processing concepts, rather than a connection to a live database transaction log.

## Learning Outcomes

- Understanding Change Data Capture concepts.
- Implementing incremental data processing.
- Working with Delta Lake tables and MERGE operations.
- Managing pipeline checkpoints.
- Building data analytics dashboards.
- Understanding Bronze/Silver/Gold data architecture.

## Author

**Sakshi Ranjan**

Aspiring Data Engineer | Python | SQL | Databricks | Data Engineering
