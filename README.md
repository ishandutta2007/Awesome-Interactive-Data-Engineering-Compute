![Awesome Interactive Data Engineering Compute Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome-Interactive-Data-Engineering-Compute

## ⚡ Top Interactive Data Engineering Compute Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Distributed DataFrame & SQL Engines, Interactive Notebooks, Serverless Compute Clusters, Lakehouse Query Acceleration & Python Cluster Scaling*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Interactive Data Engineering Compute**. These systems empower data engineers and analysts to interactively explore, transform, join, and benchmark gigabyte- to petabyte-scale datasets across object storage (S3, GCS, Azure Blob) and open table formats (Apache Iceberg, Delta Lake, Apache Hudi)—providing sub-second interactive SQL/Python feedback, auto-scaling worker clusters, vectorized execution, and collaborative notebook environments.



**Examples** include Databricks All-Purpose Compute, Snowflake Virtual Warehouses, Google BigQuery, Amazon EMR, Azure Synapse Analytics, Starburst Galaxy, Dremio, Coiled, Modal, and Anyscale (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for distributed compute & dataframe engines (`Apache Spark`, `Ray`, `Dask`, `Polars`, `Ibis`, `Daft`, `Apache DataFusion`), interactive federated & lakehouse SQL engines (`Trino`, `Presto`, `DuckDB`, `ClickHouse`, `Apache Doris`, `StarRocks`, `Apache Kyuubi`), and interactive notebook/workspace environments (`JupyterLab`, `Marimo`, `Apache Zeppelin`, `Livy`) — ideal for data engineers, lakehouse architects, and open-source builders.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [☁️ SaaS/Hosted Platforms](#-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#-disclaimer)

## ☁️ SaaS/Hosted Platforms

### 📊 Sector Overview & Market Dynamics

The interactive data engineering and cloud analytics compute sector is estimated at **$40B–$60B+ annually** (part of the broader $100B+ cloud data platform and analytics market), growing rapidly at 20%+ YoY as enterprises shift toward lakehouse architectures and AI/ML data pipelines. The market is **moderately concentrated (oligopolistic at the top)**—dominated by hyperscalers (AWS, Microsoft, Google) alongside category leaders Databricks and Snowflake—while remaining **moderately fragmented** across specialized serverless Python, Ray, Dask, and federated SQL engines (Modal, Starburst, Dremio, Anyscale, Coiled).

| Product | Company Size (Valuation / Revenue) | Description | Starting Price | Free Tier / Trial Limit |
| :--- | :--- | :--- | :--- | :--- |
| **[Azure Synapse Analytics (Microsoft Fabric)](https://microsoft.com)** | **~$3.1T+ market cap** (~$245B+ annual revenue) | Unified cloud analytics service combining serverless/dedicated SQL pools, Apache Spark compute pools, and interactive notebook pipelines. | From **$0.18/CU-hr** (Fabric F2, ~$262.80/mo) or **$1.20/hr** (Synapse DW100c) / **$5.00/TB** (Serverless SQL) | **60-day free trial** for Microsoft Fabric (F4/F64 capacity + 1 TB OneLake storage); Azure Free Account gives **$200 for 30 days** |
| **[Google BigQuery](https://google.com)** | **~$2.3T+ market cap** (~$350B+ annual revenue) | Serverless, petabyte-scale enterprise data warehouse and interactive analytics engine powered by Dremel execution, BigFrames Python APIs, and BigQuery Studio notebooks. | **$6.25/TiB** of data scanned (on-demand) | **Free forever:** **1 TiB/month** of query processing and **10 GiB/month** of storage |
| **[Amazon EMR (EMR Studio & EMR Serverless)](https://amazon.com)** | **~$2.3T+ market cap** (~$600B+ annual revenue) | Managed big-data compute platform running Apache Spark, Trino, Presto, and Flink across EC2, EKS, and serverless clusters with interactive Jupyter workspaces. | From **$0.05/vCPU-hr** + **$0.005/GB-hr** (EMR Serverless, US East) | **No dedicated free tier** (pay-as-you-go from first second; new AWS accounts get $200/12-month general AWS credits) |
| **[Databricks All-Purpose Compute](https://databricks.com)** | **$236B valuation** ($8B+ ARR run-rate) | Managed, auto-scaling Apache Spark and Photon vectorized compute clusters engineered for collaborative notebook development, ad-hoc SQL/Python exploration, and Unity Catalog governance. | From **$0.55/DBU** (Premium classic) + cloud VM costs | **14-day free trial** with **$400 in free usage credits** (plus permanently free limited Community/Free Edition) |
| **[Snowflake Virtual Warehouses](https://snowflake.com)** | **~$55B–$60B market cap** (~$3.5B+ annual revenue) | Elastic, multi-cluster MPP SQL and Snowpark compute engines providing instant scaling, isolated workload concurrency, and zero-copy data sharing. | From **$2.00/credit** (Standard Edition, AWS US East; 1 credit/hr for X-Small) | **30-day free trial** with **$400 in free usage credits** (no credit card required) |
| **[Modal](https://modal.com)** | **$15.75B valuation** ($1B+ ARR run-rate) | Serverless cloud compute platform allowing Python engineers to run distributed data-engineering jobs, DuckDB/Polars pipelines, and GPU transformations from local scripts with sub-second cold starts. | **$0.0000131/core-sec** (~$0.047/core-hr) + **$0.000164/sec** (T4 GPU, ~$0.59/hr) | **Free forever (Starter):** **$30/month** in free compute credits, 3 seats, 100 concurrent containers, 1 TiB egress |
| **[Starburst Galaxy](https://starburst.io)** | **$3.35B valuation** ($100M+ ARR) | Managed cloud Trino lakehouse query engine delivering high-speed interactive federated SQL across Iceberg, Delta Lake, object storage, and operational databases. | From **$0.50/credit** (Pro tier; $0.75/credit Enterprise) | **Free forever:** **3 forever-free clusters**; plus **30-day Enterprise trial** with **$500 in free compute** |
| **[Dremio Cloud](https://dremio.com)** | **$2B valuation** (~$40M–$65M est. ARR) | Self-service Apache Iceberg lakehouse platform powered by Apache Arrow and Gandiva vectorized query acceleration for sub-second interactive BI and data engineering. | **$0.20/DCU** (~$6.40/hr for XS 32-DCU engine) | **30-day free trial** with **$400 in free credits** (plus free Community/Standard tier with restricted caps) |
| **[Anyscale](https://anyscale.com)** | **$1B valuation** (~$27M–$100M est. ARR) | Managed Ray compute platform built by the creators of Ray for scaling distributed Python data processing (`Ray Data`), ML training, and interactive cluster workspaces. | From **0.0135 AC/hr** (CPU-only) or **0.5682 AC/hr** (T4 GPU) | **$100 in starting credits** for new accounts |
| **[Coiled](https://coiled.io)** | **$26M total funding** (~$1.9M est. ARR) | Cloud compute platform built by the creators of Dask enabling Python data engineers to burst local Pandas, Dask, Polars, and PyTorch workloads onto ephemeral AWS/GCP/Azure clusters. | **$0.05/CPU-hr** (platform fee + cloud VM costs) | **Free forever:** **$25/month** (~**500 CPU-hours/month**) in your own cloud, or **$10/month** (~200 CPU-hours) in Coiled's cloud |



## 🛠️ Open-Source GitHub Projects

Sorted by GitHub stars (descending):

- **[ClickHouse (`ClickHouse/ClickHouse`)](https://github.com/ClickHouse/ClickHouse)** [![GitHub Repo stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  Apache-2.0 ultra-fast open-source column-oriented OLAP database delivering real-time sub-second analytical queries over billions of rows and S3 Parquet data lakes.

- **[Apache Spark (`apache/spark`)](https://github.com/apache/spark)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/spark?style=social&color=white)](https://github.com/apache/spark/stargazers)  
  Apache-2.0 industry-standard unified analytics engine for large-scale data engineering, SQL, streaming, and distributed PySpark/Scala interactive sessions.

- **[Ray & Ray Data (`ray-project/ray`)](https://github.com/ray-project/ray)** [![GitHub Repo stars](https://img.shields.io/github/stars/ray-project/ray?style=social&color=white)](https://github.com/ray-project/ray/stargazers)  
  Apache-2.0 universal distributed Python compute framework scaling multi-node data processing, unstructured/multimodal ETL, and interactive notebook clusters seamlessly.

- **[DuckDB (`duckdb/duckdb`)](https://github.com/duckdb/duckdb)** [![GitHub Repo stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers)  
  MIT-licensed high-performance in-process analytical SQL database engine querying Parquet, Iceberg, JSON, and S3 directly on single-node workstations at blazing speed.

- **[Polars (`pola-rs/polars`)](https://github.com/pola-rs/polars)** [![GitHub Repo stars](https://img.shields.io/github/stars/pola-rs/polars?style=social&color=white)](https://github.com/pola-rs/polars/stargazers)  
  MIT-licensed lightning-fast multi-threaded DataFrame engine written in Rust on Apache Arrow delivering lazy query optimization and streaming out-of-core execution.

- **[Apache Flink (`apache/flink`)](https://github.com/apache/flink)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/flink?style=social&color=white)](https://github.com/apache/flink/stargazers)  
  Apache-2.0 stateful stream and batch processing engine supporting interactive Flink SQL, streaming lakehouse pipelines, and unified compute.

- **[Marimo (`marimo-team/marimo`)](https://github.com/marimo-team/marimo)** [![GitHub Repo stars](https://img.shields.io/github/stars/marimo-team/marimo?style=social&color=white)](https://github.com/marimo-team/marimo/stargazers)  
  Apache-2.0 reactive, reproducible Python notebook stored as pure `.py` files—eliminating hidden state bugs and integrating SQL cells, DuckDB, Polars, and interactive UI widgets.

- **[Apache Arrow (`apache/arrow`)](https://github.com/apache/arrow)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/arrow?style=social&color=white)](https://github.com/apache/arrow/stargazers)  
  Apache-2.0 universal columnar in-memory format and Flight RPC framework powering zero-copy data exchange across modern interactive compute engines.

- **[Presto (`prestodb/presto`)](https://github.com/prestodb/presto)** [![GitHub Repo stars](https://img.shields.io/github/stars/prestodb/presto?style=social&color=white)](https://github.com/prestodb/presto/stargazers)  
  Linux Foundation Apache-2.0 distributed SQL query engine originally created at Meta for interactive ad-hoc analytics over massive data warehouses and data lakes.

- **[Apache Doris (`apache/doris`)](https://github.com/apache/doris)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/doris?style=social&color=white)](https://github.com/apache/doris/stargazers)  
  Apache-2.0 high-concurrency MPP analytical database featuring vectorized execution engines, Cost-Based Optimizers (CBO), and direct Apache Iceberg/Hive lakehouse querying.

- **[JupyterLab & JupyterHub (`jupyterlab/jupyterlab`)](https://github.com/jupyterlab/jupyterlab)** [![GitHub Repo stars](https://img.shields.io/github/stars/jupyterlab/jupyterlab?style=social&color=white)](https://github.com/jupyterlab/jupyterlab/stargazers)  
  BSD-3-Clause foundational interactive computing environment and multi-user Kubernetes hub connecting data engineers to Spark, Ray, Dask, and Trino clusters.

- **[dbt-core (`dbt-labs/dbt-core`)](https://github.com/dbt-labs/dbt-core)** [![GitHub Repo stars](https://img.shields.io/github/stars/dbt-labs/dbt-core?style=social&color=white)](https://github.com/dbt-labs/dbt-core/stargazers)  
  Apache-2.0 SQL/Python data transformation framework enabling modular, version-controlled analytics engineering across DuckDB, Spark, Snowflake, BigQuery, and Trino.

- **[Dask (`dask/dask`)](https://github.com/dask/dask)** [![GitHub Repo stars](https://img.shields.io/github/stars/dask/dask?style=social&color=white)](https://github.com/dask/dask/stargazers)  
  BSD-3-Clause flexible parallel computing library for Python scaling NumPy, Pandas, and Scikit-Learn DataFrames across multi-core laptops and Kubernetes clusters.

- **[Trino (`trinodb/trino`)](https://github.com/trinodb/trino)** [![GitHub Repo stars](https://img.shields.io/github/stars/trinodb/trino?style=social&color=white)](https://github.com/trinodb/trino/stargazers)  
  Apache-2.0 distributed MPP SQL query engine designed for fast interactive analytics across petabyte-scale data lakes (Iceberg, Delta, Hudi) and federated databases.

- **[StarRocks (`StarRocks/starrocks`)](https://github.com/StarRocks/starrocks)** [![GitHub Repo stars](https://img.shields.io/github/stars/StarRocks/starrocks?style=social&color=white)](https://github.com/StarRocks/starrocks/stargazers)  
  Apache-2.0 next-generation sub-second MPP analytical database with vectorized execution and native lakehouse querying over Iceberg, Delta, and Hudi.

- **[Apache DataFusion (`apache/datafusion`)](https://github.com/apache/datafusion)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/datafusion?style=social&color=white)](https://github.com/apache/datafusion/stargazers)  
  Apache-2.0 extensible, vectorized query execution framework written in Rust on Apache Arrow powering modern interactive SQL and DataFrame engines.

- **[Apache Iceberg (`apache/iceberg`)](https://github.com/apache/iceberg)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/iceberg?style=social&color=white)](https://github.com/apache/iceberg/stargazers)  
  Apache-2.0 open table format for huge analytic datasets enabling ACID transactions, time travel, and concurrent interactive queries across Spark, Trino, DuckDB, and Flink.

- **[Delta Lake (`delta-io/delta`)](https://github.com/delta-io/delta)** [![GitHub Repo stars](https://img.shields.io/github/stars/delta-io/delta?style=social&color=white)](https://github.com/delta-io/delta/stargazers)  
  Apache-2.0 open-source storage framework bringing ACID transactions, scalable metadata handling, and unified batch/streaming to data lakes.

- **[Ibis (`ibis-project/ibis`)](https://github.com/ibis-project/ibis)** [![GitHub Repo stars](https://img.shields.io/github/stars/ibis-project/ibis?style=social&color=white)](https://github.com/ibis-project/ibis/stargazers)  
  Apache-2.0 portable Python DataFrame API writing a single expression tree that executes interactively on DuckDB, Polars, Spark, Trino, ClickHouse, BigQuery, and Snowflake.

- **[Apache Zeppelin (`apache/zeppelin`)](https://github.com/apache/zeppelin)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/zeppelin?style=social&color=white)](https://github.com/apache/zeppelin/stargazers)  
  Apache-2.0 web-based multi-language notebook enabling interactive data ingestion, discovery, and visualization across Spark, Flink, JDBC/Trino, and Python interpreters.

- **[Daft (`Eventual-Inc/Daft`)](https://github.com/Eventual-Inc/Daft)** [![GitHub Repo stars](https://img.shields.io/github/stars/Eventual-Inc/Daft?style=social&color=white)](https://github.com/Eventual-Inc/Daft/stargazers)  
  Apache-2.0 distributed Rust + Python DataFrame engine purpose-built for multimodal data engineering (images, PDFs, JSON, embeddings) over Ray and Iceberg/Delta lakes.

- **[Velox (`facebookincubator/velox`)](https://github.com/facebookincubator/velox)** [![GitHub Repo stars](https://img.shields.io/github/stars/facebookincubator/velox?style=social&color=white)](https://github.com/facebookincubator/velox/stargazers)  
  Apache-2.0 C++ vectorized database acceleration library powering native execution in Presto, Spark (via Gluten), and interactive analytical engines.

- **[SQLMesh (`TobikoData/sqlmesh`)](https://github.com/TobikoData/sqlmesh)** [![GitHub Repo stars](https://img.shields.io/github/stars/TobikoData/sqlmesh?style=social&color=white)](https://github.com/TobikoData/sqlmesh/stargazers)  
  Apache-2.0 next-generation data transformation framework providing virtual data environments, column-level lineage, and interactive SQL/Python workflows.

- **[Spark Operator (`kubeflow/spark-operator`)](https://github.com/kubeflow/spark-operator)** [![GitHub Repo stars](https://img.shields.io/github/stars/kubeflow/spark-operator?style=social&color=white)](https://github.com/kubeflow/spark-operator/stargazers)  
  Apache-2.0 Kubernetes operator for managing the lifecycle of Apache Spark applications and interactive Spark Connect clusters natively on K8s.

- **[ChDB (`chdb-io/chdb`)](https://github.com/chdb-io/chdb)** [![GitHub Repo stars](https://img.shields.io/github/stars/chdb-io/chdb?style=social&color=white)](https://github.com/chdb-io/chdb/stargazers)  
  Apache-2.0 in-process ClickHouse SQL engine embedded directly inside Python without running a separate server.

- **[KubeRay (`ray-project/kuberay`)](https://github.com/ray-project/kuberay)** [![GitHub Repo stars](https://img.shields.io/github/stars/ray-project/kuberay?style=social&color=white)](https://github.com/ray-project/kuberay/stargazers)  
  Apache-2.0 Kubernetes operator for provisioning and auto-scaling interactive Ray clusters, Ray Serve, and Ray Data jobs natively on Kubernetes.

- **[Apache Kyuubi (`apache/kyuubi`)](https://github.com/apache/kyuubi)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/kyuubi?style=social&color=white)](https://github.com/apache/kyuubi/stargazers)  
  Apache-2.0 distributed, multi-tenant Thrift JDBC/ODBC gateway providing serverless Spark, Flink, and Trino interactive SQL endpoints for BI and data engineers.

- **[DataFusion Ballista (`apache/datafusion-ballista`)](https://github.com/apache/datafusion-ballista)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/datafusion-ballista?style=social&color=white)](https://github.com/apache/datafusion-ballista/stargazers)  
  Apache-2.0 distributed compute scheduler built on Apache Arrow Flight and DataFusion for scalable Rust-based query execution.

- **[Apache Gluten (`apache/incubator-gluten`)](https://github.com/apache/incubator-gluten)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/incubator-gluten?style=social&color=white)](https://github.com/apache/incubator-gluten/stargazers)  
  Apache-2.0 middle layer offloading Apache Spark SQL execution to native C++ vectorized engines (Velox and ClickHouse) for Photon-like speedups.

- **[Apache Livy (`apache/incubator-livy`)](https://github.com/apache/incubator-livy)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/incubator-livy?style=social&color=white)](https://github.com/apache/incubator-livy/stargazers)  
  Apache-2.0 REST service enabling interactive Spark session submission, remote code execution, and shared RDD/DataFrame contexts from external apps and notebooks.

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Interactive-Data-Engineering-Compute&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Interactive-Data-Engineering-Compute&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Interactive Data Engineering Compute**! 🙏 If you find this curated list helpful:

- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute new tools
- 📢 **Share** it with your data engineering & lakehouse community
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing maintenance and updates!
