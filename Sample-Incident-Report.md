
# Simulated Incident Report

## Incident Information

- Incident ID: IR-LAB-001
- Incident Type: Credential Phishing
- Severity: High
- Status: Closed
- Environment: Simulated SOC Exercise

## Executive Summary

A simulated phishing email directed a test user
to a fraudulent authentication page.

The scenario involved suspicious sign-in activity
following the user submitting test credentials.

## Affected Assets

- User: analyst@example.test
- Device: LAB-WIN11-01
- Source IP: 203.0.113.25
- Suspicious Domain: login.example.test

## MITRE ATT&CK Mapping

- T1566.002 - Spearphishing Link
- T1078 - Valid Accounts

## Simulated Incident Timeline

| Time (UTC) | Event |
|---|---|
| 09:00 | Phishing email received |
| 09:10 | User reports suspicious email |
| 09:20 | Suspicious authentication identified |
| 09:30 | Account containment initiated |
| 10:00 | Investigation completed |
| 11:00 | Account restored and monitored |

## Simulated Response Actions

- Quarantined the phishing email.
- Revoked affected account sessions.
- Reset compromised test credentials.
- Reviewed MFA configuration.
- Investigated endpoint activity.
- Reviewed related authentication events.

## Root Cause

The simulated user submitted credentials to
a fraudulent authentication page.

## Recommendations

- Improve phishing detection controls.
- Implement phishing-resistant MFA.
- Review conditional access policies.
- Strengthen security awareness training.

## Conclusion

This fictional exercise demonstrates incident
triage, investigation, containment, recovery,
and professional incident documentation.

No real organization, user, or security
incident is represented.
