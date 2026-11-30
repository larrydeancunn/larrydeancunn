# SOC lab ticket format

Mock ticket format for home-lab SOC practice. The three files in [examples/](examples/) are filled samples of this format. They are examples, not real incidents. Names, addresses, and indicators in those tickets are placeholders.

## Severity

| Priority | Use when | Example acknowledge target | Escalation |
| --- | --- | --- | --- |
| P1 | Suspected active impact that needs a person now | 15 minutes | Page the on-call senior when the ticket is opened |
| P2 | Suspicious activity with a plausible path to account, host, or data impact | 1 hour | Shift lead inside the hour |
| P3 | Suspicious activity with a limited blast radius | 4 hours | Stay on the shift queue; raise the priority if the scope grows |
| P4 | Record-only or expected activity | Next business day | No page |

These targets belong to this mock format. They are not an employer's SLA.

## Required fields

- Ticket ID and a status (`Open`, `Escalated`, `Closed`)
- Severity (P1–P4) and the SLA row it uses
- MITRE ATT&CK technique ID and name
- Source label: `source-sentinel-lab`, `source-splunk-lab`, `source-suricata-lab`, or `source-defender-lab`
- Opened time (UTC)
- Short summary
- Observables used to triage
- Escalation note: who would be called, and why
- Disposition

## Example tickets

- [EXAMPLE-SOC-001 Impossible travel sign-in (T1078)](examples/EXAMPLE-SOC-001-impossible-travel-t1078.md)
- [EXAMPLE-SOC-002 Suspicious encoded PowerShell (T1059.001)](examples/EXAMPLE-SOC-002-encoded-powershell-t1059-001.md)
- [EXAMPLE-SOC-003 Failed-then-successful SSH brute force (T1110)](examples/EXAMPLE-SOC-003-ssh-brute-force-t1110.md)
