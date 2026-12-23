[Back to the front page](../README.md)

# 🧩 Subproject Highlights

## 📂 Dashboard & Visualization Projects

This repository includes both **dedicated dashboard engineering projects** and **project-specific operational dashboards** built inside specific detection and incident-response workflows.

Some dashboards live inside their related project folders because they are tightly coupled to the telemetry, use case, and operational scenario of that project.

### 1) Dedicated Dashboard Engineering Project
Inside **[21-dashboards](../21-dashboards/)**:

- [01: SOC Threat Monitoring Dashboard](../21-dashboards/01-soc-threat-monitoring-dashboard/)
- [02: SOC MITRE ATT&CK Coverage Dashboard](../21-dashboards/02-soc-mitre-attack-coverage-dashboard/)
- [03: SOC Compliance & CIS Benchmark Dashboard](../21-dashboards/03-soc-compliance-cis-benchmark-dashboard/)

### Additional Dashboards Embedded in Projects
These dashboards are stored inside individual project folders because they support that specific detection, monitoring, or incident-response workflow:

- [03: SOC SSH Brute Force Incident Analysis Dashboard (NDJSON)](../03-real-ssh-bruteforce-incident-response/SOC%20%E2%80%93%20SSH%20Brute%20Force%20Incident%20Analysis.ndjson)
- [08: Suricata Network Threat Detection Dashboard](../08-suricata-network-threat-detection/dashboard-agent-group/)
- [17: Zeek Network Security Monitoring & Threat Hunting Dashboard](../17-zeek-network-monitoring-wazuh/dashboards/)

### 🧠 What These Dashboards Cover

Across the repository, dashboard work supports:

- **SOC threat monitoring and alert visibility**
- **MITRE ATT&CK coverage visualization**
- **Compliance and CIS benchmark monitoring**
- **Suricata-based network threat visibility**
- **Zeek-based network security monitoring and threat hunting**
- **SSH brute-force incident analysis and operational visibility**

> This gives the portfolio both **centralized dashboard engineering depth** and **use-case-specific operational dashboards** embedded directly inside relevant projects.

---

## 📚 Learning Exploration Projects

These projects extend the portfolio beyond implementation by focusing on **feature understanding, analyst thinking, platform depth, and practical use-case exploration**.

Inside **[22-learning-projects](../22-learning-projects/)**:

- [01: IT Hygiene Module Exploration](../22-learning-projects/01-it-hygiene-module-exploration/)
- [02: Threat Hunting Module Exploration](../22-learning-projects/02-threat-hunting-module-exploration/)
- [03: Discover Indices Exploration](../22-learning-projects/03-exploring-discovery-indexes/)
- [04: Vulnerability Detection Module Exploration](../22-learning-projects/04-vulnerability-detection-module-exploration/)

### 🧠 What These Learning Projects Cover

Across this section, the learning projects support:

- **Deeper Wazuh platform understanding**
- **Analyst-focused feature exploration**
- **Threat hunting visibility and workflow awareness**
- **Security data discovery and index-level understanding**
- **Vulnerability detection module exploration and practical value**
- **Better appreciation of underused but high-impact SOC capabilities**

> This gives the portfolio not only **implementation depth**, but also **feature-level platform understanding** that strengthens analyst reasoning, investigation quality, and overall SOC maturity.

---

# 🏁 Flagship Capstone Projects

These flagship projects represent the **strongest end-to-end portfolio work** in this repository.  
Together, they show practical capability across **SOC operations, detection engineering, case management, threat intelligence, automation, and analyst-ready reporting**.

## 🚨 Flagship Capstone 01: End-to-End SOC + SOAR Malware Incident Response (Project 19)

<div align="center">

`Detect` ➜ `Analyze` ➜ `Escalate` ➜ `Enrich` ➜ `Investigate` ➜ `Contain` ➜ `Share IOCs`

</div>

<div align="center">

<img src="https://img.shields.io/badge/🖥️%20Detect%20on%20Endpoint-3F51B5?style=flat-square"/>
<img src="https://img.shields.io/badge/→-444444?style=flat-square"/>
<img src="https://img.shields.io/badge/🔎%20Analyze%20Telemetry-5E35B1?style=flat-square"/>
<img src="https://img.shields.io/badge/→-444444?style=flat-square"/>
<img src="https://img.shields.io/badge/📂%20Create%20Case-00897B?style=flat-square"/>
<img src="https://img.shields.io/badge/→-444444?style=flat-square"/>
<img src="https://img.shields.io/badge/🧠%20Enrich%20Observables-7B1FA2?style=flat-square"/>
<img src="https://img.shields.io/badge/→-444444?style=flat-square"/>
<img src="https://img.shields.io/badge/🛡️%20Investigate%20%26%20Contain-C62828?style=flat-square"/>
<img src="https://img.shields.io/badge/→-444444?style=flat-square"/>
<img src="https://img.shields.io/badge/📤%20Share%20to%20MISP-1565C0?style=flat-square"/>

</div>

### 🧩 Integrated Components Used

- **Windows Endpoint + Sysmon** for malware-behavior telemetry
- **Wazuh** for detection, correlation, and alert generation
- **TheHive** for case creation, incident tracking, and analyst workflow
- **Cortex** for observable enrichment and investigation support
- **MISP** for IOC sharing and threat intelligence feedback loop
- **Structured notes, timelines, IOC tracking, and response documentation** for full case lifecycle handling

### 🎯 What This Capstone Simulates

This capstone represents a **realistic SOC-to-IR escalation workflow** where suspicious endpoint activity is:

- detected through endpoint telemetry
- validated and triaged as a true security event
- escalated into structured case management
- enriched with investigation context and observables
- mapped into the incident response lifecycle
- converted into intelligence that can be shared back into the ecosystem

It is a full **Detect → Investigate → Respond → Share Intelligence** portfolio implementation.

### ✅ Outcome Statement

This project demonstrates the ability to execute a **complete SOC + SOAR malware incident response workflow** from endpoint detection to investigation, containment, documentation, and validated IOC sharing.

**Project link:** [19-capstone-soc-soar-malware-incident-response](../19-capstone-soc-soar-malware-incident-response/)

---

## 🤖 Flagship Capstone 02: AI-Driven SOC Alert Triage Automation (Project 20)

<div align="center">

`Receive Alert` ➜ `Normalize` ➜ `Orchestrate` ➜ `AI Triage` ➜ `Format Report` ➜ `Notify Analyst`

</div>

<div align="center">

<img src="https://img.shields.io/badge/🚨%20Receive%20Wazuh%20Alert-C62828?style=flat-square"/>
<img src="https://img.shields.io/badge/→-444444?style=flat-square"/>
<img src="https://img.shields.io/badge/🧹%20Normalize%20Payload-3949AB?style=flat-square"/>
<img src="https://img.shields.io/badge/→-444444?style=flat-square"/>
<img src="https://img.shields.io/badge/⚙️%20n8n%20Orchestration-00897B?style=flat-square"/>
<img src="https://img.shields.io/badge/→-444444?style=flat-square"/>
<img src="https://img.shields.io/badge/🧠%20Gemini%20AI%20Triage-7B1FA2?style=flat-square"/>
<img src="https://img.shields.io/badge/→-444444?style=flat-square"/>
<img src="https://img.shields.io/badge/📧%20Generate%20HTML%20Report-F57C00?style=flat-square"/>
<img src="https://img.shields.io/badge/→-444444?style=flat-square"/>
<img src="https://img.shields.io/badge/📨%20Send%20Analyst%20Notification-1565C0?style=flat-square"/>

</div>

### 🧩 Integrated Components Used

- **Wazuh custom integration** for forwarding alerts
- **n8n workflow automation** for orchestration
- **JavaScript normalization logic** for structured payload cleanup
- **Gemini AI prompt engineering** for security-focused triage summarization
- **HTML report formatting** for analyst-friendly severity-based output
- **SMTP / email delivery pipeline** for direct notification workflow

### 🎯 What This Capstone Simulates

This project represents a **modern SOC automation workflow** where raw alerts are transformed into analyst-ready intelligence by:

- receiving live security alerts from Wazuh
- cleaning and structuring the alert payload
- routing the event through an automation workflow
- generating AI-assisted triage summaries
- converting analysis into readable HTML reporting
- delivering concise actionable output to the analyst

It is a full **Alert → Context → Triage → Reporting** automation pipeline.

### ✅ Outcome Statement

This project demonstrates the ability to build a **practical AI-assisted SOC alert triage workflow** that reduces analyst effort, improves context delivery, and shows strong security automation thinking.

**Project link:** [20-ai-driven-soc-alert-triage-automation](../20-ai-driven-soc-alert-triage-automation/)

---

## ☁️ Flagship Capstone 03: AWS IAM Identity Security Automation (Project 24)

<div align="center">

`Ingest Finding` ➜ `Enrich Identity Context` ➜ `Contain Access` ➜ `Open / Promote Case` ➜ `Monitor Hygiene` ➜ `Sync Closure`

</div>

<div align="center">

<img src="https://img.shields.io/badge/☁️%20Ingest%20AWS%20Identity%20Finding-FF9900?style=flat-square"/>
<img src="https://img.shields.io/badge/→-444444?style=flat-square"/>
<img src="https://img.shields.io/badge/🧠%20Enrich%20IAM%20%26%20CloudTrail%20Context-3949AB?style=flat-square"/>
<img src="https://img.shields.io/badge/→-444444?style=flat-square"/>
<img src="https://img.shields.io/badge/🛑%20Contain%20Access%20Key-C62828?style=flat-square"/>
<img src="https://img.shields.io/badge/→-444444?style=flat-square"/>
<img src="https://img.shields.io/badge/📂%20TheHive%20Alert%20%26%20Case-7B1FA2?style=flat-square"/>
<img src="https://img.shields.io/badge/→-444444?style=flat-square"/>
<img src="https://img.shields.io/badge/🧹%20Scheduled%20IAM%20Hygiene-00897B?style=flat-square"/>
<img src="https://img.shields.io/badge/→-444444?style=flat-square"/>
<img src="https://img.shields.io/badge/🔁%20Closure%20Sync%20to%20Tracking-1565C0?style=flat-square"/>

</div>

### 🧩 Integrated Components Used

- **AWS GuardDuty / Security Hub / IAM / CloudTrail** for detection source, identity context, and audit trail validation
- **n8n** for multi-flow orchestration, normalization, branching, and scheduled automation
- **Slack** for analyst-facing triage, containment, hygiene, and closure notifications
- **TheHive 5** for alert creation, case promotion, and closure-state handling
- **n8n Data Tables** for lightweight operational state tracking
- **IAM credential report parsing** for scheduled hygiene review and proactive issue generation

### 🎯 What This Capstone Simulates

This capstone represents a **cloud identity security operations workflow** where AWS identity findings are:

- ingested and normalized from identity-focused AWS detections
- enriched with IAM and CloudTrail context before analyst action
- optionally contained through access-key deactivation flows
- pushed into TheHive for alerting and case handling
- expanded with proactive hygiene monitoring for missing MFA and stale credential issues
- synchronized back into tracking once the case lifecycle is closed

It is a full **Detect → Enrich → Contain → Track → Close** cloud identity automation implementation.

### ✅ Outcome Statement

This project demonstrates the ability to build a **multi-workflow AWS identity security automation capstone** that connects cloud detections, analyst notifications, ticketing, hygiene monitoring, and closure synchronization into one coherent SOC prototype.

**Project link:** [24-aws-iam-identity-security-automation-capstone](../24-aws-iam-identity-security-automation-capstone/)

---

## 🏰 Flagship Capstone 04: Secure AWS Infrastructure MVP (Project 25)

<div align="center">

`Architect` ➜ `Harden` ➜ `Validate` ➜ `Remediate` ➜ `Monitor`

</div>

<div align="center">

<img src="https://img.shields.io/badge/🏗️%20Terraform%20AWS%20Foundation-7B42BC?style=flat-square"/>
<img src="https://img.shields.io/badge/→-444444?style=flat-square"/>
<img src="https://img.shields.io/badge/🧱%20Public%20%2F%20Private%20Segmentation-1565C0?style=flat-square"/>
<img src="https://img.shields.io/badge/→-444444?style=flat-square"/>
<img src="https://img.shields.io/badge/🔐%20IAM%20Least%20Privilege-C62828?style=flat-square"/>
<img src="https://img.shields.io/badge/→-444444?style=flat-square"/>
<img src="https://img.shields.io/badge/🧪%20Checkov%20%2B%20Security%20Scan-F57C00?style=flat-square"/>
<img src="https://img.shields.io/badge/→-444444?style=flat-square"/>
<img src="https://img.shields.io/badge/🛠️%20Scripted%20Remediation-00897B?style=flat-square"/>
<img src="https://img.shields.io/badge/→-444444?style=flat-square"/>
<img src="https://img.shields.io/badge/👁️%20Config%20%2B%20GuardDuty%20Monitoring-3949AB?style=flat-square"/>

</div>

### 🧩 Integrated Components Used

- **Terraform** for VPC, subnet, routing, EC2, security group, S3, and CloudTrail infrastructure-as-code
- **AWS IAM** for least-privilege roles, MFA-based audit trust policy, instance profile design, and policy review logic
- **AWS CLI / Python / boto3** for security assessment, IAM automation, remediation, AWS Config, and GuardDuty setup
- **Checkov** for infrastructure security scanning and repeatable validation
- **CloudTrail, VPC Flow Logs, AWS Config, GuardDuty, EventBridge, and SNS** for continuous visibility and alerting
- **Diagrams, evidence artifacts, and long-form report** for professional portfolio documentation and interview walkthrough

### 🎯 What This Capstone Simulates

This capstone represents a **secure-by-design AWS foundation** where a small cloud environment is treated as a layered defensive system instead of a flat lab deployment.

It demonstrates how cloud infrastructure can be:

- architected with public/private subnet separation and controlled entry paths
- hardened with encrypted storage, restricted SSH, least-privilege IAM, and centralized logging
- assessed with repeatable scanning and configuration checks
- remediated with Python automation for common misconfigurations
- monitored continuously through CloudTrail, VPC Flow Logs, AWS Config, and GuardDuty
- documented as an interview-ready security engineering MVP

### ✅ Outcome Statement

This project demonstrates the ability to build a **production-minded AWS security infrastructure MVP** that connects architecture, hardening, validation, remediation, and monitoring into one clear cloud security engineering prototype.

**Project link:** [25-aws-secure-infrastructure-mvp](../25-aws-secure-infrastructure-mvp/)

---

## 🧬 Flagship Capstone 05: GenAI Detection-as-Code CI/CD for Wazuh (Project 26)

**[26-genai-detection-as-code-cicd-wazuh-n8n-thehive](../26-genai-detection-as-code-cicd-wazuh-n8n-thehive/)**

<div align="left">

<img src="https://img.shields.io/badge/🤖%20AI%20Security-7C3AED?style=flat-square"/>
<img src="https://img.shields.io/badge/🧬%20Detection%20as%20Code-0F766E?style=flat-square"/>
<img src="https://img.shields.io/badge/🛡️%20Wazuh%20CI%2FCD-0052CC?style=flat-square"/>
<img src="https://img.shields.io/badge/⚙️%20n8n%20Automation-EA4B71?style=flat-square"/>
<img src="https://img.shields.io/badge/TheHive%205-F59E0B?style=flat-square"/>
<img src="https://img.shields.io/badge/📊%20Audit%20Tables-00897B?style=flat-square"/>

</div>

This capstone extends the portfolio into modern **AI application security operations** by building a complete GenAI runtime detection and detection-engineering pipeline around Wazuh, GitHub, n8n, Slack, TheHive, and structured audit tables.

It is organized as a multi-workflow prototype:

- **Flow A: Detection CI validation:** GitHub pull request workflow for Wazuh XML, Sigma, metadata, mapping, staging, and replay validation.
- **Flow B: Controlled Wazuh deployment:** gated deployment path with approval signals, backup, checkout, staging, predeploy checks, activation, restart, postdeploy validation, and rollback path.
- **Flow C: Runtime GenAI triage:** AI demo app telemetry → Wazuh detection → n8n enrichment → Slack → TheHive alert/case/comment lifecycle → audit/dashboard rows.
- **Supporting workflows:** SOC dashboard event collector, global error/dead-letter handler, and TheHive case closure sync.

### 🧩 Integrated Components Used

- **GitHub PR events and labels** for detection-as-code workflow control
- **Wazuh manager and Wazuh agent** for rule validation and runtime GenAI alerting
- **Custom Wazuh rules/decoder** for prompt injection and unsafe output handling patterns
- **n8n** for CI validation, deployment orchestration, triage automation, dashboard events, and closure sync
- **OWASP LLM Top 10 and MITRE ATLAS-style mapping** for AI-security context
- **Slack** for analyst notification and operational evidence
- **TheHive 5** for alert creation, update-before-create logic, case promotion, comments, templates, and case closure synchronization
- **n8n DataTables** for CI runs, changed files, stage results, deployments, runtime alerts, audit events, case promotions, closure sync, dead letters, and dashboard metrics
- **AI demo app** producing structured guardrail telemetry for Wazuh localfile ingestion

### 🎯 What This Capstone Simulates

This capstone represents a production-style **AI-security detection engineering pipeline** where GenAI runtime risks are treated as first-class SOC telemetry:

- detection changes are validated before being merged or deployed
- Wazuh content deployment is controlled by CI status, labels, approval, and deploy signals
- AI-app guardrail events are detected by Wazuh rules and routed to n8n
- high-risk prompt-injection alerts are enriched, tracked, and promoted to TheHive cases
- runtime triage outcomes are sent to Slack and written into audit/dashboard tables
- closed TheHive cases synchronize back into the operational tracking layer

It is a full **Detection-as-Code → Controlled Deployment → Runtime Detection → Case Lifecycle → Audit Dashboard** implementation for GenAI security operations.

### ✅ Outcome Statement

This project demonstrates the ability to build an advanced **GenAI security SOC automation capstone** that connects detection engineering, CI/CD validation, Wazuh deployment safety, AI runtime telemetry, analyst notification, TheHive case handling, and operational auditability into one coherent MVP prototype.

**Project link:** [26-genai-detection-as-code-cicd-wazuh-n8n-thehive](../26-genai-detection-as-code-cicd-wazuh-n8n-thehive/)

---

## 🧠 Flagship Capstone 06: GenAI Detection-as-Code V2: MCP, RAG/Memory & Agentic AI Security Operations (Project 27)

**[27-genai-detection-as-code-v2-mcp-rag-agentic-wazuh-n8n-thehive](../27-genai-detection-as-code-v2-mcp-rag-agentic-wazuh-n8n-thehive/)**

<div align="left">

<img src="https://img.shields.io/badge/🧠%20MCP%20Security-7C3AED?style=flat-square"/>
<img src="https://img.shields.io/badge/🔎%20RAG%20%2F%20Memory%20Security-0F766E?style=flat-square"/>
<img src="https://img.shields.io/badge/🤖%20Agentic%20AI%20Risk-C62828?style=flat-square"/>
<img src="https://img.shields.io/badge/🛡️%20Wazuh%20Runtime%20Detection-0052CC?style=flat-square"/>
<img src="https://img.shields.io/badge/⚙️%20n8n%20SOC%20Automation-EA4B71?style=flat-square"/>
<img src="https://img.shields.io/badge/📊%20Regression%20%2B%20FP%20Analytics-00897B?style=flat-square"/>

</div>

This capstone is the **MVP V2 expansion** of the previous GenAI detection-as-code project. The earlier V1 implementation focused on AI-app prompt/output telemetry, detection CI/CD, controlled Wazuh deployment, TheHive case lifecycle, and audit/dashboard flows. V2 expands that model into the full GenAI action path:

```text
prompt → agent plan → MCP tool discovery/call/result → RAG retrieval → memory write → approval decision → SOC triage
```

It is organized as a multi-workflow AI Security Operations prototype:

- **Flow A2: AI Security Content CI:** validates Wazuh XML, Sigma, metadata, MCP manifest/policy bundle, tool-schema hashes, prompt policies, RAG/memory policies, agentic policies, case-template mappings, rule-family maps, DataTable schemas, and replay harness results.
- **Flow B2: Controlled Wazuh + Policy Deployment:** gates deployment using A2 pass labels, approval, and `/deploy-lab`, then stages Wazuh rules/decoders and policy bundles with backup, activation, postdeploy validation, and rollback-aware reporting.
- **Flow C2: Runtime MCP/RAG/Agentic SOC Triage:** processes Wazuh alerts for MCP tool misuse, RAG/memory poisoning, and agentic AI risk into Slack, TheHive alerts/cases/comments, and domain-specific DataTables.
- **Supporting workflows:** Flow E MCP runtime policy monitor, Flow F red-team replay/regression harness, Flow G false-positive analytics, and SOC dashboard V2 metrics rollup.

### 🧩 Integrated Components Used

- **GitHub PR events, labels, comments, and approval signals** for AI-security content governance
- **Wazuh rules and decoders** for MCP, RAG/memory, and agentic AI runtime events
- **n8n production workflows** for CI, deployment, runtime triage, analytics, and dashboard rollups
- **TheHive 5** alert/case templates, comments, sourceRef deduplication, and case-promotion evidence
- **Slack** for analyst-readable CI, deployment, runtime, regression, tuning, and dashboard notifications
- **n8n DataTables** for CI runs, deployments, MCP runtime events, RAG/memory events, agentic incidents, policy violations, regression runs, false-positive analytics, and dashboard metrics
- **Local demo labs** for MCP action security, RAG/memory poisoning, and agentic AI plan/approval misuse scenarios
- **Python, Bash, JavaScript, JSON, YAML, XML, and CSV artifacts** for scripts, policies, schemas, mappings, configs, rules, and validation fixtures

### 🎯 What This Capstone Simulates

This capstone represents a prototype SOC program for AI systems where GenAI applications are treated as operational security assets, not only model prompts.

It demonstrates how an AI-security workflow can:

- validate detection/policy changes before deployment
- gate Wazuh and policy-bundle deployment through approvals and CI labels
- detect risky MCP tool calls, RAG/memory poisoning, and agentic plan drift
- route alerts into Slack and TheHive with case templates and analyst context
- store runtime and governance evidence in DataTables
- replay red-team corpora to prevent rule regressions
- use closure and false-positive data to improve tuning
- summarize operational posture through dashboard rollup metrics

It is a full **AI Security Content CI → Controlled Deployment → Runtime MCP/RAG/Agentic Detection → Case Handling → Regression → False-Positive Analytics → SOC Metrics** implementation.

### ✅ Outcome Statement

This project demonstrates the ability to build a modern **GenAI / AI Security Operations capstone** that extends detection engineering into MCP, RAG/memory, and agentic AI security while preserving SOC-grade evidence, workflow governance, analyst notification, TheHive case handling, and measurable operational metrics.

**Project link:** [27-genai-detection-as-code-v2-mcp-rag-agentic-wazuh-n8n-thehive](../27-genai-detection-as-code-v2-mcp-rag-agentic-wazuh-n8n-thehive/)

---

## 🌟 Why These Flagship Capstones Matter

Together, these flagship projects show:

- **traditional SOC depth** through detection, investigation, incident response, and intelligence sharing
- **modern SOC capability** through automation, orchestration, and AI-assisted analyst support
- **cloud-focused identity operations capability** through enrichment, containment, hygiene monitoring, and lifecycle synchronization
- **cloud infrastructure security engineering capability** through Terraform provisioning, network segmentation, IAM hardening, scanning, remediation, AWS Config, GuardDuty, and defense-in-depth documentation
- **AI-security detection engineering capability** through GenAI telemetry, OWASP LLM mapping, prompt-injection detection, controlled deployment, TheHive case promotion, and audit/dashboard workflows
- **advanced GenAI security operations capability** through MCP tool-risk detection, RAG/memory poisoning detection, agentic AI plan/approval monitoring, regression testing, false-positive analytics, and SOC posture metrics
- **portfolio-level execution** across both defensive operations and workflow engineering

They are the strongest proof in this repository that the portfolio goes beyond tool setup and demonstrates **end-to-end security operations capability** across investigation, AI-assisted triage, cloud identity automation, secure AWS infrastructure engineering, GenAI detection-as-code, MCP/RAG/agentic AI security operations, and lifecycle closure.
