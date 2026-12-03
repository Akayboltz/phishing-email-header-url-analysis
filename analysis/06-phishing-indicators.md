# Phishing Indicators Analysis

## Overview

The email impersonates Banco do Bradesco Livelo and uses urgency, a financial
reward, suspicious sender infrastructure, and an external link to encourage the
recipient to click a potentially malicious URL.

## Phishing Indicators

| Indicator | Evidence | Risk |
|---|---|---|
| Brand impersonation | The email claims to be from Banco do Bradesco Livelo | Critical |
| Suspicious sender domain | `atendimento.com.br` does not appear to be an official Banco do Bradesco domain | High |
| Generic cloud-server hostname | `ubuntu-s-1vcpu-1gb-35gb-intel-sfo3-06` | High |
| Root-account sender | `root@ubuntu-s-1vcpu-1gb-35gb-intel-sfo3-06` | High |
| Missing DKIM signature | `dkim=none` | High |
| SPF temporary error | `spf=temperror` | Medium |
| DMARC temporary error | `dmarc=temperror` | Medium |
| Composite authentication failure | `compauth=fail reason=001` | High |
| Urgency | The email claims that 92,990 Livelo points expire “today” | High |
| Financial incentive | The email offers points, discounts, and rewards | High |
| Mismatched link destination | The link directs to `blog1segmentomydomaine2bra.me` | Critical |
| High bulk-complaint level | `BCL: 9` | Medium |
| Elevated spam score | `SCL: 5` | Medium |
| HTML-based email | The email uses Base64-encoded HTML content | Medium |

## Social-Engineering Techniques

### Brand Impersonation

The attacker uses the display name:

```text
BANCO DO BRADESCO LIVELO
```

This is intended to make the recipient believe the email is from a trusted
Brazilian financial institution.

### Urgency

The subject line claims that the recipient’s Livelo points are expiring today.
This creates time pressure and encourages the recipient to act without carefully
verifying the email.

### Financial Incentive

The email mentions 92,990 Livelo points, discounts of up to 35%, and rewards.
This makes the message more attractive and increases the likelihood that the
recipient will click the embedded link.

### Call to Action

The email includes a button labeled:

```text
Resgatar Agora
```

This means:

```text
Redeem Now
```

The button directs the user to an external domain rather than an official Banco
do Bradesco or Livelo domain.

## CISA Phishing Indicators

This email matches several common phishing indicators identified by CISA:

- A suspicious sender address that imitates a legitimate business
- A spoofed hyperlink leading to a different domain
- A false sense of urgency
- A message designed to persuade the user to interact with a malicious link

CISA identifies suspicious sender addresses, spoofed hyperlinks, generic
greetings, and false urgency as common phishing indicators. [225][226][231]

## Conclusion

The email contains multiple high-confidence phishing indicators. The strongest
indicators are brand impersonation, mismatched sender infrastructure, failed
composite authentication, urgency, and an external link that does not appear to
be associated with Banco do Bradesco.

The email should be classified as a high-confidence phishing attempt.
