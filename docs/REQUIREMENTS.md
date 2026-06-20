# REQUIREMENTS.md
## Introduction
The lineage-lens project aims to develop a data governance platform that provides automated data validation, data lineage, and data quality monitoring for BI reporting. This document outlines the requirements for the project, including functional, non-functional, constraints, and assumptions.

## Functional Requirements
1. **Data Ingestion**: The system shall be able to ingest data from various sources, including but not limited to, relational databases, NoSQL databases, and cloud storage services.
2. **Data Validation**: The system shall be able to validate data against predefined rules and constraints, including data type, format, and range checks.
3. **Data Lineage**: The system shall be able to track and visualize data lineage, including data origin, transformations, and dependencies.
4. **Data Quality Monitoring**: The system shall be able to monitor data quality in real-time, including data completeness, consistency, and accuracy.
5. **BI Reporting Integration**: The system shall be able to integrate with popular BI reporting tools, including but not limited to, Tableau, Power BI, and QlikView.
6. **User Management**: The system shall have a user management system that allows administrators to create, edit, and delete user accounts, as well as assign roles and permissions.
7. **Alerting and Notification**: The system shall have an alerting and notification system that sends notifications to users when data validation or quality issues are detected.
8. **Data Storage**: The system shall be able to store and manage metadata, including data catalogs, data dictionaries, and data lineage information.

## Non-Functional Requirements
### Performance
1. **Data Ingestion Rate**: The system shall be able to ingest data at a rate of at least 1000 records per second.
2. **Data Processing Time**: The system shall be able to process data in real-time, with a maximum latency of 1 minute.
3. **System Uptime**: The system shall have an uptime of at least 99.9%, with a maximum downtime of 1 hour per month.

### Security
1. **Data Encryption**: The system shall encrypt data at rest and in transit using industry-standard encryption protocols, such as SSL/TLS.
2. **Access Control**: The system shall have role-based access control, with users only able to access data and features that they are authorized to use.
3. **Audit Logging**: The system shall have audit logging capabilities, with all system activity logged and stored for at least 1 year.

### Reliability
1. **System Availability**: The system shall be available 24/7, with a maximum of 1 hour of scheduled downtime per month.
2. **Data Backup and Recovery**: The system shall have automated data backup and recovery capabilities, with data backed up at least daily and recoverable within 2 hours.

## Constraints
1. **Technology Stack**: The system shall be built using a microservices architecture, with services written in Python and using a relational database management system, such as PostgreSQL.
2. **Cloud Deployment**: The system shall be deployed on a cloud platform, such as AWS or GCP.
3. **Budget**: The system shall be developed and deployed within a budget of $500,000.

## Assumptions
1. **Data Quality**: The system assumes that data quality issues are primarily due to errors in data entry, processing, or transmission, rather than intentional tampering or manipulation.
2. **User Adoption**: The system assumes that users will adopt and use the system as intended, with minimal training and support required.
3. **Scalability**: The system assumes that the number of users and data volume will grow at a rate of 20% per year, with the system able to scale to meet this growth.
