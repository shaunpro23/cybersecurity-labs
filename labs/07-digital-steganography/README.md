# Digital Steganography

[← Back to all labs](../../README.md)

**Tools used:** Steghide, Windows Command Prompt  
**Course:** CYSE 301 | Fall 2026

## What I did

I hid a text file inside a BMP image, opened the image to check its appearance, and extracted the hidden file. I verified the recovered file in Command Prompt.

## My results

I successfully created the image containing hidden data and recovered the text file after correcting a filename error.

## Proof of my work

**My Steghide output confirms the hidden file was embedded.**

![My Steghide output confirms the hidden file was embedded.](screenshots/02-embedding-confirmation.jpg)

**My Steghide output confirms successful extraction.**

![My Steghide output confirms successful extraction.](screenshots/05-extraction-confirmation.jpg)

<details>
<summary>View 5 more screenshots</summary>

**The text file I prepared, with private contents hidden.**

![The text file I prepared, with private contents hidden.](screenshots/01-source-text-file-redacted.jpg)

**The image displayed after embedding.**

![The image displayed after embedding.](screenshots/03-cover-and-stego-image.jpg)

**My directory listing verifies the image file was created.**

![My directory listing verifies the image file was created.](screenshots/04-stego-file-directory.jpg)

**My directory listing verifies the extracted file exists.**

![My directory listing verifies the extracted file exists.](screenshots/06-extracted-file-directory.jpg)

**My content verification, with private information hidden.**

![My content verification, with private information hidden.](screenshots/07-file-content-verification-redacted.jpg)

</details>

## What I learned

How information can be hidden inside ordinary-looking files and why file inspection matters.

## Full lab report

[View my lab report (PDF)](reports/Assignment-06-Digital-Steganography-redacted.pdf) · [Download Word report (.docx)](reports/Assignment-06-Digital-Steganography-redacted.docx) · [View all screenshots](screenshots)

*Classroom lab evidence. Personal identifiers and sensitive data are removed where necessary. The PDF and Word reports are redacted public copies.*
