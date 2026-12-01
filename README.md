# Phishing Simulation — Internee.pk Internship

**Author:** Hooria Noor
**Task:** Conduct a phishing simulation to educate staff on identifying and avoiding phishing attacks.

> ⚠️ Run entirely in a **local sandbox** (GoPhish + MailHog) using **fake test employees**. No real person was emailed. This is the safe, authorized way to run a phishing exercise.

## Objective
- Design and "send" a phishing email to test employee awareness
- Analyze who opened, clicked and submitted credentials
- Produce a security awareness report, using **GoPhish**

## What's inside
| File | Description |
|---|---|
| [`security-awareness-report.md`](security-awareness-report.md) | Full report: method, the phishing email, results, analysis, recommendations |
| [`how-to-spot-phishing.md`](how-to-spot-phishing.md) | Staff training one-pager — the 6 red flags + the STOP method |
| `campaign-results.csv` | Raw GoPhish campaign results |
| `screenshots/` | Evidence (phishing emails, tracking timelines, captured password) |
| `Phishing-Simulation-Report.pdf` | PDF version of the report |

## Results at a glance
A fake "urgent payroll" email was sent to 3 test employees:

| Metric | Result |
|---|---|
| Emails delivered | 3 |
| Clicked the link | 2 (67%) |
| **Submitted credentials** | **2 (67%)** |
| Stayed safe | 1 (33%) |

**Key takeaway:** 2 of 3 untrained staff handed over their login in minutes. The fix is **training + MFA + an easy way to report**.

## Tools
- **GoPhish** — open-source phishing framework (the control panel)
- **MailHog** — local fake inbox, so no real emails are sent
