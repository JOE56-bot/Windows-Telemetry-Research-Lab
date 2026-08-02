# T1082 – System Information Discovery

## Objective

Simulate the MITRE ATT&CK System Information Discovery technique to observe how Windows telemetry records reconnaissance activity and identify opportunities for detection.

---

## MITRE ATT&CK

| Technique ID | Name | Tactic |
|--------------|------|--------|
| T1082 | System Information Discovery | Discovery |

**Reference:** https://attack.mitre.org/techniques/T1082/

---

## Lab Environment

| Component | Details |
|----------|---------|
| Operating System | Windows 10 VM |
| Telemetry | Sysmon |
| Log Source | Sysmon Event ID 1 |
| Tools | PowerShell, Event Viewer |

---

## Commands Executed

```powershell
systeminfo

hostname

wmic os get Caption,Version

# Alternative if WMIC is unavailable
Get-ComputerInfo
```

---

## Expected Telemetry

### Sysmon Event ID 1

Expected processes:

- systeminfo.exe
- hostname.exe
- wmic.exe (or powershell.exe)

Expected fields:

- Image
- ParentImage
- CommandLine
- User
- ProcessId
- ProcessGuid
- TimeCreated

---

## Investigation

### Questions

- Which process executed the discovery commands?
- Which user initiated the commands?
- Was PowerShell used?
- Was the activity interactive or automated?
- Are multiple discovery commands executed in sequence?

---

## Findings

### Observed Processes

- systeminfo.exe
- hostname.exe
- wmic.exe

### Parent Process

Example:

```
powershell.exe
```

### Command Lines

```
systeminfo
```

```
hostname
```

```
wmic os get Caption,Version
```

---

## Detection Opportunities

Potential indicators include:

- Multiple discovery commands executed within a short period.
- Discovery commands launched by Office applications.
- Discovery immediately followed by account discovery or network discovery.
- Discovery initiated by unexpected users or service accounts.

---

## Threat Hunting Notes

Observed legitimate system information discovery performed in a controlled lab environment.

The activity generated expected Sysmon Event ID 1 telemetry and demonstrated how reconnaissance commands appear in Windows logs.

---

## MITRE ATT&CK Mapping

| Technique | Status |
|-----------|--------|
| T1082 – System Information Discovery | ✅ Validated |

---

## Evidence

Include screenshots of:

- PowerShell commands
- Sysmon Event ID 1 entries
- Event Viewer Details tab

<img width="836" height="592" alt="Screenshot 2026-08-02 200927" src="https://github.com/user-attachments/assets/329fccff-8af6-4db6-83ea-fdac9d9605e8" />

<img width="840" height="559" alt="Screenshot 2026-08-02 201108" src="https://github.com/user-attachments/assets/ccd31e06-6e1f-4a4b-9213-1f46646726cb" />

- systeminfo.exe

<img width="620" height="433" alt="Screenshot 2026-08-02 202340" src="https://github.com/user-attachments/assets/7894f233-1bf1-4609-b928-1e3692aa260b" />

<img width="621" height="433" alt="Screenshot 2026-08-02 202438" src="https://github.com/user-attachments/assets/e202422a-0268-454b-a1be-e6d729f17396" />


- hostname.exe

<img width="620" height="434" alt="Screenshot 2026-08-02 202755" src="https://github.com/user-attachments/assets/83dbd12f-8ec8-4388-b6e5-2441b0d88adc" />

<img width="621" height="437" alt="Screenshot 2026-08-02 202838" src="https://github.com/user-attachments/assets/00308190-ede0-4986-8f44-8f2fc4f65975" />


- wmic.exe

<img width="622" height="437" alt="Screenshot 2026-08-02 201600" src="https://github.com/user-attachments/assets/eef7fd31-9056-4d29-b09d-d50ecb5e301c" />

<img width="618" height="433" alt="Screenshot 2026-08-02 201631" src="https://github.com/user-attachments/assets/9b120cd5-a0d0-4173-91e9-ab6d591edb04" />



---

## Lessons Learned

- System information discovery is commonly observed during the reconnaissance phase of an attack.
- Sysmon Event ID 1 provides valuable visibility into command execution.
- Correlating multiple discovery commands can improve detection accuracy and reduce false positives.

---

## Next Steps

- Validate additional ATT&CK Discovery techniques.
- Create KQL queries to detect sequences of reconnaissance commands.
- Develop Sigma rules for system discovery activity.
- Correlate discovery events with subsequent attacker actions.
