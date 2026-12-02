# Mediroza General Hospital — Penetration Testing Project (Week 4)

A black-box penetration testing and vulnerability assessment report for **Mediroza General Hospital** (`https://medirozahospital.com`), completed as part of the Networkwalks Week 4 cybersecurity project.

> **Disclaimer:** This assessment was conducted strictly in an authorized, controlled educational environment for learning purposes only. Never apply these techniques to any system without explicit written permission from the owner.

## Engagement Overview

- **Client:** Mediroza General Hospital
- **Target:** `https://medirozahospital.com`
- **Assessment Type:** Black-box Penetration Test
- **Duration:** 5 Days
- **Scope:** External web application security testing (no social engineering or denial-of-service)

## Project Milestones

1. **Milestone 1 — Initial Access:** Enumerated `robots.txt` (`/patient/`, `/staff/`, `/old/`), identified username enumeration and SQL injection on `patient/login.php`, and accessed three encrypted patient lab reports.
2. **Milestone 2 — Data Extraction & Encryption Analysis:** Extracted `$pdf$` hashes, recovered weak passwords via dictionary attacks (built-in top-100 list and John the Ripper wordlist), and decrypted the reports using `qpdf`.
3. **Milestone 3 — Deep Reconnaissance:** Inspected decrypted PDF metadata with `exiftool` (uncovering internal references to `/old/` and IT administrator `j.malik`), located the exposed `/old/` directory with directory listing enabled, and analyzed `mediroza_db_backup_2019.sql` containing staff salary and shareholder records.
4. **Milestone 4 — Penetration Testing Report:** Compiled all findings, proof-of-exploitation evidence, risk ratings, and remediation recommendations into a formal report.

## Findings Summary

| # | Vulnerability | Location | Risk |
| :---: | :--- | :--- | :---: |
| 1 | Username enumeration on login page | `patient/login.php` | Medium |
| 2 | SQL injection login bypass | `patient/login.php` | Critical |
| 3 | Encrypted PDFs accessible after bypass | `patient/reports/` | High |
| 4 | Weak PDF passwords crackable with wordlist | `patient_report_*.pdf` | High |
| 5 | Sensitive metadata left in PDF files | `patient_report_3.pdf` | Medium |
| 6 | Forgotten backup folder with directory listing | `old/` | Critical |
| 7 | Plaintext staff salaries and shareholder data | `old/mediroza_db_backup_2019.sql` | Critical |

## Tools Used

- `curl` & `wget`
- Networkwalks Hash Calculator & Password Cracker
- `qpdf`
- `exiftool`

## Repository Contents

- `Penetration testing report W4` — Complete Milestone 4 Penetration Testing Report with screenshots, extracted tables, risk ratings, and remediation steps.
