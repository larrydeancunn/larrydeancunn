# PASTA materials

Reading copy of the worksheet and of the text on the two slides. The stage rows are the prompts printed in the worksheet.

## Worksheet stages

| Stage | Prompt in the file (sneaker company) |
| --- | --- |
| I. Define business and security objectives | Make 2–3 notes of specific business requirements that will be analyzed. Will the app process transactions? Does it do a lot of back-end processing? Are there industry regulations that need to be considered? |
| II. Define the technical scope | Technologies listed: API, PKI, AES, SHA-256, SQL. Write 2–3 sentences (40–60 words) that describe why you choose to prioritize that technology over the others. |
| III. Decompose application | Sample data flow diagram |
| IV. Threat analysis | List 2 types of threats in the PASTA worksheet that are risks to the information being handled by the application. What are the internal threats? What are the external threats? |
| V. Vulnerability analysis | List 2 vulnerabilities in the PASTA worksheet that could be exploited. Could there be things wrong with the codebase? Could there be weaknesses in the database? Could there be flaws in the network? |
| VI. Attack modeling | Sample attack tree diagram |
| VII. Risk analysis and impact | List 4 security controls that you've learned about that can reduce risk. |

## Sample attack tree

The slide title is "Sample attack tree." The note says applications like this normally have large, complex attack trees with many branches. The drawn tree:

- User data
  - SQL injection
    - Lack of prepared statements
  - Session hijacking
    - Weak login credentials

## Sample data-flow diagram

The slide title is "Data flow diagram." The note says this diagram represents a single process, and that diagrams for an application like this are normally much more complex.

- User, flow labeled "Searching for sneakers for sale."
- Product search process
- Database, flow labeled "Listings of current inventory."
