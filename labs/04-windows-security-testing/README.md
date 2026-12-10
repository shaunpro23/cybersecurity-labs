# Windows Security Testing

**Module 3 | Fall 2026 | CYSE 301**

## Objective
Understand vulnerable services, authorized security assessments, session validation and privilege boundaries.

## Lab environment
Kali Linux, Metasploit, Apache and isolated Windows virtual machines.

## Coursework activities

### Windows XP
Worked through a legacy Windows service assessment in a controlled VM. Initial connectivity troubleshooting was followed by a successful session documented in the submitted report.

### Windows 7
Worked on a client-initiated connection exercise and session troubleshooting. The coursework included Apache hosting in the lab, session validation and review of Windows account privileges. A listening handler alone was not evidence of access; the submitted report later documented session identity.

### Windows Server 2022
Explored questions about legacy SMB vulnerabilities and the relevance of OS version and patch status. The documented test did not establish a session.

## Security analysis
Legacy software and unnecessary services increase risk. Remediation priorities include supported operating systems, security updates, restricted service access, least privilege, endpoint telemetry and network segmentation.

## SOC relevance
Understanding attacker techniques at a conceptual level, recognizing suspicious connections and evaluating whether evidence supports a security finding.

## Documented results

The Windows XP assessment established a Meterpreter session and returned system information identifying Windows XP SP3. The Windows Server 2022 test reported that the target was not vulnerable and created no session; this is a result of that specific test, not a guarantee of overall security. The Windows 7 report includes evidence of a session running as NT AUTHORITY\\SYSTEM. Public evidence is limited to non-operational result excerpts; no payloads, credential dumps or exploit configuration instructions are included.

## Original coursework report (Word)

[Download Assignment 3 — Windows Penetration Testing — redacted public copy (.docx)](reports/Assignment-03-Windows-Penetration-Testing-redacted.docx)

This editable report is based on the original submitted Word document. It retains the report text and tables, with selected redacted screenshots and explicit omissions to protect sensitive lab information.

## Screenshot evidence

Source: Lab Assignment 3 — Penetration Testing for Windows, Fall 2026. Selected original screenshots are cropped or redacted for public release; results are not independently reproduced.

### 1. Windows XP system information

![Windows XP system information](screenshots/01-xp-system-information.jpg)

### 2. Windows Server 2022 negative test result

![Windows Server 2022 negative test result](screenshots/02-server-2022-negative-result.jpg)

### 3. Windows 7 session identity

![Windows 7 session identity](screenshots/03-windows-7-system-identity.jpg)
