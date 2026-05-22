# DDoS Simulation and Availability Assessment

**A Dual-Origin Offensive Security Project by Ibrahim A. Fayomi (`phour44`)**

[![Project Type](https://img.shields.io/badge/Project-Offensive%20Security-orange)](#)
[![Focus](https://img.shields.io/badge/Focus-Availability%20%26%20Resilience-yellow)](#)
[![Origins](https://img.shields.io/badge/Origins-Kali%20%2B%20Parrot-darkgreen)](#)
[![Tools](https://img.shields.io/badge/Tools-Xerxes%20%7C%20Nmap%20%7C%20wafw00f-success)](#)
[![Status](https://img.shields.io/badge/Status-Completed-brightgreen)](#)

---

## Overview

In this project I conducted an authorized proof-of-concept availability assessment against `halisans.com`, a web asset my mentor owns and operates. I generated stress traffic from two independent operating systems (Kali Linux and Parrot OS) during overlapping windows to evaluate how the site responded to a primitive multi-origin traffic profile, and to make any active defensive controls (rate limiting, web application firewall) observable.

The exercise was intentionally scoped as introductory rather than a deep red-team engagement. The portfolio value is in the workflow: authorized scoping, multi-host operation, defensive-layer fingerprinting before and after the test, and translation of observations into defensive recommendations.

> **Full report:** [`DDoS_Availability_Assessment_Report.pdf`](./DDoS_Availability_Assessment_Report.pdf)

---

## Objectives

1. Perform a basic proof-of-concept availability test against an authorized web asset.
2. Generate stress from two distinct origin machines to model a primitive distributed profile.
3. Observe whether protective controls (rate limiting, WAF) were active and visible in responses.
4. Document the activity with full evidence in a portfolio-ready format.
5. Translate observations into practical defensive improvements.

---

## Scope and Authorization

Testing was strictly limited to `halisans.com`, which my mentor owns and operates. No third-party systems, customer infrastructure, shared-hosting neighbors, or upstream provider equipment were included in scope. I kept traffic volume and duration deliberately modest to avoid impact on adjacent infrastructure or provider acceptable-use policies.

---

## Tools and Topology

| Component | Role | Where Used |
|-----------|------|------------|
| Kali Linux workstation | Primary recon and attack origin | Origin A |
| Parrot OS workstation | Secondary attack origin (independent Xerxes clone) | Origin B |
| Nmap | Open-port discovery and service-surface enumeration | Both origins |
| Xerxes | Single-host traffic generation utility | Both origins |
| wafw00f | WAF / protection layer fingerprinting before and after | Parrot origin |

Both origins ran independently. There was no command-and-control channel between them; each ran its own local toolchain against the same public target hostname.

---

## Methodology

I structured the engagement in four phases. Every step is backed by screenshots captured live from both origins.

### Phase 1: Reconnaissance from Origin A (Kali)

I used the Kali workstation to establish baseline reachability and surface enumeration. A simple ping confirmed the target was responding, and an Nmap scan enumerated the publicly exposed service surface (primarily to identify the web ports the stress test would target).

![Nmap port scan from Kali](screenshots/02-kali-nmap-open-ports.jpg)
*Figure 1. Nmap port discovery from the Kali origin, surfacing the exposed HTTP/HTTPS surface.*

### Phase 2: Preparing Origin B (Parrot)

In parallel, I cloned the Xerxes utility freshly from GitHub onto the Parrot workstation, inspected the local build, and ran an independent Nmap pass from Parrot to confirm both origins were seeing a consistent view of the target. Port 443 (HTTPS) was the focus for the stress test.

### Phase 3: Dual-Origin Stress Generation

With both origins prepared, I launched Xerxes from Kali first, then independently from Parrot, with overlapping windows so the target experienced traffic from both source IPs simultaneously. I monitored live terminal output on both hosts throughout the run.

![Xerxes attacking from Kali](screenshots/04-kali-xerxes-attacking-halisans.jpg)
*Figure 2. Sustained traffic generation from the Kali origin toward `halisans.com`.*

![Xerxes attacking from Parrot](screenshots/13-parrot-packets-sent-to-halisans.jpg)
*Figure 3. Parrot origin joining the test window with independent traffic generation.*

### Phase 4: Defensive-Layer Fingerprinting

This was the most analytically interesting phase. During the live attack window, I ran wafw00f from the Parrot host to probe for fronting protection. While both origins were actively generating traffic, wafw00f reported the site as down: a strong signal that the upstream protection stack was actively blocking the probing user-agent as part of its abuse response. Once both origins ceased traffic, the same wafw00f probe immediately succeeded and surfaced the WAF fronting the application.

![wafw00f detecting WAF after attack stops](screenshots/19-parrot-wafw00f-firewall-detected-after-stop.jpg)
*Figure 4. Post-attack: wafw00f cleanly detects the fronting firewall once traffic stops.*

The absence of a signal during stress was itself the signal. Without the post-attack probe for comparison, the in-attack failure could have been misread as the WAF being absent.

---

## Observations and Results

| ID | Observation |
|----|-------------|
| O-01 | The target remained intermittently reachable but exhibited visible degradation in response time during the dual-origin window. |
| O-02 | Both origins independently observed evidence of rate limiting and anti-DoS responses, indicating active push-back from the protection stack. |
| O-03 | wafw00f failed to fingerprint the WAF while attack traffic was active; the probe itself appears to have been blocked. Once traffic ceased, the WAF identity surfaced cleanly. |
| O-04 | After traffic generation stopped on both origins, the site recovered to normal behavior without manual intervention. |

---

## Risk Statement

Availability is the third leg of the classical CIA triad and is frequently underweighted in security programs that focus on data confidentiality. A web property that degrades under modest abnormal traffic translates directly into lost revenue, eroded user trust, and operational firefighting.

For `halisans.com` specifically, the observed defensive behavior is broadly reassuring: an upstream rate-limiting and WAF layer is in place and is actively engaged under stress. The residual risk is around **visibility and tuning**, not a missing control.

**Overall risk rating: Moderate.** Defenses exist and are active; ongoing monitoring and tuning are recommended.

---

## Recommendations

1. **Continue to front the asset with a CDN / WAF.** The observed WAF behavior is the single largest contributor to the site's resilience.
2. **Tune rate-limiting against measured baselines.** Capture organic traffic patterns and set thresholds tight enough to bite but loose enough to avoid false positives on legitimate spikes.
3. **Monitor response time, error rate, and origin CPU under stress.** Add availability-focused dashboards with alerting thresholds tied to business hours.
4. **Establish a runbook for availability incidents.** Document who is paged, what dashboards they open, which mitigations are pre-authorized, and what the post-incident review looks like.
5. **Schedule recurring, authorized availability tests.** Treat this exercise as the first in a series. Quarterly re-tests catch regressions in the protective stack.

---

## Skills Demonstrated

- Multi-origin operations across Kali and Parrot with overlapping test windows
- Network reconnaissance with Nmap and ICMP reachability validation
- Defensive-layer fingerprinting (pre and post) with wafw00f, including interpretation of blocks
- Tool sourcing and build hygiene from public source
- Availability risk analysis translated into business-impact language
- Tight authorization discipline (only analyst-owned assets, no collateral)
- Defensive recommendation writing, prioritized and practical

---

## Lessons Learned

The most striking takeaway was the value of running probes both during and after the active test window. Without the post-attack wafw00f comparison, I might have misread the in-attack failure as "no WAF present" rather than recognizing it as the WAF actively blocking the probe.

Operating two independent origins, even at low volume, was a meaningful step up from single-host stress testing. It surfaced defensive behavior the single-origin run would not have, and it forced clean discipline around documentation: each origin's evidence had to be captured and labeled separately.

On the defensive side, the exercise reinforced that good availability hygiene is mostly upstream work. A CDN/WAF layer absorbed the bulk of the abnormal traffic; the origin itself never had to be heroic. That is the architecture pattern worth recommending to any web property.

---

## Repository Contents

```
DDoS-Simulation-Project/
├── README.md                                  ← You are here
├── DDoS_Availability_Assessment_Report.pdf    ← Full formatted report
└── screenshots/                               ← 19 sequenced evidence images
    ├── 01 to 08 (Kali origin evidence)
    └── 09 to 19 (Parrot origin evidence)
```

---

## Author

**Ibrahim A. Fayomi**
Cybersecurity Analyst, Certified Ethical Hacker, SOC Analyst

- GitHub: [`phour44`](https://github.com/phour44)
- LinkedIn: [`in/fayomi31`](https://www.linkedin.com/in/fayomi31)
- Email: fayomiibrahim44@gmail.com

> Companion project in this repository: [SQL Injection Assessment](../SQL-Injection-Project/README.md)
