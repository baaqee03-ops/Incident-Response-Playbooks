
# Compromised Account Response Playbook

## MITRE ATT&CK

- T1078 - Valid Accounts
- T1110 - Brute Force

## Severity

High or Critical based on account privileges.

## Detection Sources

- Microsoft Entra ID
- Okta
- Active Directory
- Microsoft Sentinel
- Microsoft Defender XDR

## Investigation

- Review successful and failed authentication.
- Identify unfamiliar IP addresses and devices.
- Review MFA activity and authentication methods.
- Investigate unusual geographic login activity.
- Review account privileges and group membership.
- Review mailbox forwarding and inbox rules.
- Investigate unauthorized application consent.

## Containment

- Disable or restrict confirmed compromised accounts.
- Revoke active sessions and refresh tokens.
- Reset credentials through an authorized process.
- Block confirmed malicious indicators.
- Escalate compromised privileged accounts.

## Eradication

- Remove unauthorized authentication methods.
- Review and remove malicious application consent.
- Remove unauthorized mailbox rules.
- Review affected endpoints for malware.

## Recovery

- Verify user identity before restoring access.
- Re-register approved MFA methods when necessary.
- Restore appropriate access permissions.
- Monitor authentication activity.

## Closure

- Document root cause and affected resources.
- Update identity security controls.
- Review conditional access and MFA policies.
