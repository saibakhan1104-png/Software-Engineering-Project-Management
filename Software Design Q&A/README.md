# ICT-3107 Software Engineering and Project Management: Final Exam 2026 Solutions

Worked solutions for the **3rd Year 1st Semester B.Sc. (Engg.) Final Examination, 2026**, Department of Information and Communication Technology (ICT), Mawlana Bhashani Science and Technology University (MBSTU).

| | |
|---|---|
| **Course** | Software Engineering and Project Management (ICT-3107) |
| **Time / Marks** | 1 hour / 40 |
| **Topics** | Design fundamentals, design metrics, architecture, GoF patterns, enterprise architecture and UI design |

> **Note:** These solutions were prepared from the question paper alone. Where the course slides may use a specific formula or list (LCOM2, architectural styles), the assumption is stated in the answer. Check against your lecture notes before relying on it.

## Table of Contents

1. [Software Design Fundamentals](#question-1-software-design-fundamentals)
2. [Software Design Metrics](#question-2-software-design-metrics)
3. [Software Architecture](#question-3-software-architecture)
4. [Gang of Four (GoF) Design Patterns](#question-4-gang-of-four-gof-design-patterns)
5. [Enterprise Application Architecture and UI Design](#question-5-enterprise-application-architecture-and-ui-design)

---

## Question 1: Software Design Fundamentals

### a) Definitions and coupling levels

- **Modular decomposition** means breaking a system into separate modules (components), each with a well-defined responsibility and interface, so that each can be designed, built, tested and changed independently.
- **Information hiding** means each module hides its design decisions, especially those likely to change, behind a stable interface. Other modules depend only on the interface, not on the internal details.

**Coupling levels, lowest (best) to highest (worst):**

1. Data coupling
2. Stamp (data-structure) coupling
3. Control coupling
4. External coupling
5. Common (global) coupling
6. Content coupling

### b) Architectural design vs detailed design

- **Architectural design** is high-level. It identifies the major components, their responsibilities and their interactions (styles, structure, deployment), and it addresses quality attributes.
- **Detailed design** is low-level. It specifies the internals of each component: classes, data structures, algorithms, interfaces and pseudocode.

**Why record the rationale behind design decisions:**

- Maintainers can see why a choice was made, not just what was chosen.
- They avoid undoing a decision without knowing the constraints behind it.
- They avoid repeating rejected alternatives.
- They can judge when the original assumptions no longer hold.
- It speeds up onboarding and impact analysis, so changes are safer and cheaper.

### c) `PayrollUtility` problems and refactoring

| Problem | Reason |
|---|---|
| **Coincidental cohesion** | `printCompanyHeader()`, `calculateEmployeeTax()` and `backupDatabaseLogs()` are unrelated: reporting, payroll logic and database maintenance. |
| **Common coupling** | It modifies a global configuration flag shared by five other modules. Any change ripples to all of them, and behaviour becomes unpredictable. |

**Refactoring plan:**

1. Split the module by responsibility:
   - `PayslipPrinter.printCompanyHeader()` (reporting)
   - `TaxCalculator.calculateEmployeeTax(salary, taxRules)` (payroll)
   - `LogBackupService.backupDatabaseLogs()` (maintenance)

   Each class now has one task, which gives **functional cohesion**.
2. Remove the global flag. Wrap the configuration in a `ConfigService` with getters and setters, or pass the needed values as parameters. Inject it through constructors instead of mutating shared state.
3. Make `calculateEmployeeTax` a pure function that takes only the data it needs (salary, rate) and returns a result. That is **data coupling**.
4. Update the five client modules to use the new interfaces, then add unit tests.

---

## Question 2: Software Design Metrics

### a) Meaning of the metrics

- **CBO (Coupling Between Object classes):** the number of other classes a class is coupled to, meaning it uses their methods or attributes, or they use its. Lower is better.
- **LCOM2 (Lack of Cohesion of Methods):** a measure of how little the methods of a class share instance variables. High values mean methods work on unrelated data, so cohesion is low.
- **WMC (Weighted Methods per Class):** the sum of the complexities of all methods in a class. It is often the cyclomatic complexity per method, or just the method count if every weight is 1. It indicates the effort to develop and maintain the class.

### b) LCOM2 and DIT

- **LCOM2 greater than 1** (in the variant normalised to a 0 to 2 range) means most methods access only a few attributes and share little. The class is probably doing several unrelated jobs and should be split. Values near 0 indicate a cohesive class.
- **DIT (Depth of Inheritance Tree)** is the length of the longest path from a class to the root of the hierarchy.
  - A deeper tree means more inherited methods, so more reuse.
  - It also means more complexity: behaviour is spread across many ancestors, which makes the class harder to understand, test and change. Subclasses are more fragile because they depend on their parents.

### c) Analysis of `OrderProcessor`

```java
public class OrderProcessor {
    private PaymentGateway gateway;
    private Logger logger;
    private double taxRate;
    public OrderProcessor(PaymentGateway g, Logger l, double rate) { ... }
    public boolean processOrder(double amount) { ... }   // one if
    public void resetRate() { taxRate = 0.0; }
}
```

**Assumptions**

- Only user-defined classes count for CBO. Primitives and `String` are excluded.
- Constructors are excluded from WMC, RFC and LCOM2. Including them is noted below.
- `PaymentGateway` and `Logger` are treated as application classes, so `logger.log` is counted in RFC.

**CBO.** The class uses `PaymentGateway` and `Logger`, so **CBO = 2**.

**WMC (McCabe), where CC = decision points + 1**

- `processOrder`: one `if`, so CC = 2
- `resetRate`: CC = 1
- **WMC = 2 + 1 = 3.** If the constructor (CC = 1) is included, WMC = 4.

**RFC = local methods + distinct external methods they call**

- Local methods: `processOrder`, `resetRate` = 2
- External calls: `gateway.charge()`, `logger.log()` = 2
- **RFC = 4.** If the constructor is included, RFC = 5.

**LCOM2.** Attributes a = 3 (`gateway`, `logger`, `taxRate`), methods m = 2.

- `processOrder` uses `taxRate`, `gateway` and `logger` (3 attributes).
- `resetRate` uses `taxRate` (1 attribute).
- Sum of attributes used = 3 + 1 = 4.
- LCOM2 = 1 - 4 / (m x a) = 1 - 4/6 = **0.33**.
- Cross-check with the pair-based definition: the only method pair shares `taxRate`, so P = 0 and Q = 1. LCOM = max(P - Q, 0) = **0**.
- Either way the value is low, so the class is cohesive.

**Summary**

| Metric | Value |
|---|---|
| CBO | 2 |
| WMC | 3 |
| RFC | 4 |
| LCOM2 | ~0.33 |

---

## Question 3: Software Architecture

### a) Definition and styles

- **Software architecture** is the fundamental organisation of a system: its components, the relationships among them and with the environment, and the principles guiding its design and evolution.
- **Five styles:** Layered, Pipe-and-Filter, Event-Based (implicit invocation), Blackboard/Repository, and MVC. Client-Server, Microservices and Broker are other common ones.

### b) Event-Based vs Blackboard/Repository

| Aspect | Event-Based | Blackboard/Repository |
|---|---|---|
| **Communication** | Indirect. Components announce events, and a dispatcher or bus delivers them to registered listeners. Publishers don't know who the subscribers are. | Indirect, through data. Components (knowledge sources) read and write a shared data store and never call each other. |
| **Shared state** | Mostly none. State stays inside each component, and events carry the needed data. | The central shared store holds all state. It is the system's core. |
| **Control flow** | Driven by events, and often asynchronous. | Driven by the blackboard's contents, with a controller or the current data state deciding which component acts next. |
| **Typical uses** | GUIs, publish/subscribe systems | Compilers, AI and speech recognition, IDEs |
| **Main risk** | Hard to predict ordering and to debug | The store becomes a bottleneck and a single point of failure, with concurrency issues |

### c) Server log-analysis engine

**Best style: Pipe-and-Filter.** The work is a continuous stream passing through sequential transformations. Each stage is an independent filter:

```
Ingest stream -> Filter malformed entries -> Mask IP addresses -> Sort by timestamp -> Output
```

**Why it beats Layered**

- Filters are stateless, reusable and composable.
- They can be reordered, replaced or added without touching the others.
- They can run concurrently, so throughput is high.
- Layered architecture models request/response interaction between abstraction levels. It would force each record through every layer and adds no natural support for streaming.

**When MVC is better:** an interactive application where the same data needs multiple views and user-driven updates, such as a web-based log-analysis dashboard with filters, charts and tables. The controller handles user input, the model holds the log data, and the views render it.

---

## Question 4: Gang of Four (GoF) Design Patterns

### a) Three classifications

| Category | Patterns |
|---|---|
| Creational | Singleton, Factory Method (also Abstract Factory, Builder, Prototype) |
| Structural | Adapter, Decorator (also Facade, Proxy, Composite) |
| Behavioral | Strategy, Observer (also Command, Iterator, State) |

### b) Decorator, Adapter and Facade

- **Decorator vs static subclassing:** subclassing fixes behaviour at compile time and causes a class explosion when features combine (`CoffeeWithMilk`, `CoffeeWithMilkAndSugar`, and so on). A decorator wraps an object that has the same interface and adds responsibilities dynamically at runtime. Decorators can be stacked in any order and combination, without changing the original class.
- **Adapter:** converts one existing interface into another that clients expect, so incompatible classes can work together. It usually wraps a single class.
- **Facade:** defines a new, simplified, unified interface to a complex subsystem of many classes, making the subsystem easier to use. It hides complexity and does not convert one interface into another.

### c) Strategy pattern for ride fares

The fare algorithm must be selectable and swappable at runtime, so **Strategy** fits.

```java
// Strategy interface
interface FareStrategy {
    double calculateFare(double distanceKm, double timeMin);
}

// Concrete strategies
class StandardFare implements FareStrategy {
    public double calculateFare(double d, double t) { return d * 20 + t * 2; }
}
class SurgeFare implements FareStrategy {
    private double multiplier;
    SurgeFare(double m) { multiplier = m; }
    public double calculateFare(double d, double t) { return (d * 20 + t * 2) * multiplier; }
}
class DiscountedFare implements FareStrategy {
    public double calculateFare(double d, double t) { return (d * 20 + t * 2) * 0.8; }
}

// Context
class Ride {
    private FareStrategy strategy;
    Ride(FareStrategy s) { strategy = s; }
    void setFareStrategy(FareStrategy s) { strategy = s; }   // switch at runtime
    double getFare(double d, double t) { return strategy.calculateFare(d, t); }
}
```

Class outline:

```
 Ride (Context) ----------------> <<interface>> FareStrategy
 - strategy: FareStrategy              + calculateFare(d, t)
 + setFareStrategy()                     ^         ^         ^
 + getFare()                             |         |         |
                                  StandardFare  SurgeFare  DiscountedFare
```

---

## Question 5: Enterprise Application Architecture and UI Design

### a) UI principles and ORM inheritance mapping

- **Four UI design principles:** user familiarity, consistency, minimal surprise, recoverability. Also: user guidance and user diversity.
- **Fowler's inheritance-mapping strategies:**
  1. Single Table Inheritance
  2. Class Table Inheritance
  3. Concrete Table Inheritance

### b) Page Controller vs Front Controller, and Service Layer

- **Page Controller** has one controller per page or action. It is simple, but with complex navigation each controller repeats common logic such as security, logging and routing. It suits sites with simple navigation.
- **Front Controller** is a single entry point that handles all requests, performs the common tasks centrally, and dispatches to command or handler objects. It suits complex navigation because routing and cross-cutting concerns are in one place, and it is easier to change dynamically.

**Why a Service Layer above the Domain Model:** it defines the application's boundary and a set of operations (use cases) that both the web UI and the REST API call. Business workflows, transaction control and security are therefore written once, in one place, instead of being duplicated in each presentation layer. The domain model stays free of presentation concerns, the clients stay thin, and new clients (a mobile app, say) can be added without touching the domain logic.

### c) Red/green dots only

**Guidelines violated**

1. **Don't use colour as the only means of conveying information.** Colour-blind users, especially those with red-green deficiency, can't tell the dots apart. Colour also doesn't work in monochrome print or on poor displays.
2. **Provide labels and context so the meaning is clear (redundant coding).** There is no legend, label or numeric value, so the user must guess what each dot means.

**Compliant fix**

- Use redundant cues: a check icon with the text "Active" in green, and a cross icon with the text "Failed" in red.
- Show counts (for example "Failed: 12, Active: 348") and a legend.
- Use a colour-blind-safe palette (for example blue and orange) and distinct shapes, such as a circle for active and a triangle for failed.

---


