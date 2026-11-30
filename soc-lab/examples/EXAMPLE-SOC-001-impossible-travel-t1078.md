# EXAMPLE-SOC-001 — Impossible travel sign-in

**Example ticket. Not a real incident.** Every value below is a placeholder for the mock SOC format.

| Field | Value |
| --- | --- |
| Status | Open |
| Severity | P2 |
| SLA | Acknowledge within 1 hour. Shift lead inside the hour if the second sign-in is not recognized. |
| MITRE ATT&CK | T1078 Valid Accounts (tactic: Defense Evasion, Persistence, Privilege Escalation, Initial Access) |
| Source | `source-sentinel-lab` |
| Opened | 2026-01-15T14:02:00Z |

## Summary

Example user `alex.example` has two successful sign-ins 40 minutes apart from locations that cannot be reached in that time. The ticket exists to show how an impossible-travel alert is recorded.

## Observables (placeholders)

- Account: `alex.example`
- Sign-in A: 2026-01-15T13:20:00Z, documented example region "Lab City A"
- Sign-in B: 2026-01-15T14:00:00Z, documented example region "Lab City B"
- Source IP A: `203.0.113.10` (TEST-NET-3, documentation range)
- Source IP B: `203.0.113.44` (TEST-NET-3, documentation range)

## Escalation

P2 path: contact the shift lead within the hour with both sign-in records. Page as P1 only if a later example step shows mailbox, file, or admin-role activity the account owner does not recognize. This sample stops at the open ticket.

## Disposition

Open. Example only. No containment action is implied.
