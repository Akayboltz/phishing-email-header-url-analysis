# Phishing Investigation Report: Banco do Bradesco Livelo Spoofing

## 1. Executive Summary
An inbound phishing email impersonating **Banco do Bradesco Livelo** was analyzed using **Google Admin Toolbox Messageheader** and raw SMTP header inspection. The investigation confirmed that the email is **malicious**, originating from an unauthorized DigitalOcean cloud server (`137[.]184[.]34[.]4`) rather than official bank infrastructure. The attacker utilized display-name spoofing, domain impersonation (`atendimento[.]com[.]br`), and urgent loyalty-point expiration lures to deceive the recipient.

---

## 2. Email Metadata & Routing Overview

| Header Field | Value |
| :--- | :--- |
| **Message-ID** | `20230919183549.39DEA3F725@ubuntu-s-1vcpu-1gb-35gb-intel-sfo3-06` |
| **Created At (UTC)** | `Tue, 19 Sep 2023 18:35:49 +0000` |
| **Created At (IST)** | `9/20/2023, 12:05:49 AM GMT+5:30` |
| **Received At (IST)** | `9/20/2023, 12:06:45 AM GMT+5:30` (`56 sec` delivery delay) |
| **From (Visible)** | `BANCO DO BRADESCO LIVELO <banco.bradesco@atendimento[.]com[.]br>` |
| **Return-Path** | `root@ubuntu-s-1vcpu-1gb-35gb-intel-sfo3-06` |
| **To** | `phishing@pot` |
| **Subject** | `CLIENTE PRIME - BRADESCO LIVELO: Seu cartão tem 92.990 pontos LIVELO expirando hoje!` |
| **Originating IP** | `137[.]184[.]34[.]4` |

---

## 3. Technical Analysis & Findings

### A. Sender & Domain Spoofing
* **Display Name Masquerading:** The attacker forged the display name as `BANCO DO BRADESCO LIVELO` to imitate a trusted Brazilian financial institution.
* **Unauthorized Domain (`From` vs. `Return-Path`):** The visible sender address uses `@atendimento[.]com[.]br` (an unrelated Brazilian customer support platform), while the actual envelope sender (`Return-Path`) is `root@ubuntu-s-1vcpu-1gb-35gb-intel-sfo3-06`. Legitimate Bradesco/Livelo communications originate from official domains (`bradesco[.]com[.]br` or `livelo[.]com[.]br`).

### B. Rogue Sending Infrastructure
* **Originating Server:** Both the `Received` headers and `Message-ID` trace the email to IP **`137[.]184[.]34[.]4`** with the hostname `ubuntu-s-1vcpu-1gb-35gb-intel-sfo3-06`.
* **Cloud VPS Indicators:** The naming pattern corresponds to a newly provisioned DigitalOcean Virtual Private Server (1 vCPU, 1GB RAM, San Francisco `sfo3` datacenter) sending mail directly via Postfix under the `root` account—a common hallmark of disposable attacker infrastructure.

### C. Email Authentication & Anti-Spam Telemetry

| Check / Header | Result | Technical Interpretation |
| :--- | :--- | :--- |
| **SPF** | `temperror` (IP Unknown!) | DNS lookup timed out when checking `ubuntu-s-1vcpu-1gb-35gb-intel-sfo3-06` for IP `137[.]184[.]34[.]4`. |
| **DKIM** | `none` | No cryptographic signature was present (`header.d=none`) to verify message authenticity. |
| **DMARC** | `temperror` | Domain alignment failed (`compauth=fail reason=001`). |
| **Microsoft SCL / BCL** | `SCL: 5` / `BCL: 9` | Exchange Online Protection flagged the message as Spam (`SCL: 5`) with a high Bulk Complaint Level (`BCL: 9`), though it reached the inbox (`dest:I`) due to `OFR:TrustedSenderList` on the `phishing@pot` honeypot. |

### D. Social Engineering & Payload Encoding
* **False Urgency:** The Portuguese subject line translates to *"PRIME CLIENT - BRADESCO LIVELO: Your card has 92,990 LIVELO points expiring today!"*, pressuring the target into acting immediately to prevent financial loss.
* **Obfuscation:** The email body uses `Content-Transfer-Encoding: base64` with `text/html` to conceal embedded phishing links from basic keyword scanners.

---

## 4. Indicators of Compromise (IoCs)

| Type | Indicator (Defanged) | Context |
| :--- | :--- | :--- |
| **IPv4 Address** | `137[.]184[.]34[.]4` | Originating DigitalOcean VPS IP (`X-Sender-IP`) |
| **Hostname** | `ubuntu-s-1vcpu-1gb-35gb-intel-sfo3-06` | Rogue Postfix mail server hostname |
| **Email Address** | `banco.bradesco@atendimento[.]com[.]br` | Spoofed `From` address |
| **Envelope Sender** | `root@ubuntu-s-1vcpu-1gb-35gb-intel-sfo3-06` | Actual `Return-Path` address |
| **Message-ID** | `20230919183549.39DEA3F725@ubuntu-s-1vcpu-1gb-35gb-intel-sfo3-06` | Unique message identifier for mail-log sweeps |

---

## 5. MITRE ATT&CK Mapping
* **Tactic:** Initial Access (`TA0001`)
* **Technique:** Phishing (`T1566`)
* **Sub-Technique:** Spearphishing Link (`T1566.002`)

---

## 6. Verdict & Remediation Actions
* **Final Verdict:** **Malicious — Credential / Loyalty Point Phishing**
* **Recommended SOC Response:**
  1. **Block Infrastructure:** Add `137[.]184[.]34[.]4` to firewall and Secure Email Gateway (SEG) blocklists.
  2. **Block Sender:** Block `banco.bradesco@atendimento[.]com[.]br` and quarantine inbound messages matching the `Message-ID` or subject line across all corporate mailboxes.
  3. **Payload Analysis:** Decode the Base64 HTML body in an isolated sandbox to extract destination URLs, detonate them in URLScan.io/VirusTotal, and block malicious domains at the web proxy.
