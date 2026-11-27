# Evidence Index

This index lists all 14 screenshots captured during testing against medirozahospital.com. It records which files are stored in this repository and why the others are withheld. Times are from the testing workstation clock (UTC-5).

Only E-14 is included in version control. The rest are held offline and must not be committed, uploaded or shared through GitHub. They should reach the instructor only through the course's secure submission process, after redaction.

## Register

| ID | Time | Description | Repository status | Reason |
|---|---|---|---|---|
| E-01 | 15:48 | WHOIS lookup | Withheld | Background window shows part of the database backup |
| E-02 | 15:50 | WhatWeb, nslookup and dnsrecon output | Withheld | Background window shows patient report titles |
| E-03 | 15:52 | Unauthenticated HTTP request returning a bot-check page | Withheld | Background window shows staff records (check before any release) |
| E-04 | 15:54 | HTTP response headers and WAF detection | Withheld | Background window shows staff records |
| E-05 | 15:58 | DNS MX, NS and TXT queries | Withheld | Background window shows staff records |
| E-06 | 15:58 | Host reachability and full port scan | Withheld | Background window shows backup content (check before any release) |
| E-07 | 16:36 | Offline password recovery run across three PDF hashes | Withheld | Not verified at full resolution, so background content is unconfirmed |
| E-08 | 16:37 | Recovered-password results file | Withheld | Contains plaintext passwords and hash strings |
| E-09 | 16:40 | Decryption commands for the three PDFs | Withheld | Contains plaintext passwords |
| E-10 | 16:41 | ExifTool metadata of decrypted files | Withheld | Contains patient names |
| E-11 | 16:42 | Decrypted patient pathology report | Withheld | Contains patient health information |
| E-12 | 16:43 | Decrypted patient pathology report | Withheld | Contains patient health information |
| E-13 | 16:43 | Decrypted patient pathology report | Withheld | Contains patient health information |
| E-14 | 16:44 | Directory index of `/old/` | **Included** | Contains no personal data or credentials. File: `E-14_directory-index-old.png` |

## Redaction Notes

Some withheld files may be releasable once redacted. Redaction should cover the full area of each sensitive item, including background windows, and should be checked at full resolution. Blacking out only the visible foreground text is not enough. Files whose content is entirely patient health information (E-11 to E-13) cannot usefully be redacted and should be described in words in the report rather than shown.

## Handling Rules

Do not commit withheld files to this repository, and do not attach them to issues, pull requests or any external service. Keep the working originals in a restricted location, and delete the copies that are no longer needed once the report has been submitted, in line with the course data rules and the client's confidentiality obligations.
