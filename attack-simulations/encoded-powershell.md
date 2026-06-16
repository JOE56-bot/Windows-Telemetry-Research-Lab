## Objective
Validate detection of encoded PowerShell execution.

## Technique
Executed PowerShell using the -enc argument.

## Expected Telemetry
- Sysmon Event ID 1
- powershell.exe process creation
- CommandLine containing '-enc'

## Detection Logic
- Sigma: encoded-powershell.yml
- KQL: encoded-powershell.kql

## Findings
[Add screenshots and observations]
