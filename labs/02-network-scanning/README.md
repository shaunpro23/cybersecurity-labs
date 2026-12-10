# Network Scanning and Service Discovery

**Module 2 | Fall 2026 | CYSE 301**

## Objective
Identify exposed network services and interpret scan results in an authorized virtual environment.

## Lab environment
Nmap, virtual test hosts and a controlled network.

## Coursework activities
- Review scan output for host availability, open ports and service versions.
- Interpret open, closed and filtered port states.
- Examine operating-system fingerprinting and service identification.
- Evaluate AI-generated scan interpretations and distinguish supported findings from assumptions.
- Consider whether services are internal or internet-facing when prioritizing risk.

## Security analysis
Open ports indicate reachable services, not necessarily exploitable vulnerabilities. Version identification and OS estimates require validation. Risk depends on exposure, configuration, patch status and business purpose.

## SOC relevance
Asset discovery, vulnerability triage and critical evaluation of automated analysis.

## Documented results

The initial scan identified four responding hosts. The report records DNS, HTTP/HTTPS, FTP, SSH, Windows RPC/NetBIOS/SMB and services associated with Splunk. The service scan reported nginx and estimated operating systems; fingerprinting was explicitly uncertain. In the AI evaluation, the student noted that filtered ports, OS uncertainty and internet exposure required additional verification.

## Original coursework report (Word)

[Download Assignment 2 — Sword vs. Shield — redacted public copy (.docx)](reports/Assignment-02-Sword-vs-Shield-redacted.docx)

This editable report is based on the original submitted Word document. It retains the report text and tables, with selected redacted screenshots and explicit omissions to protect sensitive lab information.

## Screenshot evidence

Source: Assignment 2 — Sword vs. Shield, Task A, Fall 2026. Selected original screenshots are cropped or redacted for public release; results are not independently reproduced.

### 1. Initial port scan

![Initial port scan](screenshots/01-initial-port-scan.jpg)

### 2. Service and operating-system fingerprinting

![Service and operating-system fingerprinting](screenshots/02-service-and-os-scan.jpg)

### 3. Windows service detection

![Windows service detection](screenshots/03-windows-service-detection.jpg)
