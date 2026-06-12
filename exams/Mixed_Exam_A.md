# Enterprise Systems — Mixed Exam (Version A)
**Course:** Enterprise Systems | **Topics:** Lectures 2 & 4 — Web Technologies, Java EE & Spring Boot
**Time:** 75 minutes | **Total Marks:** 60

---

## Section 1: Multiple Choice (24 marks — 2 marks each)

**Circle the best answer.**

**1.** Which web evolution introduced decentralized technologies like blockchain and AI-driven experiences?
- A) Web 1.0
- B) Web 2.0
- C) Web 3.0
- D) Web 4.0

**2.** In Service-Oriented Architecture (SOA), what problem does it solve compared to a monolithic system?
- A) It makes all services share one single database
- B) It divides work into independent, specialized services
- C) It removes the need for a network
- D) It forces all code to be written in Java

**3.** Which web service protocol uses XML exclusively and is considered more secure and reliable for enterprise systems?
- A) REST
- B) GraphQL
- C) SOAP
- D) gRPC

**4.** In REST API design, which HTTP method is used to delete an existing resource?
- A) PUT
- B) PATCH
- C) POST
- D) DELETE

**5.** Which Java EE component converts Java objects into database tables automatically using ORM?
- A) Servlet
- B) JSP
- C) JPA
- D) EJB

**6.** What is the role of Hibernate in Java development?
- A) A web server for handling HTTP requests
- B) A build tool like Maven
- C) An ORM framework that translates between Java objects and database tables
- D) A frontend JavaScript library

**7.** Which build tool uses Groovy or Kotlin-based scripts and is widely used in Android development?
- A) Apache Ant
- B) Maven
- C) Gradle
- D) Make

**8.** Who created the Spring Framework and in what year?
- A) James Gosling, 1995
- B) Rod Johnson, 2002
- C) Linus Torvalds, 1999
- D) Martin Fowler, 2005

**9.** Which annotation is the main entry point that starts and configures a Spring Boot application?
- A) @Configuration
- B) @EnableAutoConfiguration
- C) @SpringBootApplication
- D) @ComponentScan

**10.** Which Spring Boot component provides built-in HTTP endpoints to monitor and manage the application in production?
- A) Spring Boot Starters
- B) Spring Boot AutoConfigurator
- C) Spring Boot CLI
- D) Spring Boot Actuator

**11.** Which annotation is used to handle HTTP POST requests and is typically used with `@RequestBody` to receive data?
- A) @GetMapping
- B) @PutMapping
- C) @PostMapping
- D) @DeleteMapping

**12.** What does the `@Transactional` annotation guarantee when an exception is thrown during a database operation?
- A) The operation is retried automatically
- B) All changes made in that transaction are rolled back
- C) The application shuts down gracefully
- D) The exception is logged but ignored

---

## Section 2: True or False (12 marks — 1 mark each)

**Write T for True or F for False.**

13. A Progressive Web App (PWA) requires an internet connection at all times because it cannot cache data. ____

14. WSDL is an XML-based document that describes how a SOAP service works, including its operations and data formats. ____

15. In Maven, the `pom.xml` file is used to manage project dependencies, build plugins, and project metadata. ____

16. Jakarta EE is a community-driven continuation of Java EE, rebranded after Oracle donated it to the Eclipse Foundation. ____

17. Spring Boot requires XML configuration files to set up beans and dependencies. ____

18. `@PathVariable` is used to extract query parameters from the URL (the part after `?`). ____

19. Spring Boot's embedded Tomcat server means developers don't need to install an external server to run their application. ____

20. The `@Cacheable` annotation stores the result of a method call so the same calculation is not repeated with the same inputs. ____

21. Apache Ant automatically downloads required libraries from the internet. ____

22. `@Service` is used to mark a class that contains the data access (repository) logic. ____

23. GraphQL uses a single endpoint for all operations and allows clients to request exactly the fields they need. ____

24. `@Autowired` injects a dependency into a Spring bean automatically without manual instantiation. ____

---

## Section 3: Fill in the Blank (12 marks — 2 marks each)

**Complete the sentences with the correct term.**

25. The web service technology developed by Google that uses HTTP/2 and Protocol Buffers is called _________________.

26. In the URL `http://localhost:8080/user/5`, the value `5` is extracted from the URL using the `@_________________` annotation.

27. The Java EE architecture layer that handles business logic, security, and transactions in enterprise applications is _________________.

28. Spring Boot's three core capabilities are: Autoconfiguration, an opinionated approach to configuration, and the ability to create _________________ applications.

29. The Maven build phase that compiles the source code is called _________________.

30. The annotation in Spring Boot used to schedule a method to run every fixed number of milliseconds is _________________.

---

## Section 4: Short Answer (12 marks — 6 marks each)

**Answer in 3–6 sentences.**

**31.** Explain the difference between JDBC and JPA in Java EE. When would you prefer using JPA over JDBC, and what role does Hibernate play in this context?

**32.** Describe the full application flow in a Spring Boot application — from when the user makes a request in the browser to when the data is retrieved from the database and returned as a response. Name all the layers involved and the Spring annotations typically used at each layer.

---

*Good luck!*
