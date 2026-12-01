# Phishing Simulation — Security Awareness Report

**Prepared by:** Hooria Noor (Cybersecurity Intern, Internee.pk)
**Date:** December 2026
**Tool:** GoPhish (open-source phishing framework) + MailHog (local test inbox)

> ⚠️ **Ethics & safety:** This simulation ran entirely in a **local sandbox** on the tester's own machine. All "employees" were **fake test accounts**, and all emails were caught by a local mail server (MailHog) — **nothing was ever sent to a real person**. This is the safe, authorized way to run a phishing exercise.

---

## 1. Executive Summary
A simulated phishing campaign was run to measure how easily staff could be tricked into revealing their login credentials. A fake "urgent payroll" email was sent to 3 test employees. **2 of the 3 (67%) clicked the malicious link and submitted their credentials** on a fake login page. One of them had their password captured in plain text. This demonstrates a real risk and a clear need for security-awareness training.

## 2. Objective
- Test whether employees can recognize and avoid a phishing email.
- Measure the click-through and credential-submission rate.
- Produce findings and training recommendations to reduce the risk.

## 3. Methodology
1. **Setup:** GoPhish was used as the phishing control panel, with MailHog as a local fake inbox so no real emails were sent.
2. **The lure:** a fake email from "IT Support" claiming the employee's payroll details were out of date and had to be confirmed "before 5 PM today" or their salary would be held.
3. **The trap:** the email linked to a fake "Internee HR Portal" login page that captured any credentials entered.
4. **Tracking:** GoPhish recorded, per person, whether the email was opened, the link clicked, and credentials submitted.

## 4. The Phishing Email (and its red flags)
The email was deliberately designed with classic phishing triggers:

| Technique | How it was used | Red flag staff should notice 🚩 |
|---|---|---|
| **Urgency** | "before 5:00 PM today" | Real IT rarely demands action within hours |
| **Fear / threat** | "your December payment will be held" | Threats pressure you to act without thinking |
| **Greed / curiosity** | "view your updated payslip" | Money topics make people click fast |
| **Authority** | Signed "HR & IT Support Team" | Impersonating a trusted department |
| **Spoofed sender** | `it-support@internee-helpdesk.com` | Not the real `internee.pk` domain |
| **Suspicious link** | Link did not go to the real site | Hover first — the URL gives it away |

## 5. Results
**Campaign:** "Payroll Phishing Test" — 3 recipients.

| Metric | Count | Rate |
|---|---|---|
| Emails delivered | 3 | 100% |
| Emails opened | 2 | 67% |
| Links clicked | 2 | 67% |
| **Credentials submitted** | **2** | **67%** |
| Ignored / stayed safe | 1 | 33% |

**Per employee:**
| Name | Role | Result | Outcome |
|---|---|---|---|
| Ali Khan | Developer | Submitted Data | 🔴 Compromised |
| Bilal Riaz | Intern | Submitted Data (password captured) | 🔴 Compromised |
| Sara Ahmed | HR Officer | Email only — did not open/click | 🟢 Safe |

> In Bilal's case, GoPhish captured the exact password he typed into the fake page. In a real attack, that password would now be in a criminal's hands.

## 6. Analysis
- **67% compromise is high** and typical for staff without phishing training.
- The **intern and developer** fell for it; the **HR officer** did not — awareness varies by person, not just seniority.
- The **money + urgency** combination was the decisive lure. Staff acted on fear of a delayed salary instead of pausing to verify.
- The single most dangerous moment was **entering a password** into the fake page. Everything before that is recoverable; that step hands over the account.

## 7. Recommendations
1. **Regular awareness training** + repeat phishing simulations every quarter, so staff learn to spot red flags.
2. **Enable Multi-Factor Authentication (MFA)** everywhere — even if a password is phished, the attacker still can't log in.
3. **Email protection:** enable SPF/DKIM/DMARC, flag external senders with a banner, and use anti-phishing filters.
4. **A clear "Report Phishing" process** — a button or email address so staff can report suspicious messages in seconds.
5. **Golden rule for staff:** never log in via a link in an email. Open the website yourself by typing the address.
6. **Block look-alike domains** (like `internee-helpdesk.com`) at the email gateway.

## 8. Conclusion
This exercise showed that a simple, well-crafted phishing email can compromise the majority of untrained staff in minutes. The vulnerabilities here are human, not technical, so the fix is **training + MFA + a safety net to report and contain mistakes**. Running these simulations regularly turns the weakest link into the strongest line of defense.
