# Network Traffic and Packet Analysis

**Module 1 | Fall 2026 | CYSE 301**

## Objective
Inspect network communications and interpret packet-level evidence to understand what hosts and services are doing.

## Lab environment
Wireshark, tcpdump and authorized educational network traffic.

## Coursework activities
- Examine source and destination addresses, transport ports and protocol fields.
- Distinguish packets from frames and TCP from UDP.
- Use protocol filters to investigate DNS, ARP, ICMP and web traffic.
- Explore how plaintext application protocols such as FTP can expose sensitive information.

## Security analysis
Packet inspection provides context for identifying unusual connections, unencrypted traffic and potential policy violations. A single packet or port does not establish malicious activity; the surrounding traffic and system context matter.

## SOC relevance
Protocol recognition, evidence collection and investigation of network alerts.

## Documented results

Wireshark captured DNS and ARP traffic and TCP traffic during the external scan. The screenshots show packet-level observations, not proof of an intrusion.

## Screenshot evidence

Source: Assignment 2 — Sword vs. Shield, Task A, Fall 2026. Selected original screenshots are cropped or redacted for public release; results are not independently reproduced.

### 1. DNS and ARP traffic captured in Wireshark

![DNS and ARP traffic captured in Wireshark](screenshots/01-dns-and-arp-capture.jpg)

### 2. TCP traffic observed during scanning

![TCP traffic observed during scanning](screenshots/02-tcp-traffic-during-scan.jpg)
