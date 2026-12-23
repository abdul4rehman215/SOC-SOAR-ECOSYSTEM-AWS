[Back to the front page](../README.md)

# 🛠️ Tools & Technologies Used Across This Repository

<details>
<summary><strong>Click to expand full tool stack</strong></summary>

## ☁️ Infrastructure & Platform
- AWS EC2
- AWS VPC / public-private subnet architecture
- Terraform
- Ubuntu Linux
- Windows endpoint systems
- Docker / Docker Compose

## 🛡️ SIEM / SOAR / Threat Intelligence
- Wazuh
- TheHive
- Cortex
- MISP
- OpenSearch / Wazuh Dashboard
- TheHive 5 alert/case templates and comments

## 🖥️ Endpoint & Host Telemetry
- Sysmon for Windows
- Sysmon for Linux
- Osquery
- auditd
- Wazuh Agents

## 🌐 Network Security
- Suricata
- Snort
- Zeek
- DNS-Stats
- AlienVault OTX

## 🌍 Web Security
- Apache
- NGINX
- ModSecurity
- OWASP CRS
- Fail2Ban

## ☁️ Cloud Monitoring
- AWS CloudTrail
- AWS GuardDuty
- AWS Security Hub
- AWS IAM
- AWS Config
- VPC Flow Logs
- EventBridge / SNS alerting path
- Amazon S3
- IAM roles / access configuration

## 🤖 Automation & Scripting
- GitHub PR automation / GitHub API
- Terraform / IaC workflowing
- Checkov scanning
- n8n DataTables
- Python
- Bash / Shell
- PowerShell
- JavaScript
- n8n workflows
- JSON / XML / rule configuration files

## 🧬 AI Security / Detection-as-Code Context
- OWASP LLM Top 10 mapping
- MITRE ATLAS-style technique mapping
- Sigma rule validation
- Wazuh XML rule/decoder validation
- GenAI guardrail telemetry modeling
- MCP tool-call and policy telemetry modeling
- RAG/memory poisoning and retrieval-to-tool escalation modeling
- Agentic AI plan, identity, approval, and tool-chain risk modeling
- Regression replay and false-positive analytics for AI-security detections

## 🔍 Threat Intel / Enrichment / Notification
- VirusTotal
- AlienVault OTX
- Slack
- Email-based SOC reporting
- Gemini API
- n8n Data Tables

</details>

---

# 🧠 Hands-On Skills Demonstrated Across the Portfolio

<div align="center">

| Skill Area | Practical Capability Demonstrated |
|---|---|
| SOC Architecture | Building and integrating a full open-source SOC/SOAR ecosystem on AWS |
| Detection Engineering | Writing / tuning rules, decoders, thresholds, enrichment logic, and alert pipelines |
| SIEM Operations | Centralized visibility, alert triage, MITRE mapping, dashboard-driven monitoring |
| Threat Hunting | DNS hunting, process visibility, endpoint state investigation, IOC-driven analysis |
| Endpoint Detection | Windows and Linux telemetry engineering using Sysmon, Osquery, and auditd |
| Network Security Monitoring | Suricata, Snort, Zeek integration and network visibility expansion |
| Web Security Monitoring | WAF deployment, attack detection, logging, correlation, and blocking workflows |
| Incident Response | Triage, scoping, timeline, containment, eradication, recovery, and closure |
| Threat Intelligence | IOC validation, enrichment, contextualization, and MISP sharing |
| SOAR / Automation | TheHive + Cortex workflowing, Wazuh custom integrations, n8n automation |
| Cloud Identity Security Automation | GuardDuty / Security Hub / IAM / CloudTrail workflows, containment logic, hygiene checks, and case-closure synchronization |
| Secure Cloud Infrastructure Engineering | Terraform AWS foundation, VPC segmentation, bastion-only access, IAM least privilege, Checkov scanning, remediation automation, AWS Config, GuardDuty, and VPC Flow Logs |
| AI-Assisted Security Ops | Structured alert summarization, analyst-ready triage reporting, decision support |
| GenAI / AI-App Security Operations | Detection-as-code CI/CD, controlled deployment, MCP/RAG/agentic runtime triage, TheHive case promotion, Slack reporting, DataTables, regression, and false-positive analytics |
| Dashboard Engineering | Threat monitoring, ATT&CK coverage views, compliance posture visualization |
| Documentation Discipline | Commands, architecture notes, troubleshooting, interview Q&A, project walkthroughs |

</div>

---


# 📊 Security Skills Heatmap

This heatmap reflects **hands-on implementation across a full AWS-based SOC/SOAR ecosystem portfolio** covering:

**SOC Operations • SOC Analyst Workflows • Detection Engineering • Incident Response • Threat Intelligence • SOAR Automation • Security Visualization**

> Exposure bars represent practical implementation depth across the projects in this repository.

| Skill Area | Exposure Level | Practical Depth | Tools / Frameworks Used |
|---|---:|---|---|
| 🛡️ SOC Stack Integration | ██████████ **100%** | End-to-end platform buildout, multi-tool integration, workflow design | Wazuh, TheHive, Cortex, MISP, Docker, AWS |
| 📡 SIEM Operations & Alert Triage | █████████░ **90%** | Alert monitoring, triage flow, escalation logic, analyst visibility | Wazuh, dashboards, Slack, rules, alerts |
| 🧠 Detection Engineering | ██████████ **100%** | Custom rules, decoders, thresholds, tuning, MITRE-aligned detections | Wazuh rules, decoders, Sysmon, auditd |
| 💻 Endpoint Telemetry & EDR-Like Visibility | █████████░ **90%** | Process, network, file, DNS, and credential-access visibility | Sysmon Windows, Sysmon Linux, Osquery, auditd |
| 🌐 Network Security Monitoring | █████████░ **90%** | IDS/NSM integration, alert parsing, behavior visibility, correlation | Suricata, Snort, Zeek, Wazuh |
| 🌍 Web Security Monitoring & WAF Visibility | ████████░░ **80%** | Web attack logging, WAF monitoring, request-level detection, blocking workflows | Apache, NGINX, ModSecurity, Fail2Ban |
| ☁️ Cloud Security Monitoring | █████████░ **90%** | Cloud activity monitoring, log visibility, infrastructure event tracking, posture monitoring | AWS CloudTrail, AWS Config, GuardDuty, VPC Flow Logs, EC2, Wazuh |
| 🏗️ Secure Cloud Infrastructure Engineering | ████████░░ **80%** | IaC-based AWS foundation, public/private segmentation, bastion access, IAM least privilege, validation, remediation, and monitoring guardrails | Terraform, AWS IAM, Checkov, Python/boto3, AWS Config, GuardDuty, VPC Flow Logs |
| 🔎 Threat Hunting & IOC Analysis | █████████░ **90%** | DNS hunting, behavioral analysis, IOC enrichment, suspicious activity validation | DNS telemetry, OTX, VirusTotal, Wazuh |
| 🚨 Incident Response & Case Management | ██████████ **100%** | Triage → investigation → containment → recovery → lessons learned | TheHive, Cortex, Wazuh, case notes, response workflow |
| 🧬 Threat Intelligence Operations | █████████░ **90%** | Enrichment, observable analysis, IOC validation, intelligence sharing | MISP, VirusTotal, AlienVault OTX, Cortex |
| ⚙️ SOAR & Security Automation | █████████░ **90%** | Automated enrichment, workflowing, active response, orchestration | Wazuh integrations, n8n, Python, Bash, PowerShell |
| 🤖 AI-Assisted SOC Operations | ████████░░ **80%** | Alert normalization, AI triage prompting, analyst-ready summaries | n8n, Gemini, JavaScript, HTML email formatting |
| 🧬 GenAI / AI-App Security Detection | ██████████ **100%** | Prompt-injection telemetry, OWASP LLM mapping, MITRE ATLAS context, detection-as-code CI/CD, runtime triage, TheHive case promotion | Wazuh, GitHub, n8n, OWASP LLM, MITRE ATLAS, TheHive, Slack |
| 🧠 MCP / RAG / Agentic AI Security Operations | █████████░ **90%** | MCP tool-risk detection, RAG/memory poisoning detection, agentic plan/approval monitoring, regression replay, false-positive analytics, and SOC metrics | Wazuh, n8n, TheHive, Slack, GitHub, DataTables, Python, JSONL, MCP/RAG/agentic demo labs |
| 📈 Dashboard Engineering & Security Visualization | ████████░░ **80%** | Threat dashboards, ATT&CK visibility, compliance monitoring | Wazuh Dashboard, OpenSearch visualizations |
| 🧾 Security Documentation & Reporting | ██████████ **100%** | Architecture notes, commands, troubleshooting, interview Q&A, project reporting | Markdown, JSON, configs, screenshots, notes |

## 🔍 Proficiency Scale

- ██████████ = Implemented **end-to-end with strong operational depth**
- █████████░ = **Advanced practical implementation** with workflow context
- ████████░░ = **Strong working implementation** with applied portfolio depth
- ███████░░░ = **Foundational + applied exposure**

This heatmap reflects **project-level security engineering capability**, not isolated tool usage, covering:

> **Detect → Triage → Investigate → Enrich → Respond → Share Intelligence → Automate → Visualize**
