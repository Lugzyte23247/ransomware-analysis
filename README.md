# Ransomware Analysis & Response

## Objective
Analyse a ransomware infection, identify execution chain, and recommend containment and remediation steps.

## Tools Used
Splunk, Sysmon, Process Hacker, Procmon, Wireshark, Volatility

## Steps Taken
Reviewed Splunk logs for suspicious process activity.
Identified initial execution via a malicious attachment.
Used Sysmon logs to track process creation and registry changes.
Analysed behaviour using Procmon and Process Hacker.
Captured network traffic with Wireshark.
Performed memory analysis using Volatility.
Mapped activity to MITRE ATT&CK techniques.

## Findings
Evidence of file encryption activity.
Suspicious outbound connections to command-and-control infrastructure.
Registry persistence mechanism detected.

## MITRE ATT&CK Mapping
T1059 – Command Execution  
T1486 – Data Encrypted for Impact

## What I Learned
Ransomware behaviour analysis, memory forensics, SOC containment workflow, and incident response methodology.
