<p align="center">
  <img src="./assets/banner.svg" alt="Awesome Data Catalog & Metadata Explorer Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Data-Catalog-Metadata-Explorer/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🗂️ Awesome Data Catalog & Metadata Explorer

> **The Definitive Curated Directory of Enterprise Data Catalogs, Active Metadata Platforms, Column-Level Data Lineage Tools, Open Lakehouse Catalogs, and AI-Powered Data Discovery Solutions.**

**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source GitHub projects** for **Data Catalogs & Metadata Explorers**. These tools crawl, index, document, and govern datasets, BI dashboards, ML models, and streaming topics across modern data stacks—providing Google-like data discovery, end-to-end column-level lineage, automated PII classification, business glossaries, and ownership accountability.

**Keywords:** `data catalog`, `metadata management`, `data lineage`, `data governance`, `data discovery`, `active metadata`, `open lakehouse catalog`, `Unity Catalog`, `OpenMetadata`, `DataHub`, `OpenLineage`, `business glossary`, `data observability`.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global **Data Catalog & Metadata Management** market is estimated at **$3.7B–$4.4B in 2025–2026** (growing at an **18%–22% CAGR**), driven by multi-cloud adoption, AI/LLM data readiness, and regulatory compliance. The sector is **moderately concentrated at the enterprise top tier**—led by pure-play leaders (Collibra, Alation, Atlan) and cloud hyperscalers (Databricks, Snowflake, Microsoft Purview)—while remaining **semi-fragmented across mid-market and specialized open-source niches** (lineage, lakehouse REST catalogs, and data observability).

---

## ☁️ SaaS / Hosted Platforms

| Product | Description | Starting Pricing | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Databricks Catalog Explorer (Unity Catalog)](https://databricks.com)** | Unified data and AI governance explorer providing visual schema browsing, automated column-level lineage, fine-grained access controls, and AI-generated table/column descriptions. | Included with Premium/Enterprise workspace; compute starts at **$0.07/DBU** (+ cloud infra) | **14-day free trial** with **$400** in platform credits (cloud infra fees still apply); Free Edition available for learning (non-production) | **$190B valuation** ($7B+ ARR) |
| **[Collibra](https://collibra.com)** | Enterprise Data Intelligence Cloud uniting data cataloging, regulatory data governance, privacy compliance, data quality, and end-to-end lineage across hybrid estates. | Starts at **$150,000–$170,000+/year** (custom enterprise quote) | **Guided PoC only** (no public self-serve free trial; sales-led evaluation) | **$5.25B valuation** ($200M–$350M+ est. ARR) |
| **[Alation](https://alation.com)** | Enterprise data intelligence and catalog platform combining behavioral query popularity scoring, automated data governance, business glossaries, and AI-assisted data discovery. | Starts at **$60,000/year** (AWS/Azure Marketplace base; typical enterprise **$198,000+/year**) | **Guided PoC only** (no public self-serve free trial; sales-led pilot) | **$1.7B valuation** ($100M+ ARR) |
| **[Monte Carlo](https://montecarlodata.com)** | Data + AI Observability platform pairing automated freshness/volume/schema anomaly detection with granular field-level lineage and catalog health insights. | Starts at **$50,000/year** (AWS Marketplace baseline; typical **$60,000–$120,000+/year**) | **14–28 day guided PoC** on a designated warehouse subset (no self-serve free tier) | **$1.6B valuation** ($80M+ est. ARR) |
| **[Atlan](https://atlan.com)** | Active metadata platform and modern data catalog featuring automated lineage, embedded Slack/Teams collaboration, business glossaries, and programmatic metadata governance. | Starts at **$6,000–$50,000+/year** (mid-market); **$75,000–$300,000+/year** (enterprise) | **14-day guided trial / PoC** connecting a primary warehouse (via sales or AWS Marketplace) | **$750M valuation** ($10M+ est. ARR) |
| **[Acryl Data (Managed DataHub Cloud)](https://acryldata.io)** | Enterprise SaaS offering built atop open-source DataHub featuring real-time column lineage, data contracts, automated anomaly assertions, and AI metadata enrichment. | Starts at **$75,000/year** (AWS Marketplace *Discover & Govern* for up to 20 MAUs) | **Guided PoC** for Cloud; **free forever** self-hosted open-source DataHub Core (Apache 2.0, unlimited assets/users) | **$65M total funding** ($8.5M–$50M est. ARR) |
| **[CastorDoc (Catalog by Coalesce)](https://castordoc.com)** | Collaborative data catalog and AI analytics assistant automating documentation, lineage visualization, and natural-language data discovery for modern data teams. | Starter edition from **$150/year** (limited team use); custom quotes for Enterprise | **Free Developer tier** (limited team/workspace) + **free trial / PoC sandbox** | **$82M+ parent funding** (Coalesce) |
| **[Secoda](https://secoda.co)** | All-in-one AI-powered data discovery, catalog, lineage, and documentation workspace designed for rapid self-service analytics across Snowflake, BigQuery, dbt, and Looker. | Historical entry from **$50–$99/month**; typical mid-market **~$35,000/year** | **Demo-led evaluation** (self-serve free tier/trial phased out post-Atlassian acquisition) | **$16.3M funding** (~$1.9M est. ARR pre-Atlassian acquisition) |
| **[Select Star](https://selectstar.com)** | Automated data discovery and governance platform analyzing warehouse query logs to map column-level lineage, table popularity, and unused BI dashboard cleanup. | Historical Pro tier from **$270–$300/month** (now integrated into Snowflake Horizon) | **No standalone trial** (public sign-ups discontinued following Snowflake acquisition) | **~$5.3M est. ARR** (pre-Snowflake acquisition) |
| **[Metaphor](https://metaphor.io)** | Modern metadata platform bridging technical data engineering pipelines with business context, social knowledge sharing, and automated data governance. | Custom enterprise B2B / AWS Marketplace private offers | **Sales/consulting demo only** (no public self-serve free trial; embedded in KPMG offerings) | **$10.3M funding** (~$880K est. ARR pre-KPMG acquisition) |

---

## 🛠️ Open-Source GitHub Projects

*Sorted descending by GitHub_Stars.*

- **[Apache Superset](https://github.com/apache/superset)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/superset?style=social&color=white)](https://github.com/apache/superset/stargazers)  
  Modern data exploration and BI visualization platform with native DataHub/OpenMetadata connectors to surface table certification badges and lineage inside dashboards.

- **[Metabase](https://github.com/metabase/metabase)** [![GitHub_Stars](https://img.shields.io/github/stars/metabase/metabase?style=social&color=white)](https://github.com/metabase/metabase/stargazers)  
  Open-source business intelligence and self-service analytics tool that integrates with modern metadata catalogs for table documentation and lineage visibility.

- **[Backstage (Spotify)](https://github.com/backstage/backstage)** [![GitHub_Stars](https://img.shields.io/github/stars/backstage/backstage?style=social&color=white)](https://github.com/backstage/backstage/stargazers)  
  Extensible developer portal and software catalog for unifying service ownership, data product documentation, and metadata plugins.

- **[OpenMetadata](https://github.com/open-metadata/OpenMetadata)** [![GitHub_Stars](https://img.shields.io/github/stars/open-metadata/OpenMetadata?style=social&color=white)](https://github.com/open-metadata/OpenMetadata/stargazers)  
  Unified open-source metadata repository, data quality profiler, and data collaboration workspace offering interactive lineage graphs, glossary terms, and native data quality tests.

- **[dbt Core (dbt Docs)](https://github.com/dbt-labs/dbt-core)** [![GitHub_Stars](https://img.shields.io/github/stars/dbt-labs/dbt-core?style=social&color=white)](https://github.com/dbt-labs/dbt-core/stargazers)  
  Analytics engineering framework that generates lightweight static data catalogs, column-level DAG lineage, and YAML-driven model documentation (`dbt docs`).

- **[DataHub](https://github.com/datahub-project/datahub)** [![GitHub_Stars](https://img.shields.io/github/stars/datahub-project/datahub?style=social&color=white)](https://github.com/datahub-project/datahub/stargazers)  
  Leading modern open-source metadata platform built on a stream-first architecture supporting real-time column lineage, data contracts, business glossaries, and 80+ connectors.

- **[Microsoft Presidio](https://github.com/microsoft/presidio)** [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/presidio?style=social&color=white)](https://github.com/microsoft/presidio/stargazers)  
  Context-aware, pluggable PII detection and anonymization engine used for automated sensitive column tagging during metadata profiling scans.

- **[Great Expectations](https://github.com/great-expectations/great_expectations)** [![GitHub_Stars](https://img.shields.io/github/stars/great-expectations/great_expectations?style=social&color=white)](https://github.com/great-expectations/great_expectations/stargazers)  
  Python-based data quality and validation framework for publishing live data quality test results and expectations directly into catalog table views.

- **[CKAN](https://github.com/ckan/ckan)** [![GitHub_Stars](https://img.shields.io/github/stars/ckan/ckan?style=social&color=white)](https://github.com/ckan/ckan/stargazers)  
  World's leading open-source data portal platform for publishing, cataloging, indexing, and sharing open government and enterprise datasets.

- **[Amundsen (Linux Foundation)](https://github.com/amundsen-io/amundsen)** [![GitHub_Stars](https://img.shields.io/github/stars/amundsen-io/amundsen?style=social&color=white)](https://github.com/amundsen-io/amundsen/stargazers)  
  Open-source data discovery and metadata engine created at Lyft that indexes tables, dashboards, and users using PageRank-style query popularity scoring.

- **[Unity Catalog (Open Source)](https://github.com/unitycatalog/unitycatalog)** [![GitHub_Stars](https://img.shields.io/github/stars/unitycatalog/unitycatalog?style=social&color=white)](https://github.com/unitycatalog/unitycatalog/stargazers)  
  Open, multi-modal catalog for data and AI governing tabular datasets (Delta Lake, Apache Iceberg, UniForm), unstructured files, and AI functions across compute engines.

- **[Apache Gravitino](https://github.com/apache/gravitino)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/gravitino?style=social&color=white)](https://github.com/apache/gravitino/stargazers)  
  High-performance, geo-distributed federated metadata lake managing relational, lakehouse (Iceberg/Hudi/Paimon), messaging, and AI/fileset catalogs under one unified namespace.

- **[OpenLineage](https://github.com/OpenLineage/OpenLineage)** [![GitHub_Stars](https://img.shields.io/github/stars/OpenLineage/OpenLineage?style=social&color=white)](https://github.com/OpenLineage/OpenLineage/stargazers)  
  Open standard and ecosystem for capturing real-time job runs, dataset versions, and column-level lineage across Airflow, Spark, dbt, and Flink.

- **[Soda Core](https://github.com/sodadata/soda-core)** [![GitHub_Stars](https://img.shields.io/github/stars/sodadata/soda-core?style=social&color=white)](https://github.com/sodadata/soda-core/stargazers)  
  Open-source data reliability and SQL-based data quality testing CLI that integrates with metadata catalogs to surface dataset health.

- **[Marquez](https://github.com/MarquezProject/marquez)** [![GitHub_Stars](https://img.shields.io/github/stars/MarquezProject/marquez?style=social&color=white)](https://github.com/MarquezProject/marquez/stargazers)  
  Reference metadata server for OpenLineage, providing a centralized backend and UI for visualizing dataset lineage graphs and job execution history.

- **[Apache Atlas](https://github.com/apache/atlas)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/atlas?style=social&color=white)](https://github.com/apache/atlas/stargazers)  
  Mature open-source metadata management and governance framework for Hadoop and enterprise data lakes providing classification tagging, lineage, and Ranger security integration.

- **[Apache Polaris (Incubating)](https://github.com/apache/polaris)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/polaris?style=social&color=white)](https://github.com/apache/polaris/stargazers)  
  Vendor-neutral open-source catalog implementation for Apache Iceberg supporting the Iceberg REST Catalog protocol, credential vending, and fine-grained RBAC.

- **[Project Nessie](https://github.com/projectnessie/nessie)** [![GitHub_Stars](https://img.shields.io/github/stars/projectnessie/nessie?style=social&color=white)](https://github.com/projectnessie/nessie/stargazers)  
  Transactional data lakehouse catalog bringing Git-like branching, tagging, and atomic multi-table commits to Apache Iceberg.

- **[Magda](https://github.com/magda-io/magda)** [![GitHub_Stars](https://img.shields.io/github/stars/magda-io/magda?style=social&color=white)](https://github.com/magda-io/magda/stargazers)  
  Federated, open-source data catalog system designed to crawl, index, and search metadata across disparate organizational data silos.

> 💡 **Frameworks for building custom systems**: Combine **DataHub** or **OpenMetadata** (enterprise discovery, glossary & UI), **Unity Catalog / Apache Polaris** (technical lakehouse REST catalog), **OpenLineage + Marquez** (automated pipeline lineage), and **dbt Core + Great Expectations** (data quality badges) for a sovereign Data Catalog & Metadata Explorer stack.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

⭐ Star the repo if you find it useful!

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Data-Catalog-Metadata-Explorer&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Data-Catalog-Metadata-Explorer&type=date&legend=top-left)

---

## 💖 Support

Thank you for visiting and supporting **Awesome Data Catalog & Metadata Explorer**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your data engineering & governance community

[![Buy Me A Coffee / Sponsor](https://img.shields.io/badge/Sponsor-Buy%20Me%20a%20Coffee-ff69b4?style=for-the-badge&logo=github-sponsors)](https://github.com/sponsors/ishandutta2007)

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
