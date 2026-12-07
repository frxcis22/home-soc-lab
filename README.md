# Home Security Operations Center (SOC) Lab

A defensive security monitoring portfolio by **Francis Bockarie**. This project is separate from my Azure Cloud Security Lab and focuses on collecting Windows security events, investigating alerts, reviewing vulnerability findings, and documenting incident response.

> **Evidence and reconstruction note:** The original lab documents and records are no longer available. The experience summary below reflects what I described about the project; the architecture, procedures, queries, and checklists in this repository are a **proposed reconstruction**, not recovered configurations or proof that the lab is currently running. Validate details and replace them with newly captured, sanitized evidence as the lab is rebuilt.

## Project overview

I described a home SOC lab using **Splunk and Microsoft Sentinel in Azure**, with **50,000+ Windows security events** as a self-reported figure. I described mapping detection activity to MITRE ATT&CK, prioritizing Nessus and OpenVAS vulnerability findings by risk, and documenting incidents in reports. The event count is not independently verified here; its time period, unique sources, retention window, and relationship to the two SIEMs are unknown. It should not be read as a count of alerts, incidents, or threats.

The original project description supplied for this portfolio is the source of these claims. No original export, incident report, architecture diagram, rule definition, scan report, or measurement is included. This repository does not claim to reproduce the exact original order, settings, results, or ongoing maintenance.

## What this demonstrates

- **Monitoring:** collect and search Windows Security logs in Splunk and Sentinel.
- **Detection:** investigate suspicious patterns using example searches mapped to ATT&CK, while recognizing that a failed login alone is not proof of an attack.
- **Triage:** validate an alert, add context, assess impact, and document a disposition.
- **Vulnerability management:** review existing Nessus and OpenVAS findings, prioritize by likelihood and impact, and track remediation and verification.
- **Reporting:** write concise incident and vulnerability narratives suitable for technical and nontechnical readers.

## Proposed architecture

```text
                 Isolated, authorized lab
             ┌──────────────────────────────┐
             │ Windows lab VM               │
             │ Security log: 4624 / 4625   │
             └──────────┬──────────┬────────┘
                        │          │
          Splunk        │          │ Azure Monitor Agent
          forwarder     │          │ (DCR + connector)
                        ▼          ▼
              Splunk Enterprise    Log Analytics workspace
              index + searches     → Microsoft Sentinel
                        │          │
                        └────┬─────┘
                             ▼
                   Triage + incident report

   Existing Nessus / OpenVAS findings → risk review → remediation tracker
```

This is a suggested two-path design, not a diagram of the lost setup. The same event can arrive in both tools; do not add their counts together as unique events. For a non-Azure Windows Server, Azure Arc onboarding is an alternative to an Azure VM; supported OS and connector prerequisites must be checked first.

## Start here

| Resource | Purpose |
| --- | --- |
| [Rebuild guide](docs/rebuild-guide.md) | Step-by-step implementation, verification and troubleshooting |
| [Detection and triage](docs/detection-and-triage.md) | Example KQL/SPL, benign testing, ATT&CK and alert decisions |
| [Vulnerability management](docs/vulnerability-management.md) | Review existing scan findings, prioritize and verify fixes |
| [Maintenance checklist](docs/maintenance-checklist.md) | Suggested daily, weekly and monthly operating routine |
| [Interview preparation](docs/interview-prep.md) | Honest talking points, questions and limitations |
| [Incident report template](templates/incident-report.md) | Blank report for a real or clearly labeled lab event |
| [References](docs/references.md) | Vendor and ATT&CK documentation |

## Safety and privacy

Work only on systems you own or are explicitly authorized to use. Keep the lab isolated; avoid public RDP, real user accounts, production data, and unnecessary exposure. Test using a single manually generated failed login on a dedicated lab account, respecting lockout policies. Review existing scan results only; this repository does not instruct you to scan outside the lab. Never commit credentials, tokens, IP addresses, identifying usernames, raw logs, or unredacted vulnerability reports. The included `.gitignore` is a safeguard, not a guarantee: manually inspect all staged files and repository history before any publication.

## Status

**Portfolio reconstruction for review.** The files are ready to use as a repository, but no lab environment was deployed or validated as part of preparing them. No claims of a currently running service, actual incident outcomes, or maintenance performed should be inferred from the proposed checklists.
