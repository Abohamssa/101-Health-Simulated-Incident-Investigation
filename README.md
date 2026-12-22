# 101 Health | Simulated Cybersecurity Incident Investigation

## Project Overview

This project documents an evidence-based cybersecurity investigation conducted in an authorized laboratory environment using Kali Linux and Metasploitable 2.

The investigation was developed around a fictional organization, 101 Health, to demonstrate practical Security Operations Center (SOC) analysis and incident-response documentation skills.

Previously completed cybersecurity laboratories were used to examine vulnerability findings, authentication activity, simulated persistence mechanisms, and potential security indicators.

**Important:** This is an educational simulation. No actual compromise of 101 Health or any real healthcare organization was established.

## Objectives

- Investigate security events using available laboratory evidence.
- Identify and document significant system vulnerabilities.
- Analyze Linux authentication and system logs.
- Examine simulated persistence activity.
- Map observed behaviors to MITRE ATT&CK.
- Distinguish confirmed observations from unverified hypotheses.
- Preserve evidence integrity using SHA-256.
- Produce a structured incident investigation report.

## Laboratory Environment

| Component | Description |
|---|---|
| Assessment System | Kali Linux |
| Target System | Metasploitable 2 |
| Network | Isolated laboratory network |
| Vulnerability Assessment | Nmap and OpenVAS |
| Log Analysis | Linux command-line utilities |
| Investigation Framework | MITRE ATT&CK |
| Evidence Integrity | SHA-256 |
| Reporting | LibreOffice Writer and PDF |

The laboratory used private IP addresses within the 192.168.100.0/24 network.

## Investigation Methodology

### 1. Vulnerability Assessment

Reviewed previously collected Nmap and OpenVAS findings to identify exposed services and significant security weaknesses.

Key findings included:

- DistCC remote code execution vulnerability, CVE-2004-2687.
- Command execution demonstrated under the Linux daemon account.
- Insecure MySQL administrative authentication using an empty password.

The findings represent vulnerabilities observed in the laboratory, not evidence of a real organizational compromise.

### 2. Authentication Log Analysis

Examined Linux authentication records to identify unsuccessful and successful authentication activity.

Findings included:

- 169 entries matching selected authentication-failure patterns.
- 102 FTP authentication-failure entries associated with the authorized Kali assessment system.
- 20 successful SSH authentication records.
- Two successful root SSH public-key authentication records originating from the target system's own IP address.

The authorization context of certain authentication events could not be independently established.

### 3. Persistence Investigation

Reviewed a controlled Linux cron persistence simulation.

The laboratory exercise demonstrated:

- A scheduled shell script configured to execute every five minutes.
- Three preserved execution records.
- Execution under the msfadmin laboratory account.
- Subsequent checks showing the script and user crontab entry were absent.

The exercise demonstrates scheduled-task persistence behavior, not confirmed malicious persistence in a production environment.

### 4. MITRE ATT&CK Mapping

| Technique | ID | Evidence Classification |
|---|---|---|
| Exploitation of Remote Services | T1210 | Demonstrated authorized laboratory testing |
| Scheduled Task/Job: Cron | T1053.003 | Demonstrated laboratory simulation |
| Brute Force | T1110 | Candidate mapping; automation not confirmed |
| Sudo and Sudo Caching | T1548.003 | Candidate mapping; malicious abuse not demonstrated |

MITRE ATT&CK mappings distinguish demonstrated laboratory behaviors from analytical hypotheses.

### 5. Candidate Security Indicators

Three laboratory-specific indicators were documented:

1. A scheduled cron script used during the persistence simulation.
2. Repeated FTP authentication failures from the authorized assessment machine.
3. A temporary file referenced during privileged command activity.

These are investigative artifacts and candidate indicators, not confirmed malicious indicators of compromise.

### 6. Evidence Preservation

Supporting laboratory evidence was preserved and checked using SHA-256 fingerprints.

Evidence categories included:

- E-001: OpenVAS vulnerability assessment report.
- E-002: Linux authentication logs.
- E-003: Linux system logs.
- E-004: Cron persistence laboratory evidence.

Original evidence files are retained privately and excluded from this public repository.

A sanitized evidence inventory is provided for documentation and traceability.

## Key Recommendations

- Remediate vulnerable remote services.
- Eliminate empty administrative database passwords.
- Restrict unnecessary network exposure.
- Review privileged access and sudo permissions.
- Monitor authentication failures and scheduled tasks.
- Centralize relevant security logs in a SIEM.
- Validate remediation through follow-up assessments.

These recommendations are proposed improvements. Production remediation was not demonstrated.

## Investigation Limitations

- The investigation used authorized educational laboratory evidence.
- 101 Health is a fictional organization.
- No real healthcare data exposure was established.
- Authentication logs do not explicitly identify the year or time zone.
- Some observed activities cannot be conclusively attributed to a particular tool or actor.
- No confirmed malicious attacker compromise was established.
- SHA-256 verification confirms consistency with saved reference hashes, not independent evidence authenticity.

## Project Deliverables

- [Final Incident Investigation Report (PDF)](reports/101_Health_Simulated_Incident_Report.pdf)
- [Editable Incident Investigation Report (DOCX)](reports/101_Health_Simulated_Incident_Report.docx)
- [Public Evidence Inventory](analysis/public_evidence_inventory.md)
- [Final Report SHA-256 Checksums](integrity/FINAL_REPORT_SHA256SUMS.txt)

## Skills Demonstrated

- SOC Alert and Event Investigation
- Linux Log Analysis
- Vulnerability Assessment
- Incident Response Documentation
- MITRE ATT&CK Mapping
- IOC Analysis and Classification
- Evidence Preservation
- SHA-256 Integrity Verification
- Security Reporting
- Technical Risk Assessment

## Tools and Technologies

Kali Linux | Metasploitable 2 | Nmap | OpenVAS | Linux | Bash | grep | awk | SHA-256 | MITRE ATT&CK | LibreOffice | Git

## Author

Waleed Saad Alkalla

Cybersecurity Analyst Aspirant | SOC Analysis | Incident Response | Threat Detection

## Disclaimer

This project is intended exclusively for educational and cybersecurity portfolio purposes.

All investigation activities were performed using authorized laboratory environments and previously collected training evidence.

No unauthorized testing of real healthcare infrastructure was performed or claimed.
