# Mixed Exam A — Answer Key

## Section 1: Multiple Choice
1. C
2. B
3. C
4. D
5. C
6. C
7. C
8. B
9. C
10. D
11. C
12. B

## Section 2: True or False
13. F (PWAs can work offline using Service Workers that cache data)
14. T
15. T
16. T
17. F (Spring Boot eliminates the need for XML configuration)
18. F (@PathVariable extracts path segments; @RequestParam extracts query parameters after ?)
19. T
20. T
21. F (Apache Ant does NOT download dependencies automatically; Maven does)
22. F (@Service marks business logic classes; @Repository marks data access classes)
23. T
24. T

## Section 3: Fill in the Blank
25. gRPC
26. PathVariable
27. EJB (Enterprise JavaBeans)
28. standalone
29. Compile
30. @Scheduled

## Section 4: Short Answer

**31. JDBC vs JPA:**
- **JDBC** (Java Database Connectivity) is a low-level API that connects Java directly to a database. Developers write raw SQL queries manually, giving full control but requiring more code and effort.
- **JPA** (Java Persistence API) is a higher-level framework that manages databases using Java objects. It converts Java classes into database tables automatically using ORM, so developers don't write SQL.
- You prefer JPA when you want faster development, less boilerplate, and object-oriented database interaction. JDBC is preferred when you need fine-grained SQL control or complex queries.
- **Hibernate** is the most popular JPA implementation in Spring Boot. It acts as the ORM engine under JPA, translating between Java objects and database rows automatically.

**32. Spring Boot Application Flow:**
1. **Browser** — the user sends an HTTP request (e.g., GET /students/1).
2. **Controller** (`@RestController`, `@GetMapping`) — receives the request, maps it to the correct method, and calls the Service layer.
3. **Service** (`@Service`) — contains business logic; validates or transforms data, then calls the Repository.
4. **Repository** (`@Repository`) — interfaces with the database using Spring Data JPA; uses methods like `findById()`, `save()`, `delete()`.
5. **Database** — the actual data store (MySQL, PostgreSQL, H2, etc.) where data is read or written.
The response travels back: Repository → Service → Controller → Browser (as JSON). Dependencies between layers are injected with `@Autowired`.
