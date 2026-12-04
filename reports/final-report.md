# Final Phishing Analysis Report

## Incident Title

Phishing Email Impersonating Banco do Bradesco Livelo

## Executive Summary

A phishing email impersonating Banco do Bradesco Livelo was analyzed from a
defensive-security and SOC-analyst perspective.

The email claims that the recipient has 92,990 Livelo points expiring today and
encourages the recipient to click a button labeled “Resgatar Agora,” meaning
“Redeem Now.” The email uses urgency, a financial incentive, and brand
impersonation to persuade the recipient to interact with an external link.

The email originated from a suspicious cloud-hosted server and was not properly
authenticated. The embedded link directed the recipient to an unrelated domain,
`blog1segmentomydomaine2bra.me`, rather than an official Banco do Bradesco or
Livelo domain.

Based on the available evidence, the email is assessed as a high-confidence
phishing attempt.

## Incident Details

| Field | Value |
|---|---|
| Incident type | Phishing email |
| Impersonated brand | Banco do Bradesco Livelo |
| Sender address | banco.bradesco@atendimento.com.br |
| Return-Path | root@ubuntu-s-1vcpu-1gb-35gb-intel-sfo3-06 |
| Sending IP | 137.184.34.4 |
| Recipient | phishing@pot |
| Subject | CLIENTE PRIME - BRADESCO LIVELO: Seu cartão tem 92.990 pontos LIVELO expirando hoje! |
| Date received | Tue, 19 Sep 2023 18:36:46 UTC |
| Embedded URL | https://blog1segmentomydomaine2bra.me/ |
| Risk rating | High |

## Key Findings

### Sender and Domain Analysis

The email claims to be from Banco do Bradesco Livelo, but the sender address uses
the domain `atendimento.com.br`, which does not appear to be an official Banco do
Bradesco domain.

The Return-Path uses a root account on a generic cloud-hosted Ubuntu server:

```text
root@ubuntu-s-1vcpu-1gb-35gb-intel-sfo3-06
```

This mismatch between the visible sender identity and the actual sending
infrastructure is a strong phishing indicator.

### Email Authentication Analysis

| Control | Result | Assessment |
|---|---|---|
| SPF | TempError | SPF evaluation could not complete due to a DNS timeout |
| DKIM | None | The message was not signed with DKIM |
| DMARC | TempError | DMARC evaluation could not complete due to a DNS issue |
| Composite Authentication | Fail, reason 001 | Microsoft’s composite authentication check failed |
| Sender ID Result | NONE | Sender ID validation did not produce a pass result |

The absence of a DKIM signature, the temporary SPF and DMARC errors, and the
failed composite authentication indicate that the message was not properly
authenticated.

### Sending Infrastructure Analysis

The email was sent from IP address `137.184.34.4` using a generic cloud-hosted
server with the hostname:

```text
ubuntu-s-1vcpu-1gb-35gb-intel-sfo3-06
```

The hostname pattern is consistent with a cloud virtual private server rather
than a legitimate banking email infrastructure.

The email was sent using Postfix from the root account, which is unusual for a
legitimate business email environment.

### URL Analysis

The email contains an embedded link to:

```text
[https://blog1segmentomydomaine2bra.me/](https://blog1segmentomydomaine2bra.me/)
```

This domain does not appear to be associated with Banco do Bradesco or Livelo.
The mismatch between the claimed brand and the actual link destination is a
major phishing indicator.

The URL was submitted to urlscan.io for safe analysis. urlscan.io returned a DNS
error because the domain could not be resolved to a valid IPv4 or IPv6 address.

This indicates that the phishing infrastructure may no longer be active, the
domain may have expired, or its DNS records may have been removed.

However, the URL remains suspicious because it was embedded in an email
impersonating Banco do Bradesco Livelo.

### Social-Engineering Analysis

The email uses several social-engineering techniques:

| Technique | Evidence |
|---|---|
| Brand impersonation | The email claims to be from Banco do Bradesco Livelo |
| Urgency | The email claims that 92,990 Livelo points expire today |
| Financial incentive | The email offers points, discounts, and rewards |
| Call to action | The email encourages the recipient to click “Resgatar Agora” |
| HTML-based lure | The email uses Base64-encoded HTML content |

## Indicators of Compromise

| IOC Type | Value | Recommended Action |
|---|---|---|
| Sender domain | atendimento.com.br | Investigate and monitor |
| Sending IP | 137.184.34.4 | Block or investigate |
| Sending hostname | ubuntu-s-1vcpu-1gb-35gb-intel-sfo3-06 | Investigate |
| URL domain | blog1segmentomydomaine2bra.me | Block at DNS, proxy, and email gateway |
| Full URL | https://blog1segmentomydomaine2bra.me/ | Block and monitor |
| Email subject | CLIENTE PRIME - BRADESCO LIVELO: Seu cartão tem 92.990 pontos LIVELO expirando hoje! | Monitor for similar campaigns |
| Message-ID | 20230919183549.39DEA3F725@ubuntu-s-1vcpu-1gb-35gb-intel-sfo3-06 | Search mail logs |

## MITRE ATT&CK Mapping

| Tactic | Technique | Technique ID | Evidence |
|---|---|---|---|
| Initial Access | Phishing | T1566 | Email impersonates Banco do Bradesco Livelo |
| Initial Access | Spearphishing Link | T1566.002 | Email contains an embedded link to an unrelated external domain |
| Execution | User Execution | T1204 | The recipient must click the embedded link for the attack to progress |
| Execution | User Execution: Malicious Link | T1204.001 | The email encourages the user to click the “Resgatar Agora” button |

## Risk Assessment

| Category | Rating |
|---|---|
| Likelihood | High |
| Impact | High |
| Overall risk | High |

## Recommended Response Actions

1. Quarantine similar emails across the email environment.
2. Block the sender address `banco.bradesco@atendimento.com.br`.
3. Block the sending IP address `137.184.34.4`.
4. Block the URL domain `blog1segmentomydomaine2bra.me`.
5. Block the full URL at the email gateway, web proxy, and DNS filter.
6. Search mail logs for other recipients using the sender address, subject, Message-ID, and URL domain.
7. Determine whether any recipient clicked the link or entered credentials.
8. Reset credentials and revoke sessions if exposure is suspected.
9. Enable or enforce multi-factor authentication.
10. Provide phishing-awareness guidance to users.

## Evidence Limitations

The original email was available in `.eml` format, but no attachment was
available, downloaded, executed, or analyzed.

The embedded URL could not be resolved by urlscan.io. Therefore, it was not
possible to confirm the final destination page, identify the hosting IP address,
or determine whether the page requested credentials.

The analysis is based on the available raw email headers, authentication results,
Base64-encoded HTML email body, and threat-intelligence checks.

## Conclusion

The email should be classified as a high-confidence phishing attempt impersonating
Banco do Bradesco Livelo.

The email uses brand impersonation, urgency, a financial incentive, suspicious
sending infrastructure, failed authentication, and an external link to encourage
the recipient to interact with a potentially malicious destination.

The recommended response is to quarantine similar messages, block the identified
indicators, search for other recipients, and determine whether any user was
compromised.
