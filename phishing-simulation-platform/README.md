# Phishing Simulation Platform

A self-hosted phishing simulation platform built with [GoPhish](https://getgophish.com/), designed to run controlled, consent-based phishing awareness tests. Built as the fourth resume project in an ongoing cybersecurity home-lab portfolio — a red-team counterpart to the detection-focused [Phishing Detection & Response Lab](../phishing-detection-lab) (Project 3).

**Author:** S Samsun Sundar Raj B.E

---

## Overview

The platform runs a controlled phishing campaign against a target group: it sends a believable pretext email, tracks recipient engagement (opens, clicks), and captures submitted credentials on a fake login page — then rolls everything into an engagement report with findings and awareness recommendations.

> ⚠️ **Status:** This repo currently documents a **sandboxed dry run** used to validate the full pipeline (send → open → click → submit) before running it against real, consenting participants. No email in this run ever left the sandbox or reached a live inbox.

## How It Works

1. **Create Campaign** — pretext email + fake landing page + target group
2. **Send to Users** — delivered through an SMTP relay (sandboxed for testing)
3. **User Interaction** — tracked via GoPhish's tracking pixel + per-recipient links
4. **Analyze Results** — click-through rate, submission rate, time-to-click

## Tools & Infrastructure

| Component | Detail |
|---|---|
| Phishing framework | GoPhish (open-source), built from source |
| Attacker host | Kali Linux VM (VMware Workstation Pro, isolated NAT network) |
| Email delivery (dry run) | Mailtrap Email Sandbox — no live delivery |
| Pretext | Fake IT/security notice: "Action Required: Verify Your Account to Avoid Suspension" |
| Landing page | Generic fake login form (does not impersonate any real company's branding) |
| Tracking | Invisible tracking pixel (opens) + unique per-recipient URL (clicks) |

## Dry-Run Results

| Stage | Count | Rate |
|---|---|---|
| Emails Sent | 1 | 100% |
| Emails Opened | 1 | 100% |
| Links Clicked | 1 | 100% |
| Credentials Submitted | 1 | 100% |
| Incident Reported | 0 | 0% |

Time from delivery to credential submission: **~8 minutes 12 seconds**.

Full write-up, attacker TTPs, ethical controls, and recommendations: [`docs/Phishing_Simulation_Dry_Run_Report.pdf`](docs/Phishing_Simulation_Dry_Run_Report.pdf)

## Ethical & Legal Notes

- All testing to date used sandboxed infrastructure that cannot deliver mail to real inboxes.
- The landing page does not copy any real company's branding or login page.
- Any live run will target only participants who gave explicit, informed consent in advance.
- Captured "credentials" are test data only and are deleted after each campaign.

## Repo Structure

```
.
├── README.md
├── docs/
│   └── Phishing_Simulation_Dry_Run_Report.pdf   # Full engagement report
├── templates/
│   ├── email_template.html                      # Pretext email (GoPhish template)
│   └── landing_page.html                        # Fake login page
├── data/
│   └── dry_run_results_sanitized.csv            # Exported campaign results (PII redacted)
└── screenshots/
    ├── 00_project_concept.png
    ├── 01_campaign_results_funnel.png
    ├── 02_fake_landing_page.png
    ├── 03_phishing_email_in_sandbox.png
    ├── 04_mailtrap_email_sandbox_option.png
    └── 05_mailtrap_smtp_credentials.png          # Credentials redacted
```

## Next Steps

- Swap the sandbox sending profile for a live SMTP relay
- Run the campaign against a real group of consenting participants
- Collect multi-person engagement statistics
- Cross-reference the phishing email's raw headers (SPF/DKIM/DMARC) in the [SIEM Home Lab](../siem-home-lab) to demonstrate the detection side of the same attack
