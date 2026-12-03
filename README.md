# Awesome-Telemetry-Data-Privacy-Security

# Top Telemetry Data Privacy & Security Tools Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on PII Masking & Redaction in Logs/Traces, Telemetry Access Control, Sensitive Data Discovery, Data Vaulting & Observability Governance*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Telemetry Data Privacy & Security**. These tools automatically detect, mask, redact, tokenize, and govern Personally Identifiable Information (PII), secrets, credentials, and regulated data flowing through logs, metrics, distributed traces, and analytics pipelines.

**Examples** include Dynatrace Data Privacy and Security Controls, Immuta, Privacera, Nightfall AI, OneTrust, BigID, Vanta, Drata, Cyral, and Skyflow (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for inline telemetry PII redaction, OpenTelemetry redaction processors, secret scanning in logs, policy-based access control, privacy engineering, and dynamic data masking — ideal for observability engineers, security architects, DevSecOps teams, and privacy leads.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Dynatrace Data Privacy and Security Controls](https://dynatrace.com)**  
  Built-in observability privacy and security governance offering automated PII/secret masking at capture, granular RBAC over logs/traces, and audit logging.

- **[Immuta](https://immuta.com)**  
  Data security and access control platform automating attribute-based access policies (ABAC), dynamic data masking, and continuous privacy monitoring across cloud data stores.

- **[Privacera](https://privacera.com)**  
  Unified data and AI governance platform (built on Apache Ranger) providing automated PII discovery, tag-based masking, and fine-grained access controls.

- **[Nightfall AI](https://nightfall.ai)**  
  Cloud-native Data Loss Prevention (DLP) platform using machine learning to detect and redact PII, PHI, PCI, and secrets across SaaS apps, logs, and APIs.

- **[OneTrust](https://onetrust.com)**  
  Enterprise Trust Intelligence platform uniting privacy compliance, automated sensitive data discovery, consent governance, and risk management.

- **[BigID](https://bigid.com)**  
  AI-driven data intelligence platform for discovering, classifying, and governing sensitive PII/PHI across structured databases, unstructured logs, and cloud pipelines.

- **[Vanta](https://vanta.com)**  
  Automated security and compliance platform continuously monitoring telemetry access controls, encryption settings, and SOC 2 / ISO 27001 / HIPAA compliance.

- **[Drata](https://drata.com)**  
  Continuous security and compliance automation platform validating infrastructure logging, access reviews, and data privacy controls in real time.

- **[Cyral](https://cyral.com)**  
  Stateless data security and governance control plane providing real-time query monitoring, dynamic data masking, and fine-grained policy enforcement.

- **[Skyflow](https://skyflow.com)**  
  Zero-trust data privacy vault isolating, tokenizing, and governing sensitive PII and PCI data so raw identifiers never leak into application logs or analytics.


## Open-Source GitHub Projects

- **[OpenTelemetry Collector (Redaction & Transform Processors)](https://github.com)**  
  Vendor-neutral CNCF telemetry pipeline featuring built-in `redactionprocessor` and OTTL transform rules to strip PII, API keys, and sensitive attributes before export.

- **[Microsoft Presidio](https://github.com)**  
  Open-source context-aware PII detection and anonymization SDK using NLP and regex recognizers to scrub sensitive text from logs, traces, and payloads.

- **[Vector (Remap Language / VRL Redaction)](https://github.com)**  
  High-performance Rust telemetry pipeline enabling inline parsing, hashing, encryption, and redaction of PII and secrets in logs and metrics via VRL.

- **[Fluent Bit (Modify & Lua Privacy Filters)](https://github.com)**  
  Lightweight C-based log and metric forwarder supporting real-time field masking, regex redaction, and secure TLS/mTLS forwarding at the edge.

- **[Gitleaks](https://github.com)**  
  Fast, open-source secret scanning engine widely integrated into CI/CD and log ingestion pipelines to detect leaked API keys, tokens, and credentials.

- **[TruffleHog](https://github.com)**  
  Open-source credential and secret scanner capable of inspecting log files, streams, containers, and repositories for verified leaked secrets.

- **[Open Policy Agent (OPA)](https://github.com)**  
  CNCF general-purpose policy engine enabling declarative Rego policies to enforce fine-grained access control and filtering over telemetry APIs and dashboards.

- **[Apache Ranger](https://github.com)**  
  Centralized open-source security framework providing column-level dynamic masking, row-level filtering, and audit logging across data and log lakes.

- **[Fides](https://github.com)**  
  Open-source privacy engineering platform automating GDPR/CCPA data mapping, privacy-as-code enforcement, and Data Subject Access Requests (DSAR).

- **[OpenMetadata](https://github.com)**  
  Unified open-source metadata and governance catalog featuring automated PII detection, sensitivity tagging, and lineage tracking across telemetry tables.

- **[DataHub](https://github.com)**  
  Extensible open-source metadata platform supporting automated PII classification, compliance tagging, and governance workflows across streaming and batch datasets.

- **[Logstash (Mutate & Fingerprint Filters)](https://github.com)**  
  Open-source telemetry processing pipeline supporting deterministic HMAC hashing (`fingerprint`), field anonymization, and regex scrubbing before indexing.

- **[Benthos / Redpanda Connect](https://github.com)**  
  Declarative stream processor with Bloblang mapping functions to mask, hash, encrypt, or drop sensitive fields inside high-throughput event streams.

- **[OpenBao (Vault Fork)](https://github.com)**  
  Open-source secrets management and encryption-as-a-service platform providing Transit tokenization and key rotation so sensitive values stay out of telemetry.

- **[Infisical](https://github.com)**  
  Open-source secrets management platform helping engineering teams centralize credentials, prevent hardcoded secrets in logs, and audit secret access.

- **[Prowler](https://github.com)**  
  Open-source cloud security posture management (CSPM) tool auditing cloud logging encryption, retention policies, and compliance with GDPR, HIPAA, and SOC 2.

- **[CISO Assistant](https://github.com)**  
  All-in-one open-source GRC platform for managing privacy assessments (DPIA), security controls, and compliance frameworks like ISO 27001 and GDPR.

- **[Graylog (Pipelines & RBAC)](https://github.com)**  
  Centralized open-source log management platform offering processing pipelines for PII redaction alongside role-based access control and audit trails.

- **[OpenSearch (Security Plugin & Field Masking)](https://github.com)**  
  Open-source security plugin providing document-level security, field-level security, field anonymization/masking, and audit logging for observability data.

- **[Trivy](https://github.com)**  
  Comprehensive open-source security scanner detecting exposed secrets, misconfigurations, and compliance violations across infrastructure and telemetry configs.

### Additional Strong Open-Source Options

- **[Philter](https://github.com)** for an open-source natural language PII and PHI redaction engine built specifically for unstructured text and logs.
- **[Scrubadub](https://github.com)** for a clean, extensible Python library removing personally identifiable information from dirty text and log dumps.
- **[Pomerium](https://github.com)** for an identity-aware access proxy securing internal observability UIs (Grafana, Jaeger, Prometheus) with zero-trust policies.
- **[authentik](https://github.com)** for centralized SSO, MFA, and RBAC group enforcement across self-hosted telemetry and security dashboards.
- **[Wazuh](https://github.com)** for open-source security monitoring, file integrity auditing, and compliance reporting across telemetry infrastructure.

**Frameworks for building custom systems**: Combine **OpenTelemetry Collector (`redactionprocessor`) + Vector (VRL)** (inline PII & secret scrubbing), **Microsoft Presidio** (NLP-based sensitive entity redaction), **OpenBao** (tokenization & encryption), and **OpenSearch Security + Pomerium** (field-level masking & zero-trust dashboard access) for a complete open-source Telemetry Data Privacy & Security stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
