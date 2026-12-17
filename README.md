 <div align="center">

# 🛡️ Windows Attack Telemetry Research Lab

### Detection Engineering • Threat Hunting • Purple Teaming

[![Windows](https://img.shields.io/badge/Windows-10-0078D6?logo=windows&logoColor=white)]()
[![Sysmon](https://img.shields.io/badge/Sysmon-Telemetry-success)]()
[![MITRE ATT&CK](https://img.shields.io/badge/MITRE-ATT%26CK-red)]()
[![Sigma](https://img.shields.io/badge/Sigma-Detection-yellow)]()
[![KQL](https://img.shields.io/badge/KQL-Hunting-blueviolet)]()
[![PowerShell](https://img.shields.io/badge/PowerShell-Automation-5391FE?logo=powershell)]()

*A hands-on Windows endpoint research lab focused on telemetry analysis, detection engineering, threat hunting, and ATT&CK-aligned investigations.*

</div>

---

# 📖 Project Overview

The **Windows Attack Telemetry Research Lab** is a hands-on cybersecurity project focused on collecting and analyzing Windows endpoint telemetry, investigating selected ATT&CK-aligned activities, and developing detection content.

The project documents practical work involving:

- Sysmon configuration analysis and endpoint telemetry.
- Windows process creation and DNS activity investigations.
- Registry monitoring and persistence-related telemetry.
- Threat-hunting hypotheses and investigation reports.
- Sigma detection rule development.
- KQL query authoring for Microsoft Defender XDR.
- MITRE ATT&CK technique mapping.

The objective is to understand how endpoint telemetry is generated, how suspicious behavior can be investigated, and how detection logic can be developed and evaluated.

**Validation transparency:** The two Sigma rules were parsed and converted using PySigma. The three KQL queries were authored but were not executed against a live Microsoft Defender XDR or Microsoft Sentinel environment. The project distinguishes observed telemetry, documented investigations, rule validation, and outstanding testing.

---

# 🎯 Project Objectives

- Build a Windows endpoint research environment.
- Analyze Sysmon configuration and event collection.
- Investigate Windows process creation telemetry.
- Examine DNS and registry-related activity.
- Conduct hypothesis-driven threat hunting.
- Develop Sigma detection rules.
- Author KQL queries for Defender XDR process telemetry.
- Map documented activities to MITRE ATT&CK.
- Record findings, evidence, limitations, and improvement opportunities.

---

# 🏗️ Lab Architecture

```text
             ATT&CK-Aligned Lab Activities
                         |
                         v
                Windows 10 Virtual Machine
                         |
                         v
                  Sysmon Telemetry
                         |
                         v
                Windows Event Logging
                         |
             +-----------+-----------+
             |           |           |
             v           v           v
         Process       DNS        Registry
         Events       Events       Events
             |           |           |
             +-----------+-----------+
                         |
                         v
                 Threat Hunting
                         |
                         v
                Detection Development
                         |
                +--------+--------+
                |                 |
                v                 v
              Sigma              KQL
                |                 |
                v                 v
             PySigma         Defender XDR
             Conversion      Query Authoring
                |                 |
                +--------+--------+
                         |
                         v
                 ATT&CK Mapping
                         |
                         v
                 Documentation
```

*Note: KQL is authored for Microsoft Defender XDR. No live Defender XDR or Sentinel execution is claimed.*

---

# 🧰 Technologies and Tools

| Technology | Purpose |
|---|---|
| Windows 10 | Original endpoint research environment |
| Sysmon | Endpoint telemetry collection |
| Windows Event Viewer | Event inspection and investigation |
| PowerShell | Windows command execution and discovery activities |
| Sigma | Detection rule development |
| PySigma | Sigma parsing and rule conversion |
| KQL | Defender XDR process-event query authoring |
| MITRE ATT&CK | Adversary technique classification |
| Git & GitHub | Version control and documentation |

---

# 📂 Repository Structure

```text
Windows-Telemetry-Research-Lab/
│
├── atomic-red-team/
│   ├── MITRE-Mapping.md
│   ├── T1016-System-Network-Configuration.md
│   ├── T1059.001-PowerShell.md
│   ├── T1082-System-Information-Discovery.md
│   └── T1087-Account-Discovery.md
│
├── attack-simulations/
│   └── encoded-powershell.md
│
├── case-studies/
│   ├── CS-001-Encoded-PowerShell.md
│   ├── CS-002-System-Discovery.md
│   ├── CS-003-Account-Discovery.md
│   └── CS-004-Network-Discovery.md
│
├── detections/
│   ├── kql/
│   │   ├── behavior-suspicious-process-tree.kql
│   │   ├── encoded-powershell.kql
│   │   └── suspicious-process-tree.kql
│   │
│   └── sigma/
│       ├── encoded-powershell.yml
│       └── suspicious-office-child-process.yml
│
├── screenshots/
│
├── scripts/
│
├── telemetry-notes/
│
├── threat-hunting/
│   ├── hunt-dns-activity.md
│   ├── hunt-lolbins.md
│   ├── hunt-persistence.md
│   └── hunt-powershell.md
│
├── .gitignore
└── README.md
```

---

# 🔬 Threat Hunting Investigations

The project contains four documented threat-hunting investigations.

| Investigation | Telemetry Source | Investigation Focus |
|---|---|---|
| PowerShell Activity | Sysmon Event ID 1 | PowerShell execution and process context |
| LOLBins Activity | Sysmon Event ID 1 | Windows command and scripting utilities |
| DNS Activity | Sysmon Event ID 22 | DNS query activity and potential anomalies |
| Persistence-Related Activity | Sysmon Event ID 13 | Registry modifications |

### Investigation approach

Each investigation follows a hypothesis-driven process:

1. Establish a hunting hypothesis.
2. Identify relevant telemetry sources.
3. Examine available event data.
4. Review process context and execution relationships.
5. Document observations and findings.
6. Identify potential detection opportunities.
7. Record limitations and follow-up investigations.

The documented investigations primarily observed expected lab or normal system activity. They should not be interpreted as evidence of confirmed malware detection.

---

# 🛡️ Sigma Detection Engineering

Two Sigma detection rules are included.

| Detection Rule | Purpose | Status |
|---|---|---|
| `encoded-powershell.yml` | Identifies PowerShell execution with encoded command arguments | Experimental |
| `suspicious-office-child-process.yml` | Identifies Office applications spawning command or scripting engines | Experimental |

### Validation performed

- YAML parsing completed.
- Individual Sigma rule parsing completed.
- Combined rule collection parsing completed.
- PySigma conversion using the Splunk backend completed.
- Windows pipeline conversion completed.

**Validation limitation:** Successful parsing and conversion demonstrate that the rules can be processed by the selected tooling. They do not establish detection effectiveness against live endpoint telemetry. The rules have not been tested in a live Splunk environment.

---

# 🔎 KQL Detection Queries

Three KQL queries are included.

| Query | Purpose |
|---|---|
| `encoded-powershell.kql` | Searches for encoded PowerShell command arguments |
| `suspicious-process-tree.kql` | Investigates suspicious parent-child process relationships |
| `behavior-suspicious-process-tree.kql` | Searches for Office applications spawning command and scripting processes |

The queries use the Microsoft Defender XDR `DeviceProcessEvents` table.

**Validation status:** Query development and documentation completed. Live execution and result validation against Defender XDR or Sentinel remain outstanding.

---

# 🎯 MITRE ATT&CK Coverage

The project documents activities aligned with the following techniques.

| Technique | Name | Documented Activity |
|---|---|---|
| T1059.001 | PowerShell | PowerShell execution investigation |
| T1082 | System Information Discovery | System information commands |
| T1087 | Account Discovery | Local account discovery |
| T1016 | System Network Configuration Discovery | Network configuration commands |

These technique reports document expected process telemetry and observations from controlled lab activities.

The encoded PowerShell detection exercise remains incomplete and should not be interpreted as a successful positive detection test.

---

# ⚙️ Sysmon Configuration Research

The original Sysmon configuration was reviewed to understand its telemetry coverage and filtering strategy.

Areas examined include:

- Process creation monitoring.
- Network connection filtering.
- DNS query filtering.
- Registry event monitoring.
- Alternate Data Stream monitoring.
- Sysmon configuration change events.
- Named pipe monitoring.
- WMI event monitoring.

The configuration uses both inclusion and exclusion rules to balance visibility and event volume.

### Important configuration considerations

- Broad exclusions can introduce telemetry blind spots.
- DNS filtering can reduce noise but may hide useful investigative context.
- Registry monitoring focuses on selected security-relevant paths.
- Named pipe monitoring targets selected patterns rather than every possible pipe.
- Commented-out event examples should not be treated as active configuration.

The configuration review represents analytical research, not proof that every configured event type was independently tested.

---

# 📚 Case Studies and Evidence

The repository includes four case-study files under `case-studies/`.

The supporting ATT&CK technique reports and threat-hunting documents provide additional investigation context and evidence.

**Documentation status:** Not all case-study files are complete. CS-003 contains a substantive account-discovery report; the remaining case-study files require further development.

Screenshots referenced in investigation documents are hosted using GitHub user attachments. The local `screenshots/` directory is currently a placeholder.

---

# 🧠 Skills Demonstrated

- Windows endpoint telemetry analysis.
- Sysmon configuration review.
- Process creation investigation.
- DNS activity investigation.
- Registry monitoring analysis.
- Threat-hunting methodology.
- Sigma detection engineering.
- PySigma rule validation and conversion.
- KQL query development.
- MITRE ATT&CK mapping.
- Technical documentation.
- Git-based project management.

---

# 🚀 Future Improvements

| Improvement | Status |
|---|---|
| Complete encoded PowerShell simulation | Planned |
| Complete remaining case studies | Planned |
| Test Sigma rules against representative telemetry | Planned |
| Execute KQL queries in Defender XDR or Sentinel | Planned |
| Add reproducible telemetry test datasets | Planned |
| Expand detection coverage and false-positive analysis | Planned |
| Populate the local screenshots and scripts directories | Planned |

---

# 📌 Project Status

**Core research and documentation:** Partially complete.

The repository contains documented endpoint investigations, ATT&CK-aligned activity reports, Sysmon configuration research, two experimental Sigma rules, and three authored KQL queries.

Further positive detection testing, live KQL validation, and completion of outstanding documentation are required before the project can be considered fully validated.

---

# 👨‍💻 Author

**Jose van Schalkwyk**

Cybersecurity Portfolio | Detection Engineering | Threat Hunting | Purple Teaming

LinkedIn: [Connect with me](https://www.linkedin.com/in/jose-van-schalkwyk-288775266)

---

# ⚠️ Disclaimer

This project was developed for educational and defensive cybersecurity research purposes.

All attack simulations were intended for isolated, personally controlled virtual lab environments. No unauthorized systems or networks were targeted.

---

# © Copyright and Usage

© 2026 Jose van Schalkwyk. All rights reserved.

This repository is published for viewing and educational reference.

No permission is granted to copy, modify, distribute, or commercially reuse its contents without prior written permission.

Public availability does not grant a license to reuse this material.





