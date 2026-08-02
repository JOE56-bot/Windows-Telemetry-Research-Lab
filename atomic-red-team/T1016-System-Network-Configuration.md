# T1016 – System Network Configuration Discovery

## Objective

Simulate the MITRE ATT&CK System Network Configuration Discovery technique to observe how Windows telemetry captures network reconnaissance activity and identify opportunities for detection.

---

## MITRE ATT&CK

| Technique ID | Name | Tactic |
|--------------|------|--------|
| T1016 | System Network Configuration Discovery | Discovery |

**Reference:** https://attack.mitre.org/techniques/T1016/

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
ipconfig /all

route print

arp -a

netstat -ano
```

---

## Expected Telemetry

### Sysmon Event ID 1

Expected processes:

- ipconfig.exe
- route.exe
- arp.exe
- netstat.exe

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

- Which process launched the network discovery commands?
- Was PowerShell used as the parent process?
- Which user executed the commands?
- Were multiple discovery commands executed in sequence?
- Does the execution context appear normal?

---

## Findings

### Observed Processes

- ipconfig.exe
- route.exe
- arp.exe
- netstat.exe

### Parent Process

Example:

```
powershell.exe
```

### Command Lines

```
ipconfig /all
```

```
route print
```

```
arp -a
```

```
netstat -ano
```

---

## Detection Opportunities

Potential indicators include:

- Multiple network discovery commands executed in a short period.
- Office applications spawning PowerShell before network discovery.
- Discovery activity followed by remote connections or lateral movement.
- Network reconnaissance initiated by unexpected users or service accounts.

---

## Threat Hunting Notes

Observed legitimate network discovery activity performed in a controlled lab environment.

The commands generated expected Sysmon Event ID 1 telemetry and demonstrated how common administrative utilities appear in process creation logs.

---

## MITRE ATT&CK Mapping

| Technique | Status |
|-----------|--------|
| T1016 – System Network Configuration Discovery | ✅ Validated |

---

## Evidence

Include screenshots of:

- PowerShell commands
- Sysmon Event ID 1 entries
- Event Viewer Details tab
- GitHub documentation

- ipconfig.exe
- route.exe
- arp.exe
- netstat.exe

---

## Lessons Learned

- Network discovery commands generate clear process creation telemetry.
- Process context and execution sequence are critical when distinguishing normal administration from attacker reconnaissance.
- Correlating multiple discovery techniques improves detection quality and reduces false positives.

---

## Next Steps

- Build behavioral detections for reconnaissance activity.
- Create KQL queries to identify sequences of discovery commands.
- Develop Sigma rules for network discovery.
- Correlate network discovery with subsequent attacker behavior.
