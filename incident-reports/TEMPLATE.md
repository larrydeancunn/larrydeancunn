# Incident report template

Skeleton for a home-lab or coursework incident write-up. Replace every bracketed prompt. Leave sections blank until there is a source to cite. A completed course example is in [coursework/google-cybersecurity/incident-final-report/](../coursework/google-cybersecurity/incident-final-report/).

## Summary

[One short paragraph: what happened, when it was detected, current status, and who is affected.]

## Timeline

All times in UTC unless noted.

| Time (UTC) | Event | Source |
| --- | --- | --- |
| [YYYY-MM-DDThh:mmZ] | [What was observed] | [Log, alert, or ticket] |

## Scope

- Systems: [Hosts, applications, accounts]
- Data: [What data was accessible or taken, if known]
- Users: [Accounts involved]
- Time window: [First evidence through containment]
- Out of scope: [What was checked and ruled out]

## Indicators of compromise

| Type | Value | Where seen | Notes |
| --- | --- | --- | --- |
| [IP, domain, hash, email, URL, account] | [value] | [source] | [context] |

## MITRE ATT&CK mapping

| Tactic | Technique | ID | Evidence in this incident |
| --- | --- | --- | --- |
| [Tactic] | [Technique name] | [Txxxx] | [The log line, alert, or artifact that supports the mapping] |

## Containment, eradication, and recovery

### Containment

[Actions that stopped the activity from spreading, and when they happened.]

### Eradication

[How the cause was removed.]

### Recovery

[How service was restored, and what was monitored afterward.]

## Lessons learned

- What worked: [...]
- What to change: [...]
- Owners and follow-up: [...]
