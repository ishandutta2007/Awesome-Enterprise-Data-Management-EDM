# Awesome-Enterprise-Data-Management-EDM

# Top Enterprise Data Management (EDM) Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on Master Data Management (MDM), Data Governance & Business Glossaries, Active Metadata Catalogs, Data Quality & Profiling, Entity Resolution & Reference Data Management*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise Data Management (EDM)**. These platforms and frameworks establish a single trusted source of truth across organizational data—governing hierarchical reference data and charts of accounts, deduplicating and merging customer/product golden records (MDM), cataloging metadata and end-to-end lineage, enforcing automated data quality rules, and managing privacy/compliance policies.

**Examples** include Oracle Enterprise Data Management Cloud (EDMCS), Informatica Intelligent Data Management Cloud (IDMC), Collibra, Reltio, Qlik Talend Cloud, Profisee, Semarchy xDM, Ataccama ONE, Stibo Systems STEP, and Alation (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, active metadata catalogs & governance platforms (OpenMetadata, DataHub, Apache Atlas, Amundsen), probabilistic entity resolution & MDM golden-record engines (Splunk/Zingg, Dedupe, Pimcore), data quality & contract validators (Great Expectations, Soda Core, Apache Griffin), and lakehouse governance catalogs (Apache Polaris, Unity Catalog OSS) — ideal for CDOs, data governance leads, data architects, and enterprise data engineers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle Enterprise Data Management Cloud (EDMCS)](https://oracle.com)**  
  Cloud enterprise data governance and reference data management platform managing complex hierarchies, charts of accounts, cost centers, and cross-application metadata synchronization.

- **[Informatica Intelligent Data Management Cloud (IDMC)](https://informatica.com)**  
  Comprehensive cloud data management suite powered by CLAIRE AI uniting Master Data Management (MDM), Data Governance & Catalog, Data Quality, and Cloud Data Integration.

- **[Collibra Data Intelligence Platform](https://collibra.com)**  
  Enterprise data governance, active metadata catalog, data lineage, and data privacy platform providing business glossaries, stewardship workflows, and AI governance policies.

- **[Reltio](https://reltio.com)**  
  Cloud-native, real-time Master Data Management (MDM) SaaS utilizing a graph-enabled architecture to unify customer, product, and supplier golden records in milliseconds.

- **[Qlik Talend Cloud (Data Quality & Governance)](https://qlik.com)**  
  Enterprise data management platform combining automated data quality profiling, Talend Trust Score™, data cataloging, and self-service data preparation.

- **[Profisee](https://profisee.com)**  
  Multi-domain Master Data Management platform tightly integrated with Microsoft Purview and Azure to enforce matching, survivorship, and golden-record governance at scale.

- **[Semarchy xDM](https://semarchy.com)**  
  Intelligent Data Hub and collaborative MDM platform uniting master data governance, reference data management, data quality, and workflow-driven stewardship.

- **[Ataccama ONE](https://ataccama.com)**  
  AI-powered unified data management platform combining automated data quality, Master Data Management, reference data, data catalog, and lineage in a single fabric.

- **[Stibo Systems STEP](https://stibosystems.com)**  
  Enterprise multi-domain Master Data Management and Product Information Management (PIM) platform connecting product, supplier, customer, and location data across global supply chains.

- **[Alation](https://alation.com)**  
  Enterprise data intelligence and active data catalog platform featuring behavioral usage analysis, automated lineage, policy management, and AI-assisted data discovery.

## Open-Source GitHub Projects

- **[OpenMetadata (`open-metadata/OpenMetadata`)](https://github.com)**  
  Flagship unified open-source metadata repository, data catalog, and governance platform featuring end-to-end column-level lineage, business glossaries, data quality profiling, and RBAC policies.

- **[DataHub (`datahub-project/datahub`)](https://github.com)**  
  Extensible, stream-based open-source metadata platform originally created at LinkedIn for enterprise data discovery, federated governance, impact analysis, and schema/domain ownership.

- **[Zingg (`zinggAI/zingg`)](https://github.com)**  
  Scalable open-source Machine Learning entity resolution and record-linkage engine built on Apache Spark for deduplicating, matching, and building Master Data Management (MDM) golden records.

- **[Splink (`moj-analytical-services/splink`)](https://github.com)**  
  Ultra-fast, open-source probabilistic record linkage and entity deduplication library developed by the UK Ministry of Justice capable of linking 100M+ records across DuckDB, Spark, and PostgreSQL.

- **[Pimcore (`pimcore/pimcore`)](https://github.com)**  
  Comprehensive open-source Master Data Management (MDM), Product Information Management (PIM), Digital Asset Management (DAM), and Customer Data Platform (CDP) suite.

- **[Apache Atlas (`apache/atlas`)](https://github.com)**  
  Enterprise-grade open-source metadata management and governance framework providing classification-based security tagging, data lineage, and glossary management for big data ecosystems.

- **[Great Expectations (`great-expectations/great_expectations`)](https://github.com)**  
  Industry-standard open-source data quality and validation framework enabling data stewards and engineers to codify automated schema, completeness, and statistical expectations.

- **[Soda Core (`sodadata/soda-core`)](https://github.com)**  
  Developer-friendly open-source data quality CLI and Python library using human-readable YAML checks (`SodaCL`) to continuously monitor data reliability across warehouses and lakes.

- **[Apache Polaris (`apache/polaris`) & Unity Catalog OSS (`unitycatalog/unitycatalog`)](https://github.com)**  
  Vendor-neutral open-source lakehouse catalogs providing unified multi-engine data governance, RBAC permissions, credential vending, and Iceberg REST APIs.

- **[OpenLineage & Marquez (`MarquezProject/marquez`)](https://github.com)**  
  CNCF open-source metadata standard and lineage server automatically collecting dataset and job provenance from Airflow, Dagster, Spark, dbt, and Flink.

- **[Apache Griffin (`apache/griffin`)](https://github.com)**  
  Open-source big data quality solution built on Apache Spark supporting real-time and batch accuracy, completeness, timeliness, and profiling metrics across enterprise datasets.

- **[Dedupe (`dedupeio/dedupe`)](https://github.com)**  
  Active-learning open-source Python library using machine learning to perform fuzzy matching, deduplication, and entity resolution across messy customer and vendor spreadsheets/databases.

- **[OpenRefine (`OpenRefine/OpenRefine`)](https://github.com)**  
  Power-user open-source workbench for exploring, cleaning, clustering, reconciling against Wikidata/APIs, and transforming messy reference and master datasets.

- **[Amundsen (`amundsen-io/amundsen`)](https://github.com)**  
  Open-source data discovery and metadata engine originally built at Lyft for indexing tables, dashboards, and organizational data ownership with PageRank-style relevance search.

- **[Nessie (`projectnessie/nessie`)](https://github.com)**  
  Open-source transactional catalog for Apache Iceberg bringing Git-like branching, tagging, and atomic multi-table governance to enterprise data lakes.

- **[Microsoft Presidio (`microsoft/presidio`)](https://github.com)**  
  Open-source context-aware PII detection, classification, and anonymization SDK helping data governance teams automatically discover and redact sensitive personal data.

- **[NocoDB (`nocodb/nocodb`) & Directus (`directus/directus`)](https://github.com)**  
  Open-source collaborative database platforms widely deployed by data stewards to manage Reference Data Management (RDM) lookup tables, approval workflows, and audit histories.

- **[Erxes / Akeneo PIM Community Edition (`akeneo/pim-community-dev`)](https://github.com)**  
  Leading open-source Product Information Management (PIM) and product master data platform centralizing product attributes, taxonomies, and multi-channel enrichment.

- **[Egeria (`odpi/egeria`)](https://github.com)**  
  LF AI & Data open-source metadata and governance standard providing open APIs and automated connectors to synchronize metadata and glossaries across heterogeneous enterprise catalogs.

- **[CKAN (`ckan/ckan`)](https://github.com)**  
  World's leading open-source enterprise and government data portal platform for cataloging, governing, versioning, and publishing trusted reference and analytical datasets.

### Additional Strong Open-Source Options
