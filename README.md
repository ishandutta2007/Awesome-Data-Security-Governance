<div align="center">
  <img src="assets/banner.svg" alt="Awesome Data Security and Governance - DSPM, ABAC, PII Discovery, and Data Lineage" width="100%" />
</div>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Data-Security-Governance/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Data-Security-Governance/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Data-Security-Governance?style=flat-square&color=gold" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome Data Security & Governance

## 🌐 Top Data Security Posture Management (DSPM) & Enterprise Data Governance Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Data Security Posture Management (DSPM), Enterprise Data Governance Catalogs, Fine-Grained Access Control (ABAC/RBAC/ReBAC), PII/PHI/PCI Sensitive Data Discovery, Data Lineage, AI DLP & Privacy Compliance (GDPR, CCPA, HIPAA, SOC 2, DPDP)*  

**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Data Security & Governance**. These tools continuously discover and classify sensitive PII/PHI/PCI records across structured and unstructured data estates, map end-to-end data lineage and ownership, enforce dynamic masking and attribute-based access policies, and automate regulatory governance across cloud warehouses, data lakes, and AI models.

**SaaS Leaders** include Microsoft Purview, Intuit Data Security and Governance, Cyera, Varonis Data Security Platform, Collibra, OneTrust, Securiti, Alation, BigID, and Immuta.

**Open-source emphasis**: Expanded with major active projects for active metadata catalogs & governance (`OpenMetadata`, `DataHub`, `Unity Catalog OSS`, `Apache Gravitino`, `OpenLineage`, `Apache Atlas`, `Apache Polaris`, `Egeria`), fine-grained data authorization & masking (`Open Policy Agent (OPA)`, `Casbin`, `OpenFGA`, `Cerbos`, `Apache Ranger`, `Greenmask`), sensitive data discovery & privacy engineering (`Microsoft Presidio`, `LLM Guard`, `Data Contracts CLI`, `Fides`, `Piicatcher`), and DSPM/CSPM posture & zero-trust data access (`HashiCorp Vault`, `Teleport`, `Wazuh`, `Prowler`, `OpenBao`, `Steampipe`, `CISO Assistant`) — ideal for CISOs, data governance officers, security architects, and platform engineers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global Data Security Posture Management (DSPM) market is estimated at **$1.7 billion to $3.3 billion in 2026** (projected to exceed $8B–$12B+ by the early 2030s at a 19%–30%+ CAGR), while the adjacent Data Governance market is valued at roughly **$5.38 billion in 2026**. The sector is **moderately concentrated at the top**—dominated by cloud/security giants (Microsoft, Palo Alto Networks, Varonis) and multi-billion-dollar consolidated platforms (Cyera, Collibra, OneTrust, Veeam/Securiti)—alongside a **fragmented long tail** of 25+ specialized vendors targeting niche AI security, shadow data, and multi-cloud access governance use cases.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Company Size (Valuation / Revenue) | Pricing (Starting Tier) | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft Purview](https://microsoft.com)** | Unified data governance, risk, and compliance solution providing automated data discovery, sensitivity labeling, Data Loss Prevention (DLP), insider risk management, and AI governance across hybrid estates. | **$3.15T–$3.21T** market cap (~$331.8B FY26 revenue) | **$12/user/mo** (Purview Suite add-on to M365 E3 at $39/user/mo); **$15/user/mo** (Business Premium add-on); **$60/user/mo** (M365 E5) | **Free Data Governance tier:** up to 1,000 annotated assets (cleaned up after 3 months of inactivity). **Purview Suite trial:** 90 days, 25 licenses (M365 E3 tenants). |
| **[Intuit Data Security and Governance (Enterprise FinTech Architecture)](https://intuit.com)** | Enterprise-scale financial data protection and governance architecture integrating automated PII/PCI tokenization, attribute-based access policies, lineage tracking, and continuous compliance auditing. | **$72B–$74B** market cap (~$21.45B FY26 revenue) | Internal enterprise architecture (not sold as a standalone SaaS; commercial Intuit enterprise suites start via custom annual contracts) | No public free tier or standalone trial (internal FinTech architecture; Intuit developer APIs/sandboxes are free for registered developers). |
| **[Cyera](https://cyera.io)** | AI-native Data Security Posture Management (DSPM) platform delivering agentless discovery, deep semantic classification, identity-to-data access graphing, and remediation across multi-cloud environments. | **$20B** valuation (~$300M–$400M ARR) | Starts at **~$50,000/year** (entry ~25 TB package); median enterprise contract ~$150,000/year | No public self-serve free trial; **guided PoC** scoped by terabytes indexed and connected cloud accounts. |
| **[Varonis Data Security Platform](https://varonis.com)** | Autonomous data security and DSPM platform monitoring permissions, user behavior, sensitive file/database access, and AI copilot exposure across cloud drives, SaaS, and warehouses. | **$5.6B–$5.75B** market cap ($623.5M FY25 / ~$716M TTM revenue) | Starts at **~$50–$95+/user/year** (custom annual enterprise quotes with minimum user thresholds) | No self-serve free trial; **Free Data Risk Assessment** (time-bound, guided scan of a scoped environment like M365 or Salesforce). |
| **[Collibra](https://collibra.com)** | Enterprise Data Intelligence Cloud uniting data cataloging, regulatory data governance, privacy compliance, business glossaries, data quality, and end-to-end lineage. | **$5.25B** valuation ($100M+ ARR) | Starts at **~$170,000/year** (base enterprise platform package; Viewer seats unmetered) | No public free trial or sandbox; **sales-led demo/PoC** (base tiers cap Creator seats at ~20 and restrict non-prod environments). |
| **[OneTrust](https://onetrust.com)** | Enterprise Trust Intelligence platform uniting privacy automation, consent management, DSAR fulfillment, AI governance, and third-party risk management. | **$4.5B** valuation (hundreds of millions ARR) | Starts at **~$10,000/year** minimum (SMB/mid-market $10k–$40k/yr; enterprise $50k–$300k+/yr) | No public free trial or permanent free tier; **sales-gated demo/PoC** only. |
| **[Securiti (Data Command Center)](https://securiti.ai)** | Unified data security, privacy, governance, and AI posture platform automating DSPM, DSR fulfillment, consent orchestration, and LLM data firewall controls. | **$1.725B** acquisition valuation by Veeam (~$100M–$300M+ ARR) | Median enterprise contracts start at **$50,000+/year** (custom module-based quotes) | No public free trial or free tier for Data Command Center; **sales-facilitated PoC** only. |
| **[Alation](https://alation.com)** | Enterprise data intelligence and catalog platform pairing behavioral query governance, stewardship workflows, and policy enforcement with self-service data discovery. | **$1.7B** valuation ($100M+ ARR) | Starts at **~$60,000/year** (baseline enterprise data catalog subscription) | No self-serve free trial; **custom guided PoC/sandbox** scoped by creator seats, connectors, and Alation Consumption Units (ACUs). |
| **[BigID](https://bigid.com)** | AI-augmented data intelligence platform specializing in automated PII/PHI sensitive data discovery, classification, DSPM risk scoring, data minimization, and privacy regulation compliance. | **$1B+** valuation (~$100M ARR) | Starts at **~$25,000/year** (Express tier; mid-to-large enterprise $75,000+/year) | No public free trial or freemium tier; **custom-scoped PoC** capped by data sources, cloud buckets, or data volume. |
| **[Immuta](https://immuta.com)** | Cloud data security platform automating attribute-based access control (ABAC), dynamic data masking, and real-time query auditing across Snowflake, Databricks, BigQuery, and Redshift. | **$1B** valuation (~$23M–$110M est. revenue) | Starts at **~$800–$8,000+/user/year** depending on role tier (Access, Power, Policy Owner) plus connector fees | No permanent free tier; **time-bound free trial / PoC** restricted to non-production nodes and capped connectors/users. |



## 🔓 Open-Source GitHub Projects

- **[HashiCorp Vault](https://github.com/hashicorp/vault)** [![GitHub Repo stars](https://img.shields.io/github/stars/hashicorp/vault?style=social&color=white)](https://github.com/hashicorp/vault/stargazers)  
  Industry-standard secrets management, encryption-as-a-service, and dynamic short-lived database credential engine with hardware KMS auto-unseal and tamper-evident audit logging.

- **[Teleport](https://github.com/gravitational/teleport)** [![GitHub Repo stars](https://img.shields.io/github/stars/gravitational/teleport?style=social&color=white)](https://github.com/gravitational/teleport/stargazers)  
  Open-source identity-aware access proxy providing Zero Trust, short-lived certificate access, MFA, and full SQL query/session recording for PostgreSQL, MySQL, MongoDB, and Kubernetes.

- **[Casbin](https://github.com/casbin/casbin)** [![GitHub Repo stars](https://img.shields.io/github/stars/casbin/casbin?style=social&color=white)](https://github.com/casbin/casbin/stargazers)  
  Powerful and efficient open-source access control library supporting ACL, RBAC, and ABAC models across multiple programming languages.

- **[Wazuh](https://github.com/wazuh/wazuh)** [![GitHub Repo stars](https://img.shields.io/github/stars/wazuh/wazuh?style=social&color=white)](https://github.com/wazuh/wazuh/stargazers)  
  Unified open-source XDR/SIEM platform for log auditing, File Integrity Monitoring (FIM), vulnerability detection, and regulatory compliance reporting.

- **[OpenMetadata](https://github.com/open-metadata/OpenMetadata)** [![GitHub Repo stars](https://img.shields.io/github/stars/open-metadata/OpenMetadata?style=social&color=white)](https://github.com/open-metadata/OpenMetadata/stargazers)  
  Unified open-source metadata repository, data quality profiler, and governance workspace offering interactive lineage graphs, role-based policies, sensitivity tags, and glossaries.

- **[Prowler](https://github.com/prowler-cloud/prowler)** [![GitHub Repo stars](https://img.shields.io/github/stars/prowler-cloud/prowler?style=social&color=white)](https://github.com/prowler-cloud/prowler/stargazers)  
  Leading open-source Cloud & Data Security Posture Management (CSPM/DSPM) scanner auditing AWS, Azure, GCP, and Kubernetes against CIS, NIST, ISO 27001, PCI-DSS, HIPAA, SOC 2, and GDPR benchmarks.

- **[DataHub](https://github.com/datahub-project/datahub)** [![GitHub Repo stars](https://img.shields.io/github/stars/datahub-project/datahub?style=social&color=white)](https://github.com/datahub-project/datahub/stargazers)  
  Leading modern open-source active metadata platform built on a stream-first architecture supporting real-time column lineage, data contracts, PII classification tags, and business glossaries.

- **[Open Policy Agent (OPA)](https://github.com/open-policy-agent/opa)** [![GitHub Repo stars](https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white)](https://github.com/open-policy-agent/opa/stargazers)  
  CNCF-graduated general-purpose policy engine enabling declarative, policy-as-code authorization (`Rego`) across data APIs, Trino, Kubernetes, and microservices.

- **[Microsoft Presidio](https://github.com/microsoft/presidio)** [![GitHub Repo stars](https://img.shields.io/github/stars/microsoft/presidio?style=social&color=white)](https://github.com/microsoft/presidio/stargazers)  
  Context-aware open-source PII detection and anonymization SDK identifying, redacting, hashing, or masking sensitive entities across structured tables, free text, and images.

- **[Great Expectations (GX)](https://github.com/great-expectations/great_expectations)** [![GitHub Repo stars](https://img.shields.io/github/stars/great-expectations/great_expectations?style=social&color=white)](https://github.com/great-expectations/great_expectations/stargazers)  
  Open-source data quality and validation framework ensuring schema integrity, data contracts, and automated compliance assertions across data pipelines.

- **[OpenBao](https://github.com/openbao/openbao)** [![GitHub Repo stars](https://img.shields.io/github/stars/openbao/openbao?style=social&color=white)](https://github.com/openbao/openbao/stargazers)  
  Community-driven open-source fork of Vault providing secrets management, encryption-as-a-service, and dynamic database credentials under an OSI-approved license.

- **[Steampipe (Turbot)](https://github.com/turbot/steampipe)** [![GitHub Repo stars](https://img.shields.io/github/stars/turbot/steampipe?style=social&color=white)](https://github.com/turbot/steampipe/stargazers)  
  Open-source SQL query engine and compliance-as-code platform auditing AWS, Azure, GCP, Kubernetes, Snowflake, and GitHub against 50+ security and governance benchmarks.

- **[SpiceDB (AuthZed)](https://github.com/authzed/spicedb)** [![GitHub Repo stars](https://img.shields.io/github/stars/authzed/spicedb?style=social&color=white)](https://github.com/authzed/spicedb/stargazers)  
  Open-source, Google Zanzibar-inspired database for storing and evaluating fine-grained Relationship-Based Access Control (ReBAC) permissions at scale.

- **[OpenFGA](https://github.com/openfga/openfga)** [![GitHub Repo stars](https://img.shields.io/github/stars/openfga/openfga?style=social&color=white)](https://github.com/openfga/openfga/stargazers)  
  CNCF-incubating high-performance, fine-grained authorization engine inspired by Google Zanzibar for modeling complex Relationship-Based Access Control (ReBAC) over datasets and files.

- **[CISO Assistant (Intuitem)](https://github.com/intuitem/ciso-assistant-community)** [![GitHub Repo stars](https://img.shields.io/github/stars/intuitem/ciso-assistant-community?style=social&color=white)](https://github.com/intuitem/ciso-assistant-community/stargazers)  
  Modern open-source Governance, Risk, and Compliance (GRC) platform managing ISO 27001, SOC 2, NIST CSF, GDPR, and DPDP risk registers and control audits.

- **[Cerbos](https://github.com/cerbos/cerbos)** [![GitHub Repo stars](https://img.shields.io/github/stars/cerbos/cerbos?style=social&color=white)](https://github.com/cerbos/cerbos/stargazers)  
  Cloud-native open-source authorization engine for expressing and verifying fine-grained ABAC and RBAC access control policies over sensitive data resources.

- **[Unity Catalog (Open Source)](https://github.com/unitycatalog/unitycatalog)** [![GitHub Repo stars](https://img.shields.io/github/stars/unitycatalog/unitycatalog?style=social&color=white)](https://github.com/unitycatalog/unitycatalog/stargazers)  
  Open, multi-modal catalog for data and AI governing tabular datasets (Delta Lake, Apache Iceberg), unstructured volumes, and AI functions with unified access APIs.

- **[Apache Gravitino](https://github.com/apache/gravitino)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/gravitino?style=social&color=white)](https://github.com/apache/gravitino/stargazers)  
  High-performance, geo-distributed, and federated metadata lake for managing and governing data and AI assets across multi-cloud catalogs.

- **[LLM Guard (Protect AI)](https://github.com/protectai/llm-guard)** [![GitHub Repo stars](https://img.shields.io/github/stars/protectai/llm-guard?style=social&color=white)](https://github.com/protectai/llm-guard/stargazers)  
  Open-source security toolkit for AI pipelines featuring real-time PII/secret DLP detection, vault-backed deanonymization, and prompt-injection protection.

- **[OpenLineage](https://github.com/OpenLineage/OpenLineage)** [![GitHub Repo stars](https://img.shields.io/github/stars/OpenLineage/OpenLineage?style=social&color=white)](https://github.com/OpenLineage/OpenLineage/stargazers)  
  LF AI & Data open standard for metadata and data lineage collection across Spark, Airflow, dbt, Flink, and Trino.

- **[Apache Atlas](https://github.com/apache/atlas)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/atlas?style=social&color=white)](https://github.com/apache/atlas/stargazers)  
  Mature open-source metadata management and data governance framework providing classification propagation, audit trails, lineage visualization, and Ranger policy integration.

- **[Apache Polaris (Incubating)](https://github.com/apache/polaris)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/polaris?style=social&color=white)](https://github.com/apache/polaris/stargazers)  
  Vendor-neutral, open-source Apache Iceberg REST catalog supporting credential vending and fine-grained multi-engine access governance.

- **[Greenmask](https://github.com/GreenmaskIO/greenmask)** [![GitHub Repo stars](https://img.shields.io/github/stars/GreenmaskIO/greenmask?style=social&color=white)](https://github.com/GreenmaskIO/greenmask/stargazers)  
  Open-source PostgreSQL logical dump/restore tool with declarative, referentially intact PII anonymization and data masking.

- **[Data Contracts CLI (`datacontract-cli`)](https://github.com/datacontract/datacontract-cli)** [![GitHub Repo stars](https://img.shields.io/github/stars/datacontract/datacontract-cli?style=social&color=white)](https://github.com/datacontract/datacontract-cli/stargazers)  
  Open-source CLI for defining, linting, testing, and enforcing YAML data contracts covering schema, quality, and PII classification rules.

- **[Apache Ranger](https://github.com/apache/ranger)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/ranger?style=social&color=white)](https://github.com/apache/ranger/stargazers)  
  Industry-standard open-source data security framework providing tag-based access control, row-level filtering, dynamic column masking, and centralized audit logs across lakehouses.

- **[Egeria (LF AI & Data)](https://github.com/odpi/egeria)** [![GitHub Repo stars](https://img.shields.io/github/stars/odpi/egeria?style=social&color=white)](https://github.com/odpi/egeria/stargazers)  
  Open-source metadata and governance interoperability standard synchronizing governance classifications, glossaries, and policies automatically across heterogeneous enterprise catalogs.

- **[Fides (Ethyca)](https://github.com/ethyca/fides)** [![GitHub Repo stars](https://img.shields.io/github/stars/ethyca/fides?style=social&color=white)](https://github.com/ethyca/fides/stargazers)  
  Open-source privacy engineering platform enabling developers to declare privacy taxonomies as code and automate GDPR/CCPA/DPDP Right-to-Erasure, consent, and DSAR workflows.

- **[Piicatcher (Tokern)](https://github.com/tokern/piicatcher)** [![GitHub Repo stars](https://img.shields.io/github/stars/tokern/piicatcher?style=social&color=white)](https://github.com/tokern/piicatcher/stargazers)  
  Open-source sensitive data discovery scanner inspecting relational databases and cloud warehouses to identify and catalog PII/PHI columns automatically.

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Data-Security-Governance&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Data-Security-Governance&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Data Security & Governance**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository to help others discover it
- 🍴 **Forking** and contributing new tools or updates via Pull Requests
- 📢 **Sharing** it with your security, data engineering, and governance teams
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing maintenance and curation!
