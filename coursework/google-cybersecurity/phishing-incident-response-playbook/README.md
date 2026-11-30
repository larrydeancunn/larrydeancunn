# Phishing incident response playbook

Version 1.0 of a playbook whose purpose is to help level-one SOC analysts respond to a phishing alert in order. Step 1 is receiving the ticket. Step 2 is evaluating severity (low: no escalation; medium: may escalate; high: escalate immediately), receiver and sender email and IP, subject, body, and any attachments or links, with a note not to open those except in an authorized isolated environment. Step 3 branches: if there are no links or attachments, close the ticket; if there are, check reputation (the playbook names VirusTotal and file hashes) and either close as not malicious or escalate to a level-two analyst with the ticket status set to Escalated. A flowchart in the document follows the same steps from Start to End.

Skills and frameworks: level-one alert triage, severity-based escalation, and a close-or-escalate decision for phishing mail. This is a course playbook, not an employer's procedure.

Completed as part of the Google Cybersecurity Professional Certificate (Coursera).

- Original: [phishing-incident-response-playbook.docx](phishing-incident-response-playbook.docx)
- Reading copy: [playbook.md](playbook.md)
