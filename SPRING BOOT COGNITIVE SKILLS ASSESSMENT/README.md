### GitHub Repository: https://github.com/saibakhan1104-png/Software-Engineering-Project-Management/tree/main/SPRING%20BOOT%20COGNITIVE%20SKILLS%20ASSESSMENT

# Spring Boot Cognitive Skills Assessment: Answers

Topics: Framework, JPA, Annotation, Dependency Injection, IoC, JDBC, REST API

---

## Q1. Framework Basics (Main Class)

**Errors**

1. The class is missing `@SpringBootApplication`. Without it there is no component scanning, no auto-configuration, and no `@Configuration` behaviour. The app will not start as a Spring Boot web app (with the web starter it fails with a missing `ServletWebServerFactory` bean; otherwise it starts an empty context and exits).
2. The imports for `SpringApplication` and `SpringBootApplication` are missing, so the class does not compile.
3. `args` is not passed to `run`, so command-line properties (e.g. `--server.port=9090`) never reach the application.

**Fix**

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

`@SpringBootApplication` = `@SpringBootConfiguration` + `@EnableAutoConfiguration` + `@ComponentScan`.

---

## Q2. Annotation: Stereotypes

**Errors**

1. `@Repository` is on `OrderService`. It is a business-logic class, so it should be `@Service`. `@Repository` marks the persistence layer (and adds exception translation).
2. `OrderRepository` has no stereotype annotation. Component scanning only registers classes annotated with `@Component` or one of its specialisations, so `OrderRepository` is **not a bean**. Spring cannot inject it and startup fails with `UnsatisfiedDependencyException` / `NoSuchBeanDefinitionException`.

**Fix**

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

@Repository
public class OrderRepository {
    public List<Order> findAll() { return new ArrayList<>(); }
}
```

---

## Q3. Dependency Injection

**Error:** `NullPointerException` while the bean is being created.

**Why:** The constructor runs first. Field injection happens after the object is constructed. So when `gateway.init()` runs inside the constructor, `gateway` is still `null`.

**Fix 1: Constructor injection**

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

**Fix 2: Lifecycle callback (`@PostConstruct`)**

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

(`PostConstruct` comes from `jakarta.annotation.PostConstruct` in Spring Boot 3.)

---

## Q4. Dependency Injection: Ambiguity

**Exception:** `NoUniqueBeanDefinitionException` (wrapped in `UnsatisfiedDependencyException`).

**Cause:** Two beans of type `Notifier` exist (`EmailNotifier` and `SmsNotifier`). `AlertService` asks for a single `Notifier` and Spring cannot decide which one.

**Fix 1: `@Primary` on the default implementation**

```java
@Component
@Primary
public class EmailNotifier implements Notifier { ... }
```

**Fix 2: `@Qualifier` at the injection point**

```java
@Service
public class AlertService {
    private final Notifier notifier;

    public AlertService(@Qualifier("emailNotifier") Notifier notifier) {
        this.notifier = notifier;
    }
}
```

(Alternative: inject `List<Notifier>` if all implementations should be used.)

---

## Q5. IoC: Bean Configuration

**What violates IoC:** `ReportService` creates `AppConfig` with `new` and calls `dataSource()` itself. The class takes control of object creation instead of letting the container supply the dependency.

**Why it bypasses the container / creates multiple instances**

- `new AppConfig()` is not the container-managed, proxied configuration object. Spring wraps `@Configuration` classes in a CGLIB proxy so that `@Bean` methods return the same singleton on every call. A plain `new` skips that proxy.
- Each call to `dataSource()` builds a **new** `HikariDataSource`, so a new connection pool is created every time.
- That `DataSource` is not a bean, so it gets no lifecycle management (no init or destroy callbacks, never closed) and cannot be shared or replaced in tests.

**Fix:** let the container inject the bean.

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

## Q6. JPA: Entity Mapping

**Errors**

1. **Syntax:** `private String email` is missing a semicolon.
2. **No primary key:** the entity has no `@Id` on `id`. Hibernate throws `AnnotationException: No identifier specified for entity`. Add `@Id` and normally `@GeneratedValue(strategy = GenerationType.IDENTITY)`.
3. **Missing imports:** `jakarta.persistence.Entity`, `Id`, `GeneratedValue`, `GenerationType`, `Column`.
4. **No getters/setters:** not strictly required by JPA field access, but needed for normal use and for JSON serialisation in a REST API. (Optional: add `@Table(name = "students")`.)

**Fix**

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

## Q7. JPA: Repository

**Errors**

1. It is declared as a **class** with `extends`. A Spring Data repository must be an **interface**, because Spring generates the implementation at runtime. An interface extends another interface (`public interface ... extends ...`).
2. `@Repository` is not needed. Spring Data detects interfaces extending `JpaRepository` automatically.
3. `JpaRepository<Student>` has the wrong generics. It needs two type arguments: the entity type and the ID type, `JpaRepository<Student, Long>`.
4. `findByNameAndAge(String name)` has one parameter but the method name has two properties (`Name` and `Age`). It needs two parameters in the same order (`String name, int age`). `Student` must also have an `age` field, otherwise Spring Data fails with `PropertyReferenceException`.

**Fix**

```java
public interface StudentRepository extends JpaRepository<Student, Long> {

    List<Student> findByNameAndAge(String name, int age);
}
```

---

## Q8. JDBC

**Problem 1: SQL injection (security).** The query is built by string concatenation. Input such as `' OR '1'='1` changes the query's meaning. Use a `PreparedStatement` with a `?` placeholder.

**Problem 2: Resource leaks.** `Connection`, `Statement` and `ResultSet` are never closed. If an exception occurs, or even on normal return, connections leak and the pool eventually runs out. Use try-with-resources.

**Fix A: Plain JDBC, safe**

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

**Fix B: Spring `JdbcTemplate`** (handles parameters, closing, and exception translation)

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

## Q9. REST API: Controller

**Errors**

1. `@Controller` instead of `@RestController`. With `@Controller`, the returned `User` is treated as a **view name**, not a response body, so Spring tries to resolve a view and fails (error or 404). `@RestController` = `@Controller` + `@ResponseBody`, which serialises the object to JSON.
2. `getUser(Long id)` is missing `@PathVariable`. The `{id}` in the URL is not bound, so `id` is `null` for `GET /api/users/5`.
3. `create(User user)` is missing `@RequestBody`. Without it Spring does not read the JSON body. It tries form/query-parameter binding, so the `User` comes out empty or with null fields.
4. (Improvement) `POST` should return `201 Created`, and `GET` should return `404` when the user is not found, not `200` with null.

**Fix**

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

## Q10. REST API: HTTP Semantics and Error Handling

**Problem 1: Optional handling.** `repo.findById(id).get()` throws `NoSuchElementException` when the product is missing, which results in a `500 Internal Server Error`. It should be `404 Not Found`. Use `orElseThrow(...)` with a custom exception mapped to 404 (via `@RestControllerAdvice`).

**Problem 2: HTTP method and URI convention.** `POST /delete/{id}` puts a verb in the URI and uses the wrong method. Deletion should be `DELETE /api/products/{id}`. URIs should name resources, and the HTTP method carries the action.

**Problem 3: Response status codes and body.** Returning the plain string `"deleted"` with `200 OK` is not good REST design. A successful delete should return `204 No Content` with no body. Deleting a non-existent product should return `404`.

**Fix**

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

public class ResourceNotFoundException extends RuntimeException {
    public ResourceNotFoundException(String message) { super(message); }
}

@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<String> notFound(ResourceNotFoundException ex) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(ex.getMessage());
    }
}
```
