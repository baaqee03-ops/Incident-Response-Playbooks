
# Phishing Incident Response Playbook

## MITRE ATT&CK

- T1566 - Phishing

## Severity

Medium to High, depending on impact.

## Detection Sources

- Mimecast
- Microsoft Defender for Office 365
- User-reported phishing
- Microsoft Sentinel

## Investigation

- Collect the original email and headers.
- Review sender and return-path addresses.
- Extract suspicious URLs and attachments.
- Check SPF, DKIM, and DMARC results.
- Identify additional recipients.
- Determine whether users clicked links.
- Investigate possible credential compromise.

## Containment

- Quarantine malicious emails.
- Block confirmed malicious domains and URLs.
- Remove related messages from affected mailboxes.
- Isolate affected endpoints when necessary.
- Escalate confirmed credential compromise.

## Eradication

- Remove confirmed malicious files.
- Reset compromised credentials.
- Revoke active sessions.
- Remove unauthorized mailbox rules.

## Recovery

- Validate account and endpoint security.
- Restore legitimate access.
- Monitor for further suspicious activity.

## Closure

- Document findings and incident timeline.
- Record indicators of compromise.
- Update email detection controls.
- Provide user awareness recommendations.
