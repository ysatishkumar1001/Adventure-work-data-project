

## End-to-End Azure Data Engineering Platform: AdventureWorks

A production-grade, end-to-end data lakehouse platform built on Microsoft Azure. The architecture automates data ingestion from a REST API, processes big data through structural Medallion layers using Apache Spark, and abstracts data via Serverless SQL for business intelligence reporting .
------------------------------
## 🏗️ Architecture Design
The platform implements a cloud-native Medallion Architecture to guarantee raw data retention, strict cleaning rules, and optimized query serving ([4:42]

* Data Source: AdventureWorks transactional operational data.
* Ingestion (Bronze): Azure Data Factory driving parameter-driven pipelines .
* Storage Layer: Azure Data Lake Storage (ADLS) Gen2 utilizing Hierarchical Namespaces .
* Processing (Silver): Azure Databricks cluster executing Apache Spark/PySpark pipelines .
* Serving (Gold): Azure Synapse Analytics logical data warehousing and database modeling .
* Visualization: Power BI Desktop connecting directly to serverless endpoints .

------------------------------
## 🛠️ Step-by-Step Implementation Guide

## Step 1: Storage and Cloud Infrastructure Setup
Establish the structural storage layer and network constraints inside the Azure portal .

* Create a unified Azure Resource Group.
* Provision an Azure Data Lake Storage Gen2 Account.
* Enable Hierarchical Namespace during configuration to support directory directory paths .
* Create four file containers: bronze, silver, gold, and parameters .
* Upload an orchestration configuration file (get.json) listing all endpoint paths into the parameters container .

## Step 2: Dynamic Data Ingestion Pipeline (Bronze)
Build low-code orchestration logic to dynamically strip data from the source API without hardcoding values .

* Deploy an Azure Data Factory instance .
* Create two Linked Services: one HTTP connector for the API and one ADLS Gen2 connector .
* Build an ADF pipeline utilizing a Lookup Activity to scan the uploaded JSON parameters file .
* Configure a ForEach Activity to consume the Lookup array sequentially.
* Embed a parameterized Copy Data Activity inside the loop to map dynamic fields onto target landing directories.

## Step 3: Secure Storage Authentication & Spark Compute
Establish safe cross-resource token handshakes across storage boundaries .

* Deploy an Azure Databricks workspace and initialize a Single-Node cluster .
* Open Microsoft Entra ID and generate a new secure App Registration .
* Save the target Application ID, Directory Tenant ID, and client Secret Key credentials .
* Grant the App Registration explicit Storage Blob Data Contributor access roles inside ADLS Gen2 IAM options .
* Authenticate Databricks compute sessions using your Service Principal tokens to read/write files cleanly .

## Step 4: Big Data Transformation Processing (Silver)
Execute schema enforcement, metadata extraction, and cleansing scripts via PySpark .

* Recursively extract raw data frames from storage blocks enforcing inferSchema=true .
* Target Customer files and run concat_ws() to elegantly derive single calculated string columns .
* Apply a Spark split() indexing logic on complex product numbers to extract pure descriptive codes .
* Parse Sales data formats using to_timestamp() while replacing alpha keys using regexp_replace() regex parameters .
* Process database aggregation tests by executing analytical groupBy() queries .
* Stream transformed outputs directly into standard columnar Parquet files inside the silver lake container .

## Step 5: Relational Serving Layer Modeling (Gold)
Construct a unified database structure to map physical files into logical SQL definitions without moving raw files .

* Provision an Azure Synapse Analytics workspace .
* Grant your User ID explicit Storage Blob Data Contributor operational authorizations in storage properties .
* Initialize a logical workspace schema container running database CREATE SCHEMA gold declarations .
* Build lightweight structural SQL Views on top of storage paths leveraging Synapse high-performance OPENROWSET() capabilities .
* Execute Create External Table As Select (CTAS) scripts to safely write, optimize, and catalogue production datasets into the lake architecture .

## Step 6: Downstream Reporting Integration
Bridge backend analytical engineering pipelines into active corporate reporting frontends .

* Copy the dedicated secure Serverless SQL Endpoint string directly out of the Azure Synapse portal .
* Fire up Power BI Desktop and instantiate a fresh structural connection choosing Get Data -> Azure Synapse Analytics .
* Key in your serverless credentials alongside explicit database query permissions parameters .
* Import modeled semantic components like gold.ext_sales to generate interactive reports for dashboard tracking .



