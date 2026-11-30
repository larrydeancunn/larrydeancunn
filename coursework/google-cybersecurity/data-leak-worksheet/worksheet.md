# Data leak worksheet

Reading copy of [data-leak-worksheet.docx](data-leak-worksheet.docx). Wording follows that file.

## Incident summary

A sales manager shared access to a folder of internal-only documents with their team during a meeting. The folder contained files associated with a new product that has not been publicly announced. It also included customer analytics and promotional materials. After the meeting, the manager did not revoke access to the internal folder, but warned the team to wait for approval before sharing the promotional materials with others.

During a video call with a business partner, a member of the sales team forgot the warning from their manager. The sales representative intended to share a link to the promotional materials so that the business partner could circulate the materials to their customers. However, the sales representative accidentally shared a link to the internal folder instead. Later, the business partner posted the link on their company's social media page assuming that it was the promotional materials.

## Security plan snapshot

The NIST Cybersecurity Framework (CSF) uses a hierarchical, tree-like structure to organize information. From left to right, it describes a broad security function, then becomes more specific as it branches out to a category, subcategory, and individual security controls.

In this example, the implemented controls that are used by the manufacturer to protect against data leaks are defined in NIST SP 800-53 — a set of guidelines for securing the privacy of information systems.

| Function | Category | Subcategory | Reference(s) |
| --- | --- | --- | --- |
| Protect | PR.DS: Data security | PR.DS-5: Protections against data leaks | NIST SP 800-53: AC-6 |

## NIST SP 800-53: AC-6

NIST developed SP 800-53 to provide businesses with a customizable information privacy plan. In the category of access controls, SP 800-53 lists least privilege sixth, i.e. AC-6.

| | |
| --- | --- |
| Control | Least privilege |
| Control text | Only the minimal access and authorization required to complete a task or function should be provided to users. |
| Discussion | Processes, user accounts, and roles should be enforced as necessary to achieve least privilege. The intention is to prevent a user from operating at privilege levels higher than what is necessary to accomplish business objectives. |
| Control enhancements | Restrict access to sensitive resources based on user role. Automatically revoke access to information after a period of time. Keep activity logs of provisioned user accounts. Regularly audit user privileges. |

## Analysis

| Row | Answer |
| --- | --- |
| Issue(s) | Access to the internal folder was not limited to the sales team and the manager. The business partner should not have been able to share the material on social media. |
| Review | NIST SP 800-53 AC-6 addresses how an organization can protect data privacy by implementing least privilege, and it suggests enhancements that make least privilege more effective. |
| Recommendation(s) | Restrict access to sensitive resources based on user role. Regularly audit user privileges. |
| Justification | Data leaks can be limited if links to internal files are restricted to employees. Regular audits of access to team files, by managers and security teams, would also limit how widely sensitive information is exposed. |
