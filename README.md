# Awesome-Data-Security-Governance

# Top Data Security & Governance Ecosystem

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

## SaaS/Hosted Platforms

- **[Microsoft Purview](https://microsoft.com)**  
  Unified data governance, risk, and compliance solution providing automated data discovery, sensitivity labeling, Data Loss Prevention (DLP), insider risk management, and AI governance across hybrid estates.

- **[Varonis Data Security Platform](https://varonis.com)**  
  Autonomous data security and DSPM platform monitoring permissions, user behavior, sensitive file/database access, and AI copilot exposure across cloud drives, SaaS, and warehouses.

- **[Cyera](https://cyera.io)**  
  AI-native Data Security Posture Management (DSPM) platform delivering agentless discovery, deep semantic classification, identity-to-data access graphing, and remediation across multi-cloud environments.

- **[BigID](https://bigid.com)**  
  AI-augmented data intelligence platform specializing in automated PII/PHI sensitive data discovery, classification, DSPM risk scoring, data minimization, and privacy regulation compliance.

- **[Collibra](https://collibra.com)**  
  Enterprise Data Intelligence Cloud uniting data cataloging, regulatory data governance, privacy compliance, business glossaries, data quality, and end-to-end lineage.

- **[Immuta](https://immuta.com)**  
  Cloud data security platform automating attribute-based access control (ABAC), dynamic data masking, and real-time query auditing across Snowflake, Databricks, BigQuery, and Redshift.

- **[Securiti (Data Command Center)](https://securiti.ai)**  
  Unified data security, privacy, governance, and AI posture platform automating DSPM, DSR fulfillment, consent orchestration, and LLM data firewall controls.

- **[OneTrust](https://onetrust.com)**  
  Enterprise Trust Intelligence platform uniting privacy automation, consent management, DSAR fulfillment, AI governance, and third-party risk management.

- **[Alation](https://alation.com)**  
  Enterprise data intelligence and catalog platform pairing behavioral query governance, stewardship workflows, and policy enforcement with self-service data discovery.

- **[Intuit Data Security and Governance (Enterprise FinTech Architecture)](https://intuit.com)**  
  Enterprise-scale financial data protection and governance architecture integrating automated PII/PCI tokenization, attribute-based access policies, lineage tracking, and continuous compliance auditing.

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
