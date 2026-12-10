# Digital Steganography

**Module 6 | Fall 2026 | CYSE 301**

## Objective
Distinguish information hiding from cryptographic protection and understand how embedded data can be recovered from media files.

## Lab environment
Windows 7 virtual machine, Steghide and Windows Command Prompt.

## Coursework activities
- Prepare a sample text file and a BMP cover image.
- Work through embedding the message with Steghide and verifying creation of the resulting image.
- Work through extraction into a separate text file.
- Use directory listings and file-content inspection to verify the expected output.

## Security analysis
Steganography conceals the existence of information, whereas cryptography protects its readability. A normal-looking image is not proof that it contains no hidden data. File analysis and monitoring may support investigations involving concealed information.

## SOC relevance
Digital evidence handling, data-hiding awareness and verification of file operations.

## Documented results

The report documents successful embedding of a text file into a BMP image, creation of the stego file, and successful extraction into a separate file after correcting a filename error. Directory listing and content inspection verified the output. The original text, university ID and identifying filename portions are masked; the actual stego file is not published.

## Original coursework report (Word)

[Download Assignment 6 — Digital Steganography — redacted public copy (.docx)](reports/Assignment-06-Digital-Steganography-redacted.docx)

This editable report is based on the original submitted Word document. It retains the report text and tables, with selected redacted screenshots and explicit omissions to protect sensitive lab information.

## Screenshot evidence

Source: Assignment 6 — Digital Steganography, Fall 2026. Selected original screenshots are cropped or redacted for public release; results are not independently reproduced.

### 1. Source text file with private contents masked

![Source text file with private contents masked](screenshots/01-source-text-file-redacted.jpg)

### 2. Successful embedding confirmation

![Successful embedding confirmation](screenshots/02-embedding-confirmation.jpg)

### 3. Cover and stego image displayed

![Cover and stego image displayed](screenshots/03-cover-and-stego-image.jpg)

### 4. Directory verification of stego file

![Directory verification of stego file](screenshots/04-stego-file-directory.jpg)

### 5. Successful extraction confirmation

![Successful extraction confirmation](screenshots/05-extraction-confirmation.jpg)

### 6. Extracted file directory verification

![Extracted file directory verification](screenshots/06-extracted-file-directory.jpg)

### 7. File-content inspection with private contents masked

![File-content inspection with private contents masked](screenshots/07-file-content-verification-redacted.jpg)
