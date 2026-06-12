# Enterprise Systems — Mixed Exam (Version B)
**Course:** Enterprise Systems | **Topics:** Lectures 2 & 4 — Web Technologies, Java EE & Spring Boot
**Time:** 75 minutes | **Total Marks:** 60

---

## Section 1: Multiple Choice (24 marks — 2 marks each)

**Circle the best answer.**

**1.** Which of the following is a backend technology that manages business logic and processes requests from clients?
- A) HTML
- B) CSS
- C) Application Server
- D) DNS

**2.** Which modern web technology allows running compiled code in the browser for high-performance applications?
- A) Progressive Web Apps (PWA)
- B) WebAssembly (Wasm)
- C) Single Page Applications (SPA)
- D) WebSocket

**3.** In web services, which technology supports full-duplex, real-time communication over a single TCP connection?
- A) REST
- B) SOAP
- C) GraphQL
- D) WebSocket

**4.** What does the URL `http://localhost:8080/student/all` identify?
- A) The API logic that processes the request
- B) The database table being queried
- C) The address of a resource on the server
- D) The HTTP method being used

**5.** Which Java EE component runs on the server, processes client HTTP requests, and handles application logic (e.g., receiving form data)?
- A) JSP (JavaServer Pages)
- B) JPA
- C) Servlet
- D) EJB

**6.** When did Oracle donate Java EE to the Eclipse Foundation, leading to the creation of Jakarta EE?
- A) 2002
- B) 2010
- C) 2017
- D) 2022

**7.** Which Maven build phase packages compiled files into a JAR or WAR format?
- A) Compile
- B) Validate
- C) Install
- D) Package

**8.** Which of the following is a key feature of Spring Boot compared to traditional Spring?
- A) It requires more XML configuration
- B) It includes an embedded server and autoconfiguration for rapid development
- C) It removes support for REST APIs
- D) It only works with relational databases

**9.** Which annotation tells Spring to scan a specified package for components and register them as beans?
- A) @EnableAutoConfiguration
- B) @ComponentScan
- C) @Autowired
- D) @Bean

**10.** What does the `@Value("${my.property}")` annotation do in Spring Boot?
- A) Marks the method as transactional
- B) Injects a value from a configuration file into the annotated field
- C) Creates a REST endpoint
- D) Schedules a background task

**11.** Which Spring Boot starter dependency is used to add security features (authentication and authorization)?
- A) spring-boot-starter-web
- B) spring-boot-starter-actuator
- C) spring-boot-starter-security
- D) spring-boot-starter-test

**12.** The `@Bean` annotation in Spring Boot is used to:
- A) Mark a class as a REST controller
- B) Inject a dependency automatically
- C) Tell a method to produce a bean managed by the Spring Container
- D) Handle HTTP POST requests

---

## Section 2: True or False (12 marks — 1 mark each)

**Write T for True or F for False.**

13. REST is more complex and slower than SOAP, which is why REST is rarely used in modern applications. ____

14. In SOA, the Enterprise Service Bus (ESB) acts as the central coordinator that routes requests between services. ____

15. Gradle is more modern than Apache Ant and uses Groovy or Kotlin for build scripts instead of XML. ____

16. Jakarta EE 8 was the first version released by the Eclipse Foundation, in September 2019. ____

17. The `@RestController` annotation is used to mark a class as a RESTful web service controller. ____

18. `@PostMapping` is used to map HTTP PUT requests to a controller method. ____

19. `@Repository` marks a class as a Spring component responsible for data access and persistence. ____

20. Spring Boot's `@Scheduled` annotation requires a separate scheduling library to be installed. ____

21. In Maven, the Local Repository is stored in the `.m2` folder on the developer's computer. ____

22. `@ExceptionHandler` is used to centralize error handling and provide consistent error messages to clients. ____

23. gRPC supports bidirectional streaming and is commonly used in microservices and IoT systems. ____

24. Spring Data JPA's Repository interface automatically provides methods like `save()`, `findById()`, and `delete()` without writing SQL. ____

---

## Section 3: Fill in the Blank (12 marks — 2 marks each)

**Complete the sentences with the correct term.**

25. The five common OWASP attack types covered in Lecture 2 include SQL Injection, XSS, and _________________.

26. The Maven phase that runs after `Package` and deploys the necessary packages for integration testing is called _________________.

27. The Spring Boot annotation that combines `@Configuration`, `@EnableAutoConfiguration`, and `@ComponentScan` is _________________.

28. The Spring module that provides support for integrating with external messaging systems and web services is _________________.

29. In Spring Boot, the default ORM implementation used with Spring Data JPA is _________________.

30. The annotation used to cache method results in Spring Boot, avoiding repeated expensive calls with the same arguments, is _________________.

---

## Section 4: Short Answer (12 marks — 6 marks each)

**Answer in 3–6 sentences.**

**31.** Compare three web service technologies covered in Lecture 2: REST, SOAP, and GraphQL. For each one, state the data format it uses, a key strength, and a key weakness.

**32.** Explain what Spring Boot Starters are and why they are useful. Give three concrete examples of Spring Boot starters, stating the name of each starter and what it is used for. Also explain how starters relate to the `pom.xml` file.

---

*Good luck!*
