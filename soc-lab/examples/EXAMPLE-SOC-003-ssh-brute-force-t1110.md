# EXAMPLE-SOC-003 — Failed-then-successful SSH brute force

**Example ticket. Not a real incident.** Every value below is a placeholder for the mock SOC format.

| Field | Value |
| --- | --- |
| Status | Open |
| Severity | P2 |
| SLA | Acknowledge within 1 hour. Shift lead inside the hour because the example includes a success after repeated failures. |
| MITRE ATT&CK | T1110 Brute Force (tactic: Credential Access) |
| Source | `source-suricata-lab` |
| Opened | 2026-01-15T18:40:00Z |

## Summary

Example host `ssh-lab-01` recorded many failed SSH authentications from one documentation-range address, then one success for account `labuser`. The same pattern is the sort of event that would also be searched under the `source-splunk-lab` label. This ticket uses `source-suricata-lab` as the opening source.

## Observables (placeholders)

- Destination: `ssh-lab-01`, SSH, documentation address `192.0.2.20` (TEST-NET-1)
- Source: `198.51.100.20` (TEST-NET-2)
- Account on the success: `labuser`
- Example counts: 86 failures, then 1 success, between 2026-01-15T18:05:00Z and 2026-01-15T18:36:00Z

## Escalation

P2 path: shift lead within the hour, with the failure count and the successful account. Raise the page to P1 if the account is an admin or service account, or if later example logs show a new key, a new listener, or outbound traffic that the lab baseline does not include. This sample stops at the open ticket.

## Disposition

Open. Example only. No host was isolated.
