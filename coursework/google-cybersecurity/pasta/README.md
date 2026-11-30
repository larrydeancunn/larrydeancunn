# PASTA worksheet, attack tree, and data-flow diagram

The worksheet walks the seven PASTA stages for a sneaker-company application. The completed notes say members can create profiles in the app or through external accounts, the app processes payments, and it should meet PCI DSS. Technical scope stays on API, PKI, AES, SHA-256, and SQL, with APIs ranked first because they carry sensitive data among customers, partners, and employees and widen the attack surface. Threats named are injection and session hijacking; vulnerabilities named are missing prepared statements and a broken API token; controls named are SHA-256, incident response procedures, password policy, and least privilege.

The attack-tree slide is labeled as a sample. It shows user data reached by SQL injection (lack of prepared statements) or by session hijacking (weak login credentials), and it notes that a real tree for an application like this would be larger. The data-flow slide is one process: a user searches for sneakers, a product-search process runs, and a database returns current inventory listings. Its note says a full application diagram would be more complex.

Skills and frameworks: PASTA stage structure, a sample attack tree, and a one-process data-flow diagram. The sneaker company is a course scenario.

Completed as part of the Google Cybersecurity Professional Certificate (Coursera).

- [pasta-worksheet.docx](pasta-worksheet.docx)
- [pasta-attack-tree.pptx](pasta-attack-tree.pptx)
- [pasta-data-flow-diagram.pptx](pasta-data-flow-diagram.pptx)
- Reading copy: [worksheet.md](worksheet.md)
