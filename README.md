# Ransomware Analysis & Response

## Objective
Analyse a ransomware infection, identify execution chain, and recommend containment and remediation steps.

## Technology stack
Splunk Enterprise Security, Yara, MISP,Volatility, Wireshark, zeek

## Steps Taken
Reviewed Splunk logs for suspicious process activity.
Identified initial execution via a malicious attachment.
Ran the hashsum through VirusTotal and confirmed a trojanized version of the ApacheBench (ab.exe) utility. .
Analysed behaviour using Splunk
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
