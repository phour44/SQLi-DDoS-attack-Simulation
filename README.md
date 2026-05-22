# SQLi and DDoS Attack Simulation Portfolio

**Offensive Security Project Pair by Ibrahim A. Fayomi (`phour44`)**

[![Cybersecurity](https://img.shields.io/badge/Field-Cybersecurity-blue)](#)
[![Discipline](https://img.shields.io/badge/Discipline-Offensive%20Security-red)](#)
[![Status](https://img.shields.io/badge/Status-Completed-brightgreen)](#)
[![Reports](https://img.shields.io/badge/Reports-2%20PDFs%20Included-yellow)](#)

---

## About This Repository

This repository contains two complete offensive security projects that I designed, executed, and documented end to end. Both were performed in authorized contexts (intentionally vulnerable training assets or assets I personally own) and are presented as portfolio-grade write-ups suitable for technical and recruiter review.

Each project is self-contained in its own folder with a deep-dive README, a full formatted PDF report, and the original evidence screenshots captured during the live exercise. This top-level README serves as the index.

---

## About Me

I am a **Cybersecurity Analyst, Certified Ethical Hacker, and SOC Analyst** focused on building resilient security across SOC operations, threat detection, vulnerability management, cloud security, and the application of AI to security workflows. I am comfortable across offensive and defensive sides of the discipline, and I document my work to the standard a recruiter or hiring manager can actually verify.

- **GitHub:** [github.com/phour44](https://github.com/phour44)
- **LinkedIn:** [linkedin.com/in/fayomi31](https://www.linkedin.com/in/fayomi31)
- **Email:** fayomiibrahim44@gmail.com
- **Web:** www.phourglobal.com, www.defcysops.com, www.guardwraith.com

---

## Projects in This Repository

### 1. SQL Injection Assessment

> [`./SQL-Injection-Project/`](./SQL-Injection-Project/)

A web application security project in which I identified and validated a SQL Injection vulnerability on an intentionally vulnerable login portal. The engagement combined manual probe-string testing, Burp Suite request interception, and automated exploitation with sqlmap to confirm backend database exposure.

**Highlights:**
- Manual SQLi probe testing against a live login flow
- Burp Suite intercept, request export, and replay artifact creation
- sqlmap parameter targeting and controlled exploitation
- Critical-severity finding with prioritized remediation guidance
- OWASP A03:2021 (Injection) mapping

**Read more:** [SQL Injection project README](./SQL-Injection-Project/README.md) · [Full PDF report](./SQL-Injection-Project/SQL_Injection_Assessment_Report.pdf)

---

### 2. DDoS Simulation and Availability Assessment

> [`./DDoS-Simulation-Project/`](./DDoS-Simulation-Project/)

A dual-origin availability assessment against `halisans.com`, a web asset my mentor owns and operates. I generated stress traffic from Kali Linux and Parrot OS simultaneously to evaluate the site's resilience and to make any active defensive controls (rate limiting, WAF) observable.

**Highlights:**
- Coordinated multi-origin operation across two independent OS environments
- Nmap surface enumeration from both origins
- Xerxes traffic generation with overlapping windows
- wafw00f fingerprinting before, during, and after the test window
- Moderate residual risk assessment with practical defensive recommendations

**Read more:** [DDoS project README](./DDoS-Simulation-Project/README.md) · [Full PDF report](./DDoS-Simulation-Project/DDoS_Availability_Assessment_Report.pdf)

---

## Skills Demonstrated Across Both Projects

| Category | Skills |
|----------|--------|
| **Offensive Tooling** | Burp Suite, sqlmap, Xerxes, Nmap, wafw00f |
| **Operating Environments** | Kali Linux, Parrot OS |
| **Methodology** | Authorized scoping, baseline establishment, manual then automated validation, evidence discipline |
| **Reporting** | OWASP-aligned classification, risk articulation, audience-aware technical writing, defensive recommendations |
| **Standards Awareness** | OWASP Top 10, CIA triad framing, least-privilege design |

These projects complement the broader scope visible on my [GitHub profile](https://github.com/phour44), which also includes work on AWS cloud security baselines, Active Directory hardening, multi-VM lab builds, information security policy frameworks, vulnerability assessments with Nessus and Nmap, MITRE ATT&CK threat hunting, phishing simulation, and Linux access-control auditing.

---

## Repository Structure

```
SQLi-DDoS-attack-Simulation/
├── README.md                                       ← Portfolio landing page (this file)
│
├── SQL-Injection-Project/
│   ├── README.md                                   ← Project deep-dive
│   ├── SQL_Injection_Assessment_Report.pdf         ← Full formatted report
│   └── screenshots/                                ← 23 sequenced evidence images
│
└── DDoS-Simulation-Project/
    ├── README.md                                   ← Project deep-dive
    ├── DDoS_Availability_Assessment_Report.pdf     ← Full formatted report
    └── screenshots/                                ← 19 sequenced evidence images
```

---

## Ethics and Authorization Notice

All testing documented in this repository was performed in authorized contexts only:
- The SQL Injection assessment targeted an intentionally vulnerable training asset.
- The DDoS availability assessment targeted a web asset my mentor owns and operates (`halisans.com`), under explicit authorization.

No third-party systems, customer infrastructure, or shared providers were targeted. Both reports intentionally limit operational details that could be reused offensively against unrelated systems. The intent of this work is portfolio documentation, defensive learning, and the demonstration of disciplined analyst workflow.

---

## License

This repository is published for portfolio review purposes. The written reports and methodology are my own work. Tools referenced (Burp Suite, sqlmap, Nmap, Xerxes, wafw00f) belong to their respective authors and are used under their public licenses.

---

## Contact

If you are a recruiter, hiring manager, or fellow practitioner reviewing this work and would like to discuss it further:

- **LinkedIn:** [linkedin.com/in/fayomi31](https://www.linkedin.com/in/fayomi31)
- **Email:** fayomiibrahim44@gmail.com
- **GitHub:** [github.com/phour44](https://github.com/phour44)
