# EXAMPLE-SOC-002 — Suspicious encoded PowerShell

**Example ticket. Not a real incident.** Every value below is a placeholder for the mock SOC format. The command line is not a real payload.

| Field | Value |
| --- | --- |
| Status | Open |
| Severity | P1 |
| SLA | Acknowledge within 15 minutes. Page the on-call senior when the ticket is opened. |
| MITRE ATT&CK | T1059.001 Command and Scripting Interpreter: PowerShell (tactic: Execution) |
| Source | `source-defender-lab` |
| Opened | 2026-01-15T16:11:00Z |

## Summary

Example host `WIN-LAB-01` ran `powershell.exe` with `-EncodedCommand` and a non-decoded placeholder string. The ticket shows how an encoded-command alert is recorded before anyone decodes it.

## Observables (placeholders)

- Host: `WIN-LAB-01`
- User: `jordan.example`
- Process: `powershell.exe`
- Command line shape: `powershell.exe -EncodedCommand <base64-placeholder>`
- Parent process: `explorer.exe` (example only)

## Escalation

P1 path: page the on-call senior on open. The sample does not include a decoded script, a binary, or a containment step. Decoding, if it were a real lab alert, would stay inside an approved isolated environment and would be written back on this ticket.

## Disposition

Open. Example only.
