# Case Study: T1087 – Account Discovery

## Objective

Simulate account discovery activity and validate that Sysmon captures the process creation events.

---

## MITRE ATT&CK

**Technique:** T1087 – Account Discovery

**Tactic:** Discovery

---

## Commands Executed

```powershell
whoami
net user
```

---

## Telemetry Collected

**Data Source**

- Sysmon Event ID 1

**Observed Processes**

- whoami.exe
- net.exe

**Observed Fields**

- Image
- ParentImage
- CommandLine
- User
- TimeCreated

---

## Detection Opportunities

Potential indicators include:

- Multiple discovery commands executed within a short period.
- Discovery commands launched by Office applications.
- Discovery activity initiated by unusual parent processes.

---

## Findings

Both commands were successfully captured by Sysmon Event ID 1.

The activity originated from an interactive PowerShell session and matched expected lab behavior.

---

## Lessons Learned

- Account discovery generates useful process creation telemetry.
- Context (parent process, user, timing) is important when determining whether the activity is benign or suspicious.
