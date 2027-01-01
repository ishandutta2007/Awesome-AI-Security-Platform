# Awesome-AI-Security-Platform

## Top AI Security Platform Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on End-to-End AI Security Platforms, AI Posture Management (AI-SPM), Supply-Chain Scanning, Red Teaming & Runtime Defense*  

**Last updated: January 2027**



This repository tracks notable **SaaS platforms** and **open-source projects** for **AI Security Platforms**. These unified platforms secure the entire AI lifecycle—combining AI asset discovery and posture management (AI-SPM), model supply-chain and serialization scanning, automated red teaming, inline prompt/response firewalls, agentic tool-call governance, and regulatory compliance across cloud and on-premises environments.



**Examples** include Palo Alto Networks AI Security Platform (Prisma AIRS), Protect AI, Wiz, HiddenLayer, Lakera, CalypsoAI, Robust Intelligence, Credo AI, Holistic AI, and Apex Security (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, full-lifecycle AI security gateways, automated LLM red teaming, model artifact auditing, AI-SPM posture engines, and runtime guardrails — ideal for CISOs, AI security architects, DevSecOps teams, and MLSecOps engineers.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## Sector Overview & Market Dynamics

The global AI security platform market is estimated at **$25B–$35B+** in 2026–2027 (including AI-SPM, MLSecOps, runtime guardrails, and AI GRC), growing rapidly at over 30% CAGR as enterprises deploy agentic and generative AI at scale. The market is currently **moderately fragmented**, with hyperscalers and major cybersecurity incumbents (Palo Alto Networks, Google/Wiz, Cisco, Tenable) aggressively consolidating specialized startups (Protect AI, Robust Intelligence, Apex Security) alongside independent category leaders like HiddenLayer, Lakera, and Credo AI.

## SaaS/Hosted Platforms

| Platform | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Palo Alto Networks AI Security Platform (Prisma AIRS)](https://paloaltonetworks.com)** | Unified enterprise AI security platform combining AI Security Posture Management (AI-SPM), model supply-chain scanning, automated AI red teaming, and real-time runtime defense across models and agents. | Token/API-call & NGFW credit-based (enterprise quote) | Guided Test Drive / PoC via sales engineering | ~$8B+ rev (PANW) |
| **[Wiz (Wiz for AI)](https://wiz.io)** | Cloud-native AI Security Posture Management (AI-SPM) platform providing full-stack visibility into AI pipelines, shadow AI discovery, toxic cloud-to-model attack paths, and data exposure remediation. | ~$24,000/yr per 100 workloads (Essential) | Guided Proof of Value (POV) in staging/prod cloud | $29.5B acquisition (Google) / $1B+ ARR |
| **[HiddenLayer](https://hiddenlayer.com)** | Comprehensive adversarial AI security platform uniting static supply-chain model scanning, automated penetration testing, and Machine Learning Detection and Response (MLDR). | Enterprise quote by model/workload count | Guided PoC & demo via sales | $500M–$1B est. valuation / ~$35M est. ARR |
| **[Protect AI](https://protectai.com)** | End-to-end MLSecOps and AI security platform delivering AI Bill of Materials (AI-BOM), model serialization scanning, automated red teaming, and inline runtime threat protection. | Enterprise licensing via Prisma AIRS credits/tokens | Open-source tools (ModelScan, LLM Guard) & guided PoC | $500M–$700M acquisition (PANW) |
| **[Robust Intelligence (Cisco)](https://robustintelligence.com)** | End-to-end AI risk and security platform offering automated pre-deployment stress testing, algorithmic red teaming, and real-time AI firewall protection. | Enterprise quote via Cisco AI Defense | Guided PoC via Cisco sales | $400M acquisition (Cisco) |
| **[Lakera](https://lakera.ai)** | Real-time AI security platform combining sub-millisecond runtime prompt/agent firewalls with continuous adversarial red teaming powered by global threat intelligence. | $0/mo (Community); Enterprise custom quote | Up to 10,000 API requests/mo, 8,000 tokens/prompt | $100M–$250M est. valuation / ~$5M–$7M ARR |
| **[CalypsoAI](https://calypsoai.com)** | Enterprise AI security and governance platform integrating model-agnostic runtime guardrails, continuous automated red teaming, and centralized compliance audit trails. | Enterprise quote by LLM volume & deployment | Personalized demo & PoC via sales | $100M–$250M est. valuation / ~$4M–$18M est. ARR |
| **[Credo AI](https://credo.ai)** | Enterprise AI governance, risk, and compliance platform uniting centralized AI inventories, policy enforcement, technical risk assessments, and EU AI Act / NIST AI RMF compliance reporting. | Annual enterprise contract by AI use-case count | Time-bound custom pilot via sales | ~$101M valuation / ~$4M–$8M est. ARR |
| **[Apex Security](https://apexsecurity.ai)** | Enterprise AI security platform providing shadow AI discovery, activity monitoring, inline data loss prevention, and automated threat detection across employee and internal AI applications. | Enterprise quote via Tenable One AI Exposure | Targeted enterprise pilot via sales | $47.8M acquisition (Tenable) |
| **[Holistic AI](https://holisticai.com)** | Unified AI governance and risk management suite offering automated fairness, robustness, and security audits alongside enterprise AI inventory and regulatory compliance workflows. | Enterprise quote by asset & compliance scope | Custom product demo via sales | ~$8M–$13M est. ARR |



## Open-Source GitHub Projects



- **[OpenGuardrails](https://github.com)**  

  Self-hosted Rust AI security platform and gateway combining inline prompt/response firewalls, PII redaction, MCP server governance, and isolated agent sandboxing.



- **[Protect AI LLM Guard & ModelScan](https://github.com)**  

  Dual open-source MLSecOps suite uniting static model serialization scanning (ModelScan) with modular inline prompt-injection, PII, and secrets guardrails (LLM Guard).



- **[Meta Purple Llama (LlamaFirewall, Llama Guard & CyberSecEval)](https://github.com)**  

  Full-lifecycle open-source AI trust and safety suite combining input/output safety classifiers, prompt-injection detectors, and offensive security evaluation benchmarks.



- **[Promptfoo](https://github.com)**  

  Comprehensive open-source AI security testing platform combining automated LLM red teaming, RAG/agent vulnerability probing, and static model artifact auditing (ModelAudit) in CI/CD.



- **[NVIDIA NeMo Guardrails & garak](https://github.com)**  

  Complementary open-source AI security stack pairing automated LLM vulnerability scanning and red teaming (garak) with programmable runtime policy enforcement (NeMo Guardrails).



- **[AWS Sample AI Security Posture Management (AI-SPM)](https://github.com)**  

  Extensible open-source AI-SPM and AIDR platform featuring cloud AI asset discovery, OWASP Agentic/LLM posture rules, privilege analysis, and automated quarantine workflows.



- **[Giskard](https://github.com)**  

  Open-source AI testing and quality assurance platform scanning ML and LLM pipelines for prompt injection, hallucinations, bias, and sensitive data disclosure.



- **[Microsoft PyRIT](https://github.com)**  

  Python Risk Identification Tool enabling security teams to orchestrate automated multi-turn adversarial red-teaming campaigns and score generative AI vulnerabilities.



- **[Tencent AI-Infra-Guard](https://github.com)**  

  Full-stack open-source AI security platform covering LLM jailbreak red teaming, MCP server auditing, and AI infrastructure/deployment vulnerability scanning.



- **[OpenLit](https://github.com)**  

  OpenTelemetry-native AI engineering and security platform uniting real-time LLM/agent observability, runtime guardrails, prompt management, and continuous evaluation.



- **[Microsoft Presidio](https://github.com)**  

  Industry-standard open-source PII and PHI detection and anonymization engine protecting sensitive data across LLM prompts, responses, and RAG ingestion pipelines.



- **[Credo AI Lens](https://github.com)**  

  Open-source AI governance and risk assessment framework evaluating models and datasets for fairness, performance, privacy, and security while exporting compliance evidence.



- **[Sigstore Model Transparency](https://github.com)**  

  Open-source cryptographic signing and verification platform ensuring end-to-end provenance, integrity, and tamper detection for AI model artifacts.



- **[Falco (CNCF)](https://github.com)**  

  Cloud-native eBPF runtime security platform detecting anomalous process execution, file access, and container escapes across AI training and inference infrastructure.



- **[Prowler](https://github.com)**  

  Open-source multi-cloud security posture platform auditing IAM permissions, storage buckets, and cloud AI service configurations across AWS, Azure, GCP, and Kubernetes.



- **[CISO Assistant (Intuitem)](https://github.com)**  

  Self-hosted open-source GRC and AI governance platform offering built-in compliance frameworks for the EU AI Act, NIST AI RMF, and ISO/IEC 42001 alongside risk registers.



### Additional Strong Open-Source Options



- **[Trail of Bits Fickling](https://github.com)** for static bytecode decompilation and runtime safety hooks preventing malicious ML model deserialization.

- **[Uber ADR](https://github.com)** for open-source AI detection and response with runtime telemetry and prompt-injection threat detection.

- **[LiteLLM Proxy](https://github.com)** for centralized open-source LLM gateway routing, RBAC key management, spend controls, and pluggable guardrail hooks.

- **[OpenPolicyAgent (OPA)](https://github.com)** for unified policy-as-code authorization across AI gateways, microservices, and agentic tool executions.

- **[OWASP Top 10 for LLM & GenAI Security](https://github.com)** for community threat taxonomies, architectural checklists, and governance guides.



**Frameworks for building custom systems**: Combine **AWS AI-SPM + Prowler** (posture & asset discovery) with **ModelScan + Sigstore** (supply-chain integrity), **NVIDIA garak + Promptfoo** (CI/CD red teaming), **OpenGuardrails + Microsoft Presidio** (runtime firewall & DLP), and **CISO Assistant** (AI GRC) for a complete open-source AI security platform.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- Building a comprehensive AI security platform requires defense-in-depth across supply chain, cloud posture, runtime inference, data privacy, and organizational governance; no single tool eliminates all AI risk.

- Self-hosted open-source solutions require proper network segmentation, secrets management, role-based access controls, and continuous monitoring.



---
