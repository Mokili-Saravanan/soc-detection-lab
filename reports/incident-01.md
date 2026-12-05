# Incident 01: Executable dropped in a commonly abused folder

**Date:** Dec 4, 2026
**Source:** Wazuh 4.14, agent "mine" (Windows 11, Sysmon logs)
**Severity:** Level 15 (highest)

## Summary
Wazuh raised rule 92213, "Executable file dropped in folder commonly used by malware", at 03:36:50. This rule fires when a .exe file is created in locations such as Temp, Downloads or AppData, which malware often uses. I investigated whether it was malicious or normal activity on my lab machine.

## Timeline
- 03:36:50: Rule 92213 fires (level 15)
- 03:37:02, 03:37:11, 03:37:21: Three failed logons (rule 60122), caused by my own `runas` test with a wrong password
- 03:45 to 04:36: Repeated rule 92910 alerts (level 12, "Explorer process was accessed") and rule 92058 (level 12, "Application Compatibility Database launched")

## Evidence
- Rule: 92213, level 15
- File created: [targetFilename]
- Created by: [image]
- Parent process: [parentImage, or "not shown"]
- MITRE ATT&CK: [rule.mitre.id and technique]

![High severity alerts](../images/05-high-severity-alerts.png)

## Analysis
[ did I download or install this file myself? Is the creating program a normal Windows or browser process? Is the file name one I recognise?]

The repeated level 12 alerts for rule 92910 were logged about 13 milliseconds apart, which indicates one event recorded twice and not separate incidents. They need the source program checked (`sourceImage`) before being dismissed.

## Verdict
[only one possibility: True positive, expected activity from my own lab work / Needs further investigation / False positive]

## Recommended actions
- Verify the file's hash on VirusTotal if I don't recognise it
- Review the source program behind the rule 92910 alerts
- Tune rules that fire on known-good software so real alerts stand out
- Keep Sysmon logging on so process creation can be traced
