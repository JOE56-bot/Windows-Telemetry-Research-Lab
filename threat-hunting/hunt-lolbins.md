# Threat Hunt: LOLBins

## Hypothesis

Attackers may abuse trusted Windows binaries for execution.

## Data Source

Sysmon Event ID 1

## Observed LOLBins

- cmd.exe
- powershell.exe

## Findings

Normal administrative usage observed.

No suspicious parent-child relationships detected.

## Detection Opportunities

- Office spawning PowerShell
- PowerShell spawning CMD
- Rundll32 abuse
