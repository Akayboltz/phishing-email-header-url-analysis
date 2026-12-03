# MITRE ATT&CK Mapping

## Overview

The phishing email impersonates Banco do Bradesco Livelo and uses social
engineering, sender spoofing, and an embedded external link to encourage the
recipient to interact with a potentially malicious destination.

## ATT&CK Mapping

| Tactic | Technique | Technique ID | Evidence |
|---|---|---|---|
| Initial Access | Phishing | T1566 | Email impersonates Banco do Bradesco Livelo to induce user action |
| Initial Access | Spearphishing Link | T1566.002 | Email contains an embedded link to an unrelated external domain |
| Execution | User Execution | T1204 | The recipient must click the embedded link for the attack to progress |
| Execution | User Execution: Malicious Link | T1204.001 | The email encourages the user to click the “Resgatar Agora” button |
| Credential Access | Potential credential harvesting | Potential follow-on activity | The destination page may request banking, card, or account credentials |

## Attack Chain

1. The attacker sends an email impersonating Banco do Bradesco Livelo.
2. The email uses urgency by claiming that 92,990 Livelo points will expire today.
3. The email offers rewards and discounts to make the lure more convincing.
4. The recipient is encouraged to click the “Resgatar Agora” button.
5. The button directs the user to an unrelated external domain.
6. The destination page may attempt credential harvesting or further compromise.

## Why This Mapping Fits

The email does not contain an attachment. Therefore, the primary ATT&CK
technique is **Spearphishing Link (T1566.002)**, not Spearphishing Attachment
(T1566.001).

MITRE defines Spearphishing Link as a phishing email containing a malicious
link intended to gain access to victim systems. [236]

User Execution (T1204) applies because the recipient must interact with the
malicious link for the attack to progress. MITRE includes **Malicious Link**
as a sub-technique of User Execution. [234][238]

## Conclusion

The email should be mapped to the Initial Access tactic and the Phishing
technique, specifically Spearphishing Link (T1566.002). The likely next stage
is user interaction with the malicious link, which may lead to credential
harvesting or further compromise.
