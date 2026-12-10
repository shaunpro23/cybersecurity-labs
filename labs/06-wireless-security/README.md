# Wireless Network Security

**Module 5 | Fall 2026 | CYSE 301**

## Objective
Compare wireless encryption mechanisms and inspect network traffic from authorized classroom captures.

## Lab environment
Kali Linux, Aircrack-ng, Airdecap-ng and Wireshark.

## Coursework activities

### WEP traffic analysis
Worked with classroom WEP capture material to understand the weaknesses of legacy wireless encryption and the role of packet analysis.

### WPA2 traffic analysis
Worked through WPA2 capture analysis and the interpretation of decrypted traffic, including protocol inspection in Wireshark.

## Security analysis
WEP is obsolete and should not be used. WPA2 with strong authentication and encryption, or WPA3 where supported, provides stronger protection. Wireless traffic analysis can assist with troubleshooting and security investigations when conducted within approved scope.

## SOC relevance
Wireless security fundamentals, traffic interpretation and identifying insecure configurations.

## Documented results

The WEP practice capture recorded 142,415 decrypted WEP packets. The WPA2 practice capture recorded 2,228 decrypted WPA packets, and the assigned WPA2 capture recorded 1,668. The decrypted capture was inspected in Wireshark, where TCP, ICMPv6, DHCP, TLS, ARP and DNS were visible. These are classroom capture results, not live-network testing. Keys and identifying network details are withheld.

## Original coursework report (Word)

[Download Assignment 5 — Wireless Security — redacted public copy (.docx)](reports/Assignment-05-Wireless-Security-redacted.docx)

This editable report is based on the original submitted Word document. It retains the report text and tables, with selected redacted screenshots and explicit omissions to protect sensitive lab information.

## Screenshot evidence

Source: Assignment 5 — Wi-Fi Password Cracking, Fall 2026. Selected original screenshots are cropped or redacted for public release; results are not independently reproduced.

### 1. WEP decryption statistics

![WEP decryption statistics](screenshots/01-wep-decryption-statistics.jpg)

### 2. WPA2 practice capture statistics

![WPA2 practice capture statistics](screenshots/02-wpa2-decryption-statistics.jpg)

### 3. Assigned WPA2 capture statistics

![Assigned WPA2 capture statistics](screenshots/03-assigned-wpa2-decryption-statistics.jpg)

### 4. Wireshark protocol analysis

![Wireshark protocol analysis](screenshots/04-wireshark-protocol-analysis.jpg)
