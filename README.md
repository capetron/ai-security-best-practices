# AI Security Best Practices

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Last Updated](https://img.shields.io/badge/Updated-March%202026-green.svg)]()
[![AI Security](https://img.shields.io/badge/AI%20Security-Enterprise%20Guide-purple.svg)]()

A practical security guide for organizations deploying AI systems, large language models, and machine learning infrastructure. Covers threat modeling, data protection, model security, infrastructure hardening, and regulatory compliance for AI deployments in regulated industries including healthcare (HIPAA), defense (CMMC), and finance (PCI DSS, SOC 2).

## Table of Contents

- [Overview](#overview)
- [Why AI Security Matters Now](#why-ai-security-matters-now)
- [AI Threat Landscape](#ai-threat-landscape)
- [AI Security Architecture Checklist](#ai-security-architecture-checklist)
- [Data Security for AI Systems](#data-security-for-ai-systems)
- [Model Security](#model-security)
- [Infrastructure Security](#infrastructure-security)
- [Private AI Deployment Guide](#private-ai-deployment-guide)
- [API Security for AI Endpoints](#api-security-for-ai-endpoints)
- [Compliance Mapping](#compliance-mapping)
- [Monitoring and Incident Response](#monitoring-and-incident-response)
- [AI Governance Framework](#ai-governance-framework)
- [About the Author](#about-the-author)
- [Professional AI Security Services](#professional-ai-security-services)
- [Contributing](#contributing)
- [License](#license)

## Overview

Enterprises deployed AI at an unprecedented rate in 2025, with Gartner reporting that 65% of organizations have adopted generative AI in at least one business function, up from 33% in 2024. This rapid adoption has outpaced security controls. According to IBM's 2025 Cost of a Data Breach report, organizations with AI systems experienced an average breach cost 23% higher than those without, largely due to the expanded attack surface and the sensitivity of training data.

This guide provides actionable security controls for every phase of the AI lifecycle: data collection, model training, deployment, inference, and monitoring. Each control maps to established frameworks (NIST AI RMF, OWASP Top 10 for LLMs, ISO 42001) and includes implementation guidance with specific tools and configurations.

The controls are organized by priority. Start with the "Critical" items, then work through "High" and "Medium" as your AI security program matures.

## Why AI Security Matters Now

Three converging factors make AI security a board-level concern in 2026:

**1. Regulatory pressure is accelerating.** The EU AI Act enforcement began February 2025. The NIST AI Risk Management Framework (AI RMF 1.0) is referenced in federal procurement requirements. State-level AI legislation passed in 17 US states during 2025. Organizations deploying AI without documented security controls face increasing legal and regulatory exposure.

**2. AI-specific attacks are maturing.** Prompt injection, training data poisoning, model theft, and membership inference attacks have moved from academic research to practical exploitation. The OWASP Top 10 for Large Language Model Applications, updated in 2025, catalogs the most critical risks with real-world exploit examples.

**3. Data exposure through AI is the new insider threat.** Employees paste confidential data into public AI services. RAG systems retrieve and expose documents beyond the user's authorization level. Fine-tuned models memorize and regurgitate sensitive training data. Samsung's 2024 trade secret leak through ChatGPT usage was one of dozens of similar incidents across industries.

## AI Threat Landscape

### OWASP Top 10 for LLM Applications (2025)

| Rank | Threat | Risk Level | Mitigation Priority |
|------|--------|-----------|-------------------|
| LLM01 | Prompt Injection | Critical | Immediate |
| LLM02 | Insecure Output Handling | High | Immediate |
| LLM03 | Training Data Poisoning | High | Before deployment |
| LLM04 | Model Denial of Service | Medium | Before deployment |
| LLM05 | Supply Chain Vulnerabilities | High | Ongoing |
| LLM06 | Sensitive Information Disclosure | Critical | Immediate |
| LLM07 | Insecure Plugin Design | High | Before deployment |
| LLM08 | Excessive Agency | High | Before deployment |
| LLM09 | Overreliance | Medium | Ongoing |
| LLM10 | Model Theft | Medium | Before deployment |

### Attack Categories

**Data-level attacks**: Training data poisoning, data extraction from models, membership inference (determining whether specific records were in training data), model inversion (reconstructing training data from model outputs).

**Model-level attacks**: Adversarial inputs that cause misclassification, model theft through API queries (model stealing attacks), backdoor insertion during training, prompt injection to bypass safety controls.

**Infrastructure-level attacks**: Unauthorized access to GPU clusters, model file exfiltration, API key compromise, supply chain attacks on model dependencies (PyTorch, Hugging Face libraries, ONNX runtimes).

**Governance-level attacks**: Shadow AI usage by employees, unmonitored API consumption, regulatory non-compliance, lack of audit trails for AI decisions.

## AI Security Architecture Checklist

### Critical Priority (Implement Before Deployment)

- [ ] **Data Classification**: Classify all data used for training, fine-tuning, and RAG retrieval by sensitivity level
- [ ] **Access Control**: Implement role-based access to models, training data, and inference endpoints
- [ ] **Input Validation**: Deploy prompt injection detection on all user-facing AI endpoints
- [ ] **Output Filtering**: Implement PII/PHI detection on all model outputs before returning to users
- [ ] **Encryption**: Encrypt model files at rest and all API communications in transit (TLS 1.3)
- [ ] **Authentication**: Require API key or OAuth 2.0 authentication for all inference endpoints
- [ ] **Rate Limiting**: Enforce per-user and per-API-key rate limits to prevent model theft and DoS
- [ ] **Audit Logging**: Log all inference requests, including prompts and responses, with user attribution

### High Priority (Implement Within 30 Days)

- [ ] **Network Segmentation**: Isolate AI infrastructure (GPU clusters, model storage, vector databases) in dedicated network segments
- [ ] **Supply Chain Verification**: Pin all ML library versions, verify checksums, scan for known vulnerabilities
- [ ] **Model Versioning**: Maintain immutable model artifacts with cryptographic hashes and rollback capability
- [ ] **Backup and Recovery**: Regular backups of model weights, training data, vector stores, and configuration
- [ ] **Vulnerability Scanning**: Include AI infrastructure in regular vulnerability assessment scope
- [ ] **Incident Response**: Extend IR plan to cover AI-specific scenarios (data leak through model, prompt injection breach)
- [ ] **Employee AI Policy**: Published acceptable use policy covering which AI tools are approved and what data may be shared

### Medium Priority (Implement Within 90 Days)

- [ ] **Red Teaming**: Conduct adversarial testing of AI systems with prompt injection, jailbreaking, and data extraction attempts
- [ ] **Bias and Fairness Auditing**: Test model outputs for discriminatory patterns across protected classes
- [ ] **Model Monitoring**: Deploy drift detection to identify when model behavior changes unexpectedly
- [ ] **Data Lineage**: Track provenance of all training data, including web-scraped content licensing
- [ ] **Privacy Impact Assessment**: Complete PIA for AI systems processing personal data
- [ ] **Third-party AI Audit**: Independent security assessment of AI systems handling sensitive data

## Data Security for AI Systems

### Training Data Protection

Training data is the foundation of model behavior and often the most sensitive component. Protect it accordingly.

**Classification requirements:**
- Identify all sources of training data (internal documents, web scraping, purchased datasets, user interactions)
- Apply data classification labels (Public, Internal, Confidential, Restricted) to each source
- Ensure no Restricted data (PII, PHI, trade secrets) enters training pipelines without explicit authorization and appropriate safeguards

**Storage requirements:**
- Encrypt training data at rest using AES-256 or equivalent
- Store in access-controlled environments with audit logging
- Implement data retention policies; purge training data that exceeds retention periods
- Maintain separate storage for production models and development/experimental data

**Processing requirements:**
- Apply differential privacy techniques when training on sensitive data
- Implement data anonymization/pseudonymization before training where feasible
- Document all data transformations in a reproducible pipeline
- Run PII detection scans on training data before model training begins

### RAG Pipeline Security

Retrieval-Augmented Generation systems introduce unique security challenges because they dynamically inject retrieved documents into model context.

- [ ] Implement document-level access control in the vector database; users should only retrieve documents they are authorized to see
- [ ] Strip or mask PII/PHI from retrieved chunks before injection into prompts
- [ ] Log all retrieved documents with user attribution for audit trails
- [ ] Regularly re-index and verify document permissions as organizational roles change
- [ ] Set maximum context window limits to prevent prompt stuffing attacks via oversized retrievals
- [ ] Validate that embedding models do not memorize sensitive document content

## Model Security

### Model Storage and Access

- Store model weights in encrypted storage with access limited to the deployment pipeline
- Use cryptographic signing for model artifacts; verify signatures before loading
- Maintain a model registry with version history, training metadata, and access logs
- Implement model access tokens with expiration and rotation policies

### Prompt Injection Defense

Prompt injection is the most exploited vulnerability in production LLM systems. Defense requires multiple layers.

**Layer 1: Input preprocessing**
- Strip known injection patterns (system prompt override attempts, role-playing instructions)
- Implement character and token limits on user inputs
- Detect and flag inputs containing instruction-like patterns

**Layer 2: System prompt hardening**
- Use delimiter tokens to clearly separate system instructions from user input
- Include explicit instructions in the system prompt to ignore attempts to override behavior
- Test system prompts against known injection techniques before deployment

**Layer 3: Output validation**
- Scan model outputs for PII, PHI, credentials, internal URLs, or other sensitive data before returning
- Implement content safety classifiers on outputs
- Rate limit responses that trigger safety filters

**Layer 4: Monitoring**
- Alert on unusual prompt patterns (length spikes, encoding anomalies, repeated injection attempts)
- Track success rate of safety filter triggers to detect evolving attack patterns

## Infrastructure Security

### GPU Cluster Hardening

| Control | Implementation | Priority |
|---------|---------------|----------|
| OS Hardening | CIS Benchmark Level 2 for GPU hosts | Critical |
| Network Isolation | Dedicated VLAN for GPU nodes, no direct internet access | Critical |
| SSH Access | Key-based only, no password auth, MFA for privileged access | Critical |
| Container Security | Read-only root filesystem, non-root user, resource limits | High |
| Driver Updates | NVIDIA driver updates within 30 days of security patches | High |
| Monitoring | GPU utilization, temperature, memory usage, process auditing | High |
| Backup | Model weights and configs backed up daily to encrypted offsite storage | High |

### Container and Orchestration Security

- Pin base images to specific digests, not tags
- Scan container images for vulnerabilities before deployment (Trivy, Grype)
- Implement Pod Security Standards (Restricted) in Kubernetes environments
- Use network policies to restrict pod-to-pod communication
- Mount model files as read-only volumes
- Implement resource quotas to prevent GPU and memory exhaustion

## Private AI Deployment Guide

For organizations in regulated industries, deploying AI on private infrastructure eliminates the risk of data exposure to third-party AI providers. This section covers the architecture for private LLM deployment.

### Architecture Overview

```
[Users] -> [API Gateway (auth, rate limit, logging)]
              |
         [Load Balancer]
              |
    [Inference Servers (GPU)]
         |          |
    [Model Store]  [Vector DB]
         |          |
    [Encrypted Storage]
```

### Hardware Requirements (Production)

| Workload | Minimum GPU | Recommended | Memory |
|----------|------------|-------------|--------|
| 7B parameter models | 1x RTX 4090 (24GB) | 1x A100 (40GB) | 32GB system |
| 14B parameter models | 1x A100 (40GB) | 1x A100 (80GB) | 64GB system |
| 32B parameter models | 1x A100 (80GB) | 2x A100 (80GB) | 128GB system |
| 70B+ parameter models | 2x A100 (80GB) | 4x H100 (80GB) | 256GB system |
| RAG + embedding | 1x RTX 4090 | 1x A100 (40GB) | 64GB system |

### Key Advantages of Private Deployment

1. **Data never leaves your network**: Training data, prompts, and responses stay on your infrastructure
2. **Compliance simplified**: No BAAs needed with AI providers; your existing compliance perimeter covers the AI system
3. **Cost predictable**: No per-token charges; hardware is a one-time capital expense
4. **Customization unlimited**: Fine-tune models on your domain data without provider restrictions
5. **No vendor lock-in**: Open-source models (Qwen, Llama, Mistral) can be swapped without API changes

## API Security for AI Endpoints

- Require TLS 1.3 for all API connections
- Implement OAuth 2.0 or API key authentication with key rotation every 90 days
- Rate limit by user, API key, and IP address
- Set maximum request body size (prevent prompt stuffing)
- Log complete request/response pairs for audit (with PII masking in logs)
- Implement request signing to prevent tampering
- Deploy WAF rules specific to LLM endpoints (prompt injection patterns)

## Compliance Mapping

### HIPAA (Healthcare)

| HIPAA Requirement | AI Security Control |
|------------------|-------------------|
| Access Control (164.312(a)) | RBAC for model endpoints, MFA for admin access |
| Audit Controls (164.312(b)) | Log all inference requests with user, timestamp, prompt, response |
| Integrity (164.312(c)) | Model signing, checksums on training data |
| Transmission Security (164.312(e)) | TLS 1.3 for API, encrypted model downloads |
| Risk Assessment (164.308(a)(1)) | Include AI systems in annual SRA scope |

### CMMC 2.0 (Defense)

| CMMC Practice | AI Security Control |
|--------------|-------------------|
| AC.L2-3.1.1 Authorized Access | API authentication, network segmentation for GPU clusters |
| AU.L2-3.3.1 System Auditing | Comprehensive logging of AI system activity |
| SC.L2-3.13.1 Boundary Protection | Network isolation for AI infrastructure |
| SI.L2-3.14.1 Flaw Remediation | ML library patching, model vulnerability management |

### NIST AI RMF 1.0

This guide's controls map to NIST AI RMF functions: GOVERN, MAP, MEASURE, and MANAGE. The full mapping is available in the `compliance/` directory.

## Monitoring and Incident Response

### AI-Specific Monitoring Alerts

| Alert | Threshold | Severity |
|-------|-----------|----------|
| Prompt injection pattern detected | Any occurrence | High |
| PII detected in model output | Any occurrence | Critical |
| Model response latency spike | >3x baseline p95 | Medium |
| Unusual query volume from single user | >10x average | High |
| Model confidence score anomaly | >2 std dev from baseline | Medium |
| GPU utilization at 100% sustained | >15 minutes | High |

### Incident Response Additions

Extend your existing IR plan with these AI-specific procedures:

1. **Model compromise**: Steps to isolate, rollback model version, investigate training data integrity
2. **Data leak through model**: Procedures to identify exposed data, notify affected parties, adjust output filters
3. **Prompt injection breach**: Forensics on injection vector, system prompt update, additional input filtering
4. **Shadow AI discovery**: Steps to inventory unauthorized AI tools, assess data exposure, implement controls

## AI Governance Framework

Effective AI security requires organizational governance beyond technical controls.

1. **AI Acceptable Use Policy**: Define which AI tools are approved, what data may be shared, and prohibited uses
2. **AI Risk Committee**: Cross-functional team (security, legal, compliance, engineering) that reviews AI deployments
3. **Model Inventory**: Central registry of all AI models in production with owner, data classification, risk rating
4. **Regular Assessments**: Annual AI security assessment by qualified assessor, quarterly internal reviews
5. **Training Program**: AI security awareness training for all employees, specialized training for AI developers

## About the Author

**Craig Petronella** is the CEO of [Petronella Technology Group, Inc.](https://petronellatech.com) and [Amazon #1 Best-Selling Author](https://www.amazon.com/stores/author/B00PWED8E4) of 14+ cybersecurity books. With credentials including CMMC-RP, Cisco CCNA (Credential ID CSCO13961360), CWNE, Hubbell Certified, and Digital Forensic Examiner (License 604180-DFE), Craig brings 30+ years of experience in cybersecurity and AI.

Craig has designed and deployed private AI infrastructure for healthcare organizations (HIPAA), defense contractors (CMMC), and financial services firms (SOC 2, PCI DSS). His approach centers on the principle that AI adoption should strengthen, not weaken, an organization's security posture.

## Professional AI Security Services

This guide covers foundational AI security controls. Organizations deploying AI in regulated environments or at enterprise scale benefit from professional assessment and implementation.

[Petronella Technology Group](https://petronellatech.com/ai/) offers:

- Private AI deployment architecture design and implementation
- AI security assessments mapped to NIST AI RMF, OWASP Top 10 for LLMs, and ISO 42001
- Custom AI development with security built in from the ground up
- RAG pipeline security review and hardening
- AI compliance mapping for HIPAA, CMMC, SOC 2, and PCI DSS
- Ongoing managed security for AI infrastructure

**Need help securing your AI deployment?** [Schedule a free assessment](https://petronellatech.com/ai/) or call 919-348-4912.

## Contributing

Contributions are welcome. Security is a moving target, and AI security evolves especially quickly. If you have updates to threat models, new control recommendations, or compliance mapping additions, please submit a pull request.

1. Fork this repository
2. Create a feature branch (`git checkout -b feature/add-llm-red-team-guide`)
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

---

Built by [Petronella Technology Group, Inc.](https://petronellatech.com) - AI + Cybersecurity experts helping organizations deploy AI securely since 2001.
