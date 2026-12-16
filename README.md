# Awesome-Data-Catalog-Metadata-Explorer

# Top Data Catalog & Metadata Explorer Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Enterprise Data Catalogs, Column-Level Data Lineage, Business Glossaries, Data Discovery & Governance, Open Lakehouse Catalogs & AI Metadata Search*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Data Catalogs & Metadata Explorers**. These tools crawl, index, document, and govern datasets, BI dashboards, ML models, and streaming topics across modern data stacks—providing Google-like data discovery, end-to-end column-level lineage, automated PII classification, business glossaries, and ownership accountability.

**Examples** include Databricks Catalog Explorer (Unity Catalog), Atlan, Alation, Collibra, Secoda, Select Star, CastorDoc (Catalog), Metaphor, Acryl Data (DataHub Cloud), and Monte Carlo (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for full-featured enterprise metadata & data discovery platforms (`DataHub`, `OpenMetadata`, `Amundsen`, `Apache Atlas`, `Magda`), open lakehouse & multi-engine catalogs (`Unity Catalog OSS`, `Apache Polaris`, `Project Nessie`, `Apache Gravitino`), open lineage standards & servers (`OpenLineage`, `Marquez`), and lightweight warehouse & documentation explorers (`dbt Docs`, `Dataedo-style Markdown/YAML catalogs`, `CKAN`) — ideal for data governance leads, analytics engineers, and platform architects building sovereign metadata stacks.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Databricks Catalog Explorer (Unity Catalog)](https://databricks.com)**  
  Unified data and AI governance explorer providing visual schema browsing, automated column-level lineage, fine-grained access controls, and AI-generated table/column descriptions.

- **[Atlan](https://atlan.com)**  
  Active metadata platform and modern data catalog featuring automated lineage, embedded Slack/Teams collaboration, business glossaries, and programmatic metadata governance.

- **[Alation](https://alation.com)**  
  Enterprise data intelligence and catalog platform combining behavioral query popularity scoring, automated data governance, business glossaries, and AI-assisted data discovery.

- **[Collibra](https://collibra.com)**  
  Enterprise Data Intelligence Cloud uniting data cataloging, regulatory data governance, privacy compliance, data quality, and end-to-end lineage across hybrid estates.

- **[Acryl Data (Managed DataHub Cloud)](https://acryldata.io)**  
  Enterprise SaaS offering built atop open-source DataHub featuring real-time column lineage, data contracts, automated anomaly assertions, and AI metadata enrichment.

- **[Secoda](https://secoda.co)**  
  All-in-one AI-powered data discovery, catalog, lineage, and documentation workspace designed for rapid self-service analytics across Snowflake, BigQuery, dbt, and Looker.

- **[Select Star](https://selectstar.com)**  
  Automated data discovery and governance platform analyzing warehouse query logs to map column-level lineage, table popularity, and unused BI dashboard cleanup.

- **[CastorDoc (Catalog by Coalesce)](https://castordoc.com)**  
  Collaborative data catalog and AI analytics assistant automating documentation, lineage visualization, and natural-language data discovery for modern data teams.

- **[Metaphor](https://metaphor.io)**  
  Modern metadata platform bridging technical data engineering pipelines with business context, social knowledge sharing, and automated data governance.

- **[Monte Carlo](https://montecarlodata.com)**  
  Data + AI Observability platform pairing automated freshness/volume/schema anomaly detection with granular field-level lineage and catalog health insights.

## Open-Source GitHub Projects

- **[DataHub](https://github.com)**  
  Leading modern open-source metadata platform built on a stream-first architecture supporting real-time column lineage, data contracts, business glossaries, and 80+ connectors.

- **[OpenMetadata](https://github.com)**  
  Unified open-source metadata repository, data quality profiler, and data collaboration workspace offering interactive lineage graphs, glossary terms, and native data quality tests.

- **[Unity Catalog (Open Source)](https://github.com)**  
  Open, multi-modal catalog for data and AI governing tabular datasets (Delta Lake, Apache Iceberg, UniForm), unstructured files, and AI functions across compute engines.

- **[Apache Polaris (Incubating)](https://github.com)**  
  Vendor-neutral open-source catalog implementation for Apache Iceberg supporting the Iceberg REST Catalog protocol, credential vending, and fine-grained RBAC.

- **[Apache Gravitino](https://github.com)**  
  High-performance, geo-distributed federated metadata lake managing relational, lakehouse (Iceberg/Hudi/Paimon), messaging, and AI/fileset catalogs under one unified namespace.

- **[Amundsen (Linux Foundation)](https://github.com)**  
  Open-source data discovery and metadata engine created at Lyft that indexes tables, dashboards, and users using PageRank-style query popularity scoring.

- **[Apache Atlas](https://github.com)**  
  Mature open-source metadata management and governance framework for Hadoop and enterprise data lakes providing classification tagging, lineage, and Ranger security integration.

- **[OpenLineage](https://github.com)** & **[Marquez](https://github.com)**  
  Open standard and reference metadata server for capturing and visualizing real-time job runs, dataset versions, and column-level lineage across Airflow, Spark, dbt, and Flink.

- **[Project Nessie](https://github.com)**  
  Git-like transactional catalog for Apache Iceberg data lakes enabling teams to branch, tag, merge, and explore historical dataset versions across engines.

- **[Magda](https://github.com)**  
  Federated, open-source data catalog platform designed to crawl, index, enrich, and search disparate organizational data repositories through one unified web UI.

- **[CKAN](https://github.com)**  
  The world's leading open-source data portal and catalog software powering enterprise, government, and research data hubs with rich metadata schemas and REST APIs.

- **[Metacat (Netflix)](https://github.com)**  
  Unified metadata exploration and federated catalog service built by Netflix providing a single API over Hive, Iceberg, S3, Redshift, Snowflake, and relational stores.

- **[dbt Docs (`dbt-core`)](https://github.com)**  
  Built-in static documentation and interactive DAG lineage explorer generating searchable model descriptions, column definitions, and test statuses directly from dbt projects.

- **[Egeria (LF AI & Data)](https://github.com)**  
  Open-source metadata and governance interoperability framework synchronizing metadata automatically across heterogeneous enterprise catalogs, tools, and clouds.

- **[Tokern (DBT / SQL Lineage Explorer)](https://github.com)** & **[SQLLineage](https://github.com)**  
  Open-source SQL parsing and static lineage analysis tools extracting table- and column-level dependencies as well as automated PII column discovery.

- **[Dataedo / SchemaSpy](https://github.com)**  
  Open-source database metadata analyzer generating interactive HTML entity-relationship (ER) diagrams, foreign-key graphs, and schema dictionaries from live SQL databases.

### Additional Strong Open-Source Options

- **[Apache Superset](https://github.com)** and **[Metabase](https://github.com)** with native DataHub/OpenMetadata connectors to surface table certification badges and lineage inside BI tools.
- **[Microsoft Presidio](https://github.com)** for automated PII entity recognition and sensitive column tagging during metadata profiling scans.
- **[Great Expectations](https://github.com)** and **[Soda Core](https://github.com)** for publishing live data quality test badges directly into catalog table views.
- **[Backstage (Spotify)](https://github.com)** for unifying software service catalogs with data product ownership and documentation portals.
- Many community **DataHub / OpenMetadata + Local LLM (Ollama)** scripts for auto-generating business descriptions for undocumented tables and columns.

**Frameworks for building custom systems**: Combine **DataHub** or **OpenMetadata** (enterprise discovery, glossary & UI), **Unity Catalog / Apache Polaris** (technical lakehouse REST catalog), **OpenLineage + Marquez** (automated pipeline lineage), and **dbt Docs + Great Expectations** (data quality badges) for a sovereign Data Catalog & Metadata Explorer stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
