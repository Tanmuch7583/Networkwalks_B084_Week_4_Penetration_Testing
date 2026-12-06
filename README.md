<div align="center">

# 🛡️ PENETRATION TESTING REPORT
### Mediroza General Hospital (`https://medirozahospital.com`)

**🎯 WEEK 4 | 🔐 CYBERSECURITY | 🎓 NETWORKWALKS**

![Batch](https://img.shields.io/badge/Batch-B083-0A66C2?style=flat-square)
![Assessment](https://img.shields.io/badge/Assessment-Penetration%20Testing-E67E22?style=flat-square)
![Overall Risk](https://img.shields.io/badge/Overall%20Risk-CRITICAL-DC2626?style=flat-square)
![Classification](https://img.shields.io/badge/Classification-Confidential-lightgrey?style=flat-square)

</div>

<table align="center" width="85%">
<tr><th align="left">FIELD</th><th align="left">DETAIL</th></tr>
<tr><td><strong>Prepared for</strong></td><td>Mediroza General Hospital</td></tr>
<tr><td><strong>Prepared by</strong></td><td>[Your Full Name]</td></tr>
<tr><td><strong>Programme/Batch</strong></td><td>B083 – NetworkWalks Cybersecurity Training</td></tr>
<tr><td><strong>Engagement type</strong></td><td>Black-box penetration test</td></tr>
<tr><td><strong>Target</strong></td><td><code>https://medirozahospital.com</code></td></tr>
<tr><td><strong>Engagement duration</strong></td><td>5 days</td></tr>
<tr><td><strong>Authorisation</strong></td><td>Written authorisation granted by NetworkWalks / Client</td></tr>
<tr><td><strong>Report date</strong></td><td>6 December 2026</td></tr>
<tr><td><strong>Classification</strong></td><td>Confidential – Authorised Personnel Only</td></tr>
</table>

> ⚠️ **Authorisation and public-repository notice:** This target is a simulated NetworkWalks training environment and testing was conducted strictly with explicit written authorisation. Never perform penetration testing or apply these techniques against any system without prior written permission from the asset owner.

---

## 📑 Contents

1. [Executive Summary](#-1-executive-summary)
2. [Scope and Methodology](#-2-scope-and-methodology)
3. [Findings and Proof of Exploitation](#-3-findings-and-proof-of-exploitation)
4. [Risk Rating](#-4-risk-rating)
5. [Recommendations and Remediation](#-5-recommendations-and-remediation)
6. [Appendices](#-6-appendices)

---

## 📌 1. Executive Summary

### 1.0 Engagement Authorisation Summary

| Field | Detail |
| :--- | :--- |
| **Project** | Penetration Testing Project – Mediroza General Hospital |
| **Client / Target Owner** | Mediroza General Hospital (Simulated via NetworkWalks) |
| **Authorised Tester** | [Your Full Name] |
| **Programme / Batch** | Batch B083 – Week 4 Penetration Testing Project |
| **Engagement Window** | 5 Days (Black-Box Assessment) |

A five-day black-box penetration test was conducted against the public-facing **Mediroza General Hospital** web application and patient portal (`https://medirozahospital.com`) from the perspective of an unauthenticated external attacker.

The assessment uncovered a multi-stage vulnerability chain that escalated from passive directory enumeration to full compromise of confidential patient pathology reports and an exposed production database backup containing employee payroll and corporate shareholder records.

### 1.1 Key Findings Overview

| # | Finding | Affected Asset | Risk |
|---:|---|---|---|
| 1 | SQL injection in the patient login form enabled authentication bypass. | `/patient/login.php` | 🔴 Critical |
| 2 | Three confidential patient pathology reports were retrieved and decrypted due to weak passwords. | `/patient/portal.php` | 🟠 High |
| 3 | PDF document metadata leaked an internal username and a note pointing to a backup path. | `report3.pdf` properties | 🟡 Medium |
| 4 | The legacy `/old/` directory was publicly accessible with directory listing enabled. | `/old/` | 🔴 Critical |
| 5 | An unencrypted SQL backup exposed 30 employee salary records and 10 shareholder records. | `/old/mediroza_db_backup_2019.sql` | 🔴 Critical |

### 1.2 Overall Risk Posture

<kbd>🔴 OVERALL ENGAGEMENT RISK: CRITICAL</kbd>

Combining an unauthenticated SQL injection bypass on a medical portal with publicly exposed payroll, National ID, and equity ownership records poses severe regulatory (POPIA/HIPAA), financial, operational, and reputational risk. Immediate remediation is required.

### 1.3 Milestone Achievement Summary

| Milestone | Deliverable | Status |
|---|---|---|
| **M1 – Initial Access** | Reconnaissance, authentication testing, SQLi bypass, and retrieval of 3 encrypted patient PDF reports. | ✅ Achieved |
| **M2 – Data Extraction** | PDF hash extraction, password cracking across all 3 files, and content recovery. | ✅ Achieved |
| **M3 – Server Exposure** | File metadata analysis, discovery of `/old/`, and extraction of staff salary and shareholder tables. | ✅ Achieved |
| **M4 – Pentest Report** | Full technical documentation, risk ratings, and prioritized remediation guidance. | ✅ Achieved |

---

## 🔍 2. Scope and Methodology

### 2.1 Target and Rules of Engagement

* **In-Scope Target:** `https://medirozahospital.com` and its hosted directories.
* **Testing Type:** Black-box (no prior credentials, source code, or network diagrams supplied).
* **Strict Constraints:**
  * Testing limited strictly to the `medirozahospital.com` domain.
  * No social engineering against staff or patients.
  * No Denial-of-Service (DoS) attacks.
  * Independent execution within the 5-day engagement timeline.

### 2.2 Methodology

1. **Reconnaissance & Initial Access (M1):** Enumerating exposed files (`robots.txt`), probing authentication behavior, and exploiting SQL injection to access restricted portals.
2. **Cryptographic Cracking (M2):** Extracting 128-bit PDF password hashes (`$pdf$`) and executing dictionary attacks to unlock patient pathology files.
3. **Forensic Analysis & Pivoting (M3):** Inspecting document properties with `ExifTool` to uncover hidden server paths and retrieving exposed database dumps.
4. **Risk Scoring & Reporting (M4):** Classifying findings by technical severity and business impact and providing actionable remediation steps.

### 2.3 Tools Used

| Tool | Purpose |
|---|---|
| Web Browser / `curl` | Inspecting `robots.txt`, HTTP responses, and manual authentication testing |
| NetworkWalks Hash Calculator | Extracting `$pdf$2*3*128...` password hashes from encrypted PDFs |
| NetworkWalks Password Cracker | Running dictionary attacks against extracted PDF hashes |
| `ExifTool` | Extracting hidden document metadata (`Author`, `Comments`, `Creator`) |
| SQL / Text Analysis | Parsing `mediroza_db_backup_2019.sql` to summarize staff and shareholder tables |

---

## 🧪 3. Findings and Proof of Exploitation

> **Note on Evidence:** Upload your screenshots into an `evidence/` folder in this repository using the filenames referenced below.

### 3.1 Milestone 1 – Initial Access

**Objective:** Conduct reconnaissance, identify authentication weaknesses, and retrieve 3 confidential patient PDF lab reports.

#### 3.1.1 🔎 Directory Disclosure via `robots.txt` (`Low`)
Inspecting `https://medirozahospital.com/robots.txt` revealed three disallowed paths that mapped out the application's restricted areas:
* `/patient/`
* `/staff/`
* `/old/`

![robots.txt Disclosure](evidence/01_robots_txt.png)
*Figure 1: `robots.txt` disclosing `/patient/`, `/staff/`, and `/old/` directories.*

---

#### 3.1.2 🔐 Username Enumeration via Verbose Login Errors (`Medium`)
Navigating to `/patient/login.php` revealed a Patient Portal login form that returned distinct error banners depending on whether an account existed:
* Entering an invalid username returned **`Username not found`**.
* Entering a valid username with an incorrect password returned **`Incorrect password`**.

| Invalid Username Response | Valid Username Response |
| :---: | :---: |
| ![Username Not Found](evidence/02_username_enum.png) | ![Incorrect Password](evidence/03_password_enum.png) |

*Figures 2 & 3: Distinct authentication error responses enabling username enumeration.*

---

#### 3.1.3 ⚠️ Authentication Bypass via SQL Injection (`Critical`)
* **Vulnerable Endpoint:** `https://medirozahospital.com/patient/login.php`
* **Root Cause:** User input in the login form is concatenated directly into SQL queries without parameterization or prepared statements.
* **Exploitation:** Injecting a boolean SQL payload (`' OR 1=1-- -`) forced the authentication query to evaluate as `TRUE`, bypassing credential verification and redirecting directly to `/patient/portal.php`.
* **Retrieved Files:**
  1. `Pathology Report - S. Dlamini` (`Lab Ref LR-2024-1187` | `2024-11-04`)
  2. `Pathology Report - P. Reddy` (`Lab Ref LR-2024-1192` | `2024-11-05`)
  3. `Pathology Report - E. Thompson` (`Lab Ref LR-2024-1205` | `2024-11-06`)

![Patient Portal Access](evidence/04_portal_access.png)
*Figure 4: Unauthorized access to `/patient/portal.php` displaying the three encrypted patient pathology reports.*

---

### 3.2 Milestone 2 – Data Extraction and Cracking

**Objective:** Analyze encryption on all 3 retrieved PDF reports and crack their passwords to recover the contents.

#### 3.2.1 🔒 Weak Dictionary-Crackable PDF Encryption (`High`)
All three downloaded PDFs were encrypted using **PDF Revision 3 (128-bit)** password protection.

1. Each PDF was loaded into the **NetworkWalks Hash Calculator** to extract its crackable `$pdf$` hash string.
2. Dictionary attacks were executed against the hashes using the **NetworkWalks Password Cracker**.
3. Because weak, predictable passwords were used (e.g., `123456` for `patient_report_1.pdf`), all three passwords were recovered rapidly.

| Password Prompt | Hash Extraction | Password Cracked |
| :---: | :---: | :---: |
| ![PDF Locked](evidence/05_pdf_locked.png) | ![Hash Extraction](evidence/06_hash_calculator.png) | ![Password Cracked](evidence/07_password_crack.png) |

*Figures 5, 6 & 7: Extracting the 128-bit PDF hash and cracking the document password (`123456`).*

#### 3.2.2 📂 Recovered Medical Report Contents
Unlocking the documents exposed sensitive Protected Health Information (PHI), including full patient names, Patient IDs (`MG-P-10231`), dates of birth, referring physicians (`Dr. Anita Naicker`), and complete laboratory test panels.

![Unlocked Report](evidence/08_pdf1_unlocked.png)
*Figure 8: Decrypted pathology laboratory report confirming full access to patient medical records (sensitive PII redacted for public portfolio).*

---

### 3.3 Milestone 3 – Deep Reconnaissance & Server Exposure

**Objective:** Inspect file properties beyond visible text to uncover critical server-side exposure containing employee salaries and shareholder records.

#### 3.3.1 🕵️ Sensitive Operational Metadata in PDF Properties (`Medium`)
Running `exiftool` against the recovered PDF files revealed internal system details and a developer comment pointing directly to the legacy `/old` directory noted in Milestone 1:

```text
Author   : j.malik
Comments : DB backup moved to /old before site migration, do not delete
Creator  : Mediroza CMS 1.4.2
Producer : Mediroza Lab Reporting Module
```

![ExifTool Metadata](evidence/09_exiftool_metadata.png)
*Figure 9: ExifTool output on `report3.pdf` disclosing author `j.malik` and the `/old` backup note.*

---

#### 3.3.2 🗂️ Unauthenticated SQL Database Backup Exposure (`Critical`)
* **Exposed File:** `https://medirozahospital.com/old/mediroza_db_backup_2019.sql`
* **Finding:** The `/old/` directory had directory indexing enabled and required no authentication, exposing a plain-text MySQL dump (`mediroza_hr`, dated `2019-08-27`).
* **Attribution Correlation:** Cross-referencing the PDF metadata author (`j.malik`) against the recovered `staff` table confirmed the account belongs to **Jameel Malik (IT Systems Administrator)**.

#### 3.3.3 📊 Summary of Compromised HR & Shareholder Data (`Critical`)
The SQL dump exposed two complete tables (`staff` and `shareholders`). Individual National IDs, phone numbers, and personal email addresses are withheld from this public report.

**A. Staff Payroll Summary (`staff` table — 30 Employees)**
* **Total Monthly Payroll Exposed:** R 1,929,000 ZAR (R 23,148,000 ZAR annually)
* **Salary Range:** R 19,000/month (Receptionist) to R 160,000/month (Medical Director)
* **Exposed Fields:** `id`, `full_name`, `job_title`, `department`, `email`, `phone`, `national_id`, `monthly_salary_zar`, `date_joined`

| Department | Staff Count | Monthly Payroll (ZAR) | Highest-Paid Role |
| :--- | :---: | :---: | :--- |
| **Radiology** | 3 | R 217,000 | Consultant Radiologist (R 130,000) |
| **Diagnostics Lab** | 3 | R 214,000 | Chief Pathologist (R 138,000) |
| **Finance** | 2 | R 181,000 | Chief Financial Officer (R 152,000) |
| **Theatre** | 2 | R 177,000 | Anaesthetist (R 135,000) |
| **Cardiology** | 2 | R 167,000 | Consultant Cardiologist (R 132,000) |
| **Management** | 1 | R 160,000 | Medical Director (R 160,000) |
| **Pediatrics** | 2 | R 151,000 | Pediatrician (R 118,000) |
| **Internal Medicine** | 1 | R 128,000 | Consultant Physician (R 128,000) |
| **Human Resources** | 2 | R 128,000 | HR Director (R 96,000) |
| **Emergency & Trauma** | 2 | R 108,000 | Senior Registrar (R 74,000) |
| **IT** | 2 | R 104,000 | IT Systems Administrator (R 58,000) |
| **Pharmacy** | 2 | R 87,000 | Pharmacist (R 61,000) |
| **Operations** | 2 | R 79,000 | Facilities Manager (R 52,000) |
| **Rehabilitation** | 1 | R 48,000 | Physiotherapist (R 48,000) |
| **Supply Chain** | 1 | R 38,000 | Procurement Officer (R 38,000) |
| **Administration** | 1 | R 21,000 | Ward Clerk (R 21,000) |
| **Front Office** | 1 | R 19,000 | Receptionist (R 19,000) |

**B. Shareholder Equity Summary (`shareholders` table — 10 Shareholders / 1,000,000 Shares)**

| Rank | Shareholder Name | Share Class | Shares Held | Ownership % |
| :---: | :--- | :--- | :---: | :---: |
| 1 | Dr. Rajesh Naidoo | Ordinary | 180,000 | 18.00% |
| 2 | Cedar Health Holdings (Pty) Ltd | Ordinary | 150,000 | 15.00% |
| 3 | Dr. Johan van der Merwe | Ordinary | 120,000 | 12.00% |
| 4 | Reddy Family Trust | Ordinary | 110,000 | 11.00% |
| 5 | Thabo Molefe | Ordinary | 100,000 | 10.00% |
| 6 | Sarah Botha | Ordinary | 90,000 | 9.00% |
| 7 | Dr. Ahmed Kara | Preferential | 80,000 | 8.00% |
| 8 | Naledi Zulu | Ordinary | 70,000 | 7.00% |
| 9 | Michael Roberts | Ordinary | 60,000 | 6.00% |
| 10 | Dr. Vikram Chetty | Preferential | 40,000 | 4.00% |

---

## ⚠️ 4. Risk Rating

Vulnerabilities were rated using a four-tier severity model (**Critical**, **High**, **Medium**, **Low**) based on exploitability and business impact:

| # | Vulnerability | Location | Risk Rating | Justification |
|---:|---|---|---|---|
| 1 | **SQL Injection Authentication Bypass** | `/patient/login.php` | 🔴 **Critical** | Allows unauthenticated attackers to bypass login controls and access restricted patient data. |
| 2 | **Publicly Exposed Unencrypted SQL Backup** | `/old/mediroza_db_backup_2019.sql` | 🔴 **Critical** | Exposes 30 employee PII/National ID/payroll records and complete shareholder ownership tables. |
| 3 | **Directory Listing Enabled on Legacy Folder** | `/old/` | 🔴 **Critical** | Allows unauthenticated browsing and downloading of sensitive backup archives. |
| 4 | **Weak, Dictionary-Crackable PDF Passwords** | Patient Pathology PDFs | 🟠 **High** | Common passwords (`123456`) permit trivial offline decryption of confidential medical records. |
| 5 | **Sensitive Metadata Leakage in PDFs** | PDF Document Properties | 🟡 **Medium** | Discloses internal usernames (`j.malik`), CMS version (`1.4.2`), and hidden backup locations (`/old`). |
| 6 | **Username Enumeration via Login Errors** | `/patient/login.php` | 🟡 **Medium** | Distinct error messages allow attackers to confirm valid portal usernames. |
| 7 | **Sensitive Directories Listed in `robots.txt`** | `/robots.txt` | 🔵 **Low** | Advertises `/patient/`, `/staff/`, and `/old/` endpoints during initial reconnaissance. |

---

## 🛠️ 5. Recommendations and Remediation

### 5.1 Remediate SQL Injection (`Critical` — Immediate)
* Rewrite all database queries in `/patient/login.php` and across the application using **parameterized queries / prepared statements** (e.g., PHP PDO or `mysqli_prepare`).
* Enforce strict server-side input validation and deploy a Web Application Firewall (WAF) as defense-in-depth.

### 5.2 Remove Public Backups & Disable Directory Listing (`Critical` — Immediate)
* Immediately delete `/old/mediroza_db_backup_2019.sql` and remove the `/old/` directory from the public web root.
* Store all database backups in encrypted, access-controlled storage outside the web server directory.
* Disable directory indexing globally (`Options -Indexes` in Apache or `autoindex off;` in Nginx).

### 5.3 Strengthen PDF Access Controls & Cryptography (`High` — Short-Term)
* Move patient lab reports outside the public web root and serve them exclusively through authenticated, session-authorized application endpoints.
* Enforce strong, randomly generated 12+ character passphrases for encrypted documents rather than predictable dictionary words or numeric sequences.

### 5.4 Sanitize Document Metadata (`Medium` — Short-Term)
* Integrate automated metadata scrubbing (`exiftool -all= <file.pdf>`) into the `Mediroza Lab Reporting Module` export pipeline before publishing patient files.
* Prohibit developers and administrators from storing operational notes inside document comment fields.

### 5.5 Harden Authentication Responses (`Medium` — Short-Term)
* Replace `"Username not found"` and `"Incorrect password"` with a single generic error message (`"Invalid username or password"`).
* Implement rate limiting and progressive account lockout against brute-force attempts.

---

## 📎 6. Appendices

### Appendix A – Compromised Database Schema Overview

| Table Name | Row Count | Sensitive Columns Exposed | Public Report Status |
| :--- | :---: | :--- | :--- |
| `staff` | 30 | `full_name`, `job_title`, `department`, `email`, `phone`, `national_id`, `monthly_salary_zar`, `date_joined` | Aggregated by department; PII withheld |
| `shareholders` | 10 | `shareholder_name`, `share_percent`, `shares_held`, `share_class` | Summary table included |

### Appendix B – Disclaimer

This report was produced solely for educational and authorized penetration testing demonstration purposes as part of the **NetworkWalks Cyber Academy (Batch B083)** curriculum. All testing was performed within an authorized lab environment. Unauthorized testing against external systems is illegal and strictly prohibited.

---

<div align="center">

**🎓 NETWORKWALKS CYBER ACADEMY**

**BATCH B083 – PENETRATION TESTING PROJECT (WEEK 4)**

*Prepared by [Your Full Name] | December 2026*

**🛡️ END OF REPORT**

</div>
