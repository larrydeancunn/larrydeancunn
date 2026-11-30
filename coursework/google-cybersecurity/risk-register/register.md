# Risk register

Reading copy of [risk-register.docx](risk-register.docx), with the course completed scores. The bank is a course scenario. Priority is likelihood times severity.

## Operational environment

The bank is located in a coastal area with low crime rates. Many people and systems handle the bank's data — 100 on-premise employees and 20 remote employees. The customer base of the bank includes 2,000 individual accounts and 200 commercial accounts. The bank's services are marketed by a professional sports team and ten local businesses in the community. There are strict financial regulations that require the bank to secure their data and funds, like having enough cash available each day to meet Federal Reserve requirements.

- **Asset:** The asset at risk of being harmed, damaged, or stolen.
- **Risk(s):** A potential risk to the organization's information systems and data.
- **Description:** A vulnerability that might lead to a security incident.
- **Likelihood:** Score from 1–3 of the chances of a vulnerability being exploited. A 1 means a low likelihood, a 2 means a moderate likelihood, and a 3 means a high likelihood.
- **Severity:** Score from 1–3 of the potential damage the threat would cause to the business. A 1 means a low severity impact, a 2 is a moderate severity impact, and a 3 is a high severity impact.
- **Priority:** How quickly a risk should be addressed to avoid the potential incident. Formula given in the file: Likelihood × Impact Severity = Risk.

## Register rows

| Asset | Risk(s) | Description | Likelihood | Severity | Priority |
| --- | --- | --- | --- | --- | --- |
| Funds | Business email compromise | An employee is tricked into sharing confidential information. | 2 | 2 | 4 |
| Funds | Compromised user database | Customer data is poorly encrypted. | 2 | 3 | 6 |
| Funds | Financial records leak | A database server of backed up data is publicly accessible. | 3 | 3 | 9 |
| Funds | Theft | The bank's safe is left unlocked. | 1 | 3 | 3 |
| Funds | Supply chain disruption | Delivery delays due to natural disasters. | 1 | 2 | 2 |

Notes: Doing business with other companies can raise the risk to data, because it opens more paths for that information to be exposed. Theft still matters, and it is a lower priority because the bank is in an area with a low crime rate.

## Sample risk matrix

|  | Low (1) | Moderate (2) | Catastrophic (3) |
| --- | --- | --- | --- |
| Certain (3) | 3 | 6 | 9 |
| Likely (2) | 2 | 4 | 6 |
| Rare (1) | 1 | 2 | 3 |
