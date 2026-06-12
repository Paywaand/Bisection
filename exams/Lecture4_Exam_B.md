# Enterprise Systems — Lecture 4 Exam (Version B)
**Course:** Enterprise Systems | **Topic:** Spring Boot Framework
**Time:** 60 minutes | **Total Marks:** 50

---

## Section 1: Multiple Choice (20 marks — 2 marks each)

**Circle the best answer.**

**1.** Which Spring module provides the core features of dependency injection and inversion of control?
- A) Spring MVC
- B) Spring Data
- C) Spring Core
- D) Spring Security

**2.** Which Spring module provides support for building web applications using the MVC architecture?
- A) Spring Core
- B) Spring MVC
- C) Spring Batch
- D) Spring Integration

**3.** What is the main advantage of Spring Boot's "convention over configuration" approach?
- A) It forces developers to write more XML
- B) It decreases the effort required from developers
- C) It removes the need for a Java compiler
- D) It eliminates the use of databases

**4.** Which embedded servers does Spring Boot support by default?
- A) Apache and Nginx
- B) WebLogic and JBoss
- C) Tomcat and Jetty
- D) IIS and Lighttpd

**5.** In the Spring Boot application flow, after the Controller, what is typically the next layer that handles business logic?
- A) Database
- B) Repository
- C) Browser
- D) Service

**6.** Which Spring Boot deployment method packages the app inside a container for consistent environment management?
- A) WAR Deployment
- B) JAR Deployment
- C) Docker (Container) Deployment
- D) Cloud Deployment

**7.** What does the `@ComponentScan` annotation do?
- A) Schedules periodic tasks
- B) Scans the project for classes annotated with @Component, @Service, @Repository, @Controller
- C) Caches method results
- D) Injects values from configuration files

**8.** Which annotation is used to mark a class as a data access (persistence) component in Spring Boot?
- A) @Service
- B) @Controller
- C) @Repository
- D) @Component

**9.** The `@ExceptionHandler` annotation is used to:
- A) Schedule methods to run at fixed intervals
- B) Cache method results for performance
- C) Handle exceptions thrown by a controller or service
- D) Inject external configuration values

**10.** Which annotation makes Spring manage a Java class as a Spring bean and automatically detect it during classpath scanning?
- A) @Value
- B) @Transactional
- C) @Scheduled
- D) @Component

---

## Section 2: True or False (10 marks — 1 mark each)

**Write T for True or F for False.**

11. The `@SpringBootApplication` annotation combines three annotations: @Configuration, @EnableAutoConfiguration, and @ComponentScan. ____

12. Spring Boot Starters are predefined dependency bundles that reduce manual setup of JARs. ____

13. `@PostMapping` is used to handle HTTP DELETE requests. ____

14. `@RequestBody` is typically used with POST and PUT requests to bind request body content to a method parameter. ____

15. The `@Service` annotation marks a class as a repository component for data access. ____

16. Spring Data JPA automatically generates queries so developers do not need to write SQL manually. ____

17. `@Scheduled(fixedRate = 10000)` causes the annotated method to execute every 10 seconds. ____

18. The Spring Boot CLI is used to monitor and manage the application in production via HTTP endpoints. ____

19. `@Autowired` allows Spring to automatically inject a required dependency into a class field. ____

20. In Spring Boot, ORM (Object-Relational Mapping) is typically implemented by Hibernate by default. ____

---

## Section 3: Fill in the Blank (10 marks — 2 marks each)

**Complete the sentences with the correct term.**

21. The annotation used to inject values from an external configuration file into a Spring bean field is _________________.

22. In the URL `http://localhost:8080/user/getUser?id=1`, the value `id=1` is a _________________ parameter extracted using `@RequestParam`.

23. The Spring Boot starter dependency used for security is _________________.

24. The `@Transactional` annotation ensures that database changes are _________________ if an exception is thrown.

25. `@RestController` is used to create a _________________ web service that returns data directly (e.g., JSON) instead of a view.

---

## Section 4: Short Answer (10 marks — 5 marks each)

**Answer in 3–5 sentences.**

**26.** Explain the purpose of the `@Autowired` annotation. Write a short code example showing a `@Repository` class being injected into a `@RestController` class using `@Autowired`.

**27.** What is Spring Boot's application flow? Describe each layer from the browser to the database, explaining what each layer is responsible for.

---

*Good luck!*
