# Firewall Configuration and Validation

**Module 2 | Fall 2026 | CYSE 301**

## Objective
Understand how firewall policy affects network accessibility and service exposure.

## Lab environment
pfSense, Nmap and authorized virtual network hosts.

## Coursework activities
- Review firewall rules, source and destination criteria, and allow/block actions.
- Relate WAN and LAN interfaces to network trust boundaries.
- Study rule ordering and stateful inspection.
- Compare network scanning observations with the expected effects of firewall policy.

## Security analysis
Least-privilege firewall policies reduce unnecessary exposure. A filtered port or unanswered ping does not prove that a host is offline. Expected policy behavior should be tested and documented, rather than assumed.

## SOC relevance
Network access control, firewall alert interpretation and validation of segmentation.

## Documented results

Host and LAN ICMP blocking were tested using ping; captured tests show 100% packet loss. An FTP exception permitted a successful test login while ICMP remained blocked. A subsequent Nmap scan reported zero hosts up, which demonstrates the effect of filtering on discovery rather than proving that the hosts were offline.

## Original coursework report (Word)

[Download Assignment 2 — Sword vs. Shield — redacted public copy (.docx)](../02-network-scanning/reports/Assignment-02-Sword-vs-Shield-redacted.docx)

This editable report is based on the original submitted Word document. It retains the report text and tables, with selected redacted screenshots and explicit omissions to protect sensitive lab information.

## Screenshot evidence

Source: Assignment 2 — Sword vs. Shield, firewall tasks, Fall 2026. Selected original screenshots are cropped or redacted for public release; results are not independently reproduced.

### 1. Host-specific ICMP block rules

![Host-specific ICMP block rules](screenshots/01-icmp-host-block-rule.jpg)

### 2. Ping test with no replies

![Ping test with no replies](screenshots/02-icmp-host-ping-test.jpg)

### 3. LAN ICMP block rule

![LAN ICMP block rule](screenshots/03-icmp-lan-block-rule.jpg)

### 4. LAN ping verification

![LAN ping verification](screenshots/04-icmp-lan-ping-tests.jpg)

### 5. FTP exception rule

![FTP exception rule](screenshots/05-ftp-exception-rule.jpg)

### 6. FTP login and ICMP test

![FTP login and ICMP test](screenshots/06-ftp-and-ping-test.jpg)

### 7. Post-change scan reporting zero hosts up

![Post-change scan reporting zero hosts up](screenshots/07-post-firewall-nmap-scan.jpg)
