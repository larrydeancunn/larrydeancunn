# PASTA worksheet, attack tree, and data-flow diagram

The worksheet is the seven PASTA stages laid out for a sneaker-company application: business and security objectives, technical scope, application decomposition, threat analysis, vulnerability analysis, attack modeling, and risk analysis. The scope row names API, PKI, AES, SHA-256, and SQL as technologies to prioritize, and the prompt asks for internal and external threats, places vulnerabilities might sit (code, database, network), and four security controls. Those response lines are still the prompts. They do not contain filled notes.

The attack-tree slide is labeled as a sample. It shows user data reached by SQL injection (lack of prepared statements) or by session hijacking (weak login credentials), and it notes that a real tree for an application like this would be larger. The data-flow slide is one process: a user searches for sneakers, a product-search process runs, and a database returns current inventory listings. Its note says a full application diagram would be more complex.

Skills and frameworks: PASTA stage structure, a sample attack tree, and a one-process data-flow diagram. The sneaker company is a course scenario.

Completed as part of the Google Cybersecurity Professional Certificate (Coursera).

- [pasta-worksheet.docx](pasta-worksheet.docx)
- [pasta-attack-tree.pptx](pasta-attack-tree.pptx)
- [pasta-data-flow-diagram.pptx](pasta-data-flow-diagram.pptx)
- Reading copy: [worksheet.md](worksheet.md)
