# Mediroza Penetration Testing Project

A comprehensive, end-to-end penetration testing engagement conducted on the **Mediroza** healthcare web application as part of the Networkwalks cybersecurity training curriculum.

> **Disclaimer:** *This project was conducted in a controlled environment for educational purposes only. The target system was explicitly authorized for security testing by Networkwalks. These techniques must never be applied to any system without explicit, written permission from the owner.*

---

## Project Objectives & Milestones

The engagement followed a structured four-phase methodology to identify, exploit, and document critical vulnerabilities within the target infrastructure:

* **M1: Initial Access**
  * Enumerated and exploited vulnerabilities in the Mediroza web application to gain unauthorized access.
  * Successfully retrieved **3 confidential patient PDF lab reports**.
* **M2: Data Extraction**
  * Analyzed the security mechanisms protecting the exfiltrated documents.
  * Cracked the encryption on all **3 retrieved PDF files** to expose sensitive patient health information (PHI).
* **M3: Attack & Privilege Escalation (Cracking)**
  * Pivoted deeper into the internal environment to access restricted administrative records.
  * Successfully located and extracted **hospital staff salaries and shareholder details**.
* **M4: Penetration Testing Report**
  * Compiled all technical findings, proof-of-concept (PoC) exploits, risk assessments (CVSS), and actionable remediation strategies into a professional executive and technical pentest report for the client.

---

## Skills & Methodologies Demonstrated

* **Web Application Exploitation:** Reconnaissance, vulnerability scanning, and initial foothold acquisition.
* **Cryptanalysis & File Cracking:** Password recovery and decryption of protected document formats.
* **Post-Exploitation & Lateral Movement:** Navigating internal systems to locate high-value corporate and financial data.
* **Security Reporting:** Translating complex technical vulnerabilities into clear business risks and remediation steps.

---

##  Repository Structure

* `/report` - Final sanitized penetration testing report (PDF).
* `/notes` - Methodology, commands, and enumeration logs.
* `/remediation` - Key security recommendations for securing web portals and sensitive data.
