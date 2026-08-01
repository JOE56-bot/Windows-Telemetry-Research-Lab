# T1087 – Account Discovery

## Objective

Simulate the MITRE ATT&CK Account Discovery technique to observe how Windows telemetry captures user enumeration activities and identify opportunities for detection and threat hunting.

---

## MITRE ATT&CK

| Technique ID | Name | Tactic |
|--------------|------|--------|
| T1087 | Account Discovery | Discovery |

**Reference:** https://attack.mitre.org/techniques/T1087/

---

## Lab Environment

| Component | Details |
|----------|---------|
| Operating System | Windows 10 VM |
| Telemetry | Sysmon |
| Log Source | Sysmon Event ID 1 (Process Creation) |
| Tools | PowerShell, Event Viewer |

---

## Commands Executed

```powershell
whoami
net user
```

---

## Expected Telemetry

### Sysmon Event ID 1

Expected processes:

- whoami.exe
- net.exe

Expected fields:

- Image
- ParentImage
- CommandLine
- User
- TimeCreated
- ProcessGuid
- ProcessId

---

## Investigation

### Questions

- Which process launched the command?
- Was the command executed from PowerShell or CMD?
- Which user executed it?
- Is the parent process expected?
- Does this activity occur frequently?

---

## Findings

### Observed Processes

- whoami.exe
- net.exe

### Parent Process

Example:

```
powershell.exe
```

### User

```
<Your Username>
```

### Command Lines

```
whoami
```

```
net user
```

---

## Detection Opportunities

Potential indicators include:

- Multiple discovery commands executed within a short time period
- Office applications spawning PowerShell or CMD before discovery commands
- Discovery commands executed by service accounts
- Discovery activity immediately followed by credential access or lateral movement

---

## Threat Hunting Notes

Observed legitimate account discovery activity performed during a controlled lab exercise.

No suspicious parent-child relationships or privilege escalation behavior were identified.

---

## MITRE ATT&CK Mapping

| ATT&CK Technique | Status |
|------------------|--------|
| T1087 - Account Discovery | ✅ Validated |

---

## Evidence

<img width="596" height="199" alt="Screenshot 2026-08-01 204234" src="https://github.com/user-attachments/assets/6d3e6244-a187-460c-a7cb-5101ac3b5bb1" />

- whoami.exe

<img width="620" height="433" alt="Screenshot 2026-08-01 210122" src="https://github.com/user-attachments/assets/e16d4bc2-bc93-4038-a15c-74811b43ace6" />

<img width="622" height="436" alt="Screenshot 2026-08-01 210206" src="https://github.com/user-attachments/assets/c4f661d4-1fee-4ecd-a64d-97de903074ea" />

<img width="624" height="434" alt="Screenshot 2026-08-01 210530" src="https://github.com/user-attachments/assets/22ba3ed5-6ab7-4ee9-b8d2-e3ff237236c8" />

- net.exe

<img width="622" height="436" alt="Screenshot 2026-08-01 204745" src="https://github.com/user-attachments/assets/3a1c0fdd-1191-4d2d-b06e-20dcf513a963" />

<img width="627" height="434" alt="Screenshot 2026-08-01 204813" src="https://github.com/user-attachments/assets/7ce49d97-3b97-44fc-98e9-d4ca32e33d64" />

<img width="618" height="434" alt="Screenshot 2026-08-01 204914" src="https://github.com/user-attachments/assets/04c8ec54-d548-4d5e-b968-0c473c9b5162" />

---

## Lessons Learned

- Sysmon successfully captures account discovery commands as Process Creation events.
- Parent-child process relationships provide valuable context when assessing discovery activity.
- Multiple discovery commands executed in sequence may indicate attacker reconnaissance.
- Baseline knowledge of normal administrative activity is important to reduce false positives during threat hunting.

---

## Next Steps

- Simulate additional Discovery techniques.
- Develop KQL queries to identify discovery command sequences.
- Create Sigma rules for suspicious account enumeration activity.
- Validate detections against additional ATT&CK techniques.
