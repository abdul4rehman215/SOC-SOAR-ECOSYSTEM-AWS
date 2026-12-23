[Back to the front page](../README.md)

# 🗂️ Project Index

> Click any lab title to jump directly to its folder.

---

# 🗂 Projects Overview

## 🧱 Section 1: Platform Buildout & Core SOC Architecture

<div align="left">

![Category](https://img.shields.io/badge/Category-Platform%20Buildout-455A64?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-AWS%20Infrastructure-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![Focus](https://img.shields.io/badge/Focus-SOC%20Stack-1976D2?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-Integration%20Engineering-7B1FA2?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-Architecture%20Design-00897B?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-Analyst%20Workflow-C62828?style=for-the-badge)

</div>

Buildout of the full AWS-based SOC/SOAR foundation, covering infrastructure deployment, stack integration, and core workflow design.

| ID | Project | Focus Area | What It Covers |
|---|---|---|---|
| 00 | [Installation & Setup Guide](../00-installation-and-setup-guide/) | Stack deployment | AWS EC2, Docker, Wazuh, TheHive, MISP, Cortex, agents, and tool integrations |
| 01 | [Core SOC Ecosystem on AWS](../01-core-soc-ecosystem/) | Architecture & workflow | Detect → Enrich → Investigate → Manage operating model across the full SOC stack |

### 🧠 Skills Demonstrated
- AWS EC2 security lab deployment
- Dockerized security platform setup
- Wazuh, TheHive, Cortex, and MISP integration
- SOC pipeline architecture thinking
- End-to-end platform assembly from scratch

---

## 🛡️ Section 2: Detection Engineering, Monitoring & Threat Validation

<div align="left">

![Category](https://img.shields.io/badge/Category-Detection%20Engineering-AD1457?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-Alert%20Logic-C62828?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-Endpoint%20Visibility-3949AB?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-Authentication%20Abuse-C62828?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-Network%20Detection%20Monitoring-1565C0?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-Cloud%20Security-455A64?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-Threat%20Intel%20Enrichment-8E24AA?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-Alert%20Validation-2E7D32?style=for-the-badge)

</div>

Detection-focused projects covering alert logic, telemetry engineering, monitoring pipelines, enrichment, and validation across multiple sources.

| ID | Project | Focus Area | What It Covers |
|---|---|---|---|
| 02 | [SSH Brute Force Detection & Real-Time Alerting](../02-wazuh-ssh-bruteforce-alerting-setup/) | Authentication abuse detection | Threshold-based Wazuh alerting, source-IP grouping, Slack notifications |
| 03 | [Real SSH Brute Force Incident Response](../03-real-ssh-bruteforce-incident-response/) | Detection → IR workflow | Triage, investigation, containment, TheHive case management, MISP sharing |
| 04 | [Behavior-Based HTTP Anomaly Detection](../04-behavior-based-http-anomaly-detection/) | ML-assisted anomaly detection | OpenSearch ML, anomaly-based web behavior monitoring, Slack + TheHive escalation |
| 05 | [Wazuh + Sysmon Advanced Windows Monitoring](../05-wazuh-sysmon-windows/) | Windows endpoint detection | PowerShell, LOLBins, DNS C2, LSASS access, custom Sysmon visibility |
| 06 | [AWS CloudTrail EC2 Monitoring with Wazuh](../06-aws-cloudtrail-ec2-monitoring-wazuh/) | Cloud security monitoring | CloudTrail ingestion, EC2 action visibility, cloud-centric SOC monitoring |
| 07 | [Sysmon for Linux + Wazuh SIEM](../07-sysmon-linux-endpoint-detection/) | Linux detection engineering | Sysmon for Linux telemetry, decoding, custom rules, noise reduction |
| 08 | [Suricata IDS + Wazuh SIEM](../08-suricata-network-threat-detection/) | Network IDS integration | Suricata alerts, decoders, rules, MITRE enrichment, SOC-ready parsing |
| 09 | [Wazuh + VirusTotal Integration](../09-wazuh-virustotal-integration/) | Threat intel enrichment | FIM + VirusTotal validation + active response + TheHive visibility |

### 🧠 Skills Demonstrated
- Authentication abuse detection engineering
- Alert thresholding and noise reduction
- Endpoint telemetry engineering on Windows and Linux
- CloudTrail monitoring and SIEM ingestion
- Network IDS parsing and alert correlation
- Threat intelligence enrichment and validation
- SOC alert escalation into response workflows

---

## 🌐 Section 3: Web Security, Threat Hunting & Active Response

<div align="left">

![Category](https://img.shields.io/badge/Category-Web%20%26%20Threat%20Operations-2E7D32?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-Web%20Security-C62828?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-Threat%20Hunting-3949AB?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-Active%20Response-5E35B1?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-DNS%20Security-00897B?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-Network%20Visibility-1565C0?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-Credential%20Access%20Hunting-6A1B9A?style=for-the-badge)

</div>

Projects focused on WAF monitoring, hunting workflows, automated containment, DNS-driven investigation, endpoint context, and NSM-style visibility.

| ID | Project | Focus Area | What It Covers |
|---|---|---|---|
| 10 | [Apache + ModSecurity + Wazuh](../10-apache-wazuh-modsecurity-waf/) | Web application security monitoring | Apache WAF deployment, OWASP CRS, web attack telemetry into Wazuh |
| 11 | [NGINX + ModSecurity + Wazuh](../11-nginx-wazuh-modsecurity-waf/) | Web layer detection engineering | NGINX WAF build, active blocking, SOC visibility, MITRE mapping |
| 12 | [Fail2Ban + ModSecurity IP Blocking](../12-fail2ban-modsecurity-ip-block/) | Automated containment | Repeated attack detection, automatic host-level IP blocking, containment workflow |
| 13 | [DNS Threat Hunting Project](../13-dns-threat-hunting-project/) | DNS hunting & enrichment | Sysmon DNS telemetry, DNS-Stats, AlienVault OTX, enriched alerting |
| 14 | [Automated DNS Sinkholing](../14-automated-dns-sinkholing-wazuh/) | Active response automation | Detection → validation → sinkholing → endpoint-level malicious domain blocking |
| 15 | [Osquery Endpoint Visibility](../15-osquery-endpoint-visibility-wazuh/) | Endpoint instrumentation | SQL-based endpoint telemetry, visibility expansion, Wazuh integration |
| 16 | [Snort IDS + Wazuh Integration](../16-snort-ids-wazuh-integration/) | Signature-based network detection | Custom Snort rules, attack simulation, Wazuh monitoring pipeline |
| 17 | [Zeek Network Monitoring + Wazuh](../17-zeek-network-monitoring-wazuh/) | Network security monitoring | DNS, TLS, rejected connections, scan behavior, NSM-style visibility |
| 18 | [Auditd Credential Access Hunting](../18-auditd-wazuh-credential-access-hunting/) | Linux credential access hunting | auditd rules, exec monitoring, key file access telemetry, Wazuh custom rules |

### 🧠 Skills Demonstrated
- Web application firewall deployment and tuning
- Layer 7 attack monitoring and analysis
- Automated blocking and active response design
- DNS-based threat hunting and IOC enrichment
- Endpoint instrumentation and investigative telemetry
- Signature IDS + network security monitoring integration
- Linux kernel-level audit telemetry and credential-access detection

---

## 🚀 Section 4: Capstones, Automation, Dashboards & Portfolio Extensions

<div align="left">

![Category](https://img.shields.io/badge/Category-Flagship%20Work-F57C00?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Capstone%20%26%20Portfolio%20Highlights-F57C00?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-End--to--End%20Incident%20Response-C62828?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-SOAR%20Automation-7B1FA2?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-AI%20Triage-AD1457?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-Secure%20AWS%20Infrastructure-FF9900?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-GenAI%20Security-7C3AED?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-Detection--as--Code-0F766E?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-Dashboard%20Engineering-00897B?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-Feature%20Exploration-3949AB?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-Portfolio%20Depth-455A64?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-Learning%20Depth-3949AB?style=for-the-badge)

</div>

Flagship portfolio work covering end-to-end SOC/SOAR execution, AI-assisted automation, dashboarding, platform exploration, and supporting security research.

| ID | Project | Focus Area | What It Covers |
|---|---|---|---|
| 19 | [SOC + SOAR Malware Incident Response Capstone](../19-capstone-soc-soar-malware-incident-response/) | Full IR lifecycle | Detection, case management, Cortex enrichment, MISP sharing, reporting |
| 20 | [AI-Driven SOC Alert Triage Automation](../20-ai-driven-soc-alert-triage-automation/) | SOAR-style automation | Wazuh → n8n → Gemini → analyst-ready email triage workflow |
| 21 | [Wazuh Dashboard Engineering & Security Visualization](../21-dashboards/) | Dashboard engineering | Dedicated dashboards for threat monitoring, ATT&CK coverage, and compliance, plus additional project-embedded dashboards in SSH brute-force, Suricata, and Zeek workflows |
| 22 | [Wazuh Module Exploration & Learning Projects](../22-learning-projects/) | Structured feature exploration | IT hygiene, threat hunting, discover indices, vulnerability detection exploration |
| 23 | [Other Projects](../23-other-projects/) | Supporting research & tuning work | Supplementary PDFs around rule tuning and detection refinement |
| 24 | [AWS IAM Identity Security Automation Capstone](../24-aws-iam-identity-security-automation-capstone/) | Cloud identity security automation capstone | Four-flow prototype for AWS identity triage, IAM containment, hygiene monitoring, TheHive integration, and closure sync |
| 25 | [Secure AWS Infrastructure MVP](../25-aws-secure-infrastructure-mvp/) | Secure cloud infrastructure engineering MVP | Terraform VPC segmentation, bastion/private subnet design, IAM least privilege, Checkov scanning, remediation automation, CloudTrail, VPC Flow Logs, AWS Config, GuardDuty, and portfolio report packaging |
| 26 | [GenAI Detection-as-Code CI/CD for Wazuh, n8n, TheHive & OWASP LLM](../26-genai-detection-as-code-cicd-wazuh-n8n-thehive/) | AI security + detection-as-code capstone | GitHub PR CI, Wazuh controlled deployment, AI-demo runtime telemetry, OWASP LLM/ATLAS enrichment, Slack, TheHive cases, audit tables, dashboard collector, error handling, and closure sync |
| 27 | [GenAI Detection-as-Code V2: MCP, RAG/Memory & Agentic AI Security Operations](../27-genai-detection-as-code-v2-mcp-rag-agentic-wazuh-n8n-thehive/) | Advanced AI security operations capstone | Flow A2 AI-security CI, Flow B2 controlled Wazuh/policy deployment, Flow C2 MCP/RAG/agentic runtime triage, Flow E policy monitor, Flow F regression replay, Flow G false-positive analytics, SOC dashboard rollup, TheHive case templates, Slack evidence, DataTables, Wazuh rules/decoders, and project reporting |

### 🧠 Skills Demonstrated
- Full SOC + SOAR case lifecycle execution
- AI-assisted alert triage and decision support
- Cloud identity security automation and orchestration
- Secure AWS infrastructure design, Terraform provisioning, IAM hardening, assessment, remediation, and continuous monitoring
- GenAI application-security telemetry and prompt-injection detection engineering
- MCP, RAG/memory, and agentic AI runtime security workflowing
- Detection-as-code CI/CD and controlled Wazuh deployment governance
- TheHive alert-to-case lifecycle synchronization
- Dashboard engineering for analyst workflows
- Threat intel lifecycle thinking
- Detection tuning and portfolio documentation depth
- Structured security learning and feature exploration
