# Automated SOC Detection, Enrichment & Incident Response Lab

An end-to-end Security Operations Center (SOC) home lab engineered to simulate real-world endpoint telemetry ingestion, custom threat detection, automated threat intelligence enrichment, case management, and SOC team alerting.

---

## Architecture & Workflow Pipeline

```
[Windows 11 Endpoint]
   │  Sysmon (Olaf Hartong Modular Config) + Wazuh Agent
   ▼
[Wazuh SIEM Manager (Proxmox VM)]
   │  Custom Rule ID 100002 (MITRE ATT&CK T1003 - Credential Dumping)
   │  JSON Webhook Integration (<integration>)
   ▼
[Shuffle SOAR Workflow]
   ├─► 1. Regex Capture Group ──► Extracts SHA256 File Hash
   ├─► 2. VirusTotal v3 API   ──► Queries File Reputation Report
   ├─► 3. TheHive 6.0 API     ──► Creates Severity-2 Alert & Case Queue
   └─► 4. Shuffle Email App   ──► Dispatches Formatted Alert Notification to SOC Analysts
```

---

## Lab Stack & Components

| Layer | Technology | Role in Lab |
| :--- | :--- | :--- |
| **Virtualization** | Proxmox VE 9.2 / 9.3 (Hyper-V & VirtualBox) | Type-1 hypervisor hosting core security infrastructure VMs |
| **Monitored Endpoint** | Windows 11 Pro + Sysmon v15.22 | Generates high-fidelity process creation and registry telemetry |
| **SIEM & EDR Telemetry** | Wazuh 4.14.11 (Manager & Windows Agent) | Central log ingestion, archive indexing, and custom MITRE ATT&CK rule detection |
| **Case Management (SIRP)** | TheHive 6.0.0 + Apache Cassandra + Elasticsearch 9.x | Centralized incident triage, alert ingestion, and analyst case tracking |
| **SOAR Orchestration** | Shuffle (`shuffler.io`) | Automates IOC extraction, VirusTotal enrichment, TheHive alert creation, and email dispatch |

---

## Repository Structure

* **[`01-Proxmox-Hypervisor-Setup/`](./01-Proxmox-Hypervisor-Setup/README.md)** — Installing Proxmox Virtual Environment on Windows Hyper-V (primary nested setup) and Oracle VirtualBox (alternative setup).
* **[`02-Windows-Endpoint-Sysmon/`](./02-Windows-Endpoint-Sysmon/README.md)** — Provisioning a Windows 11 Pro endpoint VM and deploying Sysmon with `sysmon-modular`.
* **[`03-Wazuh-SIEM-Deployment/`](./03-Wazuh-SIEM-Deployment/README.md)** — Importing the Wazuh OVA into Proxmox, enrolling the Windows agent, enabling archive telemetry, validating Mimikatz execution logs, and authoring custom detection Rule `100002`.
* **[`04-TheHive-Case-Management/`](./04-TheHive-Case-Management/README.md)** — Deploying Ubuntu Server 24.04 LTS on Proxmox and configuring Amazon Corretto Java, Apache Cassandra, Elasticsearch 9.x, and TheHive 6.0.
* **[`05-Shuffle-SOAR-Integration/`](./05-Shuffle-SOAR-Integration/README.md)** — Connecting Wazuh webhooks to Shuffle, extracting SHA256 hashes via regex, enriching via VirusTotal v3, auto-creating alerts in TheHive, and sending automated SOC email notifications.
* **[`configs/`](./configs/)** — Standalone XML, YAML, HOCON, and JSON configuration snippets ready for reuse.

---

## End-to-End Validation Scenario

1. **Adversary Simulation:** Executed `mimikatz.exe` on the monitored Windows 11 Pro endpoint (`Iffi-win11`).
2. **Telemetry & Detection:** Sysmon Event ID 1 captured the process creation and file hashes (`SHA1`, `MD5`, `SHA256`, `IMPHASH`). Wazuh matched custom rule `100002` (`Mimikatz Usage Detected`, Level 10, MITRE `T1003`).
3. **Automated SOAR Response:** Wazuh forwarded the JSON alert to Shuffle's webhook, which parsed the 64-character SHA256 hash, retrieved the VirusTotal v3 hash report (`HTTP 200`), generated a `New` alert in TheHive (`HTTP 201`), and emailed the SOC team with triage instructions.

![Complete Shuffle SOAR Workflow](./05-Shuffle-SOAR-Integration/images/00-complete-shuffle-workflow.png)
