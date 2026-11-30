# Detection playbook template

Skeleton for a home-lab detection. Replace every bracketed prompt. A completed course example for phishing triage is in [coursework/google-cybersecurity/phishing-incident-response-playbook/](../coursework/google-cybersecurity/phishing-incident-response-playbook/).

## Title

[Detection name]

## Trigger

[The alert, threshold, or report that starts this playbook. Include the severity that should open a ticket.]

## Data sources

- [Log or telemetry source, for example a lab label such as `source-sentinel-lab`, `source-splunk-lab`, `source-suricata-lab`, or `source-defender-lab`]
- [The fields the analyst needs: user, host, src/dst, process, hash]

## Triage steps

Work in order. Stop and escalate when a step says to.

1. [Confirm the alert fields and the time window.]
2. [Check whether the activity matches an approved change, scan, or test.]
3. [Gather the related events from the data sources above.]
4. [Decide: close as benign, keep investigating, or escalate.]

## Escalation

| Condition | Escalate to | Time target |
| --- | --- | --- |
| [What you saw] | [Role] | [For example, immediately, or within the ticket SLA] |

Record the reason for escalation in the ticket before handing it off.

## MITRE ATT&CK mapping

| Tactic | Technique | ID | What this detection looks for |
| --- | --- | --- | --- |
| [Tactic] | [Technique name] | [Txxxx] | [The behavior, not a procedure] |
