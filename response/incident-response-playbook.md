# Phishing Incident Response Playbook

## Incident Summary

A phishing email impersonating Banco do Bradesco Livelo was identified. The
email uses brand impersonation, urgency, a suspicious sending infrastructure,
and an embedded external link to encourage the recipient to interact with a
potentially malicious destination.

## Incident Classification

| Field | Value |
|---|---|
| Incident type | Phishing email |
| Attack vector | Email with malicious or suspicious link |
| Impersonated brand | Banco do Bradesco Livelo |
| Initial assessment | High-confidence phishing |
| Risk rating | High |
| MITRE ATT&CK technique | Spearphishing Link (T1566.002) |

## Response Objectives

- Prevent users from interacting with the phishing link.
- Identify other recipients of the same campaign.
- Determine whether any user clicked the link or entered credentials.
- Contain the threat by blocking identified indicators.
- Recover affected accounts if compromise is suspected.
- Improve email-security controls to prevent similar attacks.

## 1. Detection and Analysis

### Actions

- Review the complete email headers, sender address, Return-Path, and authentication results.
- Confirm whether the email was received by other users.
- Search mail logs using the sender address, subject, Message-ID, sending IP, and URL domain.
- Determine whether any recipient clicked the embedded link.
- Review web-proxy, DNS, and endpoint logs for activity involving the URL domain.
- Determine whether any user entered credentials or personal information on the destination page.

### Key Indicators

- Sender address: `banco.bradesco@atendimento.com.br`
- Sending IP: `137.184.34.4`
- Sending hostname: `ubuntu-s-1vcpu-1gb-35gb-intel-sfo3-06`
- URL domain: `blog1segmentomydomaine2bra.me`
- Full URL: `https://blog1segmentomydomaine2bra.me/`
- Message-ID: `20230919183549.39DEA3F725@ubuntu-s-1vcpu-1gb-35gb-intel-sfo3-06`

## 2. Containment

### Email Gateway Actions

- Quarantine similar emails across all mailboxes.
- Block the sender address `banco.bradesco@atendimento.com.br`.
- Block the sender domain `atendimento.com.br` if appropriate.
- Block the sending IP address `137.184.34.4`.
- Block the URL domain `blog1segmentomydomaine2bra.me`.
- Block the full URL at the email gateway, web proxy, and DNS filter.

### User Protection Actions

- Notify users not to click the link or enter credentials.
- Remove or quarantine the phishing email from user mailboxes.
- Provide a clear phishing advisory to affected users.

## 3. Eradication

### If a User Clicked the Link

- Determine whether the user entered credentials or personal information.
- Reset the user’s password.
- Revoke active sessions and tokens.
- Review recent account activity for unauthorized access.
- Enable or enforce multi-factor authentication.
- Check the endpoint for suspicious browser activity or downloaded files.

### If a User Entered Credentials

- Immediately reset the affected account password.
- Revoke all active sessions and OAuth application grants.
- Review login history, mailbox rules, forwarding rules, and recent account changes.
- Notify the appropriate fraud, security, or financial team.
- Monitor the account for suspicious activity.

## 4. Recovery

- Confirm that no unauthorized transactions or account changes occurred.
- Restore affected accounts to a secure state.
- Confirm that email-security controls are blocking the identified indicators.
- Continue monitoring the affected user, mailbox, and network traffic.
- Verify that users can access legitimate services safely.

## 5. Post-Incident Activities

- Document the incident timeline, findings, and actions taken.
- Identify whether the phishing campaign reached other users.
- Review email-security policies and detection rules.
- Improve user-awareness training and phishing simulations.
- Test the phishing-reporting workflow.
- Review whether SPF, DKIM, and DMARC policies can be strengthened.

## Reporting

Report the phishing incident through the organization’s internal security or
IT-security process. If applicable, report the phishing domain, URL, and sender
infrastructure to the appropriate abuse or threat-intelligence channel.

CISA recommends promptly reporting phishing incidents and provides guidance for
responding to phishing-related credential compromise and malware execution. [242][252]

## Conclusion

The immediate priority is to prevent further user interaction with the phishing
link, block the identified indicators, identify other recipients, and determine
whether any user was compromised.
