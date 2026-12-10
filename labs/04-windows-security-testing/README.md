# Windows Penetration Testing

[← Back to all labs](../../README.md)

**Tools used:** Metasploit, Kali Linux, Windows virtual machines  
**Course:** CYSE 301 | Fall 2026

## What I did

I tested security weaknesses on Windows XP, Windows 7 and Windows Server 2022 in an authorized classroom environment. I compared the results and checked the access level of successful sessions.

## My results

I established a session on Windows XP, and my Windows 7 report shows a session with SYSTEM privileges. My Windows Server 2022 test did not establish a session.

## Proof of my work

**My successful Windows XP session returned system information.**

![My successful Windows XP session returned system information.](screenshots/01-xp-system-information.jpg)

**My Windows 7 session returned the SYSTEM account identity.**

![My Windows 7 session returned the SYSTEM account identity.](screenshots/03-windows-7-system-identity.jpg)

<details>
<summary>View 1 more screenshot</summary>

**My Windows Server 2022 test reported no successful session.**

![My Windows Server 2022 test reported no successful session.](screenshots/02-server-2022-negative-result.jpg)

</details>

## What I learned

Why patching and limiting privileges matter, and how to distinguish a successful test from a failed one.

## Full lab report

[View my lab report (PDF)](reports/Assignment-03-Windows-Penetration-Testing-redacted.pdf) · [Download Word report (.docx)](reports/Assignment-03-Windows-Penetration-Testing-redacted.docx) · [View all screenshots](screenshots)

*Classroom lab evidence. Personal identifiers and sensitive data are removed where necessary. The PDF and Word reports are redacted public copies.*
