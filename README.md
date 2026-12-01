# OWASP ZAP Security Testing on DVWA

![Tool](https://img.shields.io/badge/Tool-OWASP%20ZAP%202.17.0-black)
![Target](https://img.shields.io/badge/Target-DVWA-red)
![OS](https://img.shields.io/badge/OS-Kali%20Linux-557C94)
![Alerts](https://img.shields.io/badge/Alerts-12%20types-orange)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

A web application security testing project done as part of the **Skillogic Cyber Security Internship**.
I used **OWASP ZAP** to scan **DVWA** (Damn Vulnerable Web Application) running in my own local Kali Linux lab.

> **Team ID:** PTID-CSPP-SEP-26-589
> **Target:** `http://127.0.0.1/DVWA/` (local lab only)

> ⚠️ **Disclaimer:** DVWA is deliberately vulnerable and was tested only on my own machine. Do not scan websites you do not own or have permission to test.

---

## 📑 Quick navigation

- [About the project](#-about-the-project)
- [Lab setup](#-lab-setup)
- [What I did](#-what-i-did-click-to-expand)
- [Results](#-results)
- [Alert details](#-alert-details-click-to-expand)
- [Fixes](#-recommended-fixes)
- [Project files](#-project-files)
- [Checklist](#-project-checklist)
- [What I learned](#-what-i-learned)

---

## 📌 About the project

The goal was to learn how an automated scanner and manual tools in OWASP ZAP find weaknesses in a web app, and to document the findings like a real security report.

I covered:
- Passive and active scanning
- Intercepting requests with breakpoints
- Fuzzing the login and SQL injection inputs
- Reading and explaining the alerts ZAP raised

## 🧪 Lab setup

| Item | Details |
|---|---|
| OS | Kali Linux |
| Scanner | OWASP ZAP 2.17.0 |
| Target app | DVWA |
| URL | http://127.0.0.1/DVWA/ |
| Add-on used | FuzzDB Files 9.0.0 |

## 🛠 What I did (click to expand)

<details>
<summary><b>1. Automated scan</b></summary>

Ran the Automated Scan against the DVWA URL. ZAP spidered the site and built the Sites tree while the passive scanner checked every response.
</details>

<details>
<summary><b>2. Active scan</b></summary>

Active scan finished at 100% with **1715 requests** and **89 new alerts**.
</details>

<details>
<summary><b>3. Intercepting requests</b></summary>

Set a breakpoint on the Brute Force login request, looked at it, edited it and sent it on.
</details>

<details>
<summary><b>4. Fuzzing</b></summary>

- **Login fuzzer:** 124 messages, 0 errors. The original request returned `200 OK` and the fuzzed ones returned `302 Found`.
- **SQL injection fuzzer:** 8 messages, 0 errors. One payload caused a `500 Internal Server Error`.
- Installed the **FuzzDB Files** add-on for payload lists.
</details>

<details>
<summary><b>5. Reviewing alerts</b></summary>

Went through the Alerts tab, read the risk, evidence and solution for each one, and grouped them by severity.
</details>

## 📊 Results

| Risk | Alert types |
|---|---|
| High | 0 |
| Medium | 5 |
| Low | 4 |
| Informational | 3 |
| **Total** | **12** |

## 🔍 Alert details (click to expand)

<details>
<summary><b>🟠 Medium (5)</b></summary>

| Alert | Instances |
|---|---|
| Content Security Policy (CSP) Header Not Set | 4 |
| Directory Browsing | 3 |
| HTTP Only Site | – |
| Hidden File Found (`/DVWA/.git/config`, CWE-538) | – |
| Missing Anti-clickjacking Header | 2 |

</details>

<details>
<summary><b>🟡 Low (4)</b></summary>

| Alert | Instances |
|---|---|
| Cookie without SameSite Attribute | – |
| In Page Banner Leak | 2 |
| Server Leaks Version Information | 5 |
| X-Content-Type-Options Header Missing | 4 |

</details>

<details>
<summary><b>🔵 Informational (3)</b></summary>

| Alert | Instances |
|---|---|
| Authentication Request Identified | – |
| Session Management Response Identified | 2 |
| User Agent Fuzzer | 5 |

</details>

## ✅ Recommended fixes

- Add a `Content-Security-Policy` header.
- Add `X-Frame-Options` or CSP `frame-ancestors` to stop clickjacking.
- Add `X-Content-Type-Options: nosniff`.
- Turn off directory listing in the web server config.
- Block access to `.git` and other hidden files.
- Use HTTPS instead of plain HTTP.
- Set the `SameSite` attribute on cookies.
- Hide server version details in headers.

## 📁 Project files

| File | Description |
|---|---|
| [`report/OWASP_ZAP_Project_Report.docx`](report/) | Full project report |
| [`presentation/OWASP_ZAP_Presentation.pptx`](presentation/) | Slides |
| [`screenshots/`](screenshots/) | Scan, alert and fuzzer screenshots |

<!-- Change the folder names above if yours are different. -->

## ☑️ Project checklist

- [x] Set up Kali Linux and DVWA
- [x] Install and open OWASP ZAP
- [x] Run automated scan
- [x] Run active scan
- [x] Intercept a request with a breakpoint
- [x] Fuzz login and SQL injection fields
- [x] Review and explain alerts
- [x] Write report and presentation
- [x] Upload project to GitHub

## 💡 What I learned

<details>
<summary>Click to read</summary>

- The difference between passive and active scanning
- Missing security headers are easy to miss but simple to fix
- A hidden `.git` folder on a server can leak source code
- Fuzzing shows how an app reacts to unexpected input
- ZAP can also be used in CI/CD through its API

</details>

---

Made by **Kishore C** · Skillogic Cyber Security Internship
