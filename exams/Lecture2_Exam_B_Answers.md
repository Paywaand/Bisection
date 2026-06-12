# Lecture 2 Exam B — Answer Key

## Section 1: Multiple Choice
1. B
2. B
3. C
4. B
5. C
6. C
7. D
8. B
9. C
10. B

## Section 2: True or False
11. T
12. F (In SOA, services are independent and loosely coupled)
13. F (REST primarily uses JSON, not only XML)
14. T
15. T
16. T
17. T
18. T
19. T
20. F (A Web Service is a more specific concept; API is the broader concept)

## Section 3: Fill in the Blank
21. Service Registry
22. GraphQL
23. PATCH
24. EJB (Enterprise JavaBeans)
25. pom.xml

## Section 4: Short Answer

**26. API and URL:**
An API (Application Programming Interface) is a set of rules and endpoints that allows one software system to communicate with another. Using the restaurant analogy: You (the client) place an order, the Waiter (API) takes the order to the Kitchen (server/database), and returns the food (response). A URL is simply the address — it tells the browser *where* to go (protocol, domain, path). The API is the *logic* behind that address — it processes the HTTP request and returns structured data (JSON/XML). In short: URL = Where, API = How.

**27. Three Types of Maven Repositories:**
1. **Local Repository** — stored on the developer's own computer in the `.m2` folder. Maven checks here first before going online.
2. **Central Repository** — the official online repository managed by Apache Maven. Used when a dependency is not found locally; contains the most popular open-source libraries.
3. **Remote Repository** — a custom company or private server defined inside `pom.xml`. Checked after the Central repository if specified. Used for internal or proprietary libraries not available publicly.
