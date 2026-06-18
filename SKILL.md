---
name: fintech-soc-incident-response
description: Build SOC detections, alert triage, incident response playbooks, and postmortems for fintech systems. Use when Codex needs to plan detection logic, Sigma-style rules, MITRE ATT&CK mapping, payment fraud alerts, account takeover response, secret leak response, or audit-ready incident evidence.
---

# Fintech SOC Incident Response

## Purpose

Use this skill to detect, triage, contain, and learn from fintech security and fraud incidents.

## Detection Areas

- Account takeover indicators.
- Impossible travel or device change with risky transaction.
- OTP/MFA abuse.
- Beneficiary or payout destination changes.
- Refund, chargeback, or payout anomalies.
- Admin/support privilege misuse.
- API token abuse.
- Webhook replay or signature failures.
- Secret leak and suspicious key use.
- Cloud IAM anomalies.
- Data export and unusual query patterns.

## Playbook Output

Use:

`incident type | detection | triage steps | containment | eradication | recovery | evidence | communications | postmortem`

## Detection Output

Use:

`signal | log source | logic | severity | false positives | response action | owner`

## Rules

- Preserve evidence before destructive cleanup.
- Separate fraud operations from security incident handling where needed, but coordinate impact.
- Map detections to MITRE ATT&CK/Sigma only when useful.
- Route compliance artifacts to `$fintech-compliance-evidence`.
