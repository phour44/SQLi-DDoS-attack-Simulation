# SQL Injection Assessment

**A Web Application Security Project by Ibrahim A. Fayomi (`phour44`)**

[![Project Type](https://img.shields.io/badge/Project-Web%20App%20Security-blue)](#)
[![OWASP](https://img.shields.io/badge/OWASP-A03%3A2021%20Injection-red)](https://owasp.org/Top10/A03_2021-Injection/)
[![Tools](https://img.shields.io/badge/Tools-Burp%20Suite%20%7C%20sqlmap%20%7C%20Kali-success)](#)
[![Status](https://img.shields.io/badge/Status-Completed-brightgreen)](#)

---

## Overview

In this project I identified and validated a SQL Injection vulnerability on an intentionally vulnerable web application login portal. I combined manual analyst-driven testing with controlled automated exploitation to demonstrate a complete offensive workflow, from request reconnaissance through to confirmed backend data exposure.

The work shows my hands-on capability in request analysis, vulnerability validation, structured use of security tooling, and evidence-based reporting suitable for portfolio review.

> **Full report:** [`SQL_Injection_Assessment_Report.pdf`](./SQL_Injection_Assessment_Report.pdf)

---

## Objectives

1. Determine whether the target login form was susceptible to SQL injection.
2. Verify the issue manually before introducing automation.
3. Confirm exploitability with sqlmap and capture controlled evidence of impact.
4. Produce a portfolio-grade report communicating findings to technical and non-technical audiences.

---

## Scope and Authorization

Testing was limited to a single intentionally vulnerable training login portal. I confined activity to the login form, the resulting HTTP POST request, the server response behavior, and the database interaction observable through that one endpoint. I did not attempt lateral movement, out-of-scope hosts, denial-of-service activity, or destructive database operations.

All testing was performed in an educational, authorized context.

---

## Tools and Environment

| Tool | Role in the Assessment | Outcome |
|------|------------------------|---------|
| Browser + target app | Interacted with the login form to baseline behavior | Established expected response patterns |
| Kali Linux SQLi wordlist | Source of manual injection probe strings | Surfaced anomalous server-side handling |
| Burp Suite (Community) | Intercepted the HTTP POST login request | Produced a reproducible request artifact |
| sqlmap | Automated SQLi validation driven by the captured request | Confirmed injectable parameter and DB exposure |

---

## Methodology

I structured the engagement in four phases, each backed by screenshot evidence captured during the live exercise.

### Phase 1: Target Reconnaissance and Baseline

I loaded the target login portal in a browser and exercised it with normal input to establish a baseline. Without a known-good response pattern, later anomalies could not be reliably interpreted.

![Target login portal](screenshots/01-target-login-page.jpg)
*Figure 1. The target vulnerable login portal, loaded for baseline interaction.*

### Phase 2: Request Capture with Burp Suite

I configured Burp Suite as the upstream proxy for the browser. With intercept enabled, I submitted dummy credentials and Burp paused the request mid-flight, exposing the full POST body, headers, cookies, and endpoint path. I then exported the captured request to a local file for use with sqlmap.

![Burp Suite capturing POST request](screenshots/08-burpsuite-capturing-post-request.jpg)
*Figure 2. Full POST request captured in Burp Suite, including parameters and headers.*

### Phase 3: Automated Validation with sqlmap

I invoked sqlmap against the saved POST request. The first run targeted the username parameter; sqlmap reported it was not directly injectable and suggested testing additional parameters. Acting on that hint, I re-ran the test with `-p passwd` to focus on the password field. This was the key analyst decision: tools surface candidates, but I had to choose where to press.

![sqlmap running](screenshots/15-sqlmap-running.jpg)
*Figure 3. sqlmap fingerprinting the target and probing payload classes.*

The retargeted run confirmed injection and proceeded into controlled extraction of backend records.

![sqlmap successful exploitation](screenshots/21-sqlmap-passwd-exploited.jpg)
*Figure 4. Successful exploitation of the `passwd` parameter, confirming the vulnerability.*

### Phase 4: Evidence Capture and Documentation

Throughout the engagement I captured every meaningful state change: proxy configuration, intercept toggle, request capture, terminal commands, and tool output. This is the discipline that separates a hobby exploit from a portfolio-ready assessment.

---

## Key Findings

| ID | Finding | Severity |
|----|---------|----------|
| F-01 | The `passwd` field on the login POST endpoint is vulnerable to SQL injection. | **Critical** |
| F-02 | sqlmap successfully extracted credential-related records from the application database. | **Critical** |
| F-03 | Repeated injection attempts did not trigger visible defensive controls (no WAF, lockout, or rate-limit observed). | **High** |
| F-04 | Response patterns differed predictably between injected and non-injected requests, simplifying fingerprinting. | **Medium** |

---

## Risk Statement

SQL injection lets an attacker alter query logic, bypass access controls, read sensitive data, and depending on database permissions, manipulate or destroy records. In production this can lead to account compromise, mass credential disclosure, regulatory exposure (GDPR, data-protection breach notification), reputational damage, and broader compromise of any system that trusts the affected application.

For this target, the overall risk is **Critical**. Remediation should precede further feature delivery.

---

## Remediation Recommendations

1. **Parameterized queries / prepared statements.** Replace all dynamic query construction in the authentication code paths. This is the only definitive fix for SQLi.
2. **Strict server-side input validation.** Treat client-side validation as a UX feature only. Validate types, lengths, and allowed character sets on the server.
3. **Least-privilege database accounts.** The web app's DB account should be unable to read tables outside its functional need.
4. **Generic error handling.** Return uniform authentication errors. Avoid leaking differential responses that simplify blind-SQLi fingerprinting.
5. **WAF and monitoring on auth endpoints.** Deploy a WAF in front of the login flow and forward auth-endpoint events to a SIEM.
6. **SAST and DAST in the SDLC.** Integrate static and dynamic application security testing into CI.

---

## Skills Demonstrated

- Web application reconnaissance and request-flow mapping
- Proxy-based request analysis with Burp Suite
- Automated exploit validation with sqlmap
- OWASP-aligned vulnerability triage and severity rating
- Audience-aware technical writing
- Evidence discipline and methodology reproducibility
- Linux / Kali operations across a multi-tool engagement

---

## Lessons Learned

The strongest takeaway is that tool fluency is necessary but not sufficient. sqlmap initially reported the username parameter as non-injectable, and a less attentive analyst could have stopped there and missed the vulnerability entirely. Reading the tool output as a conversation, and responding by retargeting `-p passwd`, was the decisive move that delivered the result.

The exercise also reinforced the value of capturing reproducible request artifacts. Re-running sqlmap from a saved request file is faster, cleaner, and more honest than retyping payloads manually, and that artifact is also what a developer needs to trace the bug in code.

---

## Repository Contents

```
SQL-Injection-Project/
├── README.md                                ← You are here
├── SQL_Injection_Assessment_Report.pdf      ← Full formatted report
└── screenshots/                             ← 23 sequenced evidence images (01 to 23)
```

---

## Author

**Ibrahim A. Fayomi**
Cybersecurity Analyst, Certified Ethical Hacker, SOC Analyst

- GitHub: [`phour44`](https://github.com/phour44)
- LinkedIn: [`in/fayomi31`](https://www.linkedin.com/in/fayomi31)
- Email: fayomiibrahim44@gmail.com

> Companion project in this repository: [DDoS Simulation and Availability Assessment](../DDoS-Simulation-Project/README.md)
