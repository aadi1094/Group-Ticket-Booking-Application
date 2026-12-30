# Spring Boot interview notes

Questions from building the Group Ticket Booking project, with short answers in easy words that you can say aloud. New questions are added after every feature.

- ★ = learn these first.
- **In our project** = a real example from our code. Interviewers like answers with an example.
- **Core Java link** = the related question number in your Core Java PDF.

## Contents

1. [Project setup and first API (feature 1.1)](#1-project-setup-and-first-api-feature-11)

---

## 1. Project setup and first API (feature 1.1)

### Spring basics

**★ Q1. What is Spring? Why do we use it?**
Spring is a Java framework for building applications. It creates our objects, connects them, and gives ready support for web APIs, databases and security. So we write less setup code and more business logic.

**★ Q2. What is the difference between Spring and Spring Boot?**
Spring is the main framework, but we have to configure many things ourselves. Spring Boot is built on top of Spring. It adds auto-configuration, starter dependencies and an embedded server, so we can start quickly.
*In our project:* we added one web starter and got a running Tomcat server without any configuration.

**★ Q3. What is Inversion of Control (IoC)?**
Normally, our code creates objects with `new`. With IoC, we give this control to Spring. Spring creates the objects and manages them.
*In our project:* we never wrote `new HelloController()`. Spring created it.

**★ Q4. What is Dependency Injection (DI)?**
If a class needs another object to do its work, that object is its dependency. In DI, Spring gives this object to the class, so the class does not create it. DI is the way Spring implements IoC. It keeps classes loosely coupled and easy to test.
*Core Java link:* Q80 (coupling and cohesion).

**★ Q5. What is a bean?**
A bean is an object that is created and managed by the Spring container.
*In our project:* the `HelloController` object is a bean.

**Q6. What is the Spring container or ApplicationContext?**
It is the part of Spring that creates the beans, connects them and manages them until the application stops. `ApplicationContext` is the interface we commonly use for the container.

**★ Q7. What is the default scope of a bean?**
Singleton. Spring creates one object of that bean per container and shares it everywhere.
*Core Java link:* Q60 (Singleton class). In that pattern the class itself controls the single object. In Spring, the container controls it.

**Q8. Is a singleton bean thread-safe?**
Not automatically. Many requests use the same object at the same time, each on its own thread. So we should not keep changing data, such as a request's details, in the fields of a controller or service.
*Core Java link:* Q160 (race condition).

### Spring Boot

**★ Q9. What does @SpringBootApplication do?**
It marks the main class and combines three annotations:
- `@SpringBootConfiguration`: this class can hold configuration.
- `@EnableAutoConfiguration`: turn on auto-configuration.
- `@ComponentScan`: find our classes in this package and the packages below it.

**★ Q10. What is auto-configuration?**
Spring Boot looks at the libraries on the classpath and at our settings, and then creates the needed beans for us. If we define our own bean, Spring Boot usually uses ours instead.
*In our project:* it found the web library, so it set up Tomcat on its own.
*Core Java link:* Q21 (classpath).

**Q11. What is component scanning?**
Spring searches our packages for classes with annotations like `@RestController`, `@Service` and `@Repository`, and creates beans from them. If a class is outside the main class's package, Spring will not find it by default.

**★ Q12. What are starter dependencies?**
A starter is one dependency that brings a group of libraries needed for one job.
*In our project:* `spring-boot-starter-webmvc` brings Spring MVC, Tomcat and JSON support.
*Note:* before Spring Boot 4, this starter was called `spring-boot-starter-web`. Many tutorials and interviewers still use the old name.

**Q13. What is spring-boot-starter-parent?**
It is the parent of our `pom.xml`. It manages the versions of common libraries, so they work well together and we do not write each version ourselves.

**Q14. What is an embedded server?**
The web server is inside our application. We do not install Tomcat separately. We run one jar file and the server starts with it. Tomcat is the default.

**Q15. What happens when SpringApplication.run() is called?**
1. It creates the Spring container.
2. It scans our classes and applies auto-configuration.
3. It creates the beans.
4. It starts the embedded server, and the application is ready.

*Core Java link:* Q13 (the `main` method). A Spring Boot application still starts from a normal `main`.

**Q16. What is application.properties?**
It is the file for settings, such as the port and database address. We can change a setting without changing Java code. We can also write it in YAML as `application.yml`.
*In our project:* `server.port=8080`.

### Web and REST

**★ Q17. What is a REST API?**
It is a way for programs to talk over HTTP. Each thing, like an event, has a URL, and we use HTTP methods on it: GET to read, POST to create, PUT to replace, PATCH to change a part, DELETE to remove.

**★ Q18. What is the difference between @Controller and @RestController?**
`@Controller` is normally used to return a web page (a view name). `@RestController` returns data directly in the response. `@RestController` = `@Controller` + `@ResponseBody`.

**Q19. What is the difference between @RequestMapping and @GetMapping?**
`@RequestMapping` can handle any HTTP method and is often placed on the class for a common URL. `@GetMapping` is a short form for GET requests only.

**★ Q20. What happens when a request comes to a Spring Boot application?**
1. Tomcat receives the request.
2. It goes to the `DispatcherServlet`, the front desk of Spring MVC.
3. The `DispatcherServlet` finds the matching controller method.
4. The method runs, and its result is written to the response. Objects are converted to JSON.

*In our project:* `GET /api/hello` reaches the `hello()` method, which returns plain text because the result is a `String`.

**Q21. Which HTTP status codes should you know?**
- 200 OK, 201 Created, 204 No Content
- 400 Bad Request, 401 not logged in, 403 not allowed, 404 Not Found, 409 Conflict
- 500 Internal Server Error

*In our project:* `/api/hello` gives 200, and an unknown URL gives 404.

### Testing

**Q22. What is the difference between @WebMvcTest and @SpringBootTest?**
`@WebMvcTest` starts only the web part, so it is fast and is used to test controllers. `@SpringBootTest` starts the full application context, so it is slower and is used for integration tests.

**Q23. What is MockMvc?**
It is a tool that sends pretend HTTP requests to our controllers in a test, without starting a real server.

**★ Q24. What does @Autowired do? Which type of injection is best?**
`@Autowired` asks Spring to inject a bean. In real code, constructor injection is best, because the fields can be `final`, the object always gets what it needs, and testing is easy. If a class has only one constructor, we do not even need `@Autowired`.
*In our project:* we used field injection for `MockMvc`, which is fine in a test.

### Maven and Git

**Q25. What is Maven? What is pom.xml?**
Maven is a build tool. It downloads libraries, compiles the code, runs the tests and creates the jar. `pom.xml` is the file where we describe the project and its dependencies.

**Q26. What does scope "test" mean in Maven?**
The library is available only for compiling and running tests. It is not included in the final jar.

**Q27. What is the difference between git commit and git push?**
`git commit` saves a snapshot on my computer. `git push` uploads my commits to a remote repository like GitHub.

### Be careful

- For "Who creates the controller object?", say **"the Spring container"**, and use the word **bean**. Spring Boot only starts the container.
- Answer exactly what is asked first. Then add one example.
