# Network Scanning

[← Back to all labs](../../README.md)

**Tools used:** Nmap, Wireshark, Kali Linux  
**Course:** CYSE 301 | Fall 2026

## What I did

I scanned a virtual network to find active devices, open ports and the services running on those devices. I monitored traffic during the scan using Wireshark and compared an AI-generated interpretation with my scan results.

## My results

I found four responding hosts and identified services such as FTP, SSH, DNS, web servers, Splunk and Windows file sharing. Some operating system results were only estimates.

## Proof of my work

**My initial Nmap scan shows responding hosts and their open ports.**

![My initial Nmap scan shows responding hosts and their open ports.](screenshots/01-initial-port-scan.jpg)

**My service scan shows software and estimated operating system information.**

![My service scan shows software and estimated operating system information.](screenshots/02-service-and-os-scan.jpg)

<details>
<summary>View 3 more screenshots</summary>

**My scan identifies Windows networking services.**

![My scan identifies Windows networking services.](screenshots/03-windows-service-detection.jpg)

**Wireshark packet capture from Assignment 2.**

![DNS and ARP traffic captured during Assignment 2](screenshots/04-dns-and-arp-capture.jpg)

**TCP traffic observed during the Assignment 2 network scan.**

![TCP traffic during Assignment 2](screenshots/05-tcp-traffic-during-scan.jpg)

</details>

## What I learned

How to identify exposed services and verify findings before calling them security risks.

## Full lab report

[View my lab report (PDF)](reports/Assignment-02-Sword-vs-Shield-redacted.pdf) · [Download Word report (.docx)](reports/Assignment-02-Sword-vs-Shield-redacted.docx) · [View all screenshots](screenshots)

*Classroom lab evidence. Personal identifiers and sensitive data are removed where necessary. The PDF and Word reports are redacted public copies.*
