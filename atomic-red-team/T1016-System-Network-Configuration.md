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

<img width="609" height="601" alt="Screenshot 2026-08-02 204426" src="https://github.com/user-attachments/assets/c3e92d21-580b-48c7-a7c9-6367f5c4f8f6" />

<img width="609" height="603" alt="Screenshot 2026-08-02 204517" src="https://github.com/user-attachments/assets/b72a6bcc-88f4-4811-b41a-a7c73186654e" />

<img width="574" height="603" alt="Screenshot 2026-08-02 204545" src="https://github.com/user-attachments/assets/fc5c2d0a-7138-4e01-80df-542ef1f5de0c" />

- ipconfig.exe

<img width="623" height="436" alt="Screenshot 2026-08-02 204942" src="https://github.com/user-attachments/assets/6256b6e9-a456-4ca9-ae83-fde4523e18d0" />

<img width="622" height="437" alt="Screenshot 2026-08-02 205045" src="https://github.com/user-attachments/assets/562b3735-635a-427c-aa46-ede74fee2d5d" />

- route.exe

<img width="623" height="439" alt="Screenshot 2026-08-02 205410" src="https://github.com/user-attachments/assets/35c9374a-1136-482c-92ab-1484d6151de7" />

<img width="621" height="437" alt="Screenshot 2026-08-02 205448" src="https://github.com/user-attachments/assets/b437d22b-90e4-4f11-a1ec-53b7f93d990c" />

- arp.exe

<img width="620" height="434" alt="Screenshot 2026-08-02 205632" src="https://github.com/user-attachments/assets/0f18edbc-b4f1-4fe7-bbf4-cf76869e7eae" />

<img width="622" height="436" alt="Screenshot 2026-08-02 205701" src="https://github.com/user-attachments/assets/9cd5ceaa-6d45-4880-a5b4-dcbfa6d409c3" />

- netstat.exe

<img width="621" height="438" alt="Screenshot 2026-08-02 205846" src="https://github.com/user-attachments/assets/1de1db3a-95bd-445a-af6a-cb70a76c861d" />

<img width="619" height="433" alt="Screenshot 2026-08-02 205921" src="https://github.com/user-attachments/assets/aef0bbd9-be04-4138-844e-8cd664b9e7c0" />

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
