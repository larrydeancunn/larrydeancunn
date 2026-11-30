# PASTA materials

Reading copy of the worksheet answers and of the text on the two slides. The sneaker company is a course scenario.

## Worksheet stages

| Stage | Completed notes |
| --- | --- |
| I. Define business and security objectives | Users can create member profiles in the app or by connecting external accounts. The app must process financial transactions. The app should comply with PCI DSS. |
| II. Define the technical scope | Technologies: API, PKI, AES, SHA-256, and SQL. APIs are prioritized because they move data among customers, partners, and employees and carry a lot of sensitive data while connecting those users and systems. Which APIs are in use still has to be considered before one technology is ranked above another. The larger attack surface makes them easier to expose. |
| III. Decompose application | Sample data flow diagram |
| IV. Threat analysis | Injection. Session hijacking. |
| V. Vulnerability analysis | Lack of prepared statements. Broken API token. |
| VI. Attack modeling | Sample attack tree diagram |
| VII. Risk analysis and impact | SHA-256, incident response procedures, password policy, and least privilege. |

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
