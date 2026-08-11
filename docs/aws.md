# AWS Implementation

## 1. Overview

AWS was used to demonstrate how the Volve production data can be stored and queried in a cloud-based analytical environment.

The implementation uses:

* **Amazon S3** for cloud storage
* **AWS Glue Crawler** for schema discovery
* **AWS Glue Data Catalog** for table metadata
* **Amazon Athena** for serverless SQL querying

The workflow allows Parquet data to remain in its analytical storage format while being queried using SQL.

---

## 2. AWS Workflow

The implemented workflow is:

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

Each component has a specific role in the workflow:

| AWS Service           | Purpose                                           |
| --------------------- | ------------------------------------------------- |
| Amazon S3             | Stores the Parquet datasets                       |
| AWS Glue Crawler      | Discovers the structure and schema of the data    |
| AWS Glue Data Catalog | Stores metadata about the discovered tables       |
| Amazon Athena         | Provides serverless SQL querying over the S3 data |

---

## 3. Amazon S3

The Parquet datasets were uploaded to Amazon S3 to provide the cloud storage layer for the project.

The S3 bucket contains the data required for the subsequent Glue and Athena analysis.

![S3 Bucket](../images/aws/s3_bucket.png)

---

## 4. AWS Glue Crawler

An AWS Glue Crawler was used to inspect the data stored in S3 and discover its schema.

The crawler identifies information such as:

* Table structure
* Column names
* Data types
* Data location

The resulting metadata is made available through the AWS Glue Data Catalog.

![Glue Crawler](../images/aws/glue_crawler.png)

---

## 5. AWS Glue Data Catalog

The AWS Glue Data Catalog stores the metadata discovered by the crawler.

This metadata allows Athena to understand the structure of the data stored in S3 and query it using SQL.

![Glue Data Catalog](../images/aws/glue_catalog_table.png)

---

## 6. Amazon Athena

Amazon Athena was used as the serverless SQL query layer for the S3-based Parquet data.

Athena allows analytical SQL queries to be executed directly against data stored in S3 without requiring a traditional database server.

Two analytical queries were performed as part of the project.

The actual SQL commands are available in [`Athena_SQL_Queries`](Athena_SQL_Queries.sql).

### Query 1 — Production Contribution

**Business Question:**

> Which wells contribute the most to total oil production, and how much of total production does each well represent?

The query calculates total oil production and each well's percentage contribution to overall oil production.

![Athena Query 1 Result](../images/aws/athena_query_1.png)

### Query 2 — Average Daily Oil Production

**Business Question:**

> Which wells have the highest average oil production per day when they are producing?

The query calculates producing days, average daily oil production, and average on-stream hours for each well.

![Athena Query 2 Result](../images/aws/athena_query_2.png)

---

## 7. Athena S3 Location Configuration

During the AWS implementation, the Athena table location was corrected so that the table referenced the intended S3 data location.

The location can be updated using:

```sql
ALTER TABLE <table>
SET LOCATION 's3://<correct-location>/';
```

This ensured that Athena referenced the intended Parquet data stored in S3.

---

## 8. Connecting AWS Data to Power BI

For a larger-scale implementation, the data stored in Amazon S3 can remain in Parquet format and be queried through Athena before being connected to Power BI.

A simplified architecture would be:

```text
Parquet
   ↓
Amazon S3
   ↓
AWS Glue Data Catalog
   ↓
Amazon Athena
   ↓
ODBC Connection
   ↓
Power BI
```

Power BI can connect to Athena using an appropriate **Amazon Athena ODBC connection**. Athena acts as the SQL layer between Power BI and the data stored in S3.

This means the Parquet files do not necessarily need to be converted into CSV files through Python before being used for reporting.

For this portfolio implementation, the final Power BI dashboard used the prepared analytical data locally. AWS was implemented separately to demonstrate cloud storage, schema cataloging, and serverless SQL analysis while keeping the dashboard workflow straightforward.

---

## 9. Overall Implementation

The completed AWS workflow demonstrates a simple cloud analytics architecture:

```text
                    ┌─────────────────┐
                    │ Parquet Dataset │
                    └────────┬────────┘
                             ↓
                    ┌─────────────────┐
                    │   Amazon S3     │
                    └────────┬────────┘
                             ↓
                    ┌─────────────────┐
                    │  Glue Crawler   │
                    └────────┬────────┘
                             ↓
                    ┌─────────────────┐
                    │ Glue Data       │
                    │ Catalog         │
                    └────────┬────────┘
                             ↓
                    ┌─────────────────┐
                    │ Amazon Athena   │
                    └────────┬────────┘
                             ↓
                         SQL Analysis
```

This demonstrates the use of AWS for cloud-based analytical storage, schema discovery, and serverless querying of Parquet data.
