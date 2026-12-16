# Awesome-Data-Security-Governance

## Top Data Security & Governance Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Data Security Posture Management (DSPM), Enterprise Data Governance Catalogs, Fine-Grained Access Control (ABAC/RBAC), PII/Sensitive Data Discovery, Data Lineage & Privacy Compliance*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Data Security & Governance**. These tools continuously discover and classify sensitive PII/PHI/PCI records across structured and unstructured data estates, map end-to-end data lineage and ownership, enforce dynamic masking and attribute-based access policies, and automate regulatory governance across cloud warehouses, data lakes, and AI models.



**Examples** include Intuit Data Security and Governance, Varonis Data Security Platform, BigID, Collibra, OneTrust, Immuta, Cyera, Microsoft Purview, Securiti, and Alation (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for active metadata catalogs & governance (`DataHub`, `OpenMetadata`, `Unity Catalog OSS`, `Apache Atlas`, `Egeria`), fine-grained data authorization & masking (`Apache Ranger`, `Open Policy Agent (OPA)`, `OpenFGA`, `Cerbos`), sensitive data discovery & privacy engineering (`Microsoft Presidio`, `Fides`, `Piicatcher`, `LLM Guard`), and DSPM/CSPM posture & zero-trust data access (`Prowler`, `Steampipe & Powerpipe`, `Teleport`, `OpenBao`) — ideal for CISOs, data governance officers, security architects, and platform engineers building sovereign security and governance stacks.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## Sector Overview & Market Dynamics

The global Data Security Posture Management (DSPM) market is estimated at **$1.7 billion to $3.3 billion in 2026** (projected to exceed $8B–$12B+ by the early 2030s at a 19%–30%+ CAGR), while the adjacent Data Governance market is valued at roughly **$5.38 billion in 2026**. The sector is **moderately concentrated at the top**—dominated by cloud/security giants (Microsoft, Palo Alto Networks, Varonis) and multi-billion-dollar consolidated platforms (Cyera, Collibra, OneTrust, Veeam/Securiti)—alongside a **fragmented long tail** of 25+ specialized vendors targeting niche AI security, shadow data, and multi-cloud access governance use cases.

## SaaS/Hosted Platforms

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



## Open-Source GitHub Projects



- **[DataHub](https://github.com)**  

  Leading modern open-source active metadata platform built on a stream-first architecture supporting real-time column lineage, data contracts, PII classification tags, and business glossaries.



- **[OpenMetadata](https://github.com)**  

  Unified open-source metadata repository, data quality profiler, and governance workspace offering interactive lineage graphs, role-based policies, sensitivity tags, and glossaries.



- **[Apache Ranger](https://github.com)**  

  Industry-standard open-source data security framework providing tag-based access control, row-level filtering, dynamic column masking, and centralized audit logs across lakehouses.



- **[Unity Catalog (Open Source)](https://github.com)**  

  Open, multi-modal catalog for data and AI governing tabular datasets (Delta Lake, Apache Iceberg), unstructured volumes, and AI functions with unified access APIs.



- **[Open Policy Agent (OPA)](https://github.com)**  

  CNCF-graduated general-purpose policy engine enabling declarative, policy-as-code authorization (`Rego`) across data APIs, Trino, Kubernetes, and microservices.



- **[Microsoft Presidio](https://github.com)**  

  Context-aware open-source PII detection and anonymization SDK identifying, redacting, hashing, or masking sensitive entities across structured tables, free text, and images.



- **[Prowler](https://github.com)**  

  Leading open-source Cloud & Data Security Posture Management (CSPM/DSPM) scanner auditing AWS, Azure, GCP, and Kubernetes against CIS, NIST, ISO 27001, PCI-DSS, HIPAA, SOC 2, and GDPR benchmarks.



- **[Fides (Ethyca)](https://github.com)**  

  Open-source privacy engineering platform enabling developers to declare privacy taxonomies as code and automate GDPR/CCPA/DPDP Right-to-Erasure, consent, and DSAR workflows.



- **[OpenFGA](https://github.com)**  

  CNCF-incubating high-performance, fine-grained authorization engine inspired by Google Zanzibar for modeling complex Relationship-Based Access Control (ReBAC) over datasets and files.



- **[Teleport](https://github.com)**  

  Open-source identity-aware access proxy providing Zero Trust, short-lived certificate access, MFA, and full SQL query/session recording for PostgreSQL, MySQL, MongoDB, and Kubernetes.



- **[OpenBao](https://github.com)** & **[HashiCorp Vault](https://github.com)**  

  Open-source secrets management, encryption-as-a-service, and dynamic short-lived database credential engines with hardware KMS auto-unseal and tamper-evident audit logging.



- **[Steampipe & Powerpipe (Turbot)](https://github.com)**  

  Open-source compliance-as-code dashboards and SQL query engine auditing AWS, Azure, GCP, Kubernetes, Snowflake, and GitHub against 50+ security and governance benchmarks.



- **[Apache Atlas](https://github.com)**  

  Mature open-source metadata management and data governance framework providing classification propagation, audit trails, lineage visualization, and Ranger policy integration.



- **[Egeria (LF AI & Data)](https://github.com)**  

  Open-source metadata and governance interoperability standard synchronizing governance classifications, glossaries, and policies automatically across heterogeneous enterprise catalogs.



- **[LLM Guard (Protect AI)](https://github.com)**  

  Open-source security toolkit for AI pipelines featuring real-time PII/secret DLP detection, vault-backed deanonymization, and prompt-injection protection.



- **[Piicatcher (Tokern)](https://github.com)**  

  Open-source sensitive data discovery scanner inspecting relational databases and cloud warehouses to identify and catalog PII/PHI columns automatically.



- **[CISO Assistant (Intuitem)](https://github.com)**  

  Modern open-source Governance, Risk, and Compliance (GRC) platform managing ISO 27001, SOC 2, NIST CSF, GDPR, and DPDP risk registers and control audits.



- **[Cerbos](https://github.com)** & **[Casbin](https://github.com)**  

  Cloud-native open-source authorization engines for expressing and verifying fine-grained ABAC and RBAC access control policies over sensitive data resources.



### Additional Strong Open-Source Options



- **[PostgreSQL Anonymizer](https://gitlab.com)** and **[Greenmask](https://github.com)** for declarative SQL column masking and referentially intact anonymized database exports.

- **[Apache Polaris (Incubating)](https://github.com)** and **[Apache Gravitino](https://github.com)** for vendor-neutral Iceberg REST cataloging, credential vending, and federated metadata governance.

- **[Wazuh](https://github.com)** for unified open-source XDR/SIEM log auditing, File Integrity Monitoring (FIM), and regulatory compliance reporting.

- **[Data Contracts CLI (`datacontract-cli`)](https://github.com)** for defining, linting, and enforcing YAML data contracts covering schema, quality, and PII classification rules.

- Many community **OpenTofu / Terraform Data Security Guardrail Modules** enforcing encryption-at-rest, TLS-only connections, and private VPC endpoints across cloud data stores.
