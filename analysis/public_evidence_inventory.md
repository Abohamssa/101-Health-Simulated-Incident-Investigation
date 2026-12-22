# 101 Health - Simulated Incident Investigation
## Digital Forensic Evidence Inventory

Investigator: Waleed Saad Alkalla
Report Date: 2026-12-22
Investigation Type: Authorized Educational Laboratory
Assessment Platform: Kali Linux
Target Platform: Metasploitable 2

---

## 1. Investigation Scope

This evidence inventory documents artifacts collected during
previously completed cybersecurity laboratory exercises.

The investigation includes:

- Vulnerability assessment
- Linux authentication analysis
- System log investigation
- Simulated cron-based persistence
- Evidence integrity verification

The laboratory environment was isolated and authorized.

The 101 Health scenario is fictional.

The evidence does not establish an actual compromise of
101 Health infrastructure.

---

## 2. Laboratory Environment

Assessment Machine: Kali Linux
Assessment IP: 192.168.100.8

Target Machine: Metasploitable 2
Target IP: 192.168.100.9

---

## 3. Evidence Inventory

### E-001: OpenVAS Vulnerability Assessment Report

Filename:
report-145dfe84-2da4-4976-9a64-04e0c9208c52.pdf

Original Location:
Private laboratory vulnerability assessment reports
Evidence Package Location:
evidence/

SHA-256:
d673c3be176651857c80dca3535f4c3391adfeb637dfdb037570218d0cf9a5e4

Relevant Findings:
- DistCC Remote Code Execution
- CVE-2004-2687
- Reported CVSS: 9.3
- Remote command execution as daemon
- MySQL administrative authentication with an empty password
- Reported MySQL finding CVSS: 9.8

Integrity Status:
VERIFIED - SHA-256 MATCH

Limitations:
The findings were produced during authorized vulnerability testing.
Unauthorized attacker compromise was not established.

---

### E-002: Linux Authentication Log

Filename:
auth.log

Original Location:
Private laboratory authentication and system logs
Evidence Package Location:
evidence/

SHA-256:
fe22ce992bf4fd81caca45dfc93554515a17a55d7fe8ffaefe7f908c6737f80d

Relevant Findings:
- 2,508 total log lines
- 169 lines matching authentication-failure patterns
- 102 vsftpd authentication-failure entries
- 20 successful SSH authentication records
- 17 successful SSH authentications for msfadmin
- 2 successful root SSH authentications
- 1 successful SSH authentication for user
- Privileged chmod operation involving /tmp/shadow_selected

Integrity Status:
VERIFIED - SHA-256 MATCH

Limitations:
Matching log entries do not necessarily represent unique attempts.
The log does not independently establish malicious intent.
Some event timestamps lack year and timezone information.

---

### E-003: Linux System Log

Filename:
syslog

Original Location:
Private laboratory authentication and system logs
Evidence Package Location:
evidence/

SHA-256:
044fd5f60e86baa97c42ff2c59465f53ec229b3f92b64f6a0cc360fc3849234c

Relevant Findings:
- Preserved Linux system and service activity
- Available for cross-log investigation
- No matching reference to shadow_selected was found

Integrity Status:
VERIFIED - SHA-256 MATCH

Limitations:
The absence of a matching filename does not establish
that the underlying activity never occurred.

---

### E-004: Cron Persistence Laboratory Evidence

Filename:
cron_lab_evidence.txt

Original Location:
Private laboratory cron persistence evidence
Evidence Package Location:
evidence/

SHA-256:
897dc6c6831581caabf5c4dc7ce51aa0239232d33dc7708adcb759b138091c3c

Relevant Findings:
- Simulated cron-based persistence
- Script: /tmp/cron_beacon_lab.sh
- Scheduled execution every five minutes
- Three recorded script executions
- Execution account: msfadmin
- Relevant MITRE ATT&CK technique: T1053.003

Integrity Status:
VERIFIED - SHA-256 MATCH

Limitations:
The activity was an authorized laboratory simulation.
The original script was unavailable during later examination.
Network beaconing was not independently established.
The script and cron entry were absent during later verification.

---

## 4. Evidence Integrity Summary

E-001: VERIFIED
E-002: VERIFIED
E-003: VERIFIED
E-004: VERIFIED

All four packaged evidence files match their
previously recorded SHA-256 reference values.

These checks establish integrity relative to the saved
reference hashes, not independent proof of authenticity.

---

## 5. Investigation Limitations

1. The evidence originates from separate educational exercises.

2. A continuous attacker campaign has not been established.

3. No unauthorized compromise of 101 Health was demonstrated.

4. Successful exploit-based Linux root escalation was not demonstrated.

5. Vulnerabilities must not automatically be classified as IOCs.

6. Some historical event timestamps require further validation.

7. Original evidence must remain unchanged.

8. Evidence should be reviewed for sensitive information
   before publication.

---

## 6. Conclusion

This inventory provides a traceable record of four
preserved cybersecurity laboratory evidence artifacts.

The evidence supports vulnerability assessment,
authentication investigation, system log review,
and simulated persistence analysis.

All four packaged files passed SHA-256 comparison
against their recorded reference values.

The findings will support the preparation of a
professional educational incident response report.

Prepared by:
Waleed Saad Alkalla
