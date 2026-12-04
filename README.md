<p align="center">
  <img src="assets/banner.svg" alt="Awesome Telemetry Data Privacy & Security Banner" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Telemetry-Data-Privacy-Security/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome-Telemetry-Data-Privacy-Security

## 🔐 Top Telemetry Data Privacy & Security Tools Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on PII Masking & Redaction in Logs/Traces, Telemetry Access Control, Sensitive Data Discovery, Data Vaulting & Observability Governance*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Telemetry Data Privacy & Security**. These tools automatically detect, mask, redact, tokenize, and govern Personally Identifiable Information (PII), secrets, credentials, and regulated data flowing through logs, metrics, distributed traces, and analytics pipelines.



**Examples** include Dynatrace Data Privacy and Security Controls, Immuta, Privacera, Nightfall AI, OneTrust, BigID, Vanta, Drata, Cyral, and Skyflow (the category leaders).



**Open-source emphasis**: This section is heavily expanded with every major active project for inline telemetry PII redaction, OpenTelemetry redaction processors, secret scanning in logs, policy-based access control, privacy engineering, and dynamic data masking — ideal for observability engineers, security architects, DevSecOps teams, and privacy leads.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📋 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)

- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)

- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)

- [🤝 How to Contribute](#-how-to-contribute)

- [⭐ Star History](#-star-history)

- [💖 Support](#-support)

- [⚠️ Disclaimer](#️-disclaimer)



## 📊 Sector Overview & Market Dynamics

The telemetry data privacy and security sector sits at the intersection of **Data Security ($17B–$33B in 2026)**, **Privacy Management Software ($6.6B–$7.5B in 2026)**, and **Security Analytics ($24B+ in 2026)**. The market is **moderately concentrated at the overarching platform and cloud layer** (led by major cloud providers, SIEM/observability giants, and privacy monoliths like OneTrust), while remaining **highly fragmented at the specialized tooling, pipeline-masking, and open-source layer**.



## ☁️ SaaS/Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Dynatrace Data Privacy and Security Controls](https://dynatrace.com)** | Built-in observability privacy and security governance offering automated PII/secret masking at capture, granular RBAC over logs/traces, and audit logging. | **$7/mo per host** (Foundation) or **$29/mo per host** (Infra); Logs & Traces ingest ~$0.20/GiB | **15-day free trial** (unlimited seats; no permanent free tier; converts to paid DPS contract) | **$12B–$14B** market cap (NYSE: DT); **$2B+ ARR** |
| **[OneTrust](https://onetrust.com)** | Enterprise Trust Intelligence platform uniting privacy compliance, automated sensitive data discovery, consent governance, and risk management. | **~$10,000/year** (entry floor; mid-tier/enterprise $20,000–$100,000+/yr) | **No self-serve free trial** (0 days; sales-guided demo & procurement evaluation only) | **$4.5B** valuation (Series D; $5.3B peak) |
| **[Vanta](https://vanta.com)** | Automated security and compliance platform continuously monitoring telemetry access controls, encryption settings, and SOC 2 / ISO 27001 / HIPAA compliance. | **$7,500–$12,000/year** (Essentials, <50 employees; median ~$20,000–$21,000/yr) | **No self-serve free trial** (0 days; sales-guided demo only; lower tiers cap AI questionnaires at 25/yr) | **$4.15B** valuation (Series D); **$300M+ ARR** |
| **[Drata](https://drata.com)** | Continuous security and compliance automation platform validating infrastructure logging, access reviews, and data privacy controls in real time. | **$7,500–$10,000/year** (Foundation tier, up to 50 employees, 1 framework; median ~$24,600/yr) | **No self-serve free trial** (0 days; sales-guided demo only; base plan limited to 1 framework) | **$2.0B** valuation (Series C); **~$100M ARR** |
| **[BigID](https://bigid.com)** | AI-driven data intelligence platform for discovering, classifying, and governing sensitive PII/PHI across structured databases, unstructured logs, and cloud pipelines. | **$25,000–$35,000/year** (entry-level scope; enterprise $75,000–$100,000+/yr) | **No self-serve free trial** (0 days; sales-coordinated PoC / guided risk assessment only) | **$1.0B** valuation (Series E); **~$100M–$108M ARR** |
| **[Immuta](https://immuta.com)** | Data security and access control platform automating attribute-based access policies (ABAC), dynamic data masking, and continuous privacy monitoring across cloud data stores. | **~£1,000–£8,000/user/year** (G-Cloud / enterprise tiers; several thousand $/mo) | **No self-serve free trial** (0 days; request-based PoC scoped to 1 sandbox data source & limited users) | **$1.0B** valuation (Series D/E); **~$25M–$115M+ ARR** (est.) |
| **[Skyflow](https://skyflow.com)** | Zero-trust data privacy vault isolating, tokenizing, and governing sensitive PII and PCI data so raw identifiers never leak into application logs or analytics. | **~$195,000/year** (typical production contract; priced by protected data subjects/tokens) | **No self-serve free trial** (0 days; enterprise PoC via sales or cloud marketplaces only) | **~$100M–$250M** valuation (est.); **~$20M–$25M ARR** (est.) |
| **[Privacera](https://privacera.com)** | Unified data and AI governance platform (built on Apache Ranger) providing automated PII discovery, tag-based masking, and fine-grained access controls. | **~$2,000+/month** (est. via cloud marketplace private offers; custom enterprise quotes) | **30-day free trial** (PrivaceraCloud via AWS Marketplace; limited to trial data sources/policies) | **~$20M+** annual revenue (est.); **$50M+ Series B** |
| **[Nightfall AI](https://nightfall.ai)** | Cloud-native Data Loss Prevention (DLP) platform using machine learning to detect and redact PII, PHI, PCI, and secrets across SaaS apps, logs, and APIs. | **~$4.00/feature/month** (or $20,000–$60,000/yr for 100–300 users; 150 GB+ data packs) | **Free Developer Plan** (forever free, capped at **3 GB/month** uncompressed data scanning; enterprise via demo/pilot) | **~$25M–$35M+ ARR** (est.); **$60M+ funding** |
| **[Cyral](https://cyral.com)** | Stateless data security and governance control plane providing real-time query monitoring, dynamic data masking, and fine-grained policy enforcement. | **$50/identity/month** (est. entry-level; enterprise custom-quoted) | **Free forever introductory tier** (for limited user/endpoint setups) & cloud marketplace trial demos | **$25M** acquisition by Varonis; **~$3.3M+** est. revenue |





## 🛠️ Open-Source GitHub Projects

- **[HashiCorp Vault](https://github.com/hashicorp/vault)** [![GitHub Repo stars](https://img.shields.io/github/stars/hashicorp/vault?style=social&color=white)](https://github.com/hashicorp/vault/stargazers)  
  Secrets management, dynamic credentials, and Transit encryption-as-a-service platform keeping sensitive tokens and keys out of application telemetry.

- **[Trivy](https://github.com/aquasecurity/trivy)** [![GitHub Repo stars](https://img.shields.io/github/stars/aquasecurity/trivy?style=social&color=white)](https://github.com/aquasecurity/trivy/stargazers)  
  Comprehensive open-source security scanner detecting exposed secrets, misconfigurations, and compliance violations across infrastructure and telemetry configs.

- **[Gitleaks](https://github.com/gitleaks/gitleaks)** [![GitHub Repo stars](https://img.shields.io/github/stars/gitleaks/gitleaks?style=social&color=white)](https://github.com/gitleaks/gitleaks/stargazers)  
  Fast, open-source secret scanning engine widely integrated into CI/CD and log ingestion pipelines to detect leaked API keys, tokens, and credentials.

- **[TruffleHog](https://github.com/trufflesecurity/trufflehog)** [![GitHub Repo stars](https://img.shields.io/github/stars/trufflesecurity/trufflehog?style=social&color=white)](https://github.com/trufflesecurity/trufflehog/stargazers)  
  Open-source credential and secret scanner capable of inspecting log files, streams, containers, and repositories for verified leaked secrets.

- **[Vector (Remap Language / VRL Redaction)](https://github.com/vectordotdev/vector)** [![GitHub Repo stars](https://img.shields.io/github/stars/vectordotdev/vector?style=social&color=white)](https://github.com/vectordotdev/vector/stargazers)  
  High-performance Rust telemetry pipeline enabling inline parsing, hashing, encryption, and redaction of PII and secrets in logs and metrics via VRL.

- **[Infisical](https://github.com/Infisical/infisical)** [![GitHub Repo stars](https://img.shields.io/github/stars/Infisical/infisical?style=social&color=white)](https://github.com/Infisical/infisical/stargazers)  
  Open-source secrets management platform helping engineering teams centralize credentials, prevent hardcoded secrets in logs, and audit secret access.

- **[SOPS (Secrets OPerationS)](https://github.com/getsops/sops)** [![GitHub Repo stars](https://img.shields.io/github/stars/getsops/sops?style=social&color=white)](https://github.com/getsops/sops/stargazers)  
  Open-source encrypted file editor supporting YAML, JSON, ENV, and INI formats to keep telemetry collector configs and credentials encrypted at rest.

- **[authentik](https://github.com/goauthentik/authentik)** [![GitHub Repo stars](https://img.shields.io/github/stars/goauthentik/authentik?style=social&color=white)](https://github.com/goauthentik/authentik/stargazers)  
  Centralized SSO, MFA, and RBAC group enforcement across self-hosted telemetry and security dashboards.

- **[Logstash (Mutate & Fingerprint Filters)](https://github.com/elastic/logstash)** [![GitHub Repo stars](https://img.shields.io/github/stars/elastic/logstash?style=social&color=white)](https://github.com/elastic/logstash/stargazers)  
  Open-source telemetry processing pipeline supporting deterministic HMAC hashing (`fingerprint`), field anonymization, and regex scrubbing before indexing.

- **[Wazuh](https://github.com/wazuh/wazuh)** [![GitHub Repo stars](https://img.shields.io/github/stars/wazuh/wazuh?style=social&color=white)](https://github.com/wazuh/wazuh/stargazers)  
  Open-source security monitoring, file integrity auditing, and compliance reporting across telemetry infrastructure.

- **[Prowler](https://github.com/prowler-cloud/prowler)** [![GitHub Repo stars](https://img.shields.io/github/stars/prowler-cloud/prowler?style=social&color=white)](https://github.com/prowler-cloud/prowler/stargazers)  
  Open-source cloud security posture management (CSPM) tool auditing cloud logging encryption, retention policies, and compliance with GDPR, HIPAA, and SOC 2.

- **[Open Policy Agent (OPA)](https://github.com/open-policy-agent/opa)** [![GitHub Repo stars](https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white)](https://github.com/open-policy-agent/opa/stargazers)  
  CNCF general-purpose policy engine enabling declarative Rego policies to enforce fine-grained access control and filtering over telemetry APIs and dashboards.

- **[DataHub](https://github.com/datahub-project/datahub)** [![GitHub Repo stars](https://img.shields.io/github/stars/datahub-project/datahub?style=social&color=white)](https://github.com/datahub-project/datahub/stargazers)  
  Extensible open-source metadata platform supporting automated PII classification, compliance tagging, and governance workflows across streaming and batch datasets.

- **[OpenSearch (Security Plugin & Field Masking)](https://github.com/opensearch-project/OpenSearch)** [![GitHub Repo stars](https://img.shields.io/github/stars/opensearch-project/OpenSearch?style=social&color=white)](https://github.com/opensearch-project/OpenSearch/stargazers)  
  Open-source search and observability suite providing document-level security, field-level security, field anonymization/masking, and audit logging.

- **[Redpanda Connect (formerly Benthos)](https://github.com/redpanda-data/connect)** [![GitHub Repo stars](https://img.shields.io/github/stars/redpanda-data/connect?style=social&color=white)](https://github.com/redpanda-data/connect/stargazers)  
  Declarative stream processor with Bloblang mapping functions to mask, hash, encrypt, or drop sensitive fields inside high-throughput event streams.

- **[Graylog (Pipelines & RBAC)](https://github.com/Graylog2/graylog2-server)** [![GitHub Repo stars](https://img.shields.io/github/stars/Graylog2/graylog2-server?style=social&color=white)](https://github.com/Graylog2/graylog2-server/stargazers)  
  Centralized open-source log management platform offering processing pipelines for PII redaction alongside role-based access control and audit trails.

- **[Fluent Bit (Modify & Lua Privacy Filters)](https://github.com/fluent/fluent-bit)** [![GitHub Repo stars](https://img.shields.io/github/stars/fluent/fluent-bit?style=social&color=white)](https://github.com/fluent/fluent-bit/stargazers)  
  Lightweight C-based log and metric forwarder supporting real-time field masking, regex redaction, and secure TLS/mTLS forwarding at the edge.

- **[OpenMetadata](https://github.com/open-metadata/OpenMetadata)** [![GitHub Repo stars](https://img.shields.io/github/stars/open-metadata/OpenMetadata?style=social&color=white)](https://github.com/open-metadata/OpenMetadata/stargazers)  
  Unified open-source metadata and governance catalog featuring automated PII detection, sensitivity tagging, and lineage tracking across telemetry tables.

- **[Microsoft Presidio](https://github.com/microsoft/presidio)** [![GitHub Repo stars](https://img.shields.io/github/stars/microsoft/presidio?style=social&color=white)](https://github.com/microsoft/presidio/stargazers)  
  Open-source context-aware PII detection and anonymization SDK using NLP and regex recognizers to scrub sensitive text from logs, traces, and payloads.

- **[Sigstore Cosign](https://github.com/sigstore/cosign)** [![GitHub Repo stars](https://img.shields.io/github/stars/sigstore/cosign?style=social&color=white)](https://github.com/sigstore/cosign/stargazers)  
  Container signing, verification, and supply-chain security tool for verifying telemetry collectors and observability pipeline images.

- **[Pomerium](https://github.com/pomerium/pomerium)** [![GitHub Repo stars](https://img.shields.io/github/stars/pomerium/pomerium?style=social&color=white)](https://github.com/pomerium/pomerium/stargazers)  
  Identity-aware access proxy securing internal observability UIs (Grafana, Jaeger, Prometheus) with zero-trust policies.

- **[OpenTelemetry Collector (Redaction & Transform Processors)](https://github.com/open-telemetry/opentelemetry-collector-contrib)** [![GitHub Repo stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector-contrib?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector-contrib/stargazers)  
  Vendor-neutral CNCF telemetry pipeline featuring built-in `redactionprocessor` and OTTL transform rules to strip PII, API keys, and sensitive attributes before export.

- **[OpenBao (Vault Fork)](https://github.com/openbao/openbao)** [![GitHub Repo stars](https://img.shields.io/github/stars/openbao/openbao?style=social&color=white)](https://github.com/openbao/openbao/stargazers)  
  Open-source secrets management and encryption-as-a-service platform providing Transit tokenization and key rotation so sensitive values stay out of telemetry.

- **[Fides](https://github.com/ethyca/fides)** [![GitHub Repo stars](https://img.shields.io/github/stars/ethyca/fides?style=social&color=white)](https://github.com/ethyca/fides/stargazers)  
  Open-source privacy engineering platform automating GDPR/CCPA data mapping, privacy-as-code enforcement, and Data Subject Access Requests (DSAR).

- **[CISO Assistant](https://github.com/intuitem/ciso-assistant-community)** [![GitHub Repo stars](https://img.shields.io/github/stars/intuitem/ciso-assistant-community?style=social&color=white)](https://github.com/intuitem/ciso-assistant-community/stargazers)  
  All-in-one open-source GRC platform for managing privacy assessments (DPIA), security controls, and compliance frameworks like ISO 27001 and GDPR.

- **[Apache Ranger](https://github.com/apache/ranger)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/ranger?style=social&color=white)](https://github.com/apache/ranger/stargazers)  
  Centralized open-source security framework providing column-level dynamic masking, row-level filtering, and audit logging across data and log lakes.

- **[Scrubadub](https://github.com/datascopeanalytics/scrubadub)** [![GitHub Repo stars](https://img.shields.io/github/stars/datascopeanalytics/scrubadub?style=social&color=white)](https://github.com/datascopeanalytics/scrubadub/stargazers)  
  Clean, extensible Python library removing personally identifiable information from dirty text and log dumps.

- **[Philter](https://github.com/philterd/philter)** [![GitHub Repo stars](https://img.shields.io/github/stars/philterd/philter?style=social&color=white)](https://github.com/philterd/philter/stargazers)  
  Open-source natural language PII and PHI redaction engine built specifically for unstructured text and logs.



**🧩 Frameworks for building custom systems**: Combine **OpenTelemetry Collector (`redactionprocessor`) + Vector (VRL)** (inline PII & secret scrubbing), **Microsoft Presidio** (NLP-based sensitive entity redaction), **OpenBao / HashiCorp Vault** (tokenization & encryption), and **OpenSearch Security + Pomerium** (field-level masking & zero-trust dashboard access) for a complete open-source Telemetry Data Privacy & Security stack.



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Telemetry-Data-Privacy-Security&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Telemetry-Data-Privacy-Security&type=date&legend=top-left)

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Telemetry-Data-Privacy-Security&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Telemetry-Data-Privacy-Security&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome-Telemetry-Data-Privacy-Security**! 🙏 If you find this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new tools
- 📢 **Sharing** it with your security and observability teams
- ☕ **[Buying me a coffee via GitHub Sponsors](https://github.com/sponsors/ishandutta2007)**

## ⚠️ Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

## Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Telemetry-Data-Privacy-Security&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Telemetry-Data-Privacy-Security_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Telemetry-Data-Privacy-Security_growth.svg">
  </picture>
</a>
