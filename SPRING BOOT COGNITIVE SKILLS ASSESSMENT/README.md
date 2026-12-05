Repository: https://github.com/saibakhan1104-png/Software-Engineering-Project-Management/tree/main/SPRING%20BOOT%20COGNITIVE%20SKILLS%20ASSESSMENT

# Spring Boot Cognitive Skills Assessment

---

## Q1. Framework – Application Entry Point

### Error(s)
- There is no `@SpringBootApplication` annotation. This means no component scanning, no auto-configuration and no `@Configuration` processing. Without it the Spring Boot web application will not start properly: even if the web starter is present, a `ServletWebServerFactory` bean is absent, so a blank context is started and the app exits.
- The imports for `SpringApplication` and `SpringBootApplication` are missing, so the class cannot compile.
- The `args` argument is not passed to `run(...)`, so command-line properties (for example `--server.port=9090`) are never received by the app.

### Solution
`@SpringBootApplication` is a combination of `@SpringBootConfiguration`, `@EnableAutoConfiguration` and `@ComponentScan`.

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {

    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

---

## Q2. Stereotype Annotations

### Error(s)
- `OrderService` should have the `@Service` stereotype because it holds business logic.
- `OrderRepository` has no stereotype. Component scanning only processes classes annotated with `@Component` or one of its specialisations, so `OrderRepository` is not registered as a bean and cannot be injected. The app therefore fails with `UnsatisfiedDependencyException` / `NoSuchBeanDefinitionException`.
- `@Repository` is meant for the persistence layer and also enables exception translation.

### Solution

```java
@Service
public class OrderService {

    private final OrderRepository orderRepository;

    public OrderService(OrderRepository orderRepository) {   // constructor injection
        this.orderRepository = orderRepository;
    }

    public List<Order> findAll() {
        return orderRepository.findAll();
    }
}
```

```java
@Repository
public class OrderRepository {
    public List<Order> findAll() { return new ArrayList<>(); }
}
```

---

## Q3. Dependency Injection

### Error
A `NullPointerException` occurs during bean construction.

### Explanation
Field injection happens **after** the object has been created by its constructor. Therefore, calling `gateway.init()` inside the constructor operates on a `null` gateway.

### Solution 1: Constructor injection

```java
@Service
public class PaymentService {

    private final PaymentGateway gateway;

    public PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
        this.gateway.init();      // gateway is already supplied
    }
}
```

### Solution 2: Post-construction callback
(`PostConstruct` is imported from `jakarta.annotation.PostConstruct` in Spring Boot 3.)

```java
@Service
public class PaymentService {

    @Autowired
    private PaymentGateway gateway;

    @PostConstruct                // runs after injection is complete
    public void init() {
        gateway.init();
    }
}
```

---

## Q4. Dependency Injection – Ambiguity

### Exception
`NoUniqueBeanDefinitionException` (nested in `UnsatisfiedDependencyException`).

### Reason
There are two `Notifier` beans available (`EmailNotifier` and `SmsNotifier`). `AlertService` requests one `Notifier` bean, but Spring cannot determine which to provide.

### Solution 1: Annotate the default implementation with `@Primary`

```java
@Component
@Primary
public class EmailNotifier implements Notifier { ... }
```

### Solution 2: Add `@Qualifier` at the injection point

```java
@Service
public class AlertService {

    private final Notifier notifier;

    public AlertService(@Qualifier("emailNotifier") Notifier notifier) {
        this.notifier = notifier;
    }
}
```

(Alternatively, a `List<Notifier>` could be injected if all implementations are to be used.)

---

## Q5. IoC – Bean Setup

### Why this breaks IoC and why multiple instances occur
- `ReportService` constructs an `AppConfig` itself and invokes `dataSource()` on it. This breaches IoC because the class is managing object instantiation.
- `new AppConfig()` creates a plain instance, not the container's proxied version. The IoC container wraps `@Configuration` classes in a CGLIB proxy so that every `@Bean` method call returns the same singleton. Using `new` bypasses this proxy.
- `dataSource()` therefore creates a new `HikariDataSource` on each call, so a new connection pool is generated every time.
- Because this `DataSource` is not a Spring-managed bean, no init/destroy callbacks occur and it is never closed. It is also not shareable or test-replaceable.

### Solution
Let the IoC container inject the bean.

```java
@Service
public class ReportService {

    private final DataSource ds;

    public ReportService(DataSource ds) {      // singleton bean from AppConfig
        this.ds = ds;
    }

    public void run() {
        // use ds
    }
}
```

---

## Q6. JPA – Entity

### Error(s)
- There is no semicolon after `private String email`.
- There is no `@Id` annotation on the entity's id field, so Hibernate raises an `AnnotationException` stating that no identifier has been defined. `@GeneratedValue(strategy = GenerationType.IDENTITY)` should usually be added as well.
- The imports for `jakarta.persistence.Entity`, `Id`, `GeneratedValue` and `GenerationType` are missing.
- Getters and setters are not provided. They are not strictly required for JPA field access, but they are needed for general use and for JSON serialisation in a REST API. (Optionally, also add `@Table(name = "students")`.)

### Solution

```java
import jakarta.persistence.*;

@Entity
@Table(name = "students")
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @Column(name = "email")
    private String email;

    public Student() {}

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
}
```

---

## Q7. JPA – Repository

### Error(s)
- The repository is declared as a **class** that extends another. Spring Data requires repositories to be **interfaces**, because the implementation is generated at runtime. Interfaces extend other interfaces (`public interface ... extends ...`).
- `@Repository` is redundant. Spring Data automatically recognises interfaces that extend `JpaRepository`.
- The generic type parameters of `JpaRepository` are incorrect. Two are required: the entity type and the ID type, i.e. `JpaRepository<Student, Long>`.
- `findByNameAndAge()` has one argument but refers to two properties (`Name` and `Age`). It needs two arguments in that order: `(String name, int age)`. Moreover, the `Student` entity must contain an `age` field, otherwise Spring Data raises a `PropertyReferenceException`.

### Solution

```java
public interface StudentRepository extends JpaRepository<Student, Long> {
    List<Student> findByNameAndAge(String name, int age);
}
```

---

## Q8. JDBC

### Issue 1: Security – SQL injection
The query is built by string concatenation, so malicious input such as `' OR '1'='1` alters the query. Use a `PreparedStatement` and replace the value with a `?` placeholder.

### Issue 2: Resource leakage
Connections, Statements and ResultSets are never closed. Whether or not an exception occurs, connections are leaked and the connection poolis eventually exhausted. Apply try-with-resources.

### Solution A: Plain JDBC (secure)

```java
public List<String> getNames(String city) throws SQLException {
    String sql = "SELECT name FROM users WHERE city = ?";
    List<String> names = new ArrayList<>();

    try (Connection conn = DriverManager.getConnection(url, user, pass);
         PreparedStatement ps = conn.prepareStatement(sql)) {

        ps.setString(1, city);

        try (ResultSet rs = ps.executeQuery()) {
            while (rs.next()) {
                names.add(rs.getString("name"));
            }
        }
    }
    return names;
}
```

### Solution B: Spring `JdbcTemplate`
`JdbcTemplate` manages parameters, resource closing and exception translation.

```java
@Repository
public class UserDao {

    private final JdbcTemplate jdbcTemplate;

    public UserDao(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }

    public List<String> getNames(String city) {
        return jdbcTemplate.queryForList(
                "SELECT name FROM users WHERE city = ?", String.class, city);
    }
}
```

---

## Q9. REST API – Controller

### Error(s)
- `@Controller` is used instead of `@RestController`. The returned `User` objects are not written to the response body but are interpreted as a view name, so Spring looks for a matching view and fails with an error or a 404. `@RestController` is equivalent to `@Controller` plus `@ResponseBody`, which converts objects to JSON.
- `getUser()` lacks `@PathVariable`. The `{id}` in the URL is not mapped, so `id` is `null` when calling `GET /api/users/5`.
- `create()` lacks `@RequestBody`. Spring cannot parse the JSON request body and instead tries to bind form/query parameters, producing an empty or null-valued `User`.
- **Enhancement:** a `POST` should return `201 Created` rather than `200 OK`, and a `GET` should return `404 Not Found` if the user cannot be located, instead of `200 OK` with a null `User`.

### Solution

```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {
        return userService.findById(id);
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public User create(@RequestBody User user) {
        return userService.save(user);
    }
}
```

---

## Q10. REST API – HTTP and Error Management

### Issue 1: Optional handling
`repo.findById(id).get()` throws `NoSuchElementException` when the product is not found, which results in a `500 Internal Server Error`. A `404 Not Found` is more appropriate. Use `orElseThrow(...)` with a custom exception that maps to 404 via `@RestControllerAdvice`.

### Issue 2: HTTP verb and URL
Putting a verb in the URL (`POST /delete/{id}`) is inappropriate, and the wrong HTTP method is used. Products should be deleted with `DELETE /api/products/{id}`. URLs should represent resources, and HTTP methods should indicate the operation.

### Issue 3: Status code and response
Returning `200 OK` with a text body such as "deleted" is poor REST practice. A successful deletion should return `204 No Content` with no body. If the product does not exist, return `404`.

### Solution

```java
@RestController
@RequestMapping("/api/products")
public class ProductController {

    private final ProductRepository repo;

    public ProductController(ProductRepository repo) {
        this.repo = repo;
    }

    @GetMapping("/{id}")
    public Product get(@PathVariable Long id) {
        return repo.findById(id)
                .orElseThrow(() -> new ResourceNotFoundException("Product " + id + " not found"));
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)       // 204
    public void delete(@PathVariable Long id) {
        if (!repo.existsById(id)) {
            throw new ResourceNotFoundException("Product " + id + " not found");
        }
        repo.deleteById(id);
    }
}
```

```java
public class ResourceNotFoundException extends RuntimeException {
    public ResourceNotFoundException(String message) { super(message); }
}
```

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<String> notFound(ResourceNotFoundException ex) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(ex.getMessage());
    }
}
```
