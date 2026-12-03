# IOC Extraction and VirusTotal Analysis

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

## VirusTotal Analysis

The following indicators were searched in VirusTotal:

- Sender domain: `atendimento.com.br`
- URL domain: `blog1segmentomydomaine2bra.me`
- Sending IP address: `137.184.34.4`
- Full URL: `https://blog1segmentomydomaine2bra.me/`

### Sender Domain

The sender domain `atendimento.com.br` was searched in VirusTotal.

**Finding:** VirusTotal reported 0/91 security vendor detections for this domain.

### URL Domain

The URL domain `blog1segmentomydomaine2bra.me` was searched in VirusTotal.

**Finding:** VirusTotal reported 0/92 security vendor detections for this domain.

### Sending IP Address

The sending IP address `137.184.34.4` was searched in VirusTotal.

**Finding:** VirusTotal reported 0/92 security vendor detections for this domain.

### Full URL

The full URL `https://blog1segmentomydomaine2bra.me/` was searched in VirusTotal.

**Finding:** VirusTotal reported no current scan data for this domain.

## Analysis

The VirusTotal results should be considered alongside the email-header evidence.
Even if VirusTotal does not currently show detections, the email still contains
multiple phishing indicators:

- Brand impersonation of Banco do Bradesco Livelo
- Suspicious sender domain
- Generic cloud-server sending infrastructure
- Missing DKIM signature
- Failed composite authentication
- Urgency-based social engineering
- External URL that does not appear to be associated with Banco do Bradesco

## Conclusion

The identified indicators should be monitored and blocked where appropriate.
The email should be treated as a high-confidence phishing attempt based on the
combined email-header, URL, and threat-intelligence findings.
