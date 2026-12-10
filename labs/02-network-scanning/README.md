# Sword vs. Shield — Network Scanning & Firewall Configuration

[← Back to all labs](../../README.md)

**Tools used:** Nmap, Wireshark, pfSense, Kali Linux  
**Course:** CYSE 301 | Fall 2026 | Assignment 2

## What I did

- Scanned a virtual network to find active devices, open ports and services.
- Monitored network traffic using Wireshark and compared AI-generated analysis with my scan results.
- Configured firewall rules to block ping traffic while allowing FTP, then tested the rules.

## My results

- Found four responding hosts and identified services including FTP, SSH, DNS and Windows file sharing.
- Confirmed that ping traffic was blocked (100% packet loss), while the permitted FTP login still worked.
- A follow-up scan reported zero responding hosts, showing the effect of firewall filtering, not that the devices were offline.

## Proof of my work

### Network scanning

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

### Firewall configuration

**My test shows FTP access working while ping traffic is blocked.**

![My test shows FTP access working while ping traffic is blocked.](screenshots/firewall-06-ftp-and-ping-test.jpg)

**My pfSense rule blocks ICMP traffic to the internal network.**

![My pfSense rule blocks ICMP traffic to the internal network.](screenshots/firewall-03-icmp-lan-block-rule.jpg)

<details>
<summary>View 5 more screenshots</summary>

**Host-specific block rules I configured.**

![Host-specific block rules I configured.](screenshots/firewall-01-icmp-host-block-rule.jpg)

**Ping verification for the host rule.**

![Ping verification for the host rule.](screenshots/firewall-02-icmp-host-ping-test.jpg)

**Ping verification for the LAN rule.**

![Ping verification for the LAN rule.](screenshots/firewall-04-icmp-lan-ping-tests.jpg)

**The FTP exception I configured.**

![The FTP exception I configured.](screenshots/firewall-05-ftp-exception-rule.jpg)

**My follow-up Nmap scan shows no responding hosts.**

![My follow-up Nmap scan shows no responding hosts.](screenshots/firewall-07-post-firewall-nmap-scan.jpg)

</details>

## What I learned

How to identify exposed services, configure firewall rules and verify that security controls work as intended.

## Full lab report

[View my lab report (PDF)](reports/Assignment-02-Sword-vs-Shield-redacted.pdf) · [View all 12 screenshots](screenshots)

*Classroom lab evidence. Personal identifiers and sensitive data are removed where necessary. The PDF report is a redacted public copy.*
