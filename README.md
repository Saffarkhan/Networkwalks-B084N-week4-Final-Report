# Networkwalks-B084N-week4-Final-Report

## Mediroza General Hospital — Penetration Testing Project

## Week-4 Final Report | CYBERSECURITY INTERN | NETWORKWALKS

| Field | Detail |
|---|---|
| **Pentester Name (Cybersecurity Intern)** | Safar Khan, Intern |
| **Program/Batch** | B084-Networkwalks |
| **Date** | 30 December 2026 |
| **Modules completed** | Initial Access<br>Data Extraction<br>Attack (cracking)<br>Pentest Report |
| **Client/Target** | 1. Networkwalks (secured written permission already) |
| **Permission secured from client?** | Yes |

# Overview
A 5-day black-box penetration test against a hospital web application, broken into 4 milestones: gain initial access and retrieve confidential patient data, break the protection on that data, trace a secondary lead to a critical infrastructure exposure, and report it all professionally.

Result: three chained vulnerabilities — spanning the login flow, document protection, and server configuration — combined into a complete, unauthenticated path from anonymous visitor to full patient, staff and shareholder data exposure.

# Project Milestones

| # | Milestone | Outcome |
|---|-----------|---------|
| M1 | Initial Access | Bypassed patient portal authentication and retrieved 3 confidential patient lab reports |
| M2 | Data Extraction | Recovered the encryption passwords protecting all 3 retrieved documents |
| M3 | Critical Data Exposure | Pivoted from document metadata to an exposed internal database backup containing staff and shareholder records |
| M4 | Reporting | Produced a full professional penetration testing report (Executive Summary, Methodology, Findings, Risk Ratings, Recommendations) |


# Vulnerability classes identified

Broken authentication (SQL Injection) — the login form's query was built by directly concatenating user input, allowing a classic comment-based payload to bypass authentication entirely. (CWE-89)
Insecure Direct Object Reference (IDOR) — the document download endpoint trusted a client-supplied numeric ID with no ownership check, allowing enumeration of other patients' files. (CWE-639)
Directory listing / information exposure — autoindexing was enabled on internal application folders, exposing file structure and, ultimately, a forgotten backup file. (CWE-548)
Weak document encryption — patient PDFs were password-protected, but with weak, easily-guessable passwords recoverable via a standard wordlist attack in seconds.
Sensitive data exposure — an unauthenticated, publicly-listed directory contained a full database backup with staff salary/ID data and the hospital's shareholder register.

# Methodology

Reconnaissance (WHOIS, DNS, subdomain enumeration, service fingerprinting)
Content discovery (directory brute-forcing, automated vulnerability scanning)
Application mapping (manual walkthrough of every form and parameter)
Authentication testing → exploitation
Data extraction (offline password recovery)
Post-exploitation metadata analysis → secondary finding
Professional reporting

# Tools Used

| Category | Tools |
|----------|-------|
| Operating System | Kali Linux |
| Reconnaissance | `whois`, `dig`, `nslookup`, `subfinder` |
| Scanning & Enumeration | `nm

# Evidences Collected

![](week41.PNG)

![](data.PNG)

![](cracked1.PNG)

![](page1.PNG)

![](report3.PNG)

![](rawdata.PNG)

# Author
**Safar Khan** Networkwalks Internee Batch B084N

Linkedin: https://www.linkedin.com/in/saffarkhan/



