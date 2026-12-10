# Linux and Windows Password Auditing

**Module 4 | Fall 2026 | CYSE 301**

## Objective
Explore how operating systems manage users, passwords and authentication, and how weak credentials affect security.

## Lab environment
Internal Kali Linux, Windows 7 test VM John the Ripper and Cain & Abel.

## Coursework activities
- Create Linux user groups and examine user and group identifiers.
- Compare Linux account metadata and protected password storage.
- Review Windows local account and password-hash concepts.
- Examine authorized practice-hash auditing and the limitations of dictionary-based testing.

## Security analysis
Hashing differs from encryption because it is intended to be one-way. Salts, appropriate password hashing algorithms, unique passwords and MFA reduce credential-related risks. A failed password recovery attempt does not prove a password is strong.

## SOC relevance
Credential security, account auditing and investigation of suspicious authentication activity.

## Documented results

Linux test users and group membership were verified. John the Ripper output documents recovery of two Linux test passwords; the report also records recovery of Windows test credentials. Cain & Abel's brute-force dialog reports one of four hashes recovered. Passwords, hash values and university-specific account information are withheld.

## Original coursework report (Word)

[Download Assignment 4 — Password Auditing — redacted public copy (.docx)](reports/Assignment-04-Password-Auditing-redacted.docx)

This editable report is based on the original submitted Word document. It retains the report text and tables, with selected redacted screenshots and explicit omissions to protect sensitive lab information.

## Screenshot evidence

Source: Assignment 4 — Password Cracking, Fall 2026. Selected original screenshots are cropped or redacted for public release; results are not independently reproduced.

### 1. Linux test account and group verification

![Linux test account and group verification](screenshots/01-linux-user-and-group-verification.jpg)

### 2. Linux audit results with credentials masked

![Linux audit results with credentials masked](screenshots/02-linux-audit-redacted.jpg)

### 3. Cain & Abel audit result with credential values masked

![Cain & Abel audit result with credential values masked](screenshots/03-cain-brute-force-result.jpg)
