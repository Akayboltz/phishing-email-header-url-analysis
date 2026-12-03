# Phishing Detection Rules

## Detection Objective

Detect and block phishing emails impersonating Banco do Bradesco Livelo,
especially messages containing the identified sender, sending infrastructure,
and external URL indicators.

## Email Gateway Detection Rule

### Rule Name

```text
High-Confidence Phishing - Banco do Bradesco Livelo Impersonation
```

### Detection Logic

```text
IF sender_address == "banco.bradesco@atendimento.com.br"
OR sender_domain == "atendimento.com.br"
OR sending_ip == "137.184.34.4"
OR url_domain == "blog1segmentomydomaine2bra.me"
OR full_url == "[https://blog1segmentomydomaine2bra.me/](https://blog1segmentomydomaine2bra.me/)"
THEN classify_as = "high_confidence_phishing"
AND action = "quarantine"
```

### Recommended Action

```text
Quarantine message
Notify security team
Add indicators to blocklist
```

## SIEM Detection Rule

### Use Case

Identify other users who received emails containing the same sender, sending IP,
or URL indicators.

### Splunk Search Logic

```spl
index=email_logs
AND (sender_address="banco.bradesco@atendimento.com.br"
OR sender_domain="atendimento.com.br"
OR sending_ip="137.184.34.4"
OR url_domain="blog1segmentomydomaine2bra.me"
OR full_url="[https://blog1segmentomydomaine2bra.me/](https://blog1segmentomydomaine2bra.me/)")
| stats count BY recipient, sender_address, sender_domain, sending_ip, url_domain
```

Splunk’s `stats` command calculates aggregate statistics such as count, and the
`BY` clause groups results by specified fields. [257][260][261]

### Microsoft 365 Mail Flow Rule Idea

Create a transport rule that checks for the sender domain, sender address, or
URL indicators and applies a quarantine or rejection action.

Microsoft 365 supports mail flow rules, also called transport rules, which can
evaluate message properties and apply actions such as quarantine or rejection. [258][259]

## Manual Triage Checklist

Use this checklist when reviewing similar phishing emails:

- Check whether SPF, DKIM, and DMARC passed.
- Check whether the sender domain matches the claimed brand.
- Check whether the Return-Path matches the From address.
- Check whether the sending IP belongs to a legitimate organization.
- Check whether the email contains urgency or financial incentives.
- Check whether the embedded URL domain matches the claimed organization.
- Check whether the email uses a generic greeting or lacks proper contact details.
- Search mail logs for other recipients.
- Block confirmed IOCs at the email gateway, DNS filter, and web proxy.

CISA identifies suspicious sender addresses and spoofed hyperlinks as common
phishing indicators. [255][256]

## Detection Rule Improvement Ideas

- Alert when the sender domain does not match the claimed brand domain.
- Alert when the Return-Path domain differs from the visible From domain.
- Alert when an email contains urgency keywords such as “expiring today.”
- Alert when an email contains an external URL that does not match the claimed brand.
- Alert when the email has a high spam-confidence score or bulk-complaint level.
- Alert when a user clicks a link associated with a known phishing campaign.

## Conclusion

These detection rules can help identify similar phishing emails, block known
indicators, and identify additional recipients during an active phishing
campaign.
