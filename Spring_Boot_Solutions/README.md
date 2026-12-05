# Spring Boot Problems and Solutions (Questions 1--10)

A collection of 10 common Spring Boot problems with practical solutions
and corrected Java code examples. This README is designed to help
beginners understand Spring Boot configuration, dependency injection,
IoC, JPA, JDBC, and REST API development.

------------------------------------------------------------------------

## 📌 Project Overview

Spring Boot simplifies Java application development through
auto-configuration, dependency injection, and built-in support for REST
APIs and database-driven applications.

This project covers **10 common Spring Boot problems**, explains why
they occur, and demonstrates how to solve them using proper coding
practices.

## 📚 Table of Contents

  --------------------------------------------------------------------------
  No.                     Topic                   Main Concept
  ----------------------- ----------------------- --------------------------
  01                      Spring Boot Application `@SpringBootApplication`
                          Configuration           

  02                      Service and Repository  `@Service`, `@Repository`
                          Annotation              

  03                      Dependency Injection    Constructor Injection
                          Problem                 

  04                      Multiple Bean Conflict  `@Primary`, `@Qualifier`

  05                      Inversion of Control    `@Configuration`, `@Bean`
                          (IoC)                   

  06                      JPA Entity Errors       `@Entity`, `@Id`

  07                      Spring Data JPA         `JpaRepository`
                          Repository              

  08                      SQL Injection Using     `PreparedStatement`
                          JDBC                    

  09                      REST API Annotation     `@RestController`, HTTP
                          Issues                  Mapping

  10                      Optional Usage and REST `Optional`,
                          API Design              `@DeleteMapping`
  --------------------------------------------------------------------------

------------------------------------------------------------------------

# 🔰 Problems and Solutions

## Question 01: Spring Boot Application Configuration Problem

**Problem:**

The main class does not have the required Spring Boot configuration. As
a result, the application cannot start properly.

**Solution:**

Use the `@SpringBootApplication` annotation to enable auto-configuration
and component scanning. The `SpringApplication.run()` method starts the
application.

**Corrected Code:**

``` java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {

    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

**Key Learning:** - `@SpringBootApplication` identifies the main
configuration class. - `SpringApplication.run()` starts the Spring Boot
application. - Auto-configuration reduces manual configuration.

------------------------------------------------------------------------

## Question 02: Service and Repository Annotation Problem

**Problem:**

Spring cannot detect the service and repository classes because they are
missing the necessary annotations.

**Solution:**

Use `@Service` for business logic classes and `@Repository` for data
access classes. These annotations allow Spring to detect and manage them
as beans.

**Corrected Code:**

``` java
import org.springframework.stereotype.Service;
import org.springframework.stereotype.Repository;

@Repository
public class OrderRepository {

    public void save() {
        System.out.println("Order saved");
    }
}

@Service
public class OrderService {

    private final OrderRepository repository;

    public OrderService(OrderRepository repository) {
        this.repository = repository;
    }

    public void createOrder() {
        repository.save();
    }
}
```

**Key Learning:** - `@Service` represents the business logic layer. -
`@Repository` represents the data access layer. - Spring manages
annotated classes as beans.

------------------------------------------------------------------------

## Question 03: Problem with Dependency Injection (DI)

**Problem:**

A `NullPointerException` occurs because the gateway object is used
before it has been initialized.

**Solution:**

Use constructor injection to provide the required dependency when Spring
creates the object.

**Corrected Code:**

``` java
import org.springframework.stereotype.Component;

@Component
public class PaymentService {

    private final PaymentGateway gateway;

    public PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
    }

    public void pay() {
        gateway.processPayment();
    }
}
```

**Key Learning:** - Dependency Injection provides required objects
automatically. - Constructor injection ensures dependencies are
initialized. - `final` helps prevent accidental reassignment.

------------------------------------------------------------------------

## Question 04: Multiple Bean Conflict

**Problem:**

Two implementations of the same `Notifier` interface exist. Spring
cannot determine which bean should be injected, resulting in
`NoUniqueBeanDefinitionException`.

**Solution:**

Use `@Primary` to define a default bean or `@Qualifier` to select a
specific bean.

**Corrected Code:**

``` java
@Component
@Primary
public class EmailNotifier implements Notifier {

    public void send() {
        System.out.println("Email notification send");
    }
}

@Component
public class SmsNotifier implements Notifier {

    public void send() {
        System.out.println("SMS notification send");
    }
}

@Service
public class NotificationService {

    private final Notifier notifier;

    public NotificationService(Notifier notifier) {
        this.notifier = notifier;
    }
}
```

**Key Learning:** - `@Primary` selects the default bean. - `@Qualifier`
selects a specific bean by name. - Multiple implementations can exist
for one interface.

------------------------------------------------------------------------

## Question 05: Inversion of Control (IoC)

**Problem:**

Creating configuration objects manually using `new AppConfig()` bypasses
Spring's IoC container and its dependency management.

**Solution:**

Use `@Configuration` and `@Bean` to let Spring manage object creation.
Inject the required dependency through the constructor.

**Corrected Code:**

``` java
@Configuration
public class AppConfig {

    @Bean
    public DataSource dataSource() {
        return new HikariDataSource();
    }
}

@Component
public class DatabaseService {

    private final DataSource dataSource;

    public DatabaseService(DataSource dataSource) {
        this.dataSource = dataSource;
    }
}
```

**Key Learning:** - IoC means Spring controls object creation and
management. - `@Configuration` defines configuration classes. - `@Bean`
registers an object in the Spring container.

------------------------------------------------------------------------

## Question 06: JPA Entity Errors

**Problem:**

The entity class has a missing semicolon and does not define a primary
key. Every JPA entity requires a primary key.

**Solution:**

Use `@Entity` to identify the entity class, `@Id` to define its primary
key, and `@GeneratedValue` to generate IDs automatically.

**Corrected Code:**

``` java
import jakarta.persistence.*;

@Entity
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;
    private String email;

    public Student() {
    }
}
```

**Key Learning:** - `@Entity` maps a Java class to a database table. -
`@Id` defines the primary key. - `@GeneratedValue` generates primary key
values automatically. - A no-argument constructor is required by JPA.

------------------------------------------------------------------------

## Question 07: Spring Data JPA Repository

**Problem:**

The repository declaration does not follow Spring Data JPA conventions.

**Solution:**

Extend `JpaRepository` to access built-in database operations. Spring
Data JPA can generate queries automatically based on method names.

**Corrected Code:**

``` java
import java.util.List;
import org.springframework.data.jpa.repository.JpaRepository;

public interface StudentRepository
        extends JpaRepository<Student, Long> {

    List<Student> findByNameAndAge(
        String name,
        Integer age
    );
}
```

**Note:** The `Student` entity must contain both `name` and `age`
fields.

**Key Learning:** - `JpaRepository` provides CRUD operations. - Query
methods can be generated from method names. - `Student` represents the
entity type. - `Long` represents the primary key type.

------------------------------------------------------------------------

## Question 08: SQL Injection Using JDBC

**Problem:**

Using string concatenation with user input in SQL queries creates an SQL
injection vulnerability. It can also cause database resource leaks if
resources are not closed properly.

**Solution:**

Use `PreparedStatement` to separate SQL commands from user input. Use
try-with-resources to automatically close database resources.

**Corrected Code:**

``` java
String sql = "SELECT * FROM students WHERE id = ?";

try (Connection con = DriverManager.getConnection(
        url, username, password);
     PreparedStatement ps = con.prepareStatement(sql)) {

    ps.setInt(1, studentId);

    try (ResultSet rs = ps.executeQuery()) {

        while (rs.next()) {
            System.out.println(rs.getString("name"));
        }
    }
}
```

**Key Learning:** - `PreparedStatement` helps prevent SQL injection. -
`?` represents a parameter placeholder. - `setInt()` safely sets the
parameter value. - Try-with-resources automatically closes resources.

------------------------------------------------------------------------

## Question 09: REST API Annotation Issues

**Problem:**

Incorrect or missing annotations prevent the controller from properly
handling HTTP requests and receiving request data.

**Solution:**

Use the appropriate Spring MVC annotations to handle HTTP requests and
map incoming data.

**Corrected Code:**

``` java
@RestController
@RequestMapping("/students")
public class StudentController {

    @GetMapping("/{id}")
    public Student getStudent(@PathVariable Long id) {
        return studentService.getStudent(id);
    }

    @PostMapping
    public Student addStudent(@RequestBody Student student) {
        return studentService.saveStudent(student);
    }
}
```

**Key Learning:** - `@RestController` creates a REST API controller. -
`@RequestMapping` defines the base URL. - `@GetMapping` handles GET
requests. - `@PostMapping` handles POST requests. - `@PathVariable`
extracts values from URLs. - `@RequestBody` receives JSON request data.

------------------------------------------------------------------------

## Question 10: Optional Usage and REST API Design

**Problem:**

Calling `Optional.get()` without checking whether a value exists can
cause `NoSuchElementException`.

Using an incorrect HTTP method for deleting resources also makes REST
API design improper.

**Solution:**

Use `orElseThrow()` to handle missing records. Use `@DeleteMapping` for
deletion and return HTTP 204 No Content after successful deletion.

**Corrected Code:**

``` java
@DeleteMapping("/{id}")
public ResponseEntity<Void> deleteStudent(
        @PathVariable Long id) {

    Student student = studentRepository.findById(id)
        .orElseThrow(() ->
            new ResponseStatusException(
                HttpStatus.NOT_FOUND,
                "Student not found"
            )
        );

    studentRepository.delete(student);

    return ResponseEntity.noContent().build();
}
```

**Key Learning:** - `Optional` represents a value that may or may not
exist. - `orElseThrow()` handles missing records. - `@DeleteMapping`
handles HTTP DELETE requests. - HTTP 404 indicates that the requested
resource was not found. - HTTP 204 indicates successful deletion without
a response body.

------------------------------------------------------------------------

# 📖 Important Spring Boot Annotations

  Annotation                 Purpose
  -------------------------- -------------------------------------
  `@SpringBootApplication`   Main application configuration
  `@Component`               Registers a class as a Spring bean
  `@Service`                 Identifies the business logic layer
  `@Repository`              Identifies the data access layer
  `@Autowired`               Injects dependencies
  `@Primary`                 Defines the default bean
  `@Qualifier`               Selects a specific bean
  `@Configuration`           Defines configuration classes
  `@Bean`                    Registers a bean manually
  `@Entity`                  Maps a class to a database entity
  `@Id`                      Defines the primary key
  `@GeneratedValue`          Generates primary key values
  `@RestController`          Creates REST controllers
  `@GetMapping`              Handles GET requests
  `@PostMapping`             Handles POST requests
  `@DeleteMapping`           Handles DELETE requests
  `@PathVariable`            Extracts URL parameters
  `@RequestBody`             Receives request body data

------------------------------------------------------------------------

# 🎯 Learning Outcomes

After completing these 10 problems, learners should be able to:

1.  Configure and start a Spring Boot application.
2.  Understand Spring Beans and component scanning.
3.  Implement Dependency Injection using constructors.
4.  Resolve multiple bean conflicts.
5.  Understand Inversion of Control (IoC).
6.  Create JPA entities with primary keys.
7.  Implement database operations using Spring Data JPA.
8.  Prevent SQL injection using PreparedStatement.
9.  Build REST APIs using Spring MVC annotations.
10. Handle missing database records and design proper DELETE endpoints.

------------------------------------------------------------------------

# 🛠️ Technologies Used

-   Java
-   Spring Boot
-   Spring Core
-   Spring Data JPA
-   Hibernate / JPA
-   JDBC
-   REST API
-   SQL
-   HikariCP

------------------------------------------------------------------------

# 👨‍💻 Author

**Md. Shawon Ali**

Department of Information and Communication Technology (ICT)\
Mawlana Bhashani Science and Technology University (MBSTU)

------------------------------------------------------------------------

# ⭐ Conclusion

This collection demonstrates 10 common Spring Boot problems and their
practical solutions. Understanding these concepts is essential for
developing reliable, maintainable, and secure Java backend applications.

By practicing these examples, beginners can build a strong foundation in
Spring Boot, dependency management, database integration, and REST API
development.

**Happy Coding! 🚀**

------------------------------------------------------------------------

> **Note:** The code snippets are educational examples. In a complete
> Spring Boot project, place public classes in separate Java files and
> include the required imports, interfaces, dependencies, and supporting
> classes. For example, Question 5 requires a configured `DataSource`,
> and Question 9 requires a defined `studentService`.
