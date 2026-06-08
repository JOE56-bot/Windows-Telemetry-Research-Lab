# Windows-Attack-Telemetry-Research-Lab

## Overview
This project is a hands-on Detection Engineering and Threat Hunting lab focused on researching Windows telemetry, simulating adversary techniques, and building practical detections using Sysmon, Atomic Red Team, Sigma, and Microsoft Sentinel.

The lab is designed to:
- Understand Windows telemetry deeply
- Analyze attacker behavior
- Develop and validate detections
- Map activity to MITRE ATT&CK
- Improve threat hunting methodologies
- Explore Purple Teaming workflows

---

# Objectives

- Build a realistic Windows telemetry lab
- Simulate adversary techniques safely
- Analyze Windows event logs and Sysmon telemetry
- Develop Sigma and KQL detections
- Perform ATT&CK-aligned threat hunting
- Document findings and detection logic
- Create a scalable Detection Engineering research environment

---

# Lab Architecture

## Components

| Component | Purpose |
|---|---|
| Windows 10 VM | Target system |
| Sysmon | Advanced telemetry collection |
| Atomic Red Team | Adversary simulation |
| Microsoft Sentinel | Log analysis & detections |
| Sigma | Detection rule creation |
| PowerShell | Attack simulation & automation |

---

# Project Structure

```text
Windows-Telemetry-Research-Lab/
│
├── detections/
│   ├── sigma/
│   └── kql/
│
├── attack-simulations/
│
├── telemetry-notes/
│
├── threat-hunts/
│
├── screenshots/
│
├── scripts/
│
└── README.md
```

---

# Telemetry Sources

## Sysmon Event IDs Currently Researched

| Event ID | Description |
|---|---|
| 1 | Process Creation |
| 3 | Network Connection |
| 11 | File Creation |
| 13 | Registry Modification |

---

# Attack Simulations

Current attack simulations include:

- Encoded PowerShell Execution
- Suspicious Command Execution
- Persistence Mechanisms
- LOLBins Abuse
- Credential Access Techniques

---

# Detection Engineering

## Detection Types

- Sigma Rules
- KQL Queries
- Behavioral Detections
- ATT&CK-aligned detections

---

# Threat Hunting

Threat hunting activities focus on:

- PowerShell abuse
- Suspicious parent-child processes
- Persistence artifacts
- Lateral movement indicators
- Anomalous process behavior

---

# MITRE ATT&CK Mapping

| Technique | Description |
|---|---|
| T1059 | Command and Scripting Interpreter |
| T1059.001 | PowerShell |
| T1547 | Boot or Logon Autostart Execution |
| T1003 | OS Credential Dumping |

---

# Learning Goals

This project is helping develop skills in:

- Detection Engineering
- Threat Hunting
- Purple Teaming
- Windows Internals
- Security Telemetry Analysis
- SIEM Engineering
- Incident Detection
- ATT&CK Mapping

---

# Future Enhancements

Planned future enhancements include:

- AI-assisted alert enrichment
- Purple Team simulation workflows
- Automated detection validation
- Detection-as-Code pipeline
- Cloud telemetry integration
- Ransomware behavior emulation

---

# Disclaimer

This lab is built for educational, research, and defensive cybersecurity purposes only.

All attack simulations are performed in an isolated lab environment.

---

# Author

José van Schalkwyk 

Aspiring Detection Engineer | Threat Hunter | Purple Teaming Enthusiast
