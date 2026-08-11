# Volve Upstream Production & Well Performance Analytics

An end-to-end Oil & Gas Data Analytics portfolio project analyzing upstream production and well performance using Python, SQL/DuckDB, Amazon S3, AWS Glue, Amazon Athena, and Power BI.

---

## 1. Project Overview

This project analyzes production and well-performance data from the **Volve field**, an openly available North Sea oil and gas dataset.

The objective is to demonstrate how a Data Analyst can transform structured production data into meaningful operational insights using:

* Python and Pandas for data inspection and preparation
* SQL and DuckDB for analytical querying
* Amazon S3 for cloud data storage
* AWS Glue Crawler and Data Catalog for schema discovery
* Amazon Athena for serverless SQL analysis over data stored in S3
* Power BI and DAX for interactive business reporting and visualization

The project focuses on **descriptive and diagnostic analytics** rather than machine learning, forecasting, or reservoir engineering.

The final Power BI dashboard evaluates:

1. **Well Performance**
2. **Operational Efficiency & Fluid Dynamics**

The analysis covers six producing wells and examines production volumes, production trends, uptime, operating hours, production days, and fluid ratios.

---

## 2. Oil & Gas Industry Context

Upstream oil and gas operations involve the exploration and production of hydrocarbons from subsurface reservoirs.

Once a field is producing, operators continuously monitor production and operational performance to understand:

* How much oil and gas is being produced
* Which wells contribute the most production
* How consistently wells are operating
* How much time wells spend producing
* Changes in gas-oil and water-oil ratios
* Differences in operational performance between wells

Production analytics helps transform these operational measurements into information that can support production monitoring, performance assessment, and further investigation.

### Key upstream concepts

**Well**
A drilled borehole used to produce hydrocarbons or inject fluids into a reservoir.

**Oil production**
The volume of crude oil produced by a well over a specified period.

**Gas production**
The volume of natural gas produced alongside oil.

**Water production**
Water produced along with hydrocarbons from the reservoir.

**On-stream hours**
The number of hours during which a well was operational and producing.

**Production days**
The number of days during which production activity was recorded.

**Gas-Oil Ratio (GOR)**
The volume of gas produced relative to the volume of oil produced.

**Water-Oil Ratio (WOR)**
The volume of water produced relative to the volume of oil produced.

These measures provide a basis for comparing production and operating performance across wells.

---

## 3. Business Problem

Production teams need to understand how individual wells contribute to overall field production and whether differences in production are associated with operational performance.

A large production dataset can contain thousands of daily records, making it difficult to identify important patterns through raw tables alone.

The business problem addressed in this project is:

> **How can production and operational data be analyzed and presented to identify differences in well performance and field-level production behavior?**

The analysis focuses on:

* Identifying the highest- and lowest-producing wells
* Understanding monthly oil production trends
* Comparing production efficiency across wells
* Evaluating well uptime and operating hours
* Monitoring field-level gas-oil and water-oil ratios
* Highlighting areas that may require further operational investigation

---

## 4. Project Objectives

The project objectives are to:

1. Analyze daily and monthly oil, gas, and water production.
2. Compare production contribution across producing wells.
3. Evaluate well operating performance using uptime and on-stream hours.
4. Examine field-level GOR and WOR trends.
5. Build an interactive Power BI dashboard for production monitoring.
6. Demonstrate analytical SQL using DuckDB over Parquet data.
7. Demonstrate cloud-based analytical querying using Amazon S3 and Amazon Athena.
8. Create a reproducible analytics workflow suitable for a portfolio project.

---

## 5. Dataset

The project uses open Volve field production data.

A practical Parquet version of the dataset hosted through PetroData was used as the data source for the analysis.

### Source

The dataset was obtained from the [PetroData Volve production dataset](https://dev-petrodb.ocortez.com/).

### Source files

| Dataset | Approximate Size | Description |
|---|---:|---|
| `daily_production.parquet` | 15,634 × 18 | Daily production and operational measurements |
| `monthly_production.parquet` | 526 × 8 | Monthly production measurements |
| `wells.parquet` | 7 × 7 | Well-level reference information |

The dashboard focuses on **6 producing wells**.

### Why Parquet?

Parquet is a columnar storage format commonly used for analytical workloads. It is well suited to this project because it works efficiently with analytical tools such as DuckDB and cloud services such as Amazon S3 and Athena.

---

## 6. Data Preparation & Validation

The source data was already relatively structured and did not require extensive cleaning.

Therefore, this project does **not** claim to have performed a large-scale data-cleaning exercise.

Instead, the preparation stage focused on understanding the available datasets and validating that they were suitable for analysis.

### Data preparation included

* Inspecting dataset dimensions and columns
* Reviewing data types
* Understanding production and operational fields
* Reviewing well identifiers
* Checking date fields
* Reviewing available production measures
* Identifying relevant fields for dashboard calculations
* Preparing the data for analytical querying and visualization

### Validation

In this project, **validation** means checking that the data and calculations behave as expected before using them in the dashboard.

Examples include:

* Confirming the expected number of records and columns
* Checking that date fields can be used for time-based analysis
* Reviewing production measures for unexpected values
* Confirming that the producing wells represented in the dashboard are correctly identified
* Comparing analytical results from SQL/Python with Power BI calculations
* Checking that calculated KPIs produce consistent results when filtered by well or time period

This is different from claiming extensive data cleaning or data-quality remediation.

---

## 7. Analytical Approach

The analysis was performed across several stages.

### Stage 1 — Data Inspection

Python and Pandas were used to inspect the Parquet datasets and understand their structure.

### Stage 2 — Local Analytical Querying

DuckDB was used to query the Parquet datasets using SQL.

This allowed production data to be analyzed without requiring a traditional database server.

### Stage 3 — Cloud Data Storage

The Parquet data was uploaded to Amazon S3 to demonstrate cloud-based analytical storage.

### Stage 4 — AWS Schema Discovery

AWS Glue Crawler was used to inspect the data and create table metadata in the AWS Glue Data Catalog.

### Stage 5 — Serverless SQL Analysis

Amazon Athena was used to query the S3-based data using SQL.

An S3 location configuration issue was encountered during implementation and resolved by correcting the Athena table location.

### Stage 6 — Power BI Analysis

Power BI was used to create interactive visualizations and calculate business metrics using DAX.

The Power BI prototype used locally prepared/exported analytical data. For larger production implementations, direct cloud connectivity or an appropriate Power BI/Athena connectivity architecture could be evaluated instead of exporting large datasets locally.

---

## 8. Power BI Dashboard

The final Power BI dashboard contains two analytical pages focused on well performance and operational efficiency.

### Page 1 — Well Performance

This page focuses on field-level production and well-level performance.

Key areas analyzed include:

- Total oil production
- Total gas production
- Total water production
- Producing wells
- Monthly oil production trend
- Total oil production by well
- Oil production per on-stream hour
- Well-level filtering

![Well Performance Dashboard](images/dashboard_page1.png)

### Analytical interpretation

This page provides a high-level view of field production while allowing users to compare individual wells.

The combination of total production KPIs and well-level visualizations makes it possible to identify which wells contribute most to total oil production and how production changes over time.

The **Oil Production per On-Stream Hour** visual adds an operational efficiency perspective by relating production volume to the time a well was operating.

---

### Page 2 — Operational Efficiency & Fluid Dynamics

This page focuses on operational performance and produced-fluid behavior.

Key areas analyzed include:

- Field Gas-Oil Ratio
- Average Well Uptime
- Average On-Stream Hours
- Production Days
- Gas-Oil Ratio trend
- Well uptime by well
- Production days by well
- Water-Oil Ratio trend
- Well-level filtering

![Operational Efficiency & Fluid Dynamics Dashboard](images/dashboard_page2.png)

### Analytical interpretation

This page complements the production analysis by examining operational efficiency and fluid behavior.

The **Gas-Oil Ratio (GOR)** and **Water-Oil Ratio (WOR)** trends provide additional context around changes in the composition of produced fluids.

The well uptime and operating-hour measures help compare operational consistency between wells.

---

# 9. Power BI Data Model

The Power BI model uses the relationships available in the Power BI Model view.

### Power BI Model View

![Power BI Data Model](images/data_model.png)

> **Note:** This screenshot represents the model as configured in Power BI. It should not be interpreted as a claim that a relationship was manually created between the well-level and production tables.

---

# 10. AWS Implementation

AWS was used to demonstrate how the analytical workflow can be extended to a cloud-based environment.

The Parquet datasets were stored in **Amazon S3**, with **AWS Glue Crawler** used for schema discovery and the **AWS Glue Data Catalog** used to store the resulting table metadata. **Amazon Athena** was then used to query the S3-based data using SQL.

### AWS workflow

```text
Parquet Data
     ↓
Amazon S3
     ↓
AWS Glue Crawler
     ↓
Glue Data Catalog
     ↓
Amazon Athena
     ↓
SQL Analysis
```

The purpose of the AWS implementation was to demonstrate **cloud storage, metadata/cataloging, and serverless SQL analytics**, rather than build a full production data platform.

---

# 13. DuckDB vs Amazon Athena

DuckDB and Athena provide similar analytical querying capabilities but were used to demonstrate different environments.

### DuckDB

DuckDB was used for **local analytical querying** over Parquet files.

```text
Local Parquet
     ↓
DuckDB
     ↓
SQL Analysis
```

### Amazon Athena

Athena was used for **cloud/serverless analytical querying**.

```text
S3 Parquet
     ↓
Glue Catalog
     ↓
Athena
     ↓
SQL Analysis
```

Using both demonstrates that the same analytical concepts can be applied locally and in a cloud environment.

---

# 14. Key Business Insights

The dashboard analysis highlights several areas of interest.

### 1. Production contribution differs across wells

The six producing wells do not contribute equally to total oil production.

This means field-level production alone can hide meaningful differences in individual well performance.

### 2. Production trends change over time

Monthly oil production varies over the observed period.

Monitoring the production trend helps identify periods of stronger or weaker field output.

### 3. Operational performance differs between wells

Well uptime and on-stream hours vary between wells.

Comparing these measures alongside production helps distinguish production volume from operating availability.

### 4. Production efficiency provides additional context

Oil production per on-stream hour provides a way to compare production relative to operating time.

A well with lower total production may still demonstrate comparatively strong production efficiency when adjusted for operating hours.

### 5. Fluid ratios provide additional production context

Changes in GOR and WOR can provide additional context when monitoring field production behavior.

These metrics should be treated as analytical indicators rather than standalone engineering conclusions.

---

# 15. Business Recommendations

Based on the dashboard analysis, the following analytical recommendations can be considered:

### 1. Investigate differences between wells

Production and uptime should be reviewed at the well level rather than relying only on field totals.

### 2. Monitor production alongside operating availability

Production volume should be interpreted together with on-stream hours and uptime to distinguish operational availability from production efficiency.

### 3. Monitor GOR and WOR trends

Changes in fluid ratios should be tracked over time and investigated alongside production performance and relevant operational information.

### 4. Prioritize deeper investigation of underperforming wells

Wells with comparatively low production, lower uptime, or weaker production efficiency can be flagged for further operational investigation.

### 5. Use the dashboard as a monitoring layer

The dashboard can serve as a starting point for identifying trends and exceptions that require investigation using more detailed operational or engineering data.

---

# 16. Limitations

This project has several limitations.

### Dataset limitations

The analysis is based on an open Volve dataset and therefore does not represent a live production environment.

### Engineering limitations

The project is an analytics project and does not attempt to perform:

* Reservoir simulation
* Well intervention optimization
* Decline-curve forecasting
* Reservoir engineering analysis
* Production forecasting
* Artificial lift optimization
* Predictive maintenance

### Data limitations

The available data does not contain every operational or engineering variable that would normally be required for detailed root-cause analysis.

### AWS limitations

The AWS implementation demonstrates S3, Glue Crawler, Glue Data Catalog, and Athena.

It is not a fully automated production data pipeline.

### Dashboard limitations

The Power BI dashboard is designed for analytical demonstration and portfolio purposes rather than as a production operations monitoring system.

---

# 17. Future Improvements

Potential future improvements include:

* Automating data ingestion into S3
* Adding scheduled data refresh
* Evaluating direct Power BI connectivity to Athena
* Introducing additional operational datasets
* Adding more detailed well-level diagnostics
* Incorporating maintenance or downtime information
* Adding production forecasting as a separate analytical project
* Expanding the architecture into a more automated cloud data pipeline

These improvements are outside the scope of the current portfolio implementation.

---

# 18. Project Outcome

This project demonstrates an end-to-end analytical workflow across local and cloud environments:

```text
Open Production Data
        ↓
Parquet
        ↓
Python / Pandas
        ↓
DuckDB + SQL
        ↓
Amazon S3
        ↓
AWS Glue Crawler
        ↓
Glue Data Catalog
        ↓
Amazon Athena
        ↓
Power BI + DAX
        ↓
Well Performance Insights
```

The final result is an interactive Power BI dashboard that combines production, operational efficiency, and fluid-ratio analysis while demonstrating practical experience with Python, SQL, DuckDB, Parquet, AWS, and Power BI.

---

# 19. Project Structure

```text
Volve-Upstream-Production-Analytics/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   └── 01_volve_production_analysis
│
├── sql/
│   └── DuckDB_Analysis
│
├── docs/
│   ├── business_understanding.md
│   ├── data_dictionary.md
│   ├── business_dictionary.md
│   ├── aws.md
│   ├── Athena_SQL_Queries.sql
│   └── dax_methodology.md
│
├── images/
│   ├── dashboard_page1.png
│   ├── dashboard_page2.png
│   ├── data_model.png
│   └── aws/
│       ├── s3_bucket.png
│       ├── glue_crawler.png
│       ├── glue_catalog_table.png
│       ├── athena_query_1.png
│       └── athena_query_2.png
│
└── README.md
```

---
