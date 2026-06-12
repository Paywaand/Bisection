# Mixed Exam B — Answer Key

## Section 1: Multiple Choice
1. C
2. B
3. D
4. C
5. C
6. C
7. D
8. B
9. B
10. B
11. C
12. C

## Section 2: True or False
13. F (REST is simpler and faster than SOAP, and is the most widely used today in modern web and mobile apps)
14. T
15. T
16. T
17. T
18. F (@PostMapping maps HTTP POST requests; @PutMapping maps HTTP PUT requests)
19. T
20. F (@Scheduled is built into Spring Boot; no separate library is required)
21. T
22. T
23. T
24. T

## Section 3: Fill in the Blank
25. CSRF (Cross-Site Request Forgery)
26. Integration-test
27. @SpringBootApplication
28. Spring Integration
29. Hibernate
30. @Cacheable

## Section 4: Short Answer

**31. REST vs SOAP vs GraphQL:**

| Feature | REST | SOAP | GraphQL |
|---|---|---|---|
| Data Format | JSON (primarily) | XML only | JSON |
| Key Strength | Simple, fast, scalable — most popular for modern apps | Highly secure and reliable, built-in standards | Flexible — clients request exactly the data they need; no over-fetching |
| Key Weakness | No built-in standards or strict contracts | Complex, verbose, slower performance | Steeper learning curve; potential for complex queries |

- **REST** is the dominant standard for modern mobile and web APIs due to its simplicity and use of standard HTTP methods.
- **SOAP** is still used in banking, billing, and enterprise systems that require strict security and reliability guarantees.
- **GraphQL** excels in complex systems with interconnected data (e.g., social networks, e-commerce) where clients need fine-grained data control.

**32. Spring Boot Starters:**
Spring Boot Starters are predefined dependency bundles that simplify dependency management. Instead of adding many individual JAR files manually, a developer adds a single starter to the `pom.xml` and gets all required dependencies automatically downloaded and configured.

Three examples:
1. **`spring-boot-starter-web`** — used to build REST endpoints and web applications; brings in Spring MVC, Tomcat, and Jackson (JSON converter).
2. **`spring-boot-starter-security`** — adds security features (authentication and authorization) to the application.
3. **`spring-boot-starter-data-jpa`** — adds Spring Data JPA and Hibernate for database access using Java objects without writing manual SQL.

In `pom.xml`, each starter is declared inside a `<dependency>` block with its `groupId` and `artifactId`. Maven then reads the `pom.xml` and automatically downloads all required JARs from the Maven Central Repository.
