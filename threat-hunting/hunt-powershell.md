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

<img width="568" height="600" alt="Screenshot 2026-07-06 215048" src="https://github.com/user-attachments/assets/966a9b29-ba09-4878-a4a6-0c5f10f7bb5d" />

<img width="568" height="600" alt="Screenshot 2026-07-06 215048" src="https://github.com/user-attachments/assets/9d783d9b-a150-4100-bf8f-094378fe0f1a" />

<img width="623" height="435" alt="Screenshot 2026-07-06 214403" src="https://github.com/user-attachments/assets/0663d2e3-eb7e-422a-baec-589cd90f0a0d" />

<img width="621" height="435" alt="Screenshot 2026-07-06 214507" src="https://github.com/user-attachments/assets/c88b9bd8-87fd-4708-b5b9-beab20ca8405" />

<img width="620" height="432" alt="Screenshot 2026-07-06 214551" src="https://github.com/user-attachments/assets/ec497e0c-f0f2-4f42-a60e-a57ab1a64c79" />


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
