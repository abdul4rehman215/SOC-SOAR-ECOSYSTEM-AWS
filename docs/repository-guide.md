[Back to the front page](../README.md)

# 🗂️ Repository Structure

This repository is organized as a **connected SOC/SOAR portfolio ecosystem**, progressing from **platform buildout**, to **detection engineering**, to **incident response**, **automation**, **dashboarding**, and **extended learning projects**.

```text
SOC-SOAR-ECOSYSTEM-AWS/
│
├── 00-installation-and-setup-guide/                  # AWS setup, Docker, Wazuh, TheHive, MISP, Cortex, integrations
├── 01-core-soc-ecosystem/                            # Core SOC/SOAR architecture, workflow, and stack overview
│
├── 02-wazuh-ssh-bruteforce-alerting-setup/           # Authentication abuse detection and alerting
├── 03-real-ssh-bruteforce-incident-response/         # Full SSH brute-force investigation and response workflow
├── 04-behavior-based-http-anomaly-detection/         # OpenSearch ML-based HTTP anomaly detection
├── 05-wazuh-sysmon-windows/                          # Windows endpoint monitoring and detection engineering
├── 06-aws-cloudtrail-ec2-monitoring-wazuh/           # AWS CloudTrail + EC2 security visibility
├── 07-sysmon-linux-endpoint-detection/               # Sysmon for Linux + Wazuh detection engineering
├── 08-suricata-network-threat-detection/             # Suricata IDS integration and network detection
├── 09-wazuh-virustotal-integration/                  # IOC enrichment and file reputation validation
│
├── 10-apache-wazuh-modsecurity-waf/                  # Apache + ModSecurity + Wazuh web security monitoring
├── 11-nginx-wazuh-modsecurity-waf/                   # NGINX + ModSecurity + Wazuh web security monitoring
├── 12-fail2ban-modsecurity-ip-block/                 # Automated IP blocking and containment workflow
├── 13-dns-threat-hunting-project/                    # DNS hunting, enrichment, and suspicious domain analysis
├── 14-automated-dns-sinkholing-wazuh/                # Automated DNS sinkholing and active response
├── 15-osquery-endpoint-visibility-wazuh/             # Osquery-based endpoint visibility and telemetry expansion
├── 16-snort-ids-wazuh-integration/                   # Snort IDS + Wazuh correlation pipeline
├── 17-zeek-network-monitoring-wazuh/                 # Zeek network monitoring and NSM-style visibility
├── 18-auditd-wazuh-credential-access-hunting/        # Linux credential-access hunting with auditd
│
├── 19-capstone-soc-soar-malware-incident-response/   # Flagship end-to-end SOC + SOAR malware IR capstone
│   ├── part01-windows-malware-detection-and-analysis/
│   └── part02-incident-response-case-management-threat-intel/
│
├── 20-ai-driven-soc-alert-triage-automation/         # Wazuh → n8n → Gemini analyst triage automation
│
├── 21-dashboards/                                    # Security visualization and dashboard engineering
│   ├── 01-soc-threat-monitoring-dashboard/
│   ├── 02-soc-mitre-attack-coverage-dashboard/
│   └── 03-soc-compliance-cis-benchmark-dashboard/
│
├── 22-learning-projects/                             # Wazuh module exploration and feature deep-dives
│   ├── 01-it-hygiene-module-exploration/
│   ├── 02-threat-hunting-module-exploration/
│   ├── 03-exploring-discovery-indexes/
│   └── 04-vulnerability-detection-module-exploration/
│
├── 23-other-projects/                                # Supplementary security work and supporting PDFs
├── 24-aws-iam-identity-security-automation-capstone/ # AWS IAM identity triage, containment, hygiene, and case-closure automation capstone
├── 25-aws-secure-infrastructure-mvp/                 # Secure AWS infrastructure MVP with Terraform, IAM hardening, scanning, remediation, Config, GuardDuty, and VPC Flow Logs
├── 26-genai-detection-as-code-cicd-wazuh-n8n-thehive/ # GenAI detection-as-code CI/CD, Wazuh deployment, runtime triage, TheHive cases, audit/dashboard workflows
├── 27-genai-detection-as-code-v2-mcp-rag-agentic-wazuh-n8n-thehive/ # GenAI Detection-as-Code V2 for MCP, RAG/memory, agentic AI runtime security, regression, FP analytics, and SOC metrics
├── resources/                                        # Shared logos, diagrams, screenshots, and architecture visuals
└── README.md
````

---

# 🧱 Portfolio Structure at a Glance

```text
SOC-SOAR-ECOSYSTEM-AWS/
├── 🔹 Platform Buildout & Core SOC Architecture
├── 🔹 Detection Engineering, Monitoring & Threat Validation
├── 🔹 Web Security, Threat Hunting & Active Response
├── 🔹 Capstones, Automation, Dashboards & Portfolio Extensions
└── README.md
```

---

# 🧾 Common Project Structure

Most implementation-heavy folders in this repository follow a **practical project documentation pattern** like this:

```text
project-name/
├── README.md                 # Project overview, architecture, implementation flow, outcomes
├── commands.sh               # Commands executed during setup, testing, and validation
├── architecture-notes.txt    # Design logic, workflow thinking, and project structure
├── troubleshooting.md        # Fixes, validation notes, and common issues
├── interview_qna.md          # Interview-focused explanation of the project
├── configs/                  # Tool configs, rules, XML, JSON, YAML, or agent settings
├── scripts/                  # Python, Bash, PowerShell, or JavaScript automation
├── rules/                    # Detection rules, decoders, or custom monitoring logic
├── notes/                    # Analyst notes, timelines, lessons learned, IOC tracking
├── artifacts/                # Evidence files, outputs, screenshots, or generated reports
└── images/                   # Diagrams, validation screenshots, and supporting visuals
```

> Not every folder contains every item above, but this reflects the **overall documentation and implementation style** used throughout the portfolio.

---

# 🧪 How To Use

```bash
# Clone the repository
git clone https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS.git
cd SOC-SOAR-ECOSYSTEM-AWS
````

This repository is best explored as a **connected portfolio**, not as random standalone folders.

**Best approach:**

* Start with the **setup and core architecture**
* Move into the **implementation projects**
* Finish with the **capstone, automation, and dashboards**

> Each major folder is readable on its own, but together they show the full SOC/SOAR ecosystem workflow.

---

# 🧾 How to Navigate This Repository

### Recommended reading order

1. **[00-installation-and-setup-guide](../00-installation-and-setup-guide/)**
   Build and understand the core infrastructure, deployments, and integrations.

2. **[01-core-soc-ecosystem](../01-core-soc-ecosystem/)**
   Understand the overall SOC/SOAR architecture, tool roles, and workflow model.

3. **[02–18 project folders](../)**
   Explore the hands-on implementation projects across:

   * endpoint detection
   * network monitoring
   * web security
   * cloud visibility
   * threat hunting
   * active response

4. **[19-capstone-soc-soar-malware-incident-response](../19-capstone-soc-soar-malware-incident-response/)**
   Review the main end-to-end SOC + SOAR incident workflow.

5. **[20-ai-driven-soc-alert-triage-automation](../20-ai-driven-soc-alert-triage-automation/)**
   Review the automation and AI-assisted analyst triage pipeline.

6. **[24-aws-iam-identity-security-automation-capstone](../24-aws-iam-identity-security-automation-capstone/)**
   Review the four-flow AWS IAM identity security automation capstone covering triage, containment, IAM hygiene monitoring, TheHive integration, and closure sync.

7. **[25-aws-secure-infrastructure-mvp](../25-aws-secure-infrastructure-mvp/)**
   Review the secure AWS infrastructure MVP covering Terraform provisioning, public/private subnet design, bastion access, IAM hardening, Checkov scanning, remediation automation, AWS Config, GuardDuty, and VPC Flow Logs.

8. **[26-genai-detection-as-code-cicd-wazuh-n8n-thehive](../26-genai-detection-as-code-cicd-wazuh-n8n-thehive/)**
   Review the GenAI detection-as-code capstone covering GitHub PR validation, controlled Wazuh deployment, AI demo runtime telemetry, Slack triage, TheHive case promotion, audit tables, dashboard collection, error handling, and closure synchronization.

9. **[27-genai-detection-as-code-v2-mcp-rag-agentic-wazuh-n8n-thehive](../27-genai-detection-as-code-v2-mcp-rag-agentic-wazuh-n8n-thehive/)**
   Review the MVP V2 GenAI security operations capstone covering Flow A2 AI-security CI, Flow B2 controlled Wazuh/policy deployment, Flow C2 MCP/RAG/agentic runtime triage, Flow E policy monitoring, Flow F regression replay, Flow G false-positive analytics, and SOC dashboard metrics.

10. **[21-dashboards](../21-dashboards/)** and **[22-learning-projects](../22-learning-projects/)**
   Explore visibility engineering, dashboarding, and feature/module exploration.

---

# 📚 Documentation Style Across Projects

Most folders follow a practical documentation pattern so the work is easy to review.

Common files include:

* `README.md` → project overview, implementation flow, architecture, and results
* `commands.sh` → commands executed during setup, testing, or validation
* `architecture-notes.txt` → design logic, workflow thinking, and project structure
* `troubleshooting.md` → fixes, validation notes, and common issues
* `interview_qna.md` → interview-style explanation of the project
* `scripts/`, `configs/`, `rules/`, `notes/` → implementation assets and supporting material
* `artifacts/`, PDFs, or images → screenshots, outputs, diagrams, and supporting evidence

This structure keeps the repository useful as both a **portfolio showcase** and a **technical reference**.

---

# 🔐 Execution Environment

All projects in this repository were built and tested in **controlled AWS-based lab environments** designed to simulate realistic SOC, detection engineering, incident response, and security automation workflows.

**Environment characteristics:**

- **AWS EC2 lab infrastructure** for hosting the SOC/SOAR stack and test systems
- **Ubuntu Linux servers** for Wazuh, TheHive, Cortex, MISP, Docker, and supporting services
- **Windows and Linux endpoints** for endpoint telemetry, malware-behavior simulation, and investigation workflows
- **Containerized deployments** where required for repeatable setup and integration
- **Isolated monitoring and simulation workflows** for endpoint, network, web, and cloud security visibility
- **Structured outputs and evidence artifacts** including configs, logs, dashboards, scripts, notes, and response documentation

This portfolio was built to reflect **practical analyst and engineering execution quality**, not just tool installation.

---

# 🎯 Intended Use

This repository is designed to support:

- **SOC analyst skill development**
- **Detection engineering practice**
- **Incident response and case management learning**
- **Threat intelligence enrichment and sharing workflows**
- **Blue-team security monitoring and alert triage**
- **SOAR and security automation portfolio development**
- **Open-source SOC/SOAR architecture learning on AWS**

The projects are intended for **defensive security education, portfolio demonstration, workflow understanding, and professional skill development**.

---

# ⚖️ Ethical & Responsible Use

All simulations, detections, and validation activities in this repository were conducted:

- In **controlled lab environments**
- Against **self-built, test, or intentionally safe systems**
- For **defensive security, detection engineering, incident response, and educational purposes**
- Using **authorized data, generated telemetry, or lab-safe simulations**

This repository does **not** promote unauthorized access, misuse, or testing against real-world systems without permission.

The techniques and workflows shown here are intended strictly for:

- **Blue-team training**
- **SOC engineering practice**
- **Detection and monitoring improvement**
- **Incident response education**
- **Responsible security portfolio development**

Use everything here **ethically, legally, and only in approved environments**.

---

# 🎯 Open to Roles

This portfolio is aligned with roles involving **security monitoring, detection engineering, incident response, threat intelligence, and security automation**.

### Suitable Roles

- **SOC Analyst (Tier 1 / Tier 2)**
- **Detection Engineer**
- **SIEM / SOC Engineer**
- **Incident Response Analyst**
- **DFIR Analyst**
- **Threat Hunting Analyst**
- **Security Automation / SOAR Engineer**
- **Cloud Security Analyst / Cloud Security Engineer**
- **AI Security / GenAI Security Operations Engineer**
- **Blue Team Security Engineer**
- **Security Operations Engineer**
- **Junior-to-Mid Security Engineer** focused on defensive operations
