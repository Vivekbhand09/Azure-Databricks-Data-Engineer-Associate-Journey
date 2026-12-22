# Azure Databricks Data Engineering ⚡
 
![Azure Databricks](https://img.shields.io/badge/Azure_Databricks-Lakehouse-FF3621?style=for-the-badge&logo=databricks&logoColor=white)
![Microsoft Azure](https://img.shields.io/badge/Microsoft_Azure-Cloud-0078D4?style=for-the-badge)
![Apache Spark](https://img.shields.io/badge/Apache_Spark-Processing-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-Development-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/Databricks_SQL-Analytics-025E8C?style=for-the-badge&logo=databricks&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Delta_Lake-ACID-00ADD4?style=for-the-badge)
![Unity Catalog](https://img.shields.io/badge/Unity_Catalog-Governance-1B3139?style=for-the-badge&logo=databricks&logoColor=white)
![Lakeflow](https://img.shields.io/badge/Lakeflow-Pipelines_%26_Jobs-FF3621?style=for-the-badge&logo=databricks&logoColor=white)
![Auto Loader](https://img.shields.io/badge/Auto_Loader-Incremental-8A2BE2?style=for-the-badge)
![ADLS Gen2](https://img.shields.io/badge/ADLS_Gen2-Storage-0078D4?style=for-the-badge)
![Data Factory](https://img.shields.io/badge/Azure_Data_Factory-Orchestration-0078D4?style=for-the-badge)
![Azure SQL](https://img.shields.io/badge/Azure_SQL-Source-CC2927?style=for-the-badge)
![Event Hubs](https://img.shields.io/badge/Azure_Event_Hubs-Streaming-0078D4?style=for-the-badge)
![Key Vault](https://img.shields.io/badge/Azure_Key_Vault-Secrets-FFB900?style=for-the-badge)
![Azure Monitor](https://img.shields.io/badge/Azure_Monitor-Observability-0078D4?style=for-the-badge)
![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-CI%2FCD-0078D7?style=for-the-badge)
![Git](https://img.shields.io/badge/Git-Version_Control-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github&logoColor=white)
 
---
 
## About This Repository 📘
 
This repository documents my hands-on learning from the Udemy course **Microsoft Azure Databricks Data Engineer Associate** by **Ansh Lamba**, with my notes and practice code.
 
My goal was to understand not only **how** to build on Databricks, but **why** a design is chosen and what it costs.
 
### My Engineering Approach 🧭
 
- **Fundamentals:** Lakehouse, Delta Lake and platform architecture.
- **Development:** Batch, streaming and declarative pipelines.
- **Optimization:** Data layout, execution behaviour and cost.
- **Architecture:** Governance, deployment and design trade-offs.
 
---
 
## Technical Skills Developed 🧠
 
| Domain | Concepts & Technologies |
|---|---|
| Architecture | Lakehouse, Medallion, OBT, Star Schema |
| Ingestion | COPY INTO, Auto Loader, Lakeflow Connect, ADF |
| Processing | PySpark, Spark SQL, Structured Streaming |
| Pipelines | LDP, SCD, CDC, Data Quality |
| Orchestration | Lakeflow Jobs, Parameters, Task Values |
| Governance | Unity Catalog, RLS, Masking, ABAC, Lineage |
| Performance | Spark UI, Shuffle, Skew, Liquid Clustering |
| DevOps | Git, Databricks CLI, DAB, Azure DevOps |
 
---
 
# Learning & Implementation Breakdown 🛠️
 
## 01. Lakehouse & Azure Databricks Foundations 🏞️
 
🎯 **Objective:** Understand why the Lakehouse exists and how Azure Databricks is built.
 
📚 **Concepts Covered**
- Evolution of data storage
- Lakehouse architecture
- Delta Lake fundamentals
- What Databricks is
- Azure Databricks architecture
- Medallion architecture (Bronze, Silver, Gold)
- Azure account setup
- Azure Databricks workspace setup
- Azure Databricks platform overview
 
🧪 **Practical Understanding**
 
Set up the Azure environment and explored the Databricks workspace.
 
💡 **Key Engineering Insight:** A Lakehouse brings warehouse-style reliability to data lake storage.
 
---
 
## 02. Unity Catalog 🗂️
 
🎯 **Objective:** Organize and govern data through one central model.
 
📚 **Concepts Covered**
- Unity Catalog overview
- Object hierarchy: Metastore, Catalog, Schema, Objects
- Admin console and metastore access
- Metastore setup and creation
- Troubleshooting setup errors
- External locations and storage credentials
- Creating catalogs
- Managed vs external tables
- Managed vs external catalogs and schemas
 
🧪 **Practical Understanding**
 
Configured the metastore, external locations and catalogs, and compared managed with external objects.
 
💡 **Key Engineering Insight:** The table type decides who controls the data lifecycle and storage location.
 
---
 
## 03. Compute 🖥️
 
🎯 **Objective:** Choose the right compute for each workload.
 
📚 **Concepts Covered**
- Compute types in Databricks
- All-purpose compute and custom configuration
- Installing libraries on compute
- Instance pools
- Compute permissions
- Job compute
- SQL warehouse compute
- SQL warehouse sizing and scaling
- Serverless SQL compute
- Serverless compute and environments
 
🧪 **Practical Understanding**
 
Created and configured different compute types and managed their libraries and access.
 
💡 **Key Engineering Insight:** Size up for heavier queries; scale out for more concurrent users.
 
---
 
## 04. Data Ingestion 📥
 
🎯 **Objective:** Bring data into the Lakehouse in batch and streaming modes.
 
📚 **Concepts Covered**
- Batch ingestion vs stream ingestion
- Ingestion options in Databricks
- Lakeflow Connect
- Standard connectors
- Notebook-based ingestion
- COPY INTO architecture, ingestion and testing
- CREATE TABLE AS SELECT (CTAS)
- Unity Catalog Volumes
- Managed and external volumes
- REST API ingestion
 
🧪 **Practical Understanding**
 
Loaded data using notebooks, `COPY INTO`, CTAS, volumes and REST APIs.
 
💡 **Key Engineering Insight:** The right ingestion method depends on source type, latency and volume.
 
---
 
## 05. Streaming, Incremental Load & CDC 🔄
 
🎯 **Objective:** Process only new and changed data, reliably.
 
📚 **Concepts Covered**
- Spark Structured Streaming
- Auto Loader internals and streaming ingestion
- Schema evolution with Auto Loader
- Rescued data column
- Managed connectors
- Change Data Capture (CDC) and Change Tracking (CT)
- Azure SQL data ingestion
- Handling upserts
- Data lake connector
- JDBC connections
- Azure Data Factory
- ADF ingestion from Data Lake and SQL Database
 
🧪 **Practical Understanding**
 
Built incremental ingestion from files and databases, handling schema changes and upserts.
 
💡 **Key Engineering Insight:** Checkpoints track progress; idempotent writes make retries safe.
 
---
 
## 06. PySpark & Spark SQL Transformations 🔧
 
🎯 **Objective:** Turn raw data into clean, business-ready datasets.
 
📚 **Concepts Covered**
- One Big Table (OBT) architecture
- JSON, CSV and Parquet file formats
- Null handling and duplicate removal
- Filters, Union, Intersect and Except
- Select, Split and withColumn
- Date functions and complex date transformations
- CASE WHEN logic
- Upsert architecture, implementation and incremental upserts
- Bronze to Silver pipelines for Products and Orders
- Gold layer OBT
- Aggregations and Pivot
- PySpark UDFs and Spark SQL
- File connectors
- Unity Catalog scalar and table functions
- DBUTILS
 
🧪 **Practical Understanding**
 
Built Bronze → Silver → Gold transformations for product and order data.
 
💡 **Key Engineering Insight:** Prefer built-in functions over Python UDFs so Spark can optimize the plan.
 
---
 
## 07. Lakeflow Declarative Pipelines (LDP) 🚰
 
🎯 **Objective:** Build declarative, incremental and quality-checked pipelines.
 
📚 **Concepts Covered**
- LDP overview, benefits and core components
- LDP code editor
- Streaming tables and streaming views
- Incremental data processing
- Materialized views and how they are computed
- End-to-end LDP pipeline and data upload
- Bronze mapping tables and Auto Loader tables
- Transformations and OBT with LDP
- Stream-static joins and watermarks
- STAR schema fundamentals
- Slowly Changing Dimensions (SCD)
- Fact table change data
- Data quality checks and `expect_all`
- Append flows and multiple flows
- Parameters, schedules and monitoring
- SQL-first LDP development
- Azure Event Hubs ingestion
- Full refresh and event logs
- Triggered, continuous and real-time modes
 
🧪 **Practical Understanding**
 
Developed pipelines from Bronze to a dimensional model with expectations and change handling.
 
💡 **Key Engineering Insight:** Declare the target datasets and let the pipeline manage dependencies and state.
 
---
 
## 08. Databricks SQL 🗃️
 
🎯 **Objective:** Query, analyze and monitor data with SQL warehouses.
 
📚 **Concepts Covered**
- Databricks SQL overview and SQL editor
- Parameterized queries and alternative formats
- Query snippets
- Scheduled queries
- Query history and query profile
- Query caching
- SQL alerts
- SQL queries vs SQL files
- Standalone streaming tables
- Genie Agent, Genie Code and Genie One
 
🧪 **Practical Understanding**
 
Wrote, scheduled and profiled queries and configured alerts.
 
💡 **Key Engineering Insight:** Read the query profile before changing the query or the warehouse.
 
---
 
## 09. Orchestration with Lakeflow Jobs ⏱️
 
🎯 **Objective:** Automate multi-step data workflows.
 
📚 **Concepts Covered**
- Jobs vs pipelines
- Job overview and notebook orchestration
- Notebook parameters and job parameters
- Task values: setting and getting
- Passing lists and dictionaries
- If-else conditions and for-each loops
- SQL tasks, outputs and inputs
- Orchestrating LDP inside jobs
- Schedules and triggers
- Job compute
- Job health and monitoring
 
🧪 **Practical Understanding**
 
Built parameterized workflows with branching, looping and data passed between tasks.
 
💡 **Key Engineering Insight:** Pipelines define data flow; jobs coordinate the wider workflow.
 
---
 
## 10. Performance Engineering 🚀
 
🎯 **Objective:** Find bottlenecks and tune workloads.
 
📚 **Concepts Covered**
- Caching
- Partitioning
- Z-Ordering and Liquid Clustering
- VACUUM
- Deletion Vectors
- Time Travel
- Spark DAG and Spark UI
- Data skew
- Shuffle and spill
- Performance troubleshooting
 
🧪 **Practical Understanding**
 
Studied execution behaviour and Delta optimization techniques.
 
💡 **Key Engineering Insight:** Measure first, then tune. VACUUM limits how far back you can time travel.
 
---
 
## 11. Security & Governance 🔐
 
🎯 **Objective:** Control who can access what, and trace data use.
 
📚 **Concepts Covered**
- Users and groups
- Access control and Unity Catalog permissions
- Row-Level Security (RLS)
- Column masking
- Attribute-Based Access Control (ABAC)
- Azure Key Vault
- Service principals
- Data lineage
- Data retention
- Delta Sharing
 
🧪 **Practical Understanding**
 
Explored fine-grained access, secret management and secure data sharing.
 
💡 **Key Engineering Insight:** Grant least privilege to groups and never hardcode secrets.
 
---
 
## 12. Monitoring & Cost Optimization 📊
 
🎯 **Objective:** Keep workloads observable and affordable.
 
📚 **Concepts Covered**
- Databricks monitoring
- Azure Monitor
- Azure Log Analytics
- Audit logs
- Performance tracking
- Alerts and dashboards
- Cost optimization
 
🧪 **Practical Understanding**
 
Explored how to track workload health, activity and spend.
 
💡 **Key Engineering Insight:** A production pipeline must be observable and affordable, not only correct.
 
---
 
## 13. DevOps & Deployment 🚢
 
🎯 **Objective:** Version, test and promote code across environments.
 
📚 **Concepts Covered**
- Git folders
- Git and branching
- Databricks CLI
- Databricks Asset Bundles (DAB)
- Azure DevOps
- Deployment workflows
- CI/CD pipelines
- Environment-specific deployments
 
🧪 **Practical Understanding**
 
Studied version control and automated deployment of Databricks projects.
 
💡 **Key Engineering Insight:** Keep one codebase and change only configuration between environments.
 
---
 
# Selected Implementation Patterns 💻
 
**1. Incremental ingestion with Auto Loader**
 
```python
base = "/Volumes/main/bronze/landing"
 
(spark.readStream
    .format("cloudFiles")
    .option("cloudFiles.format", "csv")
    .option("cloudFiles.schemaLocation", f"{base}/_schema/orders")
    .option("header", "true")
    .load(f"{base}/orders")
    .writeStream
    .option("checkpointLocation", f"{base}/_checkpoint/orders")
    .trigger(availableNow=True)
    .toTable("main.bronze.orders"))
```
 
**2. Data quality and SCD Type 2 in LDP**
 
```python
from pyspark import pipelines as dp
from pyspark.sql import functions as F
 
@dp.temporary_view
@dp.expect_or_drop("valid_customer", "customer_id IS NOT NULL")
def customers_clean():
    return spark.readStream.table("main.bronze.customers")
 
dp.create_streaming_table("dim_customers")
 
dp.create_auto_cdc_flow(
    target="dim_customers",
    source="customers_clean",
    keys=["customer_id"],
    sequence_by=F.col("updated_at"),
    stored_as_scd_type=2,
)
```
 
**3. Column masking in Unity Catalog**
 
```sql
CREATE OR REPLACE FUNCTION main.silver.mask_email(email STRING)
RETURN CASE
  WHEN is_account_group_member('pii_readers') THEN email
  ELSE '***'
END;
 
ALTER TABLE main.silver.customers
  ALTER COLUMN email SET MASK main.silver.mask_email;
```
 
---
 
# Engineering & Architecture Understanding 🏛️
 
| Decision | Key Consideration |
|---|---|
| Managed vs External Table | Lifecycle and storage control |
| COPY INTO vs Auto Loader | File volume and schema changes |
| Triggered vs Continuous | Latency vs compute cost |
| Job vs All-Purpose Compute | Automated runs vs interactive work |
| Partitioning vs Liquid Clustering | Cardinality and query patterns |
| OBT vs Star Schema | Query simplicity vs reusable dimensions |
 
---
 
# Performance Troubleshooting 🔍
 
| Observed Problem | Investigation |
|---|---|
| One task runs much longer | Check data skew |
| Heavy shuffle | Filter early and review joins |
| Memory spill | Check partition sizes and memory pressure |
| Slow scans | Check data skipping and layout |
| Too many small files | Compact with OPTIMIZE |
 
---
 
# Learning Outcomes 🎯
 
- Design a Medallion Lakehouse on Azure Databricks.
- Build batch, streaming and CDC pipelines.
- Model data with OBT, star schema and SCD.
- Secure and govern data with Unity Catalog.
- Orchestrate, monitor and optimize workloads.
- Understand CI/CD deployment across environments.
 
---
 
<div align="center">
 
### Designed with intent. Built hands-on. Improved continuously.
 
**Vivek Bhand**
 
⭐ If you find this repository useful, consider giving it a star.
 
</div>
 
