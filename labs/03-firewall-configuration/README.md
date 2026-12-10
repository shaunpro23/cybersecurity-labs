# Firewall Configuration

[← Back to all labs](../../README.md)

**Tools used:** pfSense, Nmap, Kali Linux  
**Course:** CYSE 301 | Fall 2026

## What I did

I created firewall rules to block ping traffic to individual devices and the internal network. I then added an exception to allow FTP and tested whether the rules worked.

## My results

My ping tests showed 100% packet loss, while the permitted FTP login worked. A later Nmap scan reported zero responding hosts; this showed the effect of filtering, not that the devices were offline.

## Proof of my work

**My test shows FTP access working while ping traffic is blocked.**

![My test shows FTP access working while ping traffic is blocked.](screenshots/06-ftp-and-ping-test.jpg)

**My pfSense rule blocks ICMP traffic to the internal network.**

![My pfSense rule blocks ICMP traffic to the internal network.](screenshots/03-icmp-lan-block-rule.jpg)

<details>
<summary>View 5 more screenshots</summary>

**Host-specific block rules I configured.**

![Host-specific block rules I configured.](screenshots/01-icmp-host-block-rule.jpg)

**Ping verification for the host rule.**

![Ping verification for the host rule.](screenshots/02-icmp-host-ping-test.jpg)

**Ping verification for the LAN rule.**

![Ping verification for the LAN rule.](screenshots/04-icmp-lan-ping-tests.jpg)

**The FTP exception I configured.**

![The FTP exception I configured.](screenshots/05-ftp-exception-rule.jpg)

**My follow-up Nmap scan shows no responding hosts.**

![My follow-up Nmap scan shows no responding hosts.](screenshots/07-post-firewall-nmap-scan.jpg)

</details>

## What I learned

How to configure firewall rules and test whether they enforce the intended policy.

## Full lab report

[View my lab report (PDF)](../02-network-scanning/reports/Assignment-02-Sword-vs-Shield-redacted.pdf) · [Download Word report (.docx)](../02-network-scanning/reports/Assignment-02-Sword-vs-Shield-redacted.docx) · [View all screenshots](screenshots)

*Classroom lab evidence. Personal identifiers and sensitive data are removed where necessary. The PDF and Word reports are redacted public copies.*
