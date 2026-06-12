# Lecture 4 Exam B — Answer Key

## Section 1: Multiple Choice
1. C
2. B
3. B
4. C
5. D
6. C
7. B
8. C
9. C
10. D

## Section 2: True or False
11. T
12. T
13. F (@PostMapping handles HTTP POST; @DeleteMapping handles HTTP DELETE)
14. T
15. F (@Service marks a class as a service (business logic) component; @Repository marks data access components)
16. T
17. T
18. F (Spring Boot CLI is for running/testing apps from command line; Spring Boot Actuator handles monitoring)
19. T
20. T

## Section 3: Fill in the Blank
21. @Value
22. query
23. spring-boot-starter-security
24. rolled back
25. RESTful

## Section 4: Short Answer

**26. @Autowired example:**
`@Autowired` is used for dependency injection — it tells Spring to automatically find and provide an instance of a required class, so the developer doesn't have to instantiate it manually.

```java
@Repository
public class MyRepo {
    public String getData() {
        return "Data from repository";
    }
}

@RestController
public class MyController {
    @Autowired
    private MyRepo myRepo;

    @GetMapping("/data")
    public String getData() {
        return myRepo.getData();
    }
}
```
Spring sees `@Autowired` on `myRepo` and automatically injects an instance of `MyRepo` into the controller.

**27. Spring Boot Application Flow:**
1. **Browser** — the user makes an HTTP request (e.g., GET /students).
2. **Controller** (@RestController) — receives the request, maps it to the right method using @GetMapping/@PostMapping etc., and delegates to the Service layer.
3. **Service** (@Service) — contains the business logic; processes data and calls the Repository layer.
4. **Repository** (@Repository) — interacts with the database using Spring Data JPA; performs CRUD operations (save, findById, delete, etc.).
5. **Database** — stores and retrieves the actual data (MySQL, PostgreSQL, H2, etc.).
The response travels back up through the same layers to the browser as JSON or HTML.
