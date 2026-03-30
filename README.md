# Black-Box Pentest — Reyts Fintech
### Track 3 — KYC Fraud & Threat Intelligence Report

---

## Overview

This repository contains my Track 3 submission for the **Amdari Cybersecurity Hackathon 2026** — a KYC fraud analysis and threat intelligence report produced for Reyts Fintech Inc., a CAD-NGN remittance platform based in Brampton, Ontario.

The challenge required analysing a KYC anomaly log to identify fraud patterns, profile the threat actor responsible, map their techniques to the MITRE ATT&CK framework, and produce actionable recommendations — all written for a non-technical CISO audience.

> All incidents, threat actors, tools, and indicators of compromise in this report are fictional scenarios created for training purposes.

---

## What This Project Demonstrates

- **Threat Intelligence Analysis** — Profiling a financially motivated fraud group (TA-PHANTOM-ID), understanding their tools, methods, and target selection criteria
- **KYC Fraud Detection** — Identifying synthetic identity fraud patterns in a real-world-style submission log: low facial scores, IP velocity clustering, device fingerprint reuse, and Tor exit node matches
- **IOC Analysis** — Correlating a KYC submission IP against a confirmed threat actor infrastructure indicator from a prior incident
- **MITRE ATT&CK Mapping** — Independently mapping observed attacker behaviours to ATT&CK Enterprise techniques including T1597.002, T1585.003, T1631.001, and T1657
- **Non-Technical Reporting** — Translating complex fraud findings into plain-language business risk and actionable remediation steps for a CISO audience

---

## Threat Actor Summary — TA-PHANTOM-ID

TA-PHANTOM-ID is a financially motivated fraud group that specialises in synthetic identity attacks against mobile fintech KYC systems. Their three-step method:

```
Step 1 — Build a fake identity
Purchase real SIN/BVN numbers from criminal marketplaces
+ Attach to a fabricated person with a GAN-generated face
        │
        ▼
Step 2 — Fake the facial scan
Use GhostLens virtual camera driver to inject synthetic
deepfake video into the liveness check — blinks, turns, smiles
        │
        ▼
Step 3 — Move money and disappear
Conduct structured transactions below FINTRAC alert thresholds
Retire the account after use — minimal cross-platform trace
```

---

## KYC Anomaly Findings

| # | Finding | Pattern | Risk |
|---|---------|---------|------|
| 1 | Low facial scores passing automated approval | 10 submissions with score <0.65 auto-approved | Fraudulent accounts opened with no human review |
| 2 | Coordinated IP address clusters | 4 IPs each submitted 3+ identities within minutes | Batch synthetic identity submission undetected |
| 3 | Device fingerprint reuse | 4 devices each linked to 2 different named identities | Forensic proof of multi-identity fraud operation |
| 4 | Confirmed threat actor IoC match | Tor exit node 185.220.101.47 in TA-PHANTOM-ID infrastructure records | Direct link between KYC log and known attacker |

---

## MITRE ATT&CK Mapping

| Technique ID | Tactic | Observed Behaviour |
|---|---|---|
| T1078.001 | Initial Access | Synthetic identities onboarded as legitimate accounts |
| T1036.005 | Defense Evasion | Forged IDs replicating authentic government document layouts |
| T1556 | Credential Access | GhostLens virtual camera replacing live device feed |
| T1597.002 | Reconnaissance | Real SIN/BVN purchased from criminal marketplaces |
| T1585.003 | Resource Development | GAN-generated faces and fabricated identity profiles |
| T1631.001 | Defense Evasion | Rooted Android devices with virtualised camera modules |
| T1657 | Impact | Structured transactions below FINTRAC reporting thresholds |

*Techniques T1597.002, T1585.003, T1631.001, and T1657 were independently mapped by the analyst.*

---

## Recommendations

Three targeted fixes — all implementable within 30 days, no new technology required:

1. **Raise the facial score threshold to 0.80** — route borderline scores (0.65–0.80) to human review instead of silent automatic approval
2. **Block multiple identity submissions from the same IP** — flag and hold any second KYC submission from the same IP within a 60-minute window
3. **Screen submitting IPs against anonymisation networks** — subscribe to a commercial IP reputation feed to block Tor/VPN submissions from reaching automatic approval

---

## Report

The full KYC Fraud & Threat Intelligence report is included in this repository. It is written for both technical and non-technical audiences, with all findings presented in plain language with clear business impact and remediation steps.

> **AI Disclosure:** Report structure and language were refined with assistance from Claude (Anthropic). All technical findings, KYC log analysis, threat intelligence research, and lab work were performed independently by the analyst. All source material and details were provided by the analyst.

---

## Author

**Oluwafisayomi **
Cybersecurity Analyst | AltSchool Africa, Class of 2026
Google Cybersecurity Professional Certificate | eJPT (in progress)

[![GitHub](https://img.shields.io/badge/GitHub-Profile-181717?style=flat&logo=github)](https://github.com/sekere01)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat&logo=linkedin)](https://linkedin.com/in/oluwafisayomi-adekoya-620114117)

---

*Submitted: March 28, 2026 | Amdari Cybersecurity Hackathon 2026 | Track 3 — KYC Fraud & Threat Intelligence*
