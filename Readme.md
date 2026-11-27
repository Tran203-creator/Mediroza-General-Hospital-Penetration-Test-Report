# Penetration Test Report: Mediroza General Hospital

**CONFIDENTIAL.** This report describes exposure of patient and staff personal data. Distribute only to the engagement team, the client's named contacts and the course instructor. No personal data, passwords or unredacted evidence are reproduced in this report.

Prepared by: Anzadakalo Kenneth Mulaudzi | Batch B084, Week 4 | Date: 27 November 2026 | Status: Draft for instructor review

Target: https://medirozahospital.com (IP address 199.188.201.16) | Engagement: Black-box penetration test and vulnerability assessment | Duration: 5 days

## 1. Executive Summary

The engagement assessed the public web presence of medirozahospital.com using a black-box approach, with no prior credentials or internal knowledge. Testing identified two critical findings, three medium findings and one low finding. The overall risk to the client is Critical.

The most serious issue is an exposed database backup. A directory on the web server, /old/, has directory listing enabled, which means any visitor can browse its contents without logging in. The directory holds a SQL database backup file. Its header describes the file as containing confidential staff and shareholder records, and the staff table includes personal contact details, national identity numbers and monthly salaries. No authentication or specialist technique was needed to reach the file.

The second critical issue concerns three confidential patient pathology reports retrieved from the server. Each report was protected only by a password chosen by a user. All three passwords were recovered within a single working session using a publicly available wordlist of common passwords. The reports were then decrypted and opened, exposing patient health information.

The remaining findings are lower in severity but still matter. They include patient identifiers and internal system details in document metadata, disclosure of the web server software version, email authentication settings that do not stop spoofed mail from the hospital's domain, and several mail and file-transfer services exposed on the hosting server.

Two actions cannot wait for the final report. The client should disable directory listing and remove the backup from public access, and it should restrict or remove the patient reports. The client should also preserve web server logs so it can determine who has accessed these files. Critical findings should be escalated to the client as soon as they are verified rather than held for the final report. If that has not yet happened, it should happen now, and the client should treat the exposure as an active incident until it has been investigated.

## 2. Scope and Methodology

### 2.1 Scope

The in-scope target was the domain medirozahospital.com. The domain resolves to 199.188.201.16, which reverse lookup identifies as a shared web-hosting server. The engagement rules limited testing to the target domain, excluded social engineering and denial-of-service testing, and prohibited testing outside the agreed scope.

Because that IP address is shared with other hosted websites, port scanning and any testing against it may affect other customers. The client should confirm in writing that the IP address is in scope.

The engagement brief records written authorisation from the client. The signed authorisation document was not reviewed for this report. Its reference number should be added to this section before submission.

### 2.2 Methodology

The engagement followed a standard black-box sequence of reconnaissance, enumeration, vulnerability identification, impact demonstration and reporting.

Reconnaissance used public information only. WHOIS registration data and DNS records, including MX, NS, TXT and SRV records, were used to map the domain's infrastructure and mail configuration.

Enumeration fingerprinted the web server and technology stack using HTTP header inspection and technology detection, and it checked for a web application firewall. A full TCP port scan with service version detection was then run against the hosting IP address.

Vulnerability identification focused on exposure of files and directories on the web server. This review identified the open directory at /old/.

Impact demonstration covered three activities: downloading the exposed backup, recovering the passwords protecting the patient reports through an offline dictionary attack, and removing the PDF encryption so that the report contents could be verified. Document metadata was analysed with ExifTool. The evidence reviewed shows no sign that target systems were modified or that data was altered or deleted.

The tools used in each phase are summarised below.

| Phase | Tools | Purpose |
|---|---|---|
| Reconnaissance | whois, dig, dnsrecon, nslookup | Registration, DNS and mail configuration |
| Enumeration | whatweb, curl, wafw00f, nmap | Web technology, HTTP headers, WAF detection, port and service discovery |
| Password recovery | John the Ripper, rockyou wordlist | Offline recovery of PDF passwords |
| Decryption and analysis | qpdf, ExifTool | Removing PDF encryption and reviewing metadata |

### 2.3 Timeline

The screenshots taken during testing are time-stamped from 15:48 to 16:44 on the testing workstation clock (UTC-5). These times record when each screenshot was captured, which is not always when the underlying action took place. The sequence in the evidence runs from WHOIS and DNS lookups through web fingerprinting, HTTP and WAF checks and port scanning, then to password recovery across the three PDFs, decryption, metadata analysis, and review of the patient reports and the directory listing.

### 2.4 Data Handling

The evidence contains patient names and health information, staff personal data, salary figures and plaintext recovered passwords. None of that content is reproduced in this report. Evidence screenshots must be redacted before they are attached to a submission. Working copies of the downloaded backup, the decrypted reports and the recovered-password file should be deleted after submission, in line with the course data rules and the client's confidentiality obligations.

### 2.5 Limitations and Evidence Gaps

This assessment rests on 14 screenshots and the engagement brief. Several gaps remain and should be closed before submission. The exact URL path through which the three patient reports were retrieved is not shown in the evidence. The WHOIS screenshot, captured at 15:48, already shows the backup file open, while the directory listing was captured at 16:44. The order in which the backup and the directory were accessed should be confirmed from the testing notes. The three PDFs were cracked using the same tool format, and the encryption revision of each file was not recorded individually, which milestone 2 requires. The shareholder records are referred to in the backup header, but the shareholder table itself is not clearly visible in the evidence. The service on TCP port 21 could not be identified by the scan. The web server is identified as openresty in response headers and as LiteSpeed by fingerprinting and a page footer, and this conflict is unresolved. Only one HTTP response's headers were reviewed, so HTTPS-only controls such as HSTS were not verified. Testing was performed once, and no retest has taken place.

## 3. Findings and Proof of Exploitation

### 3.1 Summary of Findings

| ID | Finding | Severity | Affected asset |
|---|---|---|---|
| F-01 | Directory listing exposes a SQL database backup with staff and shareholder records | Critical | https://medirozahospital.com/old/ |
| F-02 | Patient pathology reports protected by weak, commonly used passwords | Critical | Three patient PDF reports (location to be confirmed) |
| F-03 | Patient identifiers and internal system details in PDF metadata | Medium | Patient report PDFs |
| F-04 | Web server software and version disclosed | Low | medirozahospital.com (HTTP responses) |
| F-05 | Email authentication policy does not stop spoofing of the hospital domain | Medium | DNS TXT records (SPF and DMARC) |
| F-06 | Non-web services exposed on the hosting IP, including an unidentified service on port 21 | Medium (provisional) | 199.188.201.16 |

### 3.2 F-01: Directory Listing Exposes a SQL Database Backup (Critical)

The web server generates an index of the /old/ directory and returns it to visitors without authentication. The index lists one file, a SQL database backup named mediroza_db_backup_2019.sql, shown with a last-modified date of 4 September 2026 and a size of about 7 KB. The year in the filename does not match the listing date, and this should be checked.

Evidence E-14 shows the directory index. Evidence E-01 shows the backup open in a text editor behind the WHOIS query. The header identifies the file as an internal database backup generated by the Mediroza CMS backup module, names the database host and database, and states that it contains confidential staff and shareholder records. The staff table holds full names, job titles, departments, email addresses, telephone numbers, national identity numbers, monthly salaries and dates of joining for multiple staff members. The values themselves are withheld from this report.

Anyone who finds the directory can download the file. The combination of national identity numbers, contact details and salary information supports identity fraud and targeted phishing or extortion of staff. Shareholder details, if present, expose financial information about individuals outside the hospital's workforce. The backup may also contain other tables, such as user accounts. This assessment did not establish whether credentials are present, and the client should check.

The root cause is that directory indexing is enabled for /old/ and the backup was stored in a location reachable from the web.

Rating: Critical. Likelihood is high because the file required no authentication and no specialist skill. Impact is severe because it exposes personal, financial and identifying data about staff and shareholders.

### 3.3 F-02: Patient Pathology Reports Protected by Weak Passwords (Critical)

Three patient pathology reports in PDF format were retrieved. Each was encrypted with a password chosen by a user, and that password was the only control preventing the contents from being read. The offline cracking tool recognised all three as encrypted PDF documents. Using a publicly available wordlist of common and leaked passwords, the password for each file was recovered within a single working session. Each recovered password appears in that public wordlist, which indicates it is among the most commonly used passwords. The passwords themselves are withheld from this report.

Evidence E-07 shows the cracking run across all three hashes, each reporting one recovered password. Evidence E-08 shows the results file with plaintext passwords redacted. Evidence E-09 shows the three files decrypted, with passwords redacted. Evidence E-11 to E-13 show the decrypted reports, redacted to remove patient names and clinical content.

The impact is that confidential patient health information was exposed. This is a serious breach of medical confidentiality and is likely reportable under health and data protection law. Patients could face fraud, discrimination or distress, and the hospital faces regulatory penalties, legal claims and reputational damage.

The root cause is that the reports were protected only by weak, common passwords and were stored where they could be retrieved. How they were located is not captured in the evidence (see Section 2.5).

Rating: Critical. Likelihood is high, since the common-password wordlist defeated all three files quickly. Impact is severe because the files contain patient health data.

### 3.4 F-03: Patient Identifiers and System Details in PDF Metadata (Medium)

ExifTool, applied to the decrypted reports, shows the author as the hospital's diagnostics laboratory, the creator as Mediroza CMS version 1.4.2, and the producer as the Mediroza lab reporting module. Keywords include pathology and patient report. The document title field includes the name of the patient.

Evidence E-10 shows the metadata output for the decrypted files, with patient names redacted.

The internal software name and version help an attacker research known weaknesses in that content management system. Patient names in the title field expose identity information to anyone who can see the file's properties or listings, and to anyone who obtains a decrypted copy.

Rating: Medium.

### 3.5 F-04: Web Server Software and Version Disclosed (Low)

The HTTP Server response header reads openresty/1.31.1.1, and the port scan reports the same version. Fingerprinting and a page footer identify LiteSpeed instead. The conflict suggests a layered setup, such as a reverse proxy in front of the origin server, but this has not been confirmed.

Evidence E-04 shows the response headers, E-06 shows service detection, E-02 shows technology fingerprinting, and E-14 shows the footer.

Version information helps an attacker choose exploits. The inconsistent identification also makes the infrastructure harder to manage and audit.

Rating: Low.

### 3.6 F-05: Email Authentication Does Not Prevent Spoofing of the Hospital Domain (Medium)

The domain's SPF record ends in ~all, a soft fail that asks receivers to accept mail from unlisted servers but mark it as suspicious. The DMARC policy is p=none, which asks receivers only to monitor and not to reject or quarantine messages that fail authentication.

Evidence E-05 shows the TXT record and E-02 shows the DMARC record.

An attacker could send email that appears to come from the hospital's domain, for example to staff requesting payments or to patients requesting information. Because staff contact details were exposed under F-01, targeting would be practical.

Rating: Medium.

### 3.7 F-06: Non-Web Services Exposed on the Hosting IP Address (Medium, Provisional)

The full port scan found open TCP ports 21, 25, 53, 80, 110, 143, 443, 587, 993 and 995. Ports 80 and 443 are expected for a public website. Mail submission and retrieval services are common on shared hosting but should be restricted where possible. The service on port 21 could not be identified and is reported as tcpwrapped. If it is FTP, it may transmit credentials in plaintext unless it is restricted to FTPS or SFTP.

Evidence E-06 shows the scan output.

Each exposed service adds attack surface, and a plaintext file-transfer or mail service could expose credentials. The rating is provisional until port 21 is identified.

Rating: Medium (provisional).

## 4. Risk Rating

Each finding is rated on likelihood, meaning how easily the issue can be found and exploited, and on impact, meaning the harm to patients, staff, the hospital and its regulatory position. The overall rating follows the most serious individual finding.

| ID | Likelihood | Impact | Rating | Justification |
|---|---|---|---|---|
| F-01 | High | Severe | Critical | No authentication required; exposes staff and shareholder personal and financial data |
| F-02 | High | Severe | Critical | Common-password protection defeated; patient health data exposed |
| F-03 | Medium | Moderate | Medium | Identity data and software details exposed in metadata |
| F-04 | Medium | Low | Low | Version disclosure aids targeting but is not directly exploitable on its own |
| F-05 | Medium | Moderate | Medium | Enables convincing phishing from the hospital domain |
| F-06 | Low to medium | Moderate | Medium (provisional) | Attack surface depends on the identity and configuration of the port 21 service |

Overall rating: Critical.

## 5. Recommendations and Remediation

Recommendations are grouped by urgency. The first group addresses active exposure and should be completed within 24 hours.

| No. | Action | Addresses | Timeframe |
|---|---|---|---|
| 1 | Disable directory listing across the entire site and confirm that /old/ no longer returns a file index | F-01 | Within 24 hours |
| 2 | Remove the database backup from web-reachable locations. Store backups outside the web root with access controls, and search the hosting account for other backup or dump files | F-01 | Within 24 hours |
| 3 | Take the three patient reports offline or restrict them to authenticated users | F-02 | Within 24 hours |
| 4 | Preserve web server and mail logs, and determine who accessed the backup and the reports, when, and from where | F-01, F-02 | Within 24 hours |
| 5 | Rotate any credentials found in the backup and invalidate any sessions that may have been exposed | F-01 | Within 24 hours |
| 6 | Start a privacy and breach assessment with the data protection officer, and determine notification duties to regulators and affected individuals (for example under POPIA, if the hospital operates in South Africa) | F-01, F-02 | Within 48 hours |
| 7 | Stop distributing patient reports as password-protected files. Serve them through an authenticated patient portal with individual access control | F-02 | Within 2 weeks |
| 8 | Where files must be sent, use AES-256 encryption (PDF 2.0) with a long random passphrase sent through a separate channel | F-02 | Within 2 weeks |
| 9 | Remove metadata before documents leave the system, and use generic document titles such as report reference numbers | F-03 | Within 2 weeks |
| 10 | Suppress version information in server responses, and reconcile the server identification with the hosting provider | F-04 | Within 2 weeks |
| 11 | Change the SPF record to a hard fail (-all) if all legitimate senders are known. Move DMARC to quarantine, then to reject once reports confirm that legitimate mail passes. Enable DKIM for every sending service | F-05 | Within 2 weeks |
| 12 | Identify the service on port 21. Replace FTP with SFTP or FTPS, or disable it. Limit mail retrieval services to trusted networks where possible | F-06 | Within 2 weeks |
| 13 | Enforce strong password policies, and require multi-factor authentication for staff and administrator access | F-02 | Within 3 months |
| 14 | Establish a secure configuration baseline and run automated checks for exposed directories and backup files | F-01, F-04 | Within 3 months |
| 15 | Classify patient and staff records formally, with handling rules that govern where they may be stored and how they may be shared | F-01, F-02, F-03 | Within 3 months |
| 16 | Provide phishing awareness training for staff, since their contact details were exposed | F-01, F-05 | Within 3 months |
| 17 | Run a retest once remediation is complete, and schedule regular assessments | All | Within 3 months |

## 6. Conclusion

The assessment found that the hospital's public web infrastructure exposed a database backup containing staff personal and financial records, and that three patient reports were protected only by passwords that a common wordlist defeated. Together these two issues represent a serious breach of confidentiality and should be treated as an incident. The lower-severity findings reflect the same underlying pattern: default configuration left in place, sensitive files stored where they can be reached, and security controls that exist but are weak. Addressing the critical items immediately, and then the medium items, would substantially reduce the hospital's exposure.

## Appendix A: Evidence Register

Evidence files must be redacted before submission. Several screenshots show background windows containing patient or staff data, even where the foreground content is harmless, so each file must be checked in full.

| ID | Time (UTC-5) | Description | Redaction required |
|---|---|---|---|
| E-01 | 15:48 | WHOIS lookup. Background shows part of the backup file | Yes |
| E-02 | 15:50 | WhatWeb, nslookup and dnsrecon output. Background shows patient report titles | Yes |
| E-03 | 15:52 | Unauthenticated HTTP request returning a bot-check interstitial page | Check background |
| E-04 | 15:54 | HTTP response headers and WAF detection. Background shows staff data | Yes |
| E-05 | 15:58 | DNS MX, NS and TXT queries. Background shows staff data | Yes |
| E-06 | 15:58 | Host reachability check and full port scan with service detection | Check background |
| E-07 | 16:36 | Offline password recovery run across three PDF hashes | Check background |
| E-08 | 16:37 | Recovered-password results file | Yes: passwords and hash strings |
| E-09 | 16:40 | Decryption commands for the three PDFs | Yes: passwords |
| E-10 | 16:41 | ExifTool metadata of decrypted files | Yes: patient names |
| E-11 | 16:42 | Decrypted patient pathology report | Yes: all personal and clinical content |
| E-12 | 16:43 | Decrypted patient pathology report | Yes: all personal and clinical content |
| E-13 | 16:43 | Decrypted patient pathology report | Yes: all personal and clinical content |
| E-14 | 16:44 | Directory index of /old/ | No |

## Appendix B: Items to Complete Before Submission

The following items are needed to close the gaps identified in Section 2.5. Insert the authorisation reference and confirm the signed scope document. Record the exact URL paths of the three patient reports and the HTTP responses that delivered them. Confirm the order in which the backup and the /old/ directory were accessed. Record the encryption revision of each PDF using qpdf's show-encryption option, which milestone 2 requires for per-file analysis. Identify the service on port 21 and confirm whether it is intended. Confirm whether shareholder records appear in the backup, and record any such findings in confidential notes rather than in this report. Confirm whether the backup contains account credentials, and pass any such finding to the client's incident response team. Redact every evidence file listed in Appendix A before attaching it. Finally, confirm the batch and instructor details.
