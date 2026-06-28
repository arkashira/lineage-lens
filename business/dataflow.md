# Dataflow Architecture
## Overview
The lineage-lens data governance platform is designed to provide automated data validation, data lineage, and data quality monitoring for BI reporting. The following dataflow architecture outlines the system's components and interactions.

## Dataflow Diagram
```markdown
                                      +---------------+
                                      |  External    |
                                      |  Data Sources  |
                                      +---------------+
                                             |
                                             |
                                             v
                                      +---------------+
                                      |  Ingestion    |
                                      |  Layer        |
                                      |  (API Gateway, |
                                      |   Data Ingestion)|
                                      +---------------+
                                             |
                                             |
                                             v
                                      +---------------+
                                      |  Processing/  |
                                      |  Transform Layer|
                                      |  (Data Validation,|
                                      |   Data Lineage,  |
                                      |   Data Quality)  |
                                      +---------------+
                                             |
                                             |
                                             v
                                      +---------------+
                                      |  Storage Tier  |
                                      |  (Data Warehouse,|
                                      |   Metadata Store) |
                                      +---------------+
                                             |
                                             |
                                             v
                                      +---------------+
                                      |  Query/Serving |
                                      |  Layer         |
                                      |  (Query Engine, |
                                      |   Data Visualization)|
                                      +---------------+
                                             |
                                             |
                                             v
                                      +---------------+
                                      |  Egress to User|
                                      |  (Web Application,|
                                      |   API)          |
                                      +---------------+
```

## Components by Tier
* **External Data Sources**
	+ BI reporting tools (e.g., Tableau, Power BI)
	+ Data warehouses (e.g., Amazon Redshift, Google BigQuery)
	+ Cloud storage services (e.g., AWS S3, Google Cloud Storage)
* **Ingestion Layer**
	+ API Gateway (e.g., AWS API Gateway, Google Cloud Endpoints)
	+ Data Ingestion Service (e.g., AWS Kinesis, Google Cloud Dataflow)
	+ Authentication Service (e.g., OAuth, OpenID Connect)
* **Processing/Transform Layer**
	+ Data Validation Service (e.g., Apache Beam, Apache Spark)
	+ Data Lineage Service (e.g., Apache Atlas, Alation)
	+ Data Quality Service (e.g., Apache Airflow, Great Expectations)
* **Storage Tier**
	+ Data Warehouse (e.g., Amazon Redshift, Google BigQuery)
	+ Metadata Store (e.g., Apache Hive, Amazon Glue)
* **Query/Serving Layer**
	+ Query Engine (e.g., Apache Presto, Google BigQuery)
	+ Data Visualization Service (e.g., Tableau, Power BI)
* **Egress to User**
	+ Web Application (e.g., React, Angular)
	+ API (e.g., REST, GraphQL)

## Auth Boundaries
* Authentication Service (Ingestion Layer) handles user authentication and authorization
* API Gateway (Ingestion Layer) enforces API keys and access controls
* Data Warehouse (Storage Tier) and Metadata Store (Storage Tier) have role-based access controls
* Query Engine (Query/Serving Layer) and Data Visualization Service (Query/Serving Layer) have row-level security and access controls
* Web Application (Egress to User) and API (Egress to User) have user authentication and authorization mechanisms