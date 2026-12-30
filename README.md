# 🛡️ SOC and SOAR Ecosystem on AWS

<p align="center">
  <img src="./resources/soc-soar-tools-row.png" alt="Logos of the tools used: Wazuh, TheHive, Cortex, MISP and AWS" width="950">
</p>

This is my security operations lab on AWS, documented across 30+ projects. Wazuh collects the logs and raises the alerts, TheHive holds the cases, Cortex enriches the evidence and MISP keeps the threat intelligence. Everything after that is me attacking it, watching it, tuning it and automating the slow parts.

🏠 **[Walk through it in 3D](https://abdul4rehman215.tech/soc-ecosystem/)**: the whole lab as a house. Let an alert in and follow it from room to room.

**Detect → Enrich → Investigate → Respond → Share Intelligence → Automate → Visualize**

![Platform](https://img.shields.io/badge/Platform-AWS%20EC2-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![SIEM](https://img.shields.io/badge/SIEM-Wazuh-0052CC?style=for-the-badge)
![SOAR](https://img.shields.io/badge/SOAR-TheHive%20%7C%20Cortex-7B1FA2?style=for-the-badge)
![Threat Intel](https://img.shields.io/badge/Threat%20Intel-MISP-8E24AA?style=for-the-badge)
![Automation](https://img.shields.io/badge/Automation-n8n%20%7C%20Gemini-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Projects](https://img.shields.io/badge/Projects-30%2B-43A047?style=for-the-badge)
![Capstones](https://img.shields.io/badge/Capstones-6-8E24AA?style=for-the-badge)
![Last Commit](https://img.shields.io/github/last-commit/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS?style=for-the-badge)

## 👀 Short on time? Open these three

| Project | What happened |
|---|---|
| [Malware investigation, alert to closure](./19-capstone-soc-soar-malware-incident-response/) | A simulated malware attack on a Windows server, worked through Wazuh, TheHive, Cortex and MISP until the case closed |
| [Real SSH brute-force incident](./03-real-ssh-bruteforce-incident-response/) | Not a simulation. Someone on the internet was trying to break into my Linux server, and [the alert I had already built](./02-wazuh-ssh-bruteforce-alerting-setup/) caught it |
| [AI-assisted alert triage](./20-ai-driven-soc-alert-triage-automation/) | Wazuh sends the alert to n8n, Gemini writes the first triage notes, and the analyst makes the call |

## 📸 What it looks like

<table>
<tr>
<td width="50%" valign="top"><img src="./docs/images/thehive-observables.png" alt="TheHive case with seven observables, including a PowerShell command, a domain, a file hash and file names, each tagged with Cortex results"><br><b>TheHive, case #6.</b> The evidence from the malware simulation, with VirusTotal, AlienVault OTX and MISP results attached by Cortex.</td>
<td width="50%" valign="top"><img src="./docs/images/thehive-case-closed.png" alt="TheHive close case dialog: status true positive, impact no, with a summary listing T1059.001, T1105 and T1112"><br><b>The same case, closed</b> as a true positive after containment, cleanup and validation.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="./docs/images/n8n-triage-workflow.png" alt="n8n workflow: Wazuh alert webhook, normalize alert, AI SOC triage engine using Gemini, format report, send email"><br><b>AI triage in n8n</b>, from the Wazuh alert to the email report.</td>
<td width="50%" valign="top"><img src="./docs/images/ai-triage-report.png" alt="AI triage report for a successful SSH login outside business hours, with a high risk level and four recommended actions"><br><b>The report it writes:</b> summary, risk level, recommended actions and the next step.</td>
</tr>
</table>

**Wazuh threat hunting**, looking across seven days of alerts.

<img src="./22-learning-projects/02-threat-hunting-module-exploration/images/1.png" alt="Wazuh Threat Hunting dashboard with alert totals, authentication failures, MITRE ATT&CK breakdown and alerts per agent" width="850">

## 🧭 Architecture

<p align="center">
  <img src="./docs/images/architecture.webp" alt="Sysmon events go from a Windows endpoint to the Wazuh agent and manager, alerts go to TheHive, Cortex enriches them, and indicators sync with MISP" width="950">
</p>

The [architecture page](./docs/architecture.md) has the original full-size picture and a detailed workflow diagram.

## 🏁 The six capstones

| ID | Capstone | The question behind it |
|---|---|---|
| 19 | [SOC + SOAR malware incident response](./19-capstone-soc-soar-malware-incident-response/) | Can one alert be followed all the way to shared threat intelligence? |
| 20 | [AI-driven alert triage](./20-ai-driven-soc-alert-triage-automation/) | How much of the first look at an alert can be prepared for the analyst? |
| 24 | [AWS IAM identity security automation](./24-aws-iam-identity-security-automation-capstone/) | What should happen in the minutes after an AWS key leaks? |
| 25 | [Secure AWS infrastructure](./25-aws-secure-infrastructure-mvp/) | What does a small, well-guarded AWS environment look like in Terraform? |
| 26 | [GenAI detection-as-code, version 1](./26-genai-detection-as-code-cicd-wazuh-n8n-thehive/) | How do you stop a bad detection rule before it reaches the SIEM? |
| 27 | [GenAI detection-as-code, version 2](./27-genai-detection-as-code-v2-mcp-rag-agentic-wazuh-n8n-thehive/) | What changes when the AI app has tools, memory and agents? |

The [capstones page](./docs/capstones.md) walks through each one: the steps, the tools and why it matters.

## 🗂️ Project index

### 🧱 1. Platform buildout and core SOC architecture

| ID | Project | Focus Area | What It Covers |
|---|---|---|---|
| 00 | [Installation & Setup Guide](./00-installation-and-setup-guide/) | Stack deployment | AWS EC2, Docker, Wazuh, TheHive, MISP, Cortex, agents, and tool integrations |
| 01 | [Core SOC Ecosystem on AWS](./01-core-soc-ecosystem/) | Architecture & workflow | Detect → Enrich → Investigate → Manage operating model across the full SOC stack |

### 🛡️ 2. Detection engineering, monitoring and threat validation

| ID | Project | Focus Area | What It Covers |
|---|---|---|---|
| 02 | [SSH Brute Force Detection & Real-Time Alerting](./02-wazuh-ssh-bruteforce-alerting-setup/) | Authentication abuse detection | Threshold-based Wazuh alerting, source-IP grouping, Slack notifications |
| 03 | [Real SSH Brute Force Incident Response](./03-real-ssh-bruteforce-incident-response/) | Detection → IR workflow | Triage, investigation, containment, TheHive case management, MISP sharing |
| 04 | [Behavior-Based HTTP Anomaly Detection](./04-behavior-based-http-anomaly-detection/) | ML-assisted anomaly detection | OpenSearch ML, anomaly-based web behavior monitoring, Slack + TheHive escalation |
| 05 | [Wazuh + Sysmon Advanced Windows Monitoring](./05-wazuh-sysmon-windows/) | Windows endpoint detection | PowerShell, LOLBins, DNS C2, LSASS access, custom Sysmon visibility |
| 06 | [AWS CloudTrail EC2 Monitoring with Wazuh](./06-aws-cloudtrail-ec2-monitoring-wazuh/) | Cloud security monitoring | CloudTrail ingestion, EC2 action visibility, cloud-centric SOC monitoring |
| 07 | [Sysmon for Linux + Wazuh SIEM](./07-sysmon-linux-endpoint-detection/) | Linux detection engineering | Sysmon for Linux telemetry, decoding, custom rules, noise reduction |
| 08 | [Suricata IDS + Wazuh SIEM](./08-suricata-network-threat-detection/) | Network IDS integration | Suricata alerts, decoders, rules, MITRE enrichment, SOC-ready parsing |
| 09 | [Wazuh + VirusTotal Integration](./09-wazuh-virustotal-integration/) | Threat intel enrichment | FIM + VirusTotal validation + active response + TheHive visibility |

### 🌐 3. Web security, threat hunting and active response

| ID | Project | Focus Area | What It Covers |
|---|---|---|---|
| 10 | [Apache + ModSecurity + Wazuh](./10-apache-wazuh-modsecurity-waf/) | Web application security monitoring | Apache WAF deployment, OWASP CRS, web attack telemetry into Wazuh |
| 11 | [NGINX + ModSecurity + Wazuh](./11-nginx-wazuh-modsecurity-waf/) | Web layer detection engineering | NGINX WAF build, active blocking, SOC visibility, MITRE mapping |
| 12 | [Fail2Ban + ModSecurity IP Blocking](./12-fail2ban-modsecurity-ip-block/) | Automated containment | Repeated attack detection, automatic host-level IP blocking, containment workflow |
| 13 | [DNS Threat Hunting Project](./13-dns-threat-hunting-project/) | DNS hunting & enrichment | Sysmon DNS telemetry, DNS-Stats, AlienVault OTX, enriched alerting |
| 14 | [Automated DNS Sinkholing](./14-automated-dns-sinkholing-wazuh/) | Active response automation | Detection → validation → sinkholing → endpoint-level malicious domain blocking |
| 15 | [Osquery Endpoint Visibility](./15-osquery-endpoint-visibility-wazuh/) | Endpoint instrumentation | SQL-based endpoint telemetry, visibility expansion, Wazuh integration |
| 16 | [Snort IDS + Wazuh Integration](./16-snort-ids-wazuh-integration/) | Signature-based network detection | Custom Snort rules, attack simulation, Wazuh monitoring pipeline |
| 17 | [Zeek Network Monitoring + Wazuh](./17-zeek-network-monitoring-wazuh/) | Network security monitoring | DNS, TLS, rejected connections, scan behavior, NSM-style visibility |
| 18 | [Auditd Credential Access Hunting](./18-auditd-wazuh-credential-access-hunting/) | Linux credential access hunting | auditd rules, exec monitoring, key file access telemetry, Wazuh custom rules |

### 🚀 4. Capstones, automation, dashboards and extensions

| ID | Project | Focus Area | What It Covers |
|---|---|---|---|
| 19 | [SOC + SOAR Malware Incident Response Capstone](./19-capstone-soc-soar-malware-incident-response/) | Full IR lifecycle | Detection, case management, Cortex enrichment, MISP sharing, reporting |
| 20 | [AI-Driven SOC Alert Triage Automation](./20-ai-driven-soc-alert-triage-automation/) | SOAR-style automation | Wazuh → n8n → Gemini → analyst-ready email triage workflow |
| 21 | [Wazuh Dashboard Engineering & Security Visualization](./21-dashboards/) | Dashboard engineering | Dedicated dashboards for threat monitoring, ATT&CK coverage, and compliance, plus additional project-embedded dashboards in SSH brute-force, Suricata, and Zeek workflows |
| 22 | [Wazuh Module Exploration & Learning Projects](./22-learning-projects/) | Structured feature exploration | IT hygiene, threat hunting, discover indices, vulnerability detection exploration |
| 23 | [Other Projects](./23-other-projects/) | Supporting research & tuning work | Supplementary PDFs around rule tuning and detection refinement |
| 24 | [AWS IAM Identity Security Automation Capstone](./24-aws-iam-identity-security-automation-capstone/) | Cloud identity security automation capstone | Four-flow prototype for AWS identity triage, IAM containment, hygiene monitoring, TheHive integration, and closure sync |
| 25 | [Secure AWS Infrastructure MVP](./25-aws-secure-infrastructure-mvp/) | Secure cloud infrastructure engineering MVP | Terraform VPC segmentation, bastion/private subnet design, IAM least privilege, Checkov scanning, remediation automation, CloudTrail, VPC Flow Logs, AWS Config, GuardDuty, and portfolio report packaging |
| 26 | [GenAI Detection-as-Code CI/CD for Wazuh, n8n, TheHive & OWASP LLM](./26-genai-detection-as-code-cicd-wazuh-n8n-thehive/) | AI security + detection-as-code capstone | GitHub PR CI, Wazuh controlled deployment, AI-demo runtime telemetry, OWASP LLM/ATLAS enrichment, Slack, TheHive cases, audit tables, dashboard collector, error handling, and closure sync |
| 27 | [GenAI Detection-as-Code V2: MCP, RAG/Memory & Agentic AI Security Operations](./27-genai-detection-as-code-v2-mcp-rag-agentic-wazuh-n8n-thehive/) | Advanced AI security operations capstone | Flow A2 AI-security CI, Flow B2 controlled Wazuh/policy deployment, Flow C2 MCP/RAG/agentic runtime triage, Flow E policy monitor, Flow F regression replay, Flow G false-positive analytics, SOC dashboard rollup, TheHive case templates, Slack evidence, DataTables, Wazuh rules/decoders, and project reporting |

The skills shown in each section are listed in the [full project index](./docs/project-index.md).

## 🔐 Where this ran

Everything was built and tested in my own lab on AWS: Ubuntu servers for Wazuh, TheHive, Cortex and MISP, with Windows and Linux endpoints sending telemetry. Attacks were simulated against my own systems, except project 03, where the attacker was real.

Please use the techniques here only on systems you own or have permission to test. The [ethical use section](./docs/repository-guide.md#%EF%B8%8F-ethical--responsible-use) says more.

## 🧾 Reading order

1. [Installation guide](./00-installation-and-setup-guide/), if you want to build it yourself
2. [Core SOC ecosystem](./01-core-soc-ecosystem/), for how the tools fit together
3. Projects 02 to 18, in any order
4. The six capstones
5. [Dashboards](./21-dashboards/) and [Wazuh module explorations](./22-learning-projects/)

```bash
git clone https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS.git
```

Most folders have their own README, commands, configuration files, troubleshooting notes and interview questions.

## 📚 More detail

| Page | What is in it |
|---|---|
| [About this portfolio](./docs/overview.md) | Original introduction, all badges, highlights, learning outcomes and role fit |
| [Architecture](./docs/architecture.md) | Full-size architecture picture and workflow diagram |
| [Project index](./docs/project-index.md) | Every project with focus badges and skills |
| [Capstones](./docs/capstones.md) | The six capstones in depth, dashboards and learning projects |
| [Tools and skills](./docs/tools-and-skills.md) | Full tool list, hands-on skills and the skills heatmap |
| [Repository guide](./docs/repository-guide.md) | Folder tree, documentation style, environment and intended use |

## 👨‍💻 Author

**Abdul Rehman**, SOC analyst in Jubail, Saudi Arabia. I'm looking for an on-site role in Saudi Arabia or the UAE: SOC analyst, detection engineering, SIEM or security automation. Remote works too.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/abdul4rehman215)
[![Email](https://img.shields.io/badge/Email-EE0000?style=for-the-badge&logo=gmail&logoColor=white)](mailto:abdul4rehman215@gmail.com)
[![GitHub](https://img.shields.io/badge/More%20projects-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/abdul4rehman215)
[![Project post](https://img.shields.io/badge/LinkedIn-Project%20Post-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/posts/abdul4rehman215_soc-soar-ecosystem-on-aws-portfolio-activity-7436500914733215744-H781)

If this helped you, a star helps other people find it ⭐
