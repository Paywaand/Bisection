# Lecture 4 Exam A — Answer Key

## Section 1: Multiple Choice
1. B
2. C
3. B
4. C
5. B
6. C
7. C
8. C
9. D
10. B

## Section 2: True or False
11. F (Spring Boot includes an embedded server — Tomcat/Jetty — so no separate installation is needed)
12. T
13. T
14. F (@RequestParam extracts query parameters from the URL; @PathVariable extracts path segments)
15. T
16. T
17. T
18. F (Actuator provides built-in HTTP endpoints to monitor and manage the application in production; Spring Initializr is for project generation)
19. T
20. F (Spring Boot supports JAR, WAR, Cloud, and Docker/Container deployments)

## Section 3: Fill in the Blank
21. Spring Initializr (start.spring.io)
22. Repository
23. @ResponseBody
24. spring-boot-starter-web
25. 10 (10,000 milliseconds = 10 seconds)

## Section 4: Short Answer

**26. @PathVariable vs @RequestParam:**
- `@PathVariable` extracts data from the path segment of a URL. Example: `/user/1` — the `1` is embedded in the path. It is declared as `@GetMapping("/user/{id}")` and retrieved with `@PathVariable("id") Long id`.
- `@RequestParam` extracts key-value query parameters that appear after `?` in the URL. Example: `/user/getUser?id=1` — `id` is a query parameter. It is used as `@RequestParam("id") Long id`.
- Use `@PathVariable` when the value is part of the resource path; use `@RequestParam` when the value is an optional filter or query parameter.

**27. Spring Boot Architecture Components:**
1. **Spring Boot Starters** — predefined dependency bundles that reduce manual setup. Instead of adding many individual JARs, you add one starter (e.g., `spring-boot-starter-web`) and get all required dependencies.
2. **Spring Boot AutoConfigurator** — automatically configures the application by checking classpath dependencies and existing beans; no complex XML or manual setup needed.
3. **Spring Boot CLI** — a command-line tool to run and test Spring Boot applications directly from the terminal.
4. **Spring Boot Actuator** — provides built-in HTTP endpoints to monitor and manage the application in production (e.g., health checks, metrics).
