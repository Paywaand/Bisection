# Enterprise Systems — Lecture 4 Exam (Version A)
**Course:** Enterprise Systems | **Topic:** Spring Boot Framework
**Time:** 60 minutes | **Total Marks:** 50

---

## Section 1: Multiple Choice (20 marks — 2 marks each)

**Circle the best answer.**

**1.** Who created the Spring Framework and in what year?
- A) James Gosling, 1995
- B) Rod Johnson, 2002
- C) Linus Torvalds, 1991
- D) Guido van Rossum, 2000

**2.** Which two core principles is Spring Framework based on?
- A) Inheritance and Polymorphism
- B) Encapsulation and Abstraction
- C) Dependency Injection (DI) and Inversion of Control (IoC)
- D) Serialization and Deserialization

**3.** What does RAD stand for in the context of Spring Boot?
- A) Remote Application Deployment
- B) Rapid Application Development
- C) Reduced Annotation Definition
- D) Runtime Automatic Discovery

**4.** Spring Boot eliminates the need for which type of configuration file that was required in traditional Spring?
- A) JSON configuration
- B) YAML configuration
- C) XML configuration (deployment descriptor)
- D) Properties file

**5.** The `@SpringBootApplication` annotation is a combination of which three annotations?
- A) @Controller, @Service, @Repository
- B) @Configuration, @EnableAutoConfiguration, @ComponentScan
- C) @Bean, @Autowired, @Value
- D) @Component, @RestController, @Scheduled

**6.** Which Spring Boot architectural component automatically configures your application based on classpath dependencies — without requiring manual XML or bean setup?
- A) Spring Boot CLI
- B) Spring Boot Starters
- C) Spring Boot AutoConfigurator
- D) Spring Boot Actuator

**7.** Which annotation is used to map a method to an HTTP GET request in Spring Boot?
- A) @PostMapping
- B) @RequestMapping with method=POST
- C) @GetMapping
- D) @PutMapping

**8.** Which annotation extracts data from the path segment of a URL (e.g., `/user/1`)?
- A) @RequestParam
- B) @RequestBody
- C) @PathVariable
- D) @QueryParam

**9.** Which annotation is used to mark a class that contains business logic in Spring Boot?
- A) @Repository
- B) @Controller
- C) @Component
- D) @Service

**10.** Which annotation marks a method to run on a separate thread asynchronously?
- A) @Scheduled
- B) @Async
- C) @Transactional
- D) @Cacheable

---

## Section 2: True or False (10 marks — 1 mark each)

**Write T for True or F for False.**

11. Spring Boot requires a separate installation of Tomcat or Jetty to run a web application. ____

12. The `@Autowired` annotation is used to inject dependencies into a Spring bean. ____

13. The `@Transactional` annotation ensures that database changes are rolled back if an exception is thrown. ____

14. `@RequestParam` is used to extract data from the URL path segments. ____

15. `@Bean` is a method-level annotation and acts as an alternative to XML `<bean>` tags. ____

16. `@EnableAutoConfiguration` checks the classpath and existing beans to automatically create appropriate beans. ____

17. The `@Value` annotation is used to inject values from a configuration file into a Spring bean. ____

18. Spring Boot Actuator is used for generating Spring Boot project templates. ____

19. The `@Cacheable` annotation caches the result of a method call to avoid repeated expensive calculations. ____

20. Spring Boot can be deployed only as a JAR file and not in any other format. ____

---

## Section 3: Fill in the Blank (10 marks — 2 marks each)

**Complete the sentences with the correct term.**

21. The web-based tool used to generate a new Spring Boot project with selected dependencies is called _________________.

22. In the Spring Boot application flow, requests travel from Browser → Controller → Service → _________________ → Database.

23. The annotation `@RestController` combines `@Controller` and `_________________ `.

24. The Spring Boot starter used to write REST endpoints is _________________.

25. The `@Scheduled(fixedRate = 10000)` annotation causes a method to execute every _________________ seconds.

---

## Section 4: Short Answer (10 marks — 5 marks each)

**Answer in 3–5 sentences.**

**26.** Explain the difference between `@PathVariable` and `@RequestParam`. Provide an example URL for each to illustrate when each is used.

**27.** Describe the four main components of Spring Boot architecture: Starters, AutoConfigurator, CLI, and Actuator. What is the role of each component?

---

*Good luck!*
