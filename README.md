# Awesome-Interactive-Data-Engineering-Compute

# Top Interactive Data Engineering Compute Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Distributed DataFrame & SQL Engines, Interactive Notebooks, Serverless Compute Clusters, Lakehouse Query Acceleration & Python Cluster Scaling*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Interactive Data Engineering Compute**. These systems empower data engineers and analysts to interactively explore, transform, join, and benchmark gigabyte- to petabyte-scale datasets across object storage (S3, GCS, Azure Blob) and open table formats (Apache Iceberg, Delta Lake, Apache Hudi)—providing sub-second interactive SQL/Python feedback, auto-scaling worker clusters, vectorized execution, and collaborative notebook environments.

**Examples** include Databricks All-Purpose Compute, Snowflake Virtual Warehouses, Google BigQuery, Amazon EMR, Azure Synapse Analytics, Starburst Galaxy, Dremio, Coiled, Modal, and Anyscale (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for distributed compute & dataframe engines (`Apache Spark`, `Ray`, `Dask`, `Polars`, `Ibis`, `Daft`, `Apache DataFusion`), interactive federated & lakehouse SQL engines (`Trino`, `Presto`, `DuckDB`, `ClickHouse`, `Apache Doris`, `StarRocks`, `Apache Kyuubi`), and interactive notebook/workspace environments (`JupyterLab`, `Marimo`, `Apache Zeppelin`, `Livy`) — ideal for data engineers, lakehouse architects, and open-source builders.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Databricks All-Purpose Compute](https://databricks.com)**  
  Managed, auto-scaling Apache Spark and Photon vectorized compute clusters engineered for collaborative notebook development, ad-hoc SQL/Python exploration, and Unity Catalog governance.

- **[Snowflake Virtual Warehouses](https://snowflake.com)**  
  Elastic, multi-cluster MPP SQL and Snowpark compute engines providing instant scaling, isolated workload concurrency, and zero-copy data sharing.

- **[Google BigQuery](https://google.com)**  
  Serverless, petabyte-scale enterprise data warehouse and interactive analytics engine powered by Dremel execution, BigFrames Python APIs, and BigQuery Studio notebooks.

- **[Amazon EMR (EMR Studio & EMR Serverless)](https://amazon.com)**  
  Managed big-data compute platform running Apache Spark, Trino, Presto, and Flink across EC2, EKS, and serverless clusters with interactive Jupyter workspaces.

- **[Azure Synapse Analytics (Microsoft Fabric)](https://microsoft.com)**  
  Unified cloud analytics service combining serverless/dedicated SQL pools, Apache Spark compute pools, and interactive notebook pipelines.

- **[Starburst Galaxy](https://starburst.io)**  
  Managed cloud Trino lakehouse query engine delivering high-speed interactive federated SQL across Iceberg, Delta Lake, object storage, and operational databases.

- **[Dremio Cloud](https://dremio.com)**  
  Self-service Apache Iceberg lakehouse platform powered by Apache Arrow and Gandiva vectorized query acceleration for sub-second interactive BI and data engineering.

- **[Coiled](https://coiled.io)**  
  Cloud compute platform built by the creators of Dask enabling Python data engineers to burst local Pandas, Dask, Polars, and PyTorch workloads onto ephemeral AWS/GCP/Azure clusters.

- **[Modal](https://modal.com)**  
  Serverless cloud compute platform allowing Python engineers to run distributed data-engineering jobs, DuckDB/Polars pipelines, and GPU transformations from local scripts with sub-second cold starts.

- **[Anyscale](https://anyscale.com)**  
  Managed Ray compute platform built by the creators of Ray for scaling distributed Python data processing (`Ray Data`), ML training, and interactive cluster workspaces.

## Open-Source GitHub Projects

- **[Apache Spark (`apache/spark`)](https://github.com)**  
  Apache-2.0 industry-standard unified analytics engine for large-scale data engineering, SQL, streaming, and distributed PySpark/Scala interactive sessions.

- **[Trino (`trinodb/trino`)](https://github.com)**  
  Apache-2.0 distributed MPP SQL query engine designed for fast interactive analytics across petabyte-scale data lakes (Iceberg, Delta, Hudi) and federated databases.

- **[DuckDB (`duckdb/duckdb`)](https://github.com)**  
  MIT-licensed high-performance in-process analytical SQL database engine querying Parquet, Iceberg, JSON, and S3 directly on single-node workstations at blazing speed.

- **[Ray & Ray Data (`ray-project/ray`)](https://github.com)**  
  Apache-2.0 universal distributed Python compute framework scaling multi-node data processing, unstructured/multimodal ETL, and interactive notebook clusters seamlessly.

- **[Dask (`dask/dask`)](https://github.com)**  
  BSD-3-Clause flexible parallel computing library for Python scaling NumPy, Pandas, and Scikit-Learn DataFrames across multi-core laptops and Kubernetes clusters.

- **[Polars (`pola-rs/polars`)](https://github.com)**  
  MIT-licensed lightning-fast multi-threaded DataFrame engine written in Rust on Apache Arrow delivering lazy query optimization and streaming out-of-core execution.

- **[Daft (`Eventual-Inc/Daft`)](https://github.com)**  
  Apache-2.0 distributed Rust + Python DataFrame engine purpose-built for multimodal data engineering (images, PDFs, JSON, embeddings) over Ray and Iceberg/Delta lakes.

- **[Apache DataFusion (`apache/datafusion`)](https://github.com)**  
  Apache-2.0 extensible, vectorized query execution framework written in Rust on Apache Arrow powering modern interactive SQL and DataFrame engines.

- **[Ibis (`ibis-project/ibis`)](https://github.com)**  
  Apache-2.0 portable Python DataFrame API writing a single expression tree that executes interactively on DuckDB, Polars, Spark, Trino, ClickHouse, BigQuery, and Snowflake.

- **[ClickHouse (`ClickHouse/ClickHouse`)](https://github.com)**  
  Apache-2.0 ultra-fast open-source column-oriented OLAP database delivering real-time sub-second analytical queries over billions of rows and S3 Parquet data lakes.

- **[Apache Doris (`apache/doris`) & StarRocks (`StarRocks/starrocks`)](https://github.com)**  
  Apache-2.0 high-concurrency MPP analytical databases featuring vectorized execution engines, Cost-Based Optimizers (CBO), and direct Apache Iceberg/Hive lakehouse querying.

- **[Presto (`prestodb/presto`)](https://github.com)**  
  Linux Foundation Apache-2.0 distributed SQL query engine originally created at Meta for interactive ad-hoc analytics over massive data warehouses and data lakes.

- **[Apache Kyuubi (`apache/kyuubi`)](https://github.com)**  
  Apache-2.0 distributed, multi-tenant Thrift JDBC/ODBC gateway providing serverless Spark, Flink, and Trino interactive SQL endpoints for BI and data engineers.

- **[Marimo (`marimo-team/marimo`)](https://github.com)**  
  Apache-2.0 reactive, reproducible Python notebook stored as pure `.py` files—eliminating hidden state bugs and integrating SQL cells, DuckDB, Polars, and interactive UI widgets.

- **[JupyterLab & JupyterHub (`jupyterlab/jupyterlab`)](https://github.com)**  
  BSD-3-Clause foundational interactive computing environment and multi-user Kubernetes hub connecting data engineers to Spark, Ray, Dask, and Trino clusters.

- **[Apache Zeppelin (`apache/zeppelin`)](https://github.com)**  
  Apache-2.0 web-based multi-language notebook enabling interactive data ingestion, discovery, and visualization across Spark, Flink, JDBC/Trino, and Python interpreters.

- **[Apache Livy (`apache/incubator-livy`)](https://github.com)**  
  Apache-2.0 REST service enabling interactive Spark session submission, remote code execution, and shared RDD/DataFrame contexts from external apps and notebooks.

### Additional Strong Open-Source Options

- **[Apache Gluten (`apache/incubator-gluten`)](https://github.com)** for offloading Apache Spark SQL execution to native C++ vectorized engines (Velox and ClickHouse) for Databricks Photon-like speedups.
- **[ChDB (`chdb-io/chdb`)](https://github.com)** for an Apache-2.0 in-process ClickHouse SQL engine embedded directly inside Python without running a separate server.
- **[KubeRay (`ray-project/kuberay`)](https://github.com)** and **[Spark Operator (`kubeflow/spark-operator`)](https://github.com)** for provisioning auto-scaling interactive Ray and Spark clusters natively on Kubernetes.
- **[Apache Arrow & Ballista (`apache/datafusion-ballista`)](https://github.com)** for distributed Rust compute scheduling built on Apache Arrow Flight and DataFusion.
- **[SQLMesh (`TobikoData/sqlmesh`)](https://github.com)** and **[dbt-core (`dbt-labs/dbt-core`)](https://github.com)** for interactive, environment-isolated SQL/Python data transformation workflows across DuckDB, Spark, and Trino.
