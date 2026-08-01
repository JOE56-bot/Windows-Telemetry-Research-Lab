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
- GitHub documentation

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
