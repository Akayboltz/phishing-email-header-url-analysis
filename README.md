# Phishing Email Header and URL Analysis

This project analyzes a simulated phishing email impersonating **Banco do Bradesco Livelo** from a defensive-security and SOC-analyst perspective.

The project focuses on email-header analysis, sender-authentication analysis, URL analysis, phishing-indicator identification, IOC extraction, MITRE ATT&CK mapping, and incident-response recommendations.

## Objective

The objective of this project is to demonstrate a basic SOC-style phishing-email triage workflow using only free, browser-based tools.

The analysis includes:

- Email-header analysis
- SPF, DKIM, DMARC, and composite authentication analysis
- Sender-domain and Return-Path analysis
- URL and domain analysis
- Phishing social-engineering analysis
- Indicator of Compromise (IOC) extraction
- MITRE ATT&CK mapping
- Incident-response recommendations
- Detection-rule ideas
- A final analysis report

## Disclaimer

This repository is for educational and defensive-security purposes only.

The email is analyzed from an available raw EML file and text copy. No attachment
was available, downloaded, executed, or analyzed. No malware sample was created,
modified, distributed, or executed as part of this project.

This project must not be used for unauthorized testing, fraud, harassment, spam, credential theft, or any malicious activity.

## Skills Demonstrated

- Email security analysis
- Phishing investigation
- Email-header analysis
- SPF, DKIM, DMARC, and composite authentication interpretation
- URL and domain analysis
- IOC extraction
- MITRE ATT&CK mapping
- Incident response
- Security documentation

## Tools Used

- Google Admin Toolbox Messageheader
- urlscan.io
- VirusTotal
- GitHub

## Project Structure

```text
analysis/       Detailed phishing-analysis files
response/       Incident-response and detection guidance
sample-email/   Raw phishing-email text sample
screenshots/    Evidence screenshots
reports/        Final analysis report
```

## How to Read This Project

Start with the final report in the `reports/` folder.

Then review the detailed analysis files in the `analysis/` folder, followed by the incident-response playbook and detection rules in the `response/` folder.

## Author

Created as a beginner cybersecurity and SOC-analyst portfolio project.
