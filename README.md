# Mediroza General Hospital: Penetration Test Report

> **PRIVATE REPOSITORY. CONFIDENTIAL.**
> Keep this repository private. The report describes an unremediated vulnerability in a live hospital website, and the evidence relates to patient and staff data. Do not make it public, and do not share it beyond the engagement team, the client and the course instructor.

This repository contains the Milestone 4 penetration testing report for the Networkwalks project against medirozahospital.com, together with the supporting evidence that can safely be stored in version control.

## Project Details

| Field | Detail |
|---|---|
| Author | Anzadakalo Kenneth Mulaudzi |
| Batch | B084, Week 4 |
| Project | Networkwalks Penetration Testing Project, Milestone 4 (Pentest Report) |
| Target | https://medirozahospital.com (IP address 199.188.201.16) |
| Engagement type | Black-box penetration test and vulnerability assessment |
| Report date | 27 November 2026 |
| Status | Draft for instructor review |

## Summary

Testing identified two Critical, three Medium and one Low finding. The overall risk to the client is **Critical**.

| ID | Finding | Severity |
|---|---|---|
| F-01 | Directory listing exposes a SQL database backup with staff and shareholder records | Critical |
| F-02 | Patient pathology reports protected by weak, commonly used passwords | Critical |
| F-03 | Patient identifiers and internal system details in PDF metadata | Medium |
| F-04 | Web server software and version disclosed | Low |
| F-05 | Email authentication policy does not stop spoofing of the hospital domain | Medium |
| F-06 | Non-web services exposed on the hosting IP, including an unidentified service on port 21 | Medium (provisional) |

The full report, including proof of exploitation, risk ratings and a prioritised remediation plan, is in [`REPORT.md`](REPORT.md).

## Repository Contents

| Path | Description |
|---|---|
| [`REPORT.md`](REPORT.md) | Full penetration test report: executive summary, scope and methodology, findings, risk ratings, recommendations and evidence register |
| [`evidence/`](evidence/) | Evidence screenshots that are safe to store in version control |
| [`evidence/EVIDENCE_INDEX.md`](evidence/EVIDENCE_INDEX.md) | Register of all 14 screenshots from testing, with the reason each one is included or withheld |
| [`evidence/SHA256SUMS.txt`](evidence/SHA256SUMS.txt) | SHA-256 checksum for each included evidence file |
| [`.gitignore`](.gitignore) | Blocks raw evidence, credentials, decrypted files and database dumps from being committed |

## Evidence

Of the 14 screenshots captured during testing, only one is included here. It shows the directory index of `/old/`, which is the main proof for finding F-01, and it contains no personal data or credentials.

The other 13 are withheld from this repository. Most of them show patient records, staff data or recovered passwords, and several show that content in background windows. Those files are held offline and must be redacted before they are shared with the instructor through the course's secure submission process. The reasons for each decision are set out in [`evidence/EVIDENCE_INDEX.md`](evidence/EVIDENCE_INDEX.md).

![Evidence E-14: directory index of /old/ on the target web server](evidence/E-14_directory-index-old.png)

*E-14: directory index of `/old/`, captured at 16:44 (UTC-5). Proof for finding F-01.*

## Verifying the Evidence

From the repository root, run:

```bash
sha256sum -c evidence/SHA256SUMS.txt
```

The expected output is:

```
evidence/E-14_directory-index-old.png: OK
```

## Data Handling

This repository must stay private. The `.gitignore` file blocks common raw-evidence formats, but it is a safeguard and not a substitute for care. Before every commit, check that no patient names, staff records, passwords or decrypted files have been added. After the report is submitted, delete the working copies of the downloaded backup, the decrypted reports and the recovered-password file, in line with the course data rules.

## Open Items

Several items must be completed before submission. These include the signed authorisation reference, the URL path of the three patient reports, the order in which the backup and the `/old/` directory were accessed, the encryption revision of each PDF, and the identity of the service on port 21. The full list is in Appendix B of the report.

## Scope

This repository documents a training engagement carried out under the Networkwalks project brief, which records written authorisation from the client. That authorisation has not been verified in this repository. Its reference number should be added to Section 2.1 of the report before submission.
