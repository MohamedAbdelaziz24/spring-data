# JDBC, Hibernate (JPA) and Spring Data in Detail

A guide to how Java applications talk to relational databases, from raw **JDBC**, through **Hibernate / JPA**, up to **Spring Data JPA**, including the annotations you will use every day.

## Table of Contents

1. [The big picture: how the layers fit together](#1-the-big-picture)
2. [JDBC](#2-jdbc)
3. [Spring JDBC (`JdbcTemplate`)](#3-spring-jdbc-jdbctemplate)
4. [ORM, JPA and Hibernate](#4-orm-jpa-and-hibernate)
5. [JPA / Hibernate annotations](#5-jpa--hibernate-annotations)
6. [Relationships](#6-relationships)
7. [Entity lifecycle and the persistence context](#7-entity-lifecycle-and-the-persistence-context)
8. [Fetching, lazy loading and the N+1 problem](#8-fetching-lazy-loading-and-the-n1-problem)
9. [JPQL / HQL](#9-jpql--hql)
10. [Spring Data JPA](#10-spring-data-jpa)
11. [Spring Data annotations](#11-spring-data-annotations)
12. [Transactions](#12-transactions)
13. [Spring Boot configuration](#13-spring-boot-configuration)
14. [Choosing between the options](#14-choosing-between-the-options)
15. [Best practices](#15-best-practices)

---

## 1. The big picture

Each layer is built on top of the one below it:

```
+------------------------------------------------------+
|  Spring Data JPA     (repositories, derived queries)  |  <- least code
+------------------------------------------------------+
|  JPA (specification: jakarta.persistence)             |
|  Hibernate (the most popular JPA implementation)      |
+------------------------------------------------------+
|  JDBC  (java.sql: Connection, Statement, ResultSet)   |
+------------------------------------------------------+
|  JDBC driver (PostgreSQL, MySQL, H2, ...)             |
+------------------------------------------------------+
|  Database                                             |
+------------------------------------------------------+
```

| Technology | What it is |
|---|---|
| **JDBC** | The low-level Java API for running SQL against a database. |
| **Spring JDBC** | A thin Spring helper (`JdbcTemplate`) that removes JDBC boilerplate. |
| **JPA** | A **specification** (an API) for mapping Java objects to tables (ORM). |
| **Hibernate** | The most widely used **implementation** of JPA, with extra features. |
| **Spring Data JPA** | A Spring layer that generates repository implementations on top of JPA/Hibernate. |

> Spring Data JPA does not replace Hibernate. It uses Hibernate underneath (by default in Spring Boot).

Note: since Jakarta EE 9 / Spring Boot 3, the package is `jakarta.persistence.*` (earlier versions used `javax.persistence.*`). This guide uses `jakarta`.

---

## 2. JDBC

**JDBC (Java Database Connectivity)** is the standard API in `java.sql` for working with relational databases. Everything else in this guide ultimately calls JDBC.

### Core types

| Type | Role |
|---|---|
| `DriverManager` / `DataSource` | Obtains a database connection |
| `Connection` | A session with the database; controls transactions |
| `Statement` | Executes a static SQL string |
| `PreparedStatement` | Executes parameterized SQL (precompiled, safe from SQL injection) |
| `CallableStatement` | Calls stored procedures |
| `ResultSet` | The rows returned by a query |

### Query example

```java
import java.sql.*;

public class JdbcDemo {

    private static final String URL = "jdbc:postgresql://localhost:5432/shop";
    private static final String USER = "app";
    private static final String PASSWORD = "secret";

    public static void main(String[] args) throws SQLException {
        String sql = "SELECT id, name, salary FROM employees WHERE salary > ?";

        // try-with-resources closes the connection, statement and result set automatically
        try (Connection con = DriverManager.getConnection(URL, USER, PASSWORD);
             PreparedStatement ps = con.prepareStatement(sql)) {

            ps.setDouble(1, 5000);                       // parameter index starts at 1

            try (ResultSet rs = ps.executeQuery()) {
                while (rs.next()) {
                    long id = rs.getLong("id");
                    String name = rs.getString("name");
                    double salary = rs.getDouble("salary");
                    System.out.println(id + " " + name + " " + salary);
                }
            }
        }
    }
}
```

### Insert, update, delete

```java
String sql = "INSERT INTO employees (name, salary) VALUES (?, ?)";
try (Connection con = DriverManager.getConnection(URL, USER, PASSWORD);
     PreparedStatement ps = con.prepareStatement(sql, Statement.RETURN_GENERATED_KEYS)) {

    ps.setString(1, "Alice");
    ps.setDouble(2, 7000);
    int rows = ps.executeUpdate();                       // number of affected rows

    try (ResultSet keys = ps.getGeneratedKeys()) {
        if (keys.next()) {
            System.out.println("New id = " + keys.getLong(1));
        }
    }
}
```

### Why `PreparedStatement` and never string concatenation

```java
// DANGEROUS: SQL injection if `name` is "x' OR '1'='1"
String bad = "SELECT * FROM users WHERE name = '" + name + "'";

// SAFE: the value is sent separately from the SQL text
PreparedStatement ps = con.prepareStatement("SELECT * FROM users WHERE name = ?");
ps.setString(1, name);
```

### Transactions in JDBC

By default a connection is in **auto-commit** mode (each statement is its own transaction). For multiple statements that must succeed or fail together:

```java
try (Connection con = DriverManager.getConnection(URL, USER, PASSWORD)) {
    con.setAutoCommit(false);
    try (PreparedStatement debit  = con.prepareStatement("UPDATE accounts SET balance = balance - ? WHERE id = ?");
         PreparedStatement credit = con.prepareStatement("UPDATE accounts SET balance = balance + ? WHERE id = ?")) {

        debit.setDouble(1, 100);  debit.setLong(2, 1);  debit.executeUpdate();
        credit.setDouble(1, 100); credit.setLong(2, 2); credit.executeUpdate();

        con.commit();                    // both succeed
    } catch (SQLException e) {
        con.rollback();                  // neither is applied
        throw e;
    }
}
```

### Batching

```java
try (PreparedStatement ps = con.prepareStatement("INSERT INTO employees (name, salary) VALUES (?, ?)")) {
    for (Employee e : employees) {
        ps.setString(1, e.getName());
        ps.setDouble(2, e.getSalary());
        ps.addBatch();
    }
    ps.executeBatch();                   // one round trip instead of many
}
```

### Connection pooling

Opening a connection is slow. Real applications use a **connection pool** via a `DataSource` (Spring Boot uses **HikariCP** by default). Connections are borrowed from the pool and returned when you call `close()`.

### Drawbacks of raw JDBC

- Lots of repetitive boilerplate (open, prepare, loop, map, close, handle exceptions).
- Checked `SQLException` everywhere.
- Manual mapping between `ResultSet` columns and objects.
- Manual transaction and resource management.

---

## 3. Spring JDBC (`JdbcTemplate`)

`JdbcTemplate` keeps SQL control but removes the boilerplate. It opens and closes connections, handles exceptions (converting them to unchecked `DataAccessException`s), and leaves you to supply only the SQL and the row mapping.

```java
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.jdbc.core.RowMapper;
import org.springframework.stereotype.Repository;

import java.util.List;

@Repository
public class EmployeeJdbcRepository {

    private final JdbcTemplate jdbc;

    public EmployeeJdbcRepository(JdbcTemplate jdbc) {   // Spring Boot auto-configures it
        this.jdbc = jdbc;
    }

    private final RowMapper<Employee> mapper = (rs, rowNum) ->
            new Employee(rs.getLong("id"), rs.getString("name"), rs.getDouble("salary"));

    public List<Employee> findRichEmployees(double minSalary) {
        return jdbc.query("SELECT id, name, salary FROM employees WHERE salary > ?",
                          mapper, minSalary);
    }

    public Employee findById(long id) {
        // throws EmptyResultDataAccessException if no row is found
        return jdbc.queryForObject("SELECT id, name, salary FROM employees WHERE id = ?",
                                   mapper, id);
    }

    public int save(Employee e) {
        return jdbc.update("INSERT INTO employees (name, salary) VALUES (?, ?)",
                           e.getName(), e.getSalary());
    }

    public int updateSalary(long id, double salary) {
        return jdbc.update("UPDATE employees SET salary = ? WHERE id = ?", salary, id);
    }

    public int delete(long id) {
        return jdbc.update("DELETE FROM employees WHERE id = ?", id);
    }
}
```

### Named parameters

```java
NamedParameterJdbcTemplate named = new NamedParameterJdbcTemplate(dataSource);

Map<String, Object> params = Map.of("min", 5000, "dept", "IT");
List<Employee> list = named.query(
        "SELECT * FROM employees WHERE salary > :min AND department = :dept",
        params, mapper);
```

### Other helpers

- `SimpleJdbcInsert`: build inserts from a table name and a map of values.
- `KeyHolder`: retrieve generated keys.
- `BatchPreparedStatementSetter` / `batchUpdate`: efficient batch operations.

---

## 4. ORM, JPA and Hibernate

### The object-relational mismatch

Objects and tables model data differently (inheritance, object references vs. foreign keys, collections vs. join tables, identity vs. primary keys). **ORM (Object-Relational Mapping)** bridges this gap so you work with objects and the framework generates SQL.

### JPA vs Hibernate

- **JPA** (Jakarta Persistence API) defines annotations (`@Entity`, `@Id`, ...), the `EntityManager` API, and the JPQL query language. It is only an interface/specification.
- **Hibernate** implements JPA and adds extras (e.g. `@BatchSize`, `@Formula`, `@NaturalId`, second-level cache, HQL features). Other implementations exist (EclipseLink, OpenJPA).

### Using the `EntityManager` directly (plain JPA)

```java
import jakarta.persistence.EntityManager;
import jakarta.persistence.PersistenceContext;
import org.springframework.stereotype.Repository;
import org.springframework.transaction.annotation.Transactional;

@Repository
public class EmployeeDao {

    @PersistenceContext
    private EntityManager em;

    @Transactional
    public void save(Employee e) {
        em.persist(e);                       // INSERT (on flush/commit)
    }

    public Employee find(Long id) {
        return em.find(Employee.class, id);  // SELECT by primary key
    }

    public List<Employee> findByName(String name) {
        return em.createQuery("SELECT e FROM Employee e WHERE e.name = :name", Employee.class)
                 .setParameter("name", name)
                 .getResultList();
    }

    @Transactional
    public void delete(Long id) {
        Employee e = em.find(Employee.class, id);
        if (e != null) em.remove(e);         // DELETE
    }
}
```

Spring Data JPA wraps all of this so you rarely write it by hand (see section 10).

---

## 5. JPA / Hibernate annotations

### Entity mapping

```java
import jakarta.persistence.*;
import java.math.BigDecimal;
import java.time.LocalDate;

@Entity                                      // this class maps to a table
@Table(name = "employees",                   // table name (default: class name)
       uniqueConstraints = @UniqueConstraint(columnNames = "email"),
       indexes = @Index(name = "idx_emp_name", columnList = "name"))
public class Employee {

    @Id                                      // primary key
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "full_name", nullable = false, length = 100)
    private String name;

    @Column(unique = true, nullable = false)
    private String email;

    @Column(precision = 10, scale = 2)
    private BigDecimal salary;

    private LocalDate hireDate;              // java.time types are supported directly

    @Enumerated(EnumType.STRING)             // store the name, not the ordinal
    private Status status;

    @Transient                               // NOT persisted
    private int temporaryCalculation;

    @Lob                                     // large object (CLOB/BLOB)
    private String biography;

    @Version                                 // optimistic locking
    private Long version;

    protected Employee() { }                 // JPA requires a no-arg constructor (protected is fine)

    // constructor, getters, setters ...
}

enum Status { ACTIVE, ON_LEAVE, TERMINATED }
```

### Annotation reference (core mapping)

| Annotation | Purpose |
|---|---|
| `@Entity` | Marks a class as a persistent entity |
| `@Table` | Customizes the table name, schema, constraints, indexes |
| `@Id` | Primary key field |
| `@GeneratedValue` | How the primary key is generated |
| `@Column` | Column name, length, nullability, uniqueness, precision/scale |
| `@Transient` | Excludes a field from persistence |
| `@Enumerated` | Stores an enum as `STRING` (recommended) or `ORDINAL` |
| `@Lob` | Large object (text or binary) |
| `@Temporal` | Date/time precision for `java.util.Date` (not needed for `java.time`) |
| `@Version` | Version field for optimistic locking |
| `@Embedded` / `@Embeddable` | Reuse a value-object's fields inside the entity's table |
| `@EmbeddedId` / `@IdClass` | Composite primary keys |
| `@Convert` | Custom attribute converter |
| `@Access` | Field vs. property access |

### `@GeneratedValue` strategies

| Strategy | Meaning |
|---|---|
| `IDENTITY` | Database auto-increment column (MySQL, SQL Server, PostgreSQL `serial`/identity). Disables JDBC insert batching. |
| `SEQUENCE` | Database sequence (best performance on PostgreSQL/Oracle; allows batching). |
| `AUTO` | Provider chooses. In Hibernate 6 this is typically a sequence. |
| `TABLE` | Uses a separate table to simulate a sequence (slow, rarely used). |
| (UUID) | `@GeneratedValue` on a `UUID` field generates a random UUID. |

```java
@Id
@GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "emp_seq")
@SequenceGenerator(name = "emp_seq", sequenceName = "employee_seq", allocationSize = 50)
private Long id;
```

### Embeddable example

```java
@Embeddable
public class Address {
    private String street;
    private String city;
    private String zipCode;
}

@Entity
public class Customer {
    @Id @GeneratedValue
    private Long id;

    @Embedded
    private Address address;        // street, city, zip_code columns live in the customer table
}
```

### Inheritance mapping

```java
@Entity
@Inheritance(strategy = InheritanceType.SINGLE_TABLE)   // or JOINED, TABLE_PER_CLASS
@DiscriminatorColumn(name = "type")
public abstract class Payment { @Id @GeneratedValue Long id; double amount; }

@Entity @DiscriminatorValue("CARD")
public class CardPayment extends Payment { String cardNumber; }

@Entity @DiscriminatorValue("PAYPAL")
public class PayPalPayment extends Payment { String email; }
```

| Strategy | Tables | Notes |
|---|---|---|
| `SINGLE_TABLE` | One table for the hierarchy | Fastest; subclass columns must be nullable |
| `JOINED` | One table per class, joined by key | Normalized; needs joins |
| `TABLE_PER_CLASS` | One table per concrete class | Polymorphic queries are costly |

---

## 6. Relationships

### Overview

| Annotation | Example | Default fetch |
|---|---|---|
| `@OneToOne` | User - Profile | `EAGER` |
| `@ManyToOne` | Employee - Department | `EAGER` |
| `@OneToMany` | Department - Employees | `LAZY` |
| `@ManyToMany` | Employee - Projects | `LAZY` |

### One-to-many / many-to-one (bidirectional)

```java
@Entity
public class Department {
    @Id @GeneratedValue
    private Long id;
    private String name;

    // "mappedBy" = the field in Employee that OWNS the relationship
    @OneToMany(mappedBy = "department", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<Employee> employees = new ArrayList<>();

    // helper methods keep both sides in sync
    public void addEmployee(Employee e) {
        employees.add(e);
        e.setDepartment(this);
    }
    public void removeEmployee(Employee e) {
        employees.remove(e);
        e.setDepartment(null);
    }
}

@Entity
public class Employee {
    @Id @GeneratedValue
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY)            // prefer LAZY
    @JoinColumn(name = "department_id")           // the foreign key column
    private Department department;
}
```

Key ideas:

- The **owning side** is the side that holds the foreign key (the `@ManyToOne` side). Only the owning side's changes are written to the database.
- `mappedBy` marks the **inverse side**.
- Always keep both sides in sync with helper methods like `addEmployee`.

### Many-to-many

```java
@Entity
public class Student {
    @Id @GeneratedValue
    private Long id;

    @ManyToMany
    @JoinTable(name = "student_course",
               joinColumns = @JoinColumn(name = "student_id"),
               inverseJoinColumns = @JoinColumn(name = "course_id"))
    private Set<Course> courses = new HashSet<>();
}

@Entity
public class Course {
    @Id @GeneratedValue
    private Long id;

    @ManyToMany(mappedBy = "courses")
    private Set<Student> students = new HashSet<>();
}
```

If the join table needs extra columns (e.g. enrollment date), model it as its own entity with two `@ManyToOne` relationships instead.

### One-to-one

```java
@Entity
public class User {
    @Id @GeneratedValue
    private Long id;

    @OneToOne(cascade = CascadeType.ALL, orphanRemoval = true)
    @JoinColumn(name = "profile_id")
    private Profile profile;
}
```

### Cascade types

| Type | Effect |
|---|---|
| `PERSIST` | Saving the parent also saves children |
| `MERGE` | Merging the parent also merges children |
| `REMOVE` | Deleting the parent also deletes children |
| `REFRESH` | Refreshing the parent refreshes children |
| `DETACH` | Detaching the parent detaches children |
| `ALL` | All of the above |

`orphanRemoval = true` deletes a child row when it is removed from the parent's collection.

> Avoid `CascadeType.REMOVE` / `ALL` on `@ManyToMany`. Deleting one side could remove entities that other parents still use.

---

## 7. Entity lifecycle and the persistence context

The **persistence context** (the `EntityManager` / Hibernate `Session`) is a first-level cache that tracks entities during a transaction.

### Entity states

```
                 persist()                         remove()
   NEW/TRANSIENT ----------> MANAGED (persistent) ----------> REMOVED
   (plain object,              |        ^                        |
    no id/not tracked)         |        | merge() / find()       | flush/commit
                      detach() |        | (returns managed copy) v
                      close()  v        |                    row deleted
                            DETACHED ---+
                     (has id, not tracked)
```

| State | Description |
|---|---|
| **Transient / New** | Created with `new`, not associated with any persistence context |
| **Managed / Persistent** | Tracked by the persistence context; changes are detected |
| **Detached** | Has an identity but the context is closed or the entity was detached |
| **Removed** | Scheduled for deletion |

### Dirty checking (automatic updates)

Inside a transaction you do not need to call `save()` to update a managed entity:

```java
@Transactional
public void giveRaise(Long id) {
    Employee e = em.find(Employee.class, id);   // MANAGED
    e.setSalary(e.getSalary().add(BigDecimal.valueOf(500)));
    // no explicit update call: Hibernate detects the change and runs UPDATE at flush/commit
}
```

### Flush

Hibernate does not send SQL immediately. It batches changes in the context and **flushes** them before a query, at commit, or when you call `flush()`.

### First-level cache

Within one persistence context, loading the same entity by id twice runs only one SELECT. The second call returns the same object.

### `persist` vs `merge`

| `persist(entity)` | `merge(entity)` |
|---|---|
| For **new** entities | For **detached** entities (or new ones) |
| Makes the given instance managed | Copies state onto a managed instance and **returns that instance** |
| Returns `void` | Always use the returned object |

---

## 8. Fetching, lazy loading and the N+1 problem

### Lazy vs eager

- **`LAZY`**: related data is loaded only when first accessed (via a proxy).
- **`EAGER`**: related data is loaded immediately together with the owner.

Prefer `LAZY` everywhere and fetch what you need per use case.

### `LazyInitializationException`

```java
Department d = departmentRepository.findById(1L).get();   // transaction ends here
d.getEmployees().size();                                   // LazyInitializationException
```

The proxy tried to load data after the persistence context closed. Fixes: load what you need inside the transaction, use `JOIN FETCH`, `@EntityGraph`, or map to a DTO. Do not "fix" it by making everything `EAGER`.

### The N+1 problem

```java
List<Department> deps = departmentRepository.findAll();   // 1 query
for (Department d : deps) {
    System.out.println(d.getEmployees().size());            // +1 query per department = N queries
}
```

That is **1 + N** queries. Solutions:

```java
// 1) JOIN FETCH in JPQL
@Query("SELECT DISTINCT d FROM Department d JOIN FETCH d.employees")
List<Department> findAllWithEmployees();

// 2) Entity graph
@EntityGraph(attributePaths = "employees")
List<Department> findAll();

// 3) Hibernate batch fetching (loads collections in groups)
@BatchSize(size = 20)
@OneToMany(mappedBy = "department")
private List<Employee> employees;
```

---

## 9. JPQL / HQL

**JPQL** is an object-oriented query language: you query **entities and their fields**, not tables and columns. **HQL** is Hibernate's superset of JPQL.

```java
// Basic
"SELECT e FROM Employee e WHERE e.salary > :min ORDER BY e.name"

// Join
"SELECT e FROM Employee e JOIN e.department d WHERE d.name = :dept"

// Aggregation
"SELECT d.name, AVG(e.salary) FROM Employee e JOIN e.department d GROUP BY d.name"

// Constructor expression (DTO projection)
"SELECT new com.example.dto.EmployeeDto(e.name, e.salary) FROM Employee e"

// Update / delete (bulk)
"UPDATE Employee e SET e.salary = e.salary * 1.1 WHERE e.department.name = :dept"
```

Other query options: **native SQL** (`createNativeQuery`), the **Criteria API** (type-safe, programmatic), and **named queries** (`@NamedQuery`).

---

## 10. Spring Data JPA

**Spring Data JPA** generates repository implementations at runtime from interfaces, so you write almost no data-access code.

### Dependency (Spring Boot)

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <scope>runtime</scope>
</dependency>
```

This pulls in Hibernate, Spring Data JPA, HikariCP and Spring transaction support.

### Repository hierarchy

```
Repository<T, ID>                       (marker interface)
   └── CrudRepository<T, ID>            save, findById, findAll, deleteById, count, existsById ...
   └── PagingAndSortingRepository<T,ID> findAll(Sort), findAll(Pageable)
          └── JpaRepository<T, ID>      flush, saveAndFlush, deleteAllInBatch, getReferenceById,
                                        and List-returning variants
```

| Interface | Adds |
|---|---|
| `CrudRepository` | Basic create, read, update, delete |
| `PagingAndSortingRepository` | Pagination and sorting |
| `JpaRepository` | JPA-specific operations (flush, batch delete) and `List` return types |
| `JpaSpecificationExecutor` | Dynamic queries with `Specification` |

### Creating a repository

```java
import org.springframework.data.jpa.repository.JpaRepository;

public interface EmployeeRepository extends JpaRepository<Employee, Long> {
    // no implementation needed
}
```

```java
@Service
public class EmployeeService {

    private final EmployeeRepository repository;

    public EmployeeService(EmployeeRepository repository) {
        this.repository = repository;
    }

    public Employee hire(Employee e) {
        return repository.save(e);                       // INSERT or UPDATE
    }

    public Employee get(Long id) {
        return repository.findById(id)
                         .orElseThrow(() -> new IllegalArgumentException("Not found: " + id));
    }

    public List<Employee> all() {
        return repository.findAll();
    }

    public void fire(Long id) {
        repository.deleteById(id);
    }
}
```

`save()` calls `persist` for new entities and `merge` for existing ones. It decides using the id (or the `@Version` field).

### Derived query methods

Spring Data parses the **method name** and builds the query:

```java
public interface EmployeeRepository extends JpaRepository<Employee, Long> {

    List<Employee> findByName(String name);
    List<Employee> findByNameAndStatus(String name, Status status);
    List<Employee> findBySalaryGreaterThan(BigDecimal salary);
    List<Employee> findByNameContainingIgnoreCase(String part);
    List<Employee> findByDepartmentName(String departmentName);       // traverses the relation
    List<Employee> findByHireDateBetween(LocalDate from, LocalDate to);
    List<Employee> findTop3ByOrderBySalaryDesc();
    Optional<Employee> findByEmail(String email);
    boolean existsByEmail(String email);
    long countByStatus(Status status);
    void deleteByStatus(Status status);
}
```

### Keyword reference

| Keyword | Example | Generated condition |
|---|---|---|
| `And` / `Or` | `findByNameAndStatus` | `name = ? and status = ?` |
| `Is`, `Equals` | `findByName` | `name = ?` |
| `Not` | `findByStatusNot` | `status <> ?` |
| `Between` | `findByHireDateBetween` | `hire_date between ? and ?` |
| `LessThan`, `GreaterThan` | `findBySalaryGreaterThan` | `salary > ?` |
| `LessThanEqual`, `GreaterThanEqual` | `findBySalaryGreaterThanEqual` | `salary >= ?` |
| `Like`, `NotLike` | `findByNameLike` | `name like ?` (you supply `%`) |
| `StartingWith`, `EndingWith`, `Containing` | `findByNameContaining` | `name like %?%` |
| `In`, `NotIn` | `findByStatusIn(Collection)` | `status in (...)` |
| `IsNull`, `IsNotNull` | `findByEmailIsNull` | `email is null` |
| `True`, `False` | `findByActiveTrue` | `active = true` |
| `IgnoreCase` | `findByNameIgnoreCase` | case-insensitive compare |
| `OrderBy` | `findByStatusOrderByNameAsc` | `order by name asc` |
| `First`, `Top` | `findTop3By...` | limit results |
| `Distinct` | `findDistinctByName` | `select distinct` |

Prefixes: `find...By`, `read...By`, `get...By`, `query...By`, `count...By`, `exists...By`, `delete...By` / `remove...By`.

### Pagination and sorting

```java
Page<Employee> findByDepartmentName(String name, Pageable pageable);
List<Employee> findByStatus(Status status, Sort sort);
```

```java
Pageable pageable = PageRequest.of(0, 10, Sort.by("salary").descending());   // page index starts at 0
Page<Employee> page = repository.findByDepartmentName("IT", pageable);

page.getContent();         // the rows of this page
page.getTotalElements();   // total rows (runs an extra COUNT query)
page.getTotalPages();
page.hasNext();
```

| Return type | Description |
|---|---|
| `List<T>` | Plain list (no paging info) |
| `Page<T>` | Content + total count + page info (extra COUNT query) |
| `Slice<T>` | Content + "has next" flag only (no COUNT query, cheaper) |

### Custom queries with `@Query`

```java
public interface EmployeeRepository extends JpaRepository<Employee, Long> {

    // JPQL with named parameter
    @Query("SELECT e FROM Employee e WHERE e.salary > :min AND e.status = :status")
    List<Employee> findWellPaid(@Param("min") BigDecimal min, @Param("status") Status status);

    // JPQL with positional parameter
    @Query("SELECT e FROM Employee e WHERE e.email LIKE %?1")
    List<Employee> findByEmailSuffix(String suffix);

    // Native SQL
    @Query(value = "SELECT * FROM employees WHERE salary > :min", nativeQuery = true)
    List<Employee> findWellPaidNative(@Param("min") BigDecimal min);

    // Paging with a custom query (provide a countQuery for complex queries)
    @Query(value = "SELECT e FROM Employee e JOIN e.department d WHERE d.name = :dept",
           countQuery = "SELECT COUNT(e) FROM Employee e WHERE e.department.name = :dept")
    Page<Employee> findByDept(@Param("dept") String dept, Pageable pageable);

    // Modifying query
    @Modifying(clearAutomatically = true)
    @Transactional
    @Query("UPDATE Employee e SET e.status = :status WHERE e.department.id = :deptId")
    int updateStatusForDepartment(@Param("status") Status status, @Param("deptId") Long deptId);
}
```

### Projections

Fetch only the columns you need.

```java
// Interface-based (closed) projection
public interface EmployeeSummary {
    String getName();
    BigDecimal getSalary();
}

List<EmployeeSummary> findByStatus(Status status);

// Class / record-based (DTO) projection
public record EmployeeDto(String name, BigDecimal salary) { }

List<EmployeeDto> findByDepartmentName(String name);
```

### Dynamic queries with Specifications

```java
public interface EmployeeRepository
        extends JpaRepository<Employee, Long>, JpaSpecificationExecutor<Employee> { }

public class EmployeeSpecs {
    public static Specification<Employee> salaryAbove(BigDecimal min) {
        return (root, query, cb) -> cb.greaterThan(root.get("salary"), min);
    }
    public static Specification<Employee> inDepartment(String name) {
        return (root, query, cb) -> cb.equal(root.get("department").get("name"), name);
    }
}

List<Employee> result = repository.findAll(
        Specification.where(EmployeeSpecs.salaryAbove(BigDecimal.valueOf(5000)))
                     .and(EmployeeSpecs.inDepartment("IT")));
```

### Auditing

```java
@Configuration
@EnableJpaAuditing
class JpaConfig { }

@MappedSuperclass
@EntityListeners(AuditingEntityListener.class)
public abstract class Auditable {

    @CreatedDate
    @Column(updatable = false)
    private Instant createdAt;

    @LastModifiedDate
    private Instant updatedAt;

    @CreatedBy
    private String createdBy;          // needs an AuditorAware<String> bean

    @LastModifiedBy
    private String updatedBy;
}

@Entity
public class Employee extends Auditable { /* ... */ }
```

---

## 11. Spring Data annotations

### Spring Data JPA (repository and query level)

| Annotation | Package | Purpose |
|---|---|---|
| `@EnableJpaRepositories` | `org.springframework.data.jpa.repository.config` | Enables scanning for repository interfaces (auto-applied by Spring Boot) |
| `@EntityScan` | `org.springframework.boot.autoconfigure.domain` | Tells Boot where to find `@Entity` classes (when outside the main package) |
| `@Repository` | `org.springframework.stereotype` | Marks a DAO/repository bean and enables persistence exception translation |
| `@NoRepositoryBean` | `org.springframework.data.repository` | Marks a base repository interface that Spring must not instantiate |
| `@Query` | `...data.jpa.repository` | Declares a JPQL or native query on a method |
| `@Param` | `...data.repository.query` | Binds a method parameter to a named query parameter |
| `@Modifying` | `...data.jpa.repository` | Marks an `@Query` as an `UPDATE` / `DELETE` (use `clearAutomatically`, `flushAutomatically`) |
| `@Procedure` | `...data.jpa.repository` | Calls a stored procedure |
| `@EntityGraph` | `...data.jpa.repository` | Defines which associations to fetch eagerly for a query |
| `@Lock` | `...data.jpa.repository` | Sets a lock mode (`PESSIMISTIC_WRITE`, `OPTIMISTIC`, ...) on a query |
| `@QueryHints` / `@QueryHint` | `...data.jpa.repository` | Passes JPA/Hibernate hints (e.g. read-only, cacheable) |
| `@Transactional` | `org.springframework.transaction.annotation` | Declares transaction boundaries |
| `@EnableJpaAuditing` | `...data.jpa.repository.config` | Turns on auditing support |
| `@EnableTransactionManagement` | `org.springframework.transaction.annotation` | Enables `@Transactional` (auto-applied by Boot) |

```java
public interface AccountRepository extends JpaRepository<Account, Long> {

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("SELECT a FROM Account a WHERE a.id = :id")
    Optional<Account> findForUpdate(@Param("id") Long id);

    @EntityGraph(attributePaths = {"owner", "transactions"})
    Optional<Account> findWithDetailsById(Long id);

    @QueryHints(@QueryHint(name = "org.hibernate.readOnly", value = "true"))
    List<Account> findByActiveTrue();
}
```

### Spring Data Commons (store-independent mapping annotations)

These work across Spring Data modules (JPA, MongoDB, Redis, JDBC, ...). With **JPA**, use `jakarta.persistence.Id` instead. The `org.springframework.data.annotation` versions apply to non-JPA stores.

| Annotation | Purpose |
|---|---|
| `@Id` | Identifier (store-independent) |
| `@Transient` | Field is not persisted |
| `@CreatedDate`, `@LastModifiedDate` | Auditing timestamps |
| `@CreatedBy`, `@LastModifiedBy` | Auditing user |
| `@Version` | Optimistic locking |
| `@Persistent`, `@Reference` | Mapping hints (store-dependent) |
| `@PersistenceCreator` | Chooses the constructor used to instantiate an object when reading |
| `@Value` | SpEL expression to compute a mapped value |
| `@ReadOnlyProperty`, `@AccessType` | Property-level behavior |

### Spring Data module-specific examples

| Module | Key annotations |
|---|---|
| **Spring Data MongoDB** | `@Document`, `@Field`, `@Indexed`, `@DBRef` |
| **Spring Data JDBC** | `@Table`, `@Column`, `@MappedCollection`, `@Query` |
| **Spring Data Redis** | `@RedisHash`, `@Indexed` |
| **Spring Data Elasticsearch** | `@Document`, `@Field` |

### Testing annotations

| Annotation | Purpose |
|---|---|
| `@DataJpaTest` | Slice test: loads only JPA components, uses an embedded DB, rolls back after each test |
| `@AutoConfigureTestDatabase` | Controls replacing the real DB with an in-memory one |
| `@Sql` | Runs SQL scripts before or after a test |

```java
@DataJpaTest
class EmployeeRepositoryTest {

    @Autowired
    EmployeeRepository repository;

    @Test
    void findsEmployeesAboveSalary() {
        repository.save(new Employee("Alice", "alice@example.com", BigDecimal.valueOf(7000)));

        List<Employee> result = repository.findBySalaryGreaterThan(BigDecimal.valueOf(5000));

        assertEquals(1, result.size());
    }
}
```

---

## 12. Transactions

A **transaction** groups operations so they follow **ACID**: Atomicity, Consistency, Isolation, Durability.

### `@Transactional`

```java
@Service
public class TransferService {

    private final AccountRepository accounts;

    public TransferService(AccountRepository accounts) {
        this.accounts = accounts;
    }

    @Transactional
    public void transfer(Long fromId, Long toId, BigDecimal amount) {
        Account from = accounts.findById(fromId).orElseThrow();
        Account to   = accounts.findById(toId).orElseThrow();

        from.withdraw(amount);          // dirty checking will UPDATE both
        to.deposit(amount);
        // commit when the method returns; rollback if a RuntimeException escapes
    }
}
```

Spring implements `@Transactional` with a **proxy** around the bean: it begins the transaction before the method, commits afterwards, and rolls back on failure.

### Attributes

```java
@Transactional(
    readOnly = true,                              // hint: no writes, allows optimizations
    propagation = Propagation.REQUIRED,
    isolation = Isolation.READ_COMMITTED,
    timeout = 30,                                 // seconds
    rollbackFor = Exception.class                 // also roll back on checked exceptions
)
```

| Propagation | Meaning |
|---|---|
| `REQUIRED` (default) | Join the existing transaction, or create one if none exists |
| `REQUIRES_NEW` | Always start a new transaction (suspends the current one) |
| `SUPPORTS` | Use a transaction if one exists, otherwise run without |
| `MANDATORY` | Must run inside an existing transaction, else throw |
| `NOT_SUPPORTED` | Run without a transaction (suspends the current one) |
| `NEVER` | Throw if a transaction exists |
| `NESTED` | Savepoint inside the current transaction |

| Isolation | Prevents |
|---|---|
| `READ_UNCOMMITTED` | Nothing (dirty reads possible) |
| `READ_COMMITTED` | Dirty reads |
| `REPEATABLE_READ` | Dirty and non-repeatable reads |
| `SERIALIZABLE` | Dirty reads, non-repeatable reads and phantom reads |

### Common pitfalls

1. **Rollback rules:** by default Spring rolls back only on **unchecked** exceptions (`RuntimeException`, `Error`). For checked exceptions use `rollbackFor`.
2. **Self-invocation:** calling a `@Transactional` method from another method **in the same class** bypasses the proxy, so the annotation has no effect. Move the method to another bean.
3. **Visibility:** `@Transactional` works on `public` methods called from outside the bean.
4. **Swallowed exceptions:** if you catch an exception and do not rethrow it, the transaction commits.
5. **Spring Data repositories** are already transactional: `save` etc. run in a transaction, and query methods are read-only by default. Put `@Transactional` on the **service** method to group several repository calls into one transaction.

### Optimistic vs pessimistic locking

- **Optimistic:** add `@Version`. On update, Hibernate checks the version and throws `OptimisticLockException` if another transaction changed the row. Best for low contention.
- **Pessimistic:** `@Lock(PESSIMISTIC_WRITE)` locks the rows (`SELECT ... FOR UPDATE`). Best when conflicts are frequent.

---

## 13. Spring Boot configuration

`src/main/resources/application.properties`:

```properties
# Data source (HikariCP is used by default)
spring.datasource.url=jdbc:postgresql://localhost:5432/shop
spring.datasource.username=app
spring.datasource.password=secret

# Connection pool
spring.datasource.hikari.maximum-pool-size=10
spring.datasource.hikari.minimum-idle=2

# JPA / Hibernate
spring.jpa.hibernate.ddl-auto=validate
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
spring.jpa.properties.hibernate.jdbc.batch_size=50
spring.jpa.open-in-view=false
```

### `ddl-auto` options

| Value | Behavior | Use for |
|---|---|---|
| `none` | Do nothing | Production |
| `validate` | Check that the schema matches the entities | Production |
| `update` | Alter the schema to match entities | Quick prototypes only |
| `create` | Drop and recreate at startup | Local testing |
| `create-drop` | Create at startup, drop at shutdown | Tests |

For real projects, manage the schema with a migration tool such as **Flyway** or **Liquibase**, not `update`.

### `open-in-view`

Spring Boot enables "Open EntityManager in View" by default, which keeps the persistence context open during web request rendering. That hides lazy-loading problems and holds database connections longer. Setting `spring.jpa.open-in-view=false` is recommended; fetch what you need in the service layer.

---

## 14. Choosing between the options

| | Raw JDBC | `JdbcTemplate` | JPA / Hibernate | Spring Data JPA |
|---|---|---|---|---|
| Boilerplate | Very high | Low | Medium | Very low |
| You write | SQL + mapping + resource handling | SQL + mapping | Entities + queries | Entities + interfaces |
| Object mapping | Manual | Manual (`RowMapper`) | Automatic | Automatic |
| Control over SQL | Full | Full | Partial (JPQL, native) | Partial |
| Caching, dirty checking, relations | No | No | Yes | Yes |
| Learning curve | Low | Low | High | Medium |
| Best for | Learning, tiny tools | Reporting, complex SQL, bulk ops | Rich domain models | Typical CRUD applications |

You can mix them in one project: for example, Spring Data JPA for everyday CRUD and `JdbcTemplate` for heavy reports or bulk operations.

---

## 15. Best practices

- **Prefer `LAZY`** fetching, and fetch what you need explicitly (`JOIN FETCH`, `@EntityGraph`, DTO projections).
- **Watch for N+1** queries. Turn on `show-sql` or a query logger in development.
- **Use `@Enumerated(EnumType.STRING)`**, not `ORDINAL`. Reordering the enum would corrupt existing data.
- **Keep both sides of bidirectional relations in sync** with helper methods.
- **Define `equals` and `hashCode` carefully** on entities (for example, based on a business key, or on the id with null handling). Do not include lazy collections.
- **Do not expose entities directly in REST APIs.** Use DTOs to avoid lazy-loading errors, over-posting and accidental data leaks.
- **Put `@Transactional` on the service layer**, not on controllers or repositories.
- **Use `readOnly = true`** for read-only service methods.
- **Use `BigDecimal` for money**, never `double`.
- **Manage schema with migrations** (Flyway or Liquibase) and set `ddl-auto` to `validate` or `none` in production.
- **Set `spring.jpa.open-in-view=false`** and design your fetch strategy deliberately.
- **Use pagination** for large result sets. Never load unbounded tables with `findAll()`.
- **Use `PreparedStatement` / named parameters** always, never concatenate user input into SQL or JPQL.
- **Use batch operations** (`jdbc.batch_size`, `saveAll`, `JdbcTemplate.batchUpdate`) for large inserts. Note that `IDENTITY` ids disable Hibernate insert batching, so prefer `SEQUENCE` for bulk inserts.

---

## Further reading

- [Spring Data JPA Reference](https://docs.spring.io/spring-data/jpa/reference/)
- [Spring Framework: Data Access](https://docs.spring.io/spring-framework/reference/data-access.html)
- [Hibernate ORM Documentation](https://hibernate.org/orm/documentation/)
- [Jakarta Persistence Specification](https://jakarta.ee/specifications/persistence/)
- [Java JDBC Tutorial (Oracle)](https://docs.oracle.com/javase/tutorial/jdbc/)
