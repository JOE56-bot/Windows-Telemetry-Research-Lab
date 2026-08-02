<div align="center">

# 🛡️ Windows Attack Telemetry Research Lab

### Detection Engineering • Threat Hunting • Purple Teaming

[![Windows](https://img.shields.io/badge/Windows-10-0078D6?logo=windows&logoColor=white)]()
[![Sysmon](https://img.shields.io/badge/Sysmon-Telemetry-success)]()
[![MITRE ATT&CK](https://img.shields.io/badge/MITRE-ATT%26CK-red)]()
[![Sigma](https://img.shields.io/badge/Sigma-Detection-yellow)]()
[![KQL](https://img.shields.io/badge/KQL-Hunting-blueviolet)]()
[![PowerShell](https://img.shields.io/badge/PowerShell-Automation-5391FE?logo=powershell)]()
[![Threat Hunting](https://img.shields.io/badge/Threat-Hunting-critical)]()
[![Detection Engineering](https://img.shields.io/badge/Detection-Engineering-success)]()
[![License](https://img.shields.io/badge/License-MIT-green)]()

*A hands-on cybersecurity project focused on Detection Engineering, Threat Hunting, and MITRE ATT&CK validation using Windows endpoint telemetry.*

</div>

---

# 📖 Project Overview

The **Windows Attack Telemetry Research Lab** is a hands-on cybersecurity lab designed to simulate real-world attacker behavior, collect endpoint telemetry, perform threat hunting investigations, and validate detections using industry-standard defensive technologies.

The objective of this project is to develop practical experience in:

- Detection Engineering
- Threat Hunting
- Purple Teaming
- Windows Endpoint Monitoring
- MITRE ATT&CK Mapping
- Security Detection Validation

Rather than simply generating alerts, this project focuses on understanding **how telemetry is produced, how detections are built, and how they are validated against real attack techniques**.

---

# 🎯 Project Objectives

- Build a Windows Detection Engineering Lab
- Configure Sysmon for endpoint telemetry
- Analyze Windows Event Logs
- Perform Threat Hunting investigations
- Develop Sigma detection rules
- Develop KQL detection queries
- Simulate MITRE ATT&CK techniques
- Validate detections using real telemetry
- Document findings through repeatable case studies

---

# 🏗️ Lab Architecture

```text
                    Attack Simulation
                           │
                           ▼
                   Windows 10 Virtual Machine
                           │
                           ▼
                         Sysmon
                           │
                           ▼
                  Windows Event Logs
                           │
          ┌────────────────┴────────────────┐
          ▼                                 ▼
   Threat Hunting                  Detection Engineering
          ▼                                 ▼
 Event Analysis               Sigma Rules + KQL Queries
          └────────────────┬────────────────┘
                           ▼
                MITRE ATT&CK Validation
                           │
                           ▼
                  GitHub Documentation
```

---

# 🔄 Detection Engineering Workflow

```text
MITRE ATT&CK Technique
        │
        ▼
Attack Simulation
        │
        ▼
Telemetry Collection
        │
        ▼
Threat Hunting
        │
        ▼
Detection Development
        │
        ▼
Detection Validation
        │
        ▼
Documentation
```

---

# 🧰 Technologies Used

| Category | Technologies |
|----------|--------------|
| Operating System | Windows 10 |
| Telemetry | Sysmon |
| Logging | Windows Event Viewer |
| Detection | Sigma |
| Query Language | KQL |
| Framework | MITRE ATT&CK |
| Automation | PowerShell |
| Version Control | Git & GitHub |

---

# 🧠 Skills Demonstrated

- Detection Engineering
- Threat Hunting
- Purple Team Fundamentals
- Windows Security Monitoring
- Windows Event Log Analysis
- Sysmon Configuration
- MITRE ATT&CK Mapping
- Sigma Rule Development
- KQL Query Development
- Security Documentation
- Process Creation Analysis
- Registry Monitoring
- DNS Monitoring
- Detection Validation

---

# 📂 Repository Structure

```text
Windows-Attack-Telemetry-Research-Lab/
│
├── architecture/
│   ├── attack-flow.drawio
│   ├── attack-flow.png
│   └── telemetry-flow.png
│
├── attack-simulations/
│
├── atomic-red-team/
│
├── case-studies/
│
├── detections/
│   ├── kql/
│   ├── sigma/
│   └── mitre/
│
├── screenshots/
│
├── threat-hunting/
│
├── references/
│
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── ROADMAP.md
└── README.md
```

---

# 🎯 MITRE ATT&CK Coverage

| Technique ID | Technique | ATT&CK Tactic | Status |
|--------------|-----------|---------------|--------|
| T1059.001 | PowerShell | Execution | ✅ |
| T1087 | Account Discovery | Discovery | ✅ |
| T1082 | System Information Discovery | Discovery | ✅ |
| T1016 | System Network Configuration Discovery | Discovery | ✅ |

---

# 🔍 Threat Hunting Investigations

This lab includes the following threat hunting exercises:

- ✅ PowerShell Activity Hunting
- ✅ Living-Off-the-Land Binary (LOLBin) Hunting
- ✅ DNS Activity Analysis
- ✅ Registry Persistence Investigation

Each investigation documents:

- Hunt Objective
- Data Source
- Investigation Process
- Findings
- Detection Opportunities
- Lessons Learned

---

# 🚨 Detection Engineering

## Sigma Rules

Developed Sigma detections for:

- Encoded PowerShell
- PowerShell Execution
- Process Creation
- Discovery Commands

---

## KQL Queries

Developed KQL detections for:

- PowerShell Activity
- Process Creation
- Discovery Commands
- Threat Hunting Queries

---

# 📚 MITRE ATT&CK Validation

Validated the following ATT&CK techniques through controlled attack simulations:

- ✅ T1059.001 – PowerShell
- ✅ T1087 – Account Discovery
- ✅ T1082 – System Information Discovery
- ✅ T1016 – System Network Configuration Discovery

Each technique includes:

- Commands Executed
- Telemetry Collected
- Detection Opportunities
- MITRE Mapping
- Lessons Learned

---

# 📄 Case Studies

This project contains documented investigations for each simulated ATT&CK technique.

Current case studies include:

- CS-001 – PowerShell Execution
- CS-002 – Account Discovery
- CS-003 – System Information Discovery
- CS-004 – System Network Configuration Discovery

Each case study follows a structured workflow:

- Objective
- Attack Simulation
- Telemetry
- Investigation
- Detection
- Findings
- Lessons Learned

---

# 📸 Screenshots

The project includes screenshots demonstrating:

- Sysmon Installation
- Windows Event Viewer
- Event ID 1 (Process Creation)
- Event ID 11 (File Creation)
- Event ID 13 (Registry Modification)
- Event ID 22 (DNS Query)
- Threat Hunting Investigations
- PowerShell Attack Simulations
- Detection Validation

*(Located in the `/screenshots` directory.)*

---

# 📊 Skills Matrix

| Skill | Status |
|---------|:------:|
| Windows Endpoint Monitoring | ✅ |
| Sysmon | ✅ |
| Event Viewer | ✅ |
| Threat Hunting | ✅ |
| Detection Engineering | ✅ |
| Sigma | ✅ |
| KQL | ✅ |
| MITRE ATT&CK | ✅ |
| PowerShell | ✅ |
| Git & GitHub | ✅ |

---

# 🚀 Roadmap

## Version 1.0

- ✅ Windows Detection Lab
- ✅ Sysmon Deployment
- ✅ Threat Hunting
- ✅ Sigma Rules
- ✅ KQL Queries
- ✅ MITRE ATT&CK Validation

---

## Version 2.0

- ⬜ Microsoft Sentinel Integration
- ⬜ Azure Log Analytics
- ⬜ Microsoft Defender XDR
- ⬜ Cloud Threat Hunting

---

## Version 3.0

- ⬜ Detection-as-Code Pipeline
- ⬜ GitHub Actions
- ⬜ Sigma Rule Validation
- ⬜ Automated Detection Testing

---

## Version 4.0

- ⬜ AI-Assisted Detection Engineering
- ⬜ AI Threat Hunting
- ⬜ Purple Team Automation
- ⬜ AI Detection Tuning

---

# 📖 Lessons Learned

Through this project I gained practical experience in:

- Building a Windows Detection Engineering Lab
- Configuring Sysmon for endpoint visibility
- Understanding Windows endpoint telemetry
- Performing Threat Hunting investigations
- Developing Sigma rules
- Developing KQL queries
- Mapping detections to MITRE ATT&CK
- Validating detections using real telemetry
- Documenting investigations through structured case studies

---

# 🔮 Future Improvements

Planned enhancements include:

- Microsoft Sentinel integration
- Microsoft Defender XDR telemetry
- Azure Log Analytics
- Detection-as-Code CI/CD
- Automated Sigma testing
- Purple Team automation
- AI-assisted detection engineering

---

# 📚 References

- MITRE ATT&CK Framework
- Microsoft Sysinternals Sysmon
- Sigma Project
- Microsoft Learn
- Atomic Red Team

---

# 👨‍💻 Author

**Jose van Schalkwyk**

Aspiring Detection Engineer | Threat Hunter | Purple Team Practitioner

Currently building hands-on cybersecurity projects focused on:

- Detection Engineering
- Threat Hunting
- Cloud Security
- Purple Teaming
- AI for Cyber Defense

---

# 🤝 Connect With Me

- LinkedIn: www.linkedin.com/in/jose-van-schalkwyk-288775266
- GitHub: [https://github.com/yourusername](https://github.com/JOE56-bot)

---

# ⚠️ Disclaimer

This project was developed in an isolated virtual lab environment for educational and defensive cybersecurity purposes only.

All attack simulations were performed on personally owned virtual machines. No unauthorized systems or networks were targeted.

---

## ⭐ If you found this project interesting, consider giving it a star!

