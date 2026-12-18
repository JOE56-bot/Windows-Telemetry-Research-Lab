# Windows Attack Telemetry Research Lab

## 1. Project Overview

### 1.1 Purpose

The Windows Attack Telemetry Research Lab is a hands-on Detection Engineering project focused on understanding how Windows endpoint activity is recorded, investigated, and translated into detection opportunities.

The project uses Sysmon telemetry to examine selected Windows activities aligned with the MITRE ATT&CK framework. It combines endpoint event analysis, threat hunting, Sigma detection engineering, and Kusto Query Language (KQL) query development.

The primary objective is to demonstrate how endpoint telemetry can support security investigations and how observed behaviours can inform detection logic.

### 1.2 Project Objectives

The project was designed to:

- Configure and examine Sysmon-based Windows endpoint telemetry.
- Investigate process creation, DNS queries, and registry activity.
- Analyse selected activities associated with MITRE ATT&CK techniques.
- Develop experimental Sigma detection rules for suspicious process behaviour.
- Author KQL queries for Microsoft Defender XDR process telemetry.
- Document investigation findings, detection opportunities, and visibility limitations.
- Understand the relationship between telemetry collection, threat hunting, and detection engineering.

### 1.3 Scope

The research focuses on selected Windows endpoint behaviours, including:

- PowerShell execution.
- Living-off-the-land binary (LOLBin) activity.
- DNS query activity.
- Registry modifications associated with potential persistence.
- Account, system information, and network configuration discovery.

The project is a controlled research lab. The documented findings describe observed lab activity and detection development; they should not be interpreted as evidence of a production security deployment or comprehensive detection coverage.

## 2. Lab Environment and Technology Stack

### 2.1 Lab Environment

The original research was conducted using a Windows 10 virtual machine configured for endpoint telemetry collection and investigation.

The Linux host environment was used for repository management, detection development, documentation, and Sigma rule validation.

The project repository preserves the research notes, detection artefacts, investigation reports, and supporting evidence.

### 2.2 Technology Stack

| Technology | Purpose |
|---|---|
| Windows 10 | Original endpoint research environment |
| Sysmon | Windows system activity monitoring |
| Event Viewer | Inspection of collected Windows event telemetry |
| MITRE ATT&CK | Adversary behaviour classification |
| Sigma | Platform-independent detection rule development |
| PySigma | Sigma rule parsing and conversion |
| Splunk backend | Conversion target used during Sigma validation |
| Kusto Query Language (KQL) | Query development for Microsoft Defender XDR telemetry |
| Git and GitHub | Version control and project publication |
| Ubuntu Linux | Host environment for development and documentation |

### 2.3 Validation Environment Notes

The archived Sysmon executable was identified as version 15.20 (64-bit). This establishes the version of the archived executable, not necessarily the version installed in the original Windows 10 virtual machine.

The Sysmon configuration XML was parsed successfully for well-formedness. Its schema version is 4.50. This parsing check does not establish runtime compatibility or prove that every configured event filter operated as intended.

Sigma rules were parsed using PySigma and successfully converted to Splunk search syntax using the Splunk Windows pipeline.

The KQL queries were authored for Microsoft Defender XDR's `DeviceProcessEvents` table. They were not executed against a live Defender XDR or Microsoft Sentinel environment.

## 3. Sysmon Telemetry Architecture

### 3.1 Role of Sysmon

Microsoft Sysmon (System Monitor) provides detailed Windows system activity telemetry that can support security monitoring, threat hunting, and incident investigation.

Unlike a traditional antivirus product, Sysmon is primarily a telemetry collection tool. It records selected system activities in the Windows Event Log, allowing analysts to investigate process execution, network activity, DNS queries, registry changes, and other behaviours.

The usefulness of collected telemetry depends on the configuration applied. Event filtering determines which activities are recorded, while exclusions can reduce noise at the cost of potentially reducing investigative visibility.

### 3.2 Relevant Event Types

The research examined the following Sysmon event types:

| Event ID | Event Type | Security Investigation Use |
|---|---|---|
| 1 | Process Create | Investigating process execution, command lines, and parent-child relationships |
| 13 | RegistryEvent (Value Set) | Examining registry modifications that may relate to persistence or configuration changes |
| 22 | DNS Query | Investigating DNS activity and potential suspicious domain lookups |

These event types provide complementary views of endpoint behaviour. For example, process creation events can establish which executable ran, while DNS query events can provide additional context about name-resolution activity.

### 3.3 Process Creation Telemetry

Sysmon Event ID 1 was a central data source in the lab.

Relevant fields include:

- `UtcTime` — event timestamp in UTC.
- `ProcessGuid` — unique identifier assigned to a process by Sysmon.
- `ProcessId` — process identifier.
- `Image` — executable image path.
- `CommandLine` — command-line arguments.
- `ParentImage` — executable path of the parent process.
- `User` — security context associated with the process.

These fields support investigation of execution context, command-line behaviour, process ancestry, and relationships between processes.

A process name alone is rarely sufficient to determine whether activity is malicious. Parent process, command line, user context, timing, and surrounding activity should also be considered.

### 3.4 Configuration Design and Visibility Trade-offs

The archived Sysmon configuration uses a combination of inclusion and exclusion filters to focus collection on selected security-relevant activity while reducing routine operating-system and application noise.

The configuration contains targeted monitoring for process creation, network connections, registry activity, DNS queries, file streams, named pipes, and Windows Management Instrumentation (WMI).

It also contains extensive DNS and registry exclusions. These can reduce event volume, but exclusions may create visibility gaps if suspicious activity occurs within excluded paths or domains.

Consequently, the configuration should be treated as a research-oriented monitoring profile rather than a universally suitable or comprehensive security baseline.

## 4. Threat Hunting Methodology

### 4.1 Investigation Approach

The threat-hunting exercises used a hypothesis-driven approach to examine selected Windows endpoint behaviours.

Each investigation began with a behaviour or activity of security interest. Relevant Sysmon telemetry was then examined to understand what occurred, identify the associated process or event context, and determine whether the observed activity warranted further investigation.

The investigations focused on four primary areas:

1. PowerShell execution.
2. Living-off-the-land binary (LOLBin) activity.
3. DNS query activity.
4. Registry modifications associated with potential persistence.

Additional ATT&CK-aligned research examined account discovery, system information discovery, and network configuration discovery.

### 4.2 Investigation Workflow

The general investigation workflow was:

1. **Define a hypothesis:** Identify a behaviour that could be relevant to attacker activity.
2. **Identify telemetry:** Determine which Sysmon event types and fields could provide useful evidence.
3. **Examine events:** Review the collected records and relevant execution context.
4. **Assess behaviour:** Consider the process, command line, parent process, user, timing, and surrounding activity.
5. **Document findings:** Record observed activity and distinguish expected lab behaviour from suspicious indicators.
6. **Identify detection opportunities:** Describe patterns that could support future detection logic or additional hunting.

### 4.3 Analytical Considerations

The investigations considered several factors when assessing endpoint activity:

- Whether the executable and command line were consistent with the expected activity.
- Whether the parent-child process relationship was expected.
- Whether the activity occurred within the controlled lab context.
- Whether multiple related events formed a meaningful sequence.
- Whether additional telemetry would be required to establish stronger investigative conclusions.

The absence of suspicious activity in a limited lab investigation does not demonstrate that a system is free from compromise. Findings were therefore scoped to the telemetry and activity examined during each exercise.

## 5. Threat Hunting Investigations and Findings

### 5.1 PowerShell Activity

**Objective:** Examine PowerShell execution and identify process activity that could provide useful indicators for investigating suspicious script execution.

**Telemetry source:** Sysmon Event ID 1 — Process Create.

**Observed activity:**
- PowerShell execution was observed.
- Related processes included `whoami.exe` and `ipconfig.exe`.
- Parent processes included `explorer.exe` and `cmd.exe`.

**Investigation findings:**

The observed PowerShell activity was associated with controlled lab testing. The reviewed events did not establish suspicious execution or malicious behaviour.

The investigation highlighted the value of examining command-line arguments and parent-child process relationships rather than relying on the presence of PowerShell alone.

**Detection opportunities:**
- Encoded PowerShell command execution.
- Office applications spawning PowerShell.
- Unusual parent processes launching PowerShell.
- Suspicious combinations of script execution and discovery commands.

### 5.2 Living-off-the-Land Binary Activity

**Objective:** Examine the use of legitimate Windows command interpreters and identify process relationships that could warrant further investigation.

**Telemetry source:** Sysmon Event ID 1 — Process Create.

**Observed activity:**
- `cmd.exe`
- `powershell.exe`

**Investigation findings:**

The observed activity was consistent with normal administrative and controlled lab usage. The investigation did not identify suspicious parent-child relationships in the reviewed events.

The findings reinforced that legitimate Windows utilities can be used for both routine administration and attacker activity. Their execution context is therefore important when assessing risk.

**Detection opportunities:**
- Office applications spawning command interpreters.
- PowerShell spawning unexpected command shells.
- Unusual process ancestry involving trusted Windows utilities.
- Command execution occurring in suspicious sequences.

### 5.3 DNS Activity

**Objective:** Examine DNS query telemetry and identify activity that could warrant further investigation.

**Telemetry source:** Sysmon Event ID 22 — DNS Query.

**Observed activity:**
- Microsoft update-related DNS activity.
- Browser-related DNS requests.

**Investigation findings:**

The reviewed DNS activity was consistent with expected operating-system and browser-related behaviour. No suspicious DNS activity was identified in the examined records.

The investigation also highlighted the impact of DNS filtering and exclusions on telemetry visibility. A reduced event volume does not necessarily mean that all relevant DNS activity is being collected.

**Detection opportunities:**
- Repeated queries to uncommon domains.
- Unusual DNS request patterns.
- Potential DNS beaconing behaviour.
- Suspicious domain activity correlated with process execution.

These are proposed hunting opportunities, not detections demonstrated as operational in this lab.

### 5.4 Registry Activity and Persistence Investigation

**Objective:** Examine registry modifications that could indicate attempts to establish or maintain persistence.

**Telemetry source:** Sysmon Event ID 13 — RegistryEvent (Value Set).

**Investigation findings:**

The reviewed telemetry contained normal registry activity. No persistence mechanism was identified in the examined records.

The investigation considered the value of monitoring security-relevant registry locations, including common Run keys and other configuration areas that may be abused for persistence.

Event ID 13 provides visibility into registry value modifications, but it does not independently cover every persistence mechanism. Additional telemetry and investigation methods are required to examine other techniques, such as scheduled tasks and Startup folder activity.

**Detection opportunities:**
- Unexpected modifications to Run and RunOnce keys.
- Changes to security-sensitive registry configuration.
- Registry modifications initiated by unusual processes.
- Correlation of registry changes with suspicious process execution.

These opportunities were identified for further detection development; they should not be interpreted as proof that every persistence technique was tested.

## 6. MITRE ATT&CK Mapping

The research activities were mapped to selected MITRE ATT&CK techniques to provide a consistent framework for describing adversary behaviours and associated detection opportunities.

| Technique ID | Technique | Research Activity | Primary Telemetry |
|---|---|---|---|
| T1059.001 | PowerShell | PowerShell execution investigation | Sysmon Event ID 1 |
| T1082 | System Information Discovery | System information commands | Sysmon Event ID 1 |
| T1087 | Account Discovery | Account enumeration commands | Sysmon Event ID 1 |
| T1016 | System Network Configuration Discovery | Network configuration commands | Sysmon Event ID 1 |

### 6.1 Technique Research

**T1059.001 — PowerShell**

Examined PowerShell execution and associated process creation telemetry. The research considered command-line arguments, parent processes, and opportunities to identify suspicious script execution.

**T1082 — System Information Discovery**

Examined system information commands, including `systeminfo`, `hostname`, and `wmic`, to understand how discovery activity appears in process creation telemetry.

**T1087 — Account Discovery**

Examined account discovery commands, including `whoami` and `net user`, and considered how process context can help distinguish expected administrative activity from suspicious reconnaissance.

**T1016 — System Network Configuration Discovery**

Examined commands such as `ipconfig`, `route`, `arp`, and `netstat` to understand how network configuration discovery appears in Sysmon process creation events.

### 6.2 Mapping Limitations

The mappings describe the techniques investigated in the controlled lab. They do not imply comprehensive coverage of each ATT&CK technique or detection of every possible implementation.

The primary focus was on observing selected command execution activity and documenting the resulting telemetry. Further testing would be required to evaluate detection coverage across different execution methods and adversary behaviours.

## 7. Sigma Detection Engineering

### 7.1 Overview

Two experimental Sigma rules were developed to demonstrate how Windows process creation telemetry can be translated into reusable detection logic.

Both rules use the Windows process creation log source and focus on identifying process execution patterns that may warrant investigation.

The rules are:

1. `encoded-powershell.yml`
2. `suspicious-office-child-process.yml`

Both are maintained with an experimental status. They represent detection development artefacts rather than production-ready detections.

### 7.2 Encoded PowerShell Detection

**Rule:** `detections/sigma/encoded-powershell.yml`

**Objective:** Identify PowerShell process creation events where the command line contains common encoded-command arguments.

**Detection logic:**

- Match process image paths ending in `powershell.exe`.
- Examine the command line for `-enc` or `-EncodedCommand`.
- Return selected process fields for investigation.

**Relevant fields:**

- `Image`
- `CommandLine`
- `ParentImage`
- `User`

**Security relevance:**

PowerShell encoded commands can be used to obscure command content and make suspicious execution harder to interpret during initial investigation.

However, encoded PowerShell is not inherently malicious. Legitimate administrative scripts may also use encoded commands.

**Limitations:**

The current rule uses a limited set of command-line indicators. It does not cover every possible encoding or obfuscation method, and it does not include every PowerShell executable variant.

### 7.3 Suspicious Office Child-Process Detection

**Rule:** `detections/sigma/suspicious-office-child-process.yml`

**Objective:** Identify selected scripting and command interpreters launched by Microsoft Office applications.

**Detection logic:**

The rule identifies selected parent processes:

- `winword.exe`
- `excel.exe`
- `powerpnt.exe`
- `outlook.exe`

It then looks for selected child processes:

- `powershell.exe`
- `cmd.exe`
- `wscript.exe`
- `cscript.exe`
- `mshta.exe`

**Security relevance:**

Office applications spawning command interpreters or scripting engines can indicate suspicious document activity, including possible macro abuse or execution initiated through malicious content.

**Limitations:**

Not every Office-to-command-interpreter relationship is malicious. Legitimate workflows and automation may generate similar process relationships. Additional context and investigation are required before classifying an event as malicious.

### 7.4 Sigma Rule Validation

The two rules were validated using PySigma.

The validation process included:

- YAML parsing.
- Sigma rule parsing.
- Combined parsing of both rules.
- Conversion using the Splunk backend and Windows pipeline.
- Review of generated search syntax.

**Validation results:**

| Validation Activity | Result |
|---|---|
| YAML parsing | Passed |
| Individual Sigma rule parsing | Passed |
| Combined PySigma parsing | Passed |
| Splunk conversion | Passed for both rules |
| Live Splunk event testing | Not performed |

Successful parsing and conversion establish that the rules can be processed by the selected PySigma tooling and backend. They do not establish detection effectiveness against real or simulated malicious events.

### 7.5 Detection Engineering Considerations

The rules demonstrate how process telemetry can be translated into behaviour-focused detection logic.

Further development should include controlled positive and negative test cases, false-positive analysis, field-mapping verification, and validation against representative endpoint telemetry before either rule is considered suitable for operational deployment.

## 8. KQL Detection Engineering

### 8.1 Overview

Three Kusto Query Language (KQL) queries were developed to demonstrate how endpoint process telemetry can be investigated using Microsoft Defender XDR's `DeviceProcessEvents` table.

The queries focus on suspicious process execution patterns, encoded PowerShell arguments, and process relationships involving scripting engines and command interpreters.

The queries are development artefacts. They were authored but not executed against a live Microsoft Defender XDR or Microsoft Sentinel environment.

All three queries use the `Timestamp` column for event-time context, aligned with the Microsoft Defender XDR `DeviceProcessEvents` table schema. This field selection has not yet been verified through live query execution.

### 8.2 Encoded PowerShell Query

**File:** `detections/kql/encoded-powershell.kql`

**Objective:** Identify PowerShell process events containing common encoded-command arguments.

The query examines:

- Process executable name.
- Command-line arguments.
- Account name.
- Event timestamp.
- Initiating process name.

The query uses `has_any` to search for `-enc` and `-EncodedCommand` indicators in the process command line.

**Investigation value:**

The results can help analysts identify PowerShell executions that warrant further examination, particularly when combined with parent-process context and user activity.

### 8.3 Suspicious Process Tree Query

**File:** `detections/kql/suspicious-process-tree.kql`

**Objective:** Identify selected process relationships involving Office applications, command interpreters, and scripting engines.

The query examines parent and child executable names and returns process details for investigation.

It includes selected parent processes such as Word, Excel, Outlook, and CMD, alongside child processes such as PowerShell, CMD, Windows Script Host, and CScript.

The query provides a starting point for investigating potentially unusual process execution chains.

### 8.4 Behaviour-Focused Process Tree Query

**File:** `detections/kql/behavior-suspicious-process-tree.kql`

**Objective:** Identify selected scripting and command interpreter processes launched by Microsoft Office applications.

The query examines:

- Word, Excel, Outlook, and PowerPoint as initiating processes.
- PowerShell, CMD, WScript, CScript, and MSHTA as child processes.
- Parent and child command-line information.
- Account and event timestamp context.

This provides additional context for investigating potentially suspicious Office-originated execution.

### 8.5 KQL Validation Status

| Activity | Status |
|---|---|
| Query development | Completed |
| Query files added to repository | Completed |
| Target table identified | `DeviceProcessEvents` |
| Live Defender XDR execution | Not performed |
| Live Microsoft Sentinel execution | Not performed |
| Live result verification | Outstanding |

The queries should therefore be considered authored detection and hunting logic rather than operationally validated detections.

Before deployment, the queries require execution in the intended environment, verification of available table fields, and testing against representative telemetry.

---

## 9. Validation and Testing Results

### 9.1 Sysmon Configuration Validation

The archived Sysmon configuration was inspected to understand its event coverage and filtering strategy.

Validation performed:

- XML well-formedness parsing using Python's XML parser.
- Identification of the configuration schema version.
- Inspection of process creation, network, registry, DNS, file stream, named pipe, and WMI monitoring sections.
- Review of inclusion and exclusion conditions.

**Result:** The XML was successfully parsed as well-formed XML. The configuration's schema version was identified as 4.50.

This does not establish successful installation, runtime compatibility, or correct operation of every filter on the original endpoint.

### 9.2 Sigma Validation

Both Sigma rules were processed using PySigma.

Validation included:

- YAML parsing.
- Individual rule parsing.
- Combined rule-set parsing.
- Splunk backend conversion.
- Splunk Windows pipeline conversion.

**Result:** Both rules parsed successfully and produced Splunk search syntax.

Live Splunk event testing was not performed.

### 9.3 KQL Validation

The three KQL queries were reviewed as repository artefacts.

They were authored for the Microsoft Defender XDR `DeviceProcessEvents` table.

**Result:** Query development was completed, but live execution and result validation remain outstanding.

### 9.4 Threat Hunting Evidence

The repository contains investigation reports and supporting screenshots for the documented PowerShell, LOLBin, DNS, and registry investigations.

Additional ATT&CK-aligned research documents account discovery, system information discovery, and network configuration discovery.

The findings describe the activity observed in the controlled research environment. They do not establish comprehensive detection coverage or successful detection of malicious activity.

---

## 10. Technical Challenges and Lessons Learned

### 10.1 Telemetry Noise and Filtering

Sysmon can generate substantial event volumes, particularly when monitoring DNS, registry, and process activity.

The inspected configuration uses exclusions to reduce noise. However, overly broad exclusions can reduce visibility into activity that may be relevant to an investigation.

**Lesson learned:** Telemetry filtering requires balancing operational noise against investigative visibility. Exclusions should be reviewed and tested against relevant threat scenarios.

### 10.2 Process Context Matters

Process creation events provide useful information, but an executable name alone is insufficient to determine whether activity is malicious.

Parent-child relationships, command-line arguments, user context, and event timing provide additional investigative value.

**Lesson learned:** Detection engineering should prioritise behavioural context rather than relying exclusively on executable names.

### 10.3 Detection Logic Requires Testing

A Sigma rule that parses successfully is not necessarily an effective detection.

Likewise, a KQL query that has been authored is not necessarily syntactically or operationally validated against a live data source.

**Lesson learned:** Detection development should include positive test cases, negative test cases, false-positive analysis, and validation against representative telemetry.

### 10.4 Visibility Is Dependent on Configuration

Different Sysmon event types provide different views of endpoint activity. A process creation event, DNS query, or registry value modification cannot independently explain every aspect of an investigation.

**Lesson learned:** Effective investigations benefit from correlating multiple telemetry sources and identifying where additional logging is required.

### 10.5 Evidence and Documentation

The project demonstrated the importance of documenting the investigation objective, telemetry source, observed behaviour, findings, and limitations.

**Lesson learned:** Clear evidence and transparent validation status make detection engineering work more reproducible and professionally credible.

---

## 11. Limitations and Future Improvements

### 11.1 Current Limitations

The project has several limitations:

- The research was conducted in a controlled Windows 10 virtual machine rather than a production enterprise environment.
- The archived Sysmon executable version does not independently confirm the version installed in the original VM.
- The Sysmon configuration was parsed and inspected, but not fully runtime-validated.
- The Sigma rules were parsed and converted but not tested against live Splunk events.
- The KQL queries were not executed against live Defender XDR or Sentinel telemetry.
- The encoded PowerShell attack simulation documentation remains incomplete.
- The experimental detection rules require additional testing and refinement.
- The investigations cover selected behaviours rather than the full range of ATT&CK techniques.

### 11.2 Planned Improvements

Future development will focus on:

1. Reproducing the original research in a documented and controlled Windows environment.
2. Completing and documenting the encoded PowerShell simulation.
3. Creating repeatable positive and negative detection test cases.
4. Testing Sigma rules against representative endpoint events.
5. Executing and validating KQL queries in an appropriate Defender XDR environment.
6. Improving detection coverage and reducing false positives.
7. Adding additional telemetry correlation and process-tree investigations.
8. Documenting detection performance and known visibility gaps.
9. Improving automated validation and detection testing workflows.

---

## 12. Conclusion

The Windows Attack Telemetry Research Lab demonstrates a practical approach to endpoint telemetry analysis, threat hunting, and detection engineering.

The project examined Sysmon process creation, DNS query, and registry telemetry, documented selected ATT&CK-aligned behaviours, and developed experimental Sigma rules and KQL queries.

The Sigma rules were successfully parsed and converted using PySigma and the Splunk Windows pipeline. The KQL queries were authored for Microsoft Defender XDR but remain untested against a live platform.

An important outcome of the research was a better understanding of the relationship between telemetry quality, behavioural context, detection logic, and validation.

The project provides a foundation for further work in Detection Engineering, Threat Hunting, and Purple Team operations.

---

## 13. References and Project Artefacts

### Project Repository

[Windows Attack Telemetry Research Lab — GitHub](https://github.com/JOE56-bot/Windows-Telemetry-Research-Lab)

### Technical References

- [Microsoft Sysmon documentation](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
- [Microsoft Defender XDR advanced hunting](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-overview)
- [Sigma rule specification](https://sigmahq.io/)
- [PySigma documentation](https://github.com/SigmaHQ/pySigma)
- [MITRE ATT&CK Framework](https://attack.mitre.org/)
- [Splunk Sigma backend](https://github.com/SigmaHQ/pySigma-backend-splunk)

### Repository Artefacts

The repository contains:

- Sysmon configuration research.
- ATT&CK technique documentation.
- Threat-hunting investigation reports.
- Experimental Sigma detection rules.
- KQL query development artefacts.
- Attack simulation documentation.
- Case studies and supporting evidence.

---

**Author:** JOE56-bot
**Project:** Windows Attack Telemetry Research Lab
**Focus:** Detection Engineering | Threat Hunting | Windows Endpoint Telemetry
**Documentation status:** Technical writeup — initial version
