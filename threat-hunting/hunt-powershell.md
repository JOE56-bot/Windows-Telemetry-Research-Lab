# Threat Hunt: PowerShell Activity

## Hypothesis

Attackers frequently use PowerShell for execution, reconnaissance, and payload delivery.

---

## Data Source

Sysmon Event ID 1

---

## Findings

### Observed Processes

- powershell.exe
- whoami.exe
- ipconfig.exe

### Parent Processes

- explorer.exe
- cmd.exe

### Command Line Observations

[Add screenshots]

---

## Assessment

No malicious activity observed.

PowerShell activity appears to be associated with lab testing.

---

## Next Steps

Continue monitoring for:

- Encoded commands
- Download activity
- Office spawning PowerShell
