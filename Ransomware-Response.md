
# Ransomware Incident Response Playbook

## MITRE ATT&CK

- T1486 - Data Encrypted for Impact
- T1490 - Inhibit System Recovery

## Severity

Critical when ransomware is confirmed.

## Detection Sources

- CrowdStrike Falcon
- Microsoft Defender XDR
- Microsoft Sentinel
- User reports

## Investigation

- Identify affected endpoints and servers.
- Review EDR alerts and process trees.
- Collect and preserve available evidence.
- Identify suspicious processes and file changes.
- Determine the scope of affected systems.
- Assess possible data exfiltration.
- Review potential initial access methods.

## Containment

- Isolate affected systems from the network.
- Escalate to incident response leadership.
- Protect unaffected backup infrastructure.
- Restrict compromised accounts.
- Coordinate with infrastructure and business teams.

## Eradication

- Identify and remove malicious persistence.
- Rebuild affected systems when required.
- Remediate exploited vulnerabilities.
- Rotate compromised credentials.

## Recovery

- Verify backup integrity.
- Restore systems from known-clean backups.
- Validate security controls before reconnection.
- Monitor restored systems for suspicious activity.

## Closure

- Complete root cause analysis.
- Document business impact.
- Record corrective actions.
- Update ransomware detection and response controls.
