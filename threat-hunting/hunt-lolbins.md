# Threat Hunt: LOLBins

## Hypothesis

Attackers may abuse trusted Windows binaries for execution.

## Data Source

Sysmon Event ID 1

## Observed LOLBins

- cmd.exe
- powershell.exe

cmd.exe
<img width="1358" height="645" alt="Screenshot 2026-07-11 175349" src="https://github.com/user-attachments/assets/d0b4e4ed-6f6b-4c9f-9398-7b8dcec6434d" />

<img width="1356" height="721" alt="Screenshot 2026-07-11 175457" src="https://github.com/user-attachments/assets/4eebf800-17f1-414a-a61a-9946c01ba376" />

<img width="1360" height="645" alt="Screenshot 2026-07-11 180106" src="https://github.com/user-attachments/assets/63db4c25-6650-4ac1-8a9f-3109e19b55ec" />

<img width="1360" height="663" alt="Screenshot 2026-07-11 180154" src="https://github.com/user-attachments/assets/fa929b5f-e920-4889-9c43-20d85b6cddb8" />



## Findings

Normal administrative usage observed.

No suspicious parent-child relationships detected.

## Detection Opportunities

- Office spawning PowerShell
- PowerShell spawning CMD
- Rundll32 abuse
