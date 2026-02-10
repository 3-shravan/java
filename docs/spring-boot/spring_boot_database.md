# 🗃️ Spring Boot & Databases – From Absolute Scratch

> 🎯 **Audience:** Absolute beginner &nbsp;|&nbsp; **Goal:** Understand JDBC → JPA → Hibernate → Spring Boot → MySQL → PostgreSQL → MongoDB and **build real projects**

---

## 📑 Table of Contents

| Part     | Section | Topic                                                                                                           |
| -------- | ------- | --------------------------------------------------------------------------------------------------------------- |
| **📗 A** | 1       | [What is a Database?](#1-what-is-a-database)                                                                    |
|          | 2       | [The Evolution of Data Storage](#2-the-evolution-of-data-storage)                                               |
|          | 3       | [SQL & CRUD — The Language of Databases](#3-sql--crud--the-language-of-databases)                               |
|          | 4       | [JDBC — How Java Talks to Databases](#4-jdbc--how-java-talks-to-databases)                                      |
|          | 5       | [Connection Pooling & HikariCP](#5-connection-pooling--hikaricp)                                                |
|          | 6       | [The Evolution: JDBC → JdbcTemplate → JPA → Spring Data](#6-the-evolution-jdbc--jdbctemplate--jpa--spring-data) |
|          | 7       | [Spring Boot — The Orchestrator](#7-spring-boot--the-orchestrator)                                              |
|          | 8       | [NoSQL & MongoDB](#8-nosql--mongodb)                                                                            |
|          | 9       | [Key Definitions Glossary](#9-key-definitions-glossary)                                                         |
| **📘 B** | 10      | [Project Setup — Pure JDBC](#10-project-setup--pure-jdbc-from-scratch)                                          |
|          | 11      | [Folder Structure — Pure JDBC](#11-folder-structure--pure-jdbc)                                                 |
|          | 12      | [Implementation — Pure JDBC Full CRUD](#12-implementation--pure-jdbc-full-crud)                                 |
|          | 13      | [Statement vs PreparedStatement](#13-statement-vs-preparedstatement)                                            |
|          | 14      | [Transactions in JDBC](#14-transactions-in-jdbc-commit--rollback)                                               |
| **📙 C** | 15      | [Project Setup — Spring Boot JDBC](#15-project-setup--spring-boot-jdbc)                                         |
|          | 16      | [Folder Structure — Spring Boot JDBC](#16-folder-structure--spring-boot-jdbc)                                   |
|          | 17      | [Implementation — Spring Boot JDBC Full CRUD](#17-implementation--spring-boot-jdbc-full-crud)                   |
| **📕 D** | 18      | [Spring Data JPA Full CRUD (MySQL)](#18-spring-data-jpa-full-crud-mysql)                                        |
|          | 19      | [Switching to PostgreSQL](#19-switching-to-postgresql)                                                          |
| **📒 E** | 20      | [Spring Boot MongoDB Full CRUD](#20-spring-boot-mongodb-full-crud)                                              |
| **📓 F** | 21      | [The Evolution at a Glance](#21-the-evolution-at-a-glance--how-everything-connects)                             |

---

---

# 📗 PART A – THEORY & MENTAL MODEL

---

## 1. What is a Database?

> 💡 **One-liner:** A database is software that **stores data permanently on disk** and lets programs read/write through a structured interface.

**Your app** uses RAM (fast, temporary) → **Database** uses disk (persistent, survives restarts)

```
  🖥️ Your Application (RAM)          💾 Database (Disk)
  ┌───────────────────────┐          ┌───────────────────────┐
  │  processes data        │  ──────→ │  stores data           │
  │  loses on restart ❌   │  ←────── │  survives restart ✅   │
  └───────────────────────┘          └───────────────────────┘
```

### Two Families of Databases

|               | 🏛️ Relational (SQL)              | 📄 Document (NoSQL)            |
| ------------- | -------------------------------- | ------------------------------ |
| **Examples**  | MySQL, PostgreSQL, Oracle        | MongoDB, CouchDB               |
| **Stores as** | Tables (rows & columns)          | Documents (JSON-like)          |
| **Schema**    | Fixed — every row same structure | Flexible — each doc can differ |
| **Query**     | SQL                              | MongoDB Query Language         |
| **Best for**  | Structured business data         | Flexible / evolving data       |

> 📌 This document focuses on **relational databases** first (JDBC, JPA, Spring Data) → then covers MongoDB separately.

---

## 2. The Evolution of Data Storage

```
  1950s          1960s           1970            1970s–80s        2000s–2010s
  ─────          ─────           ────            ─────────        ───────────
  📄 Flat Files → 🌳 Hierarchical → 🏛️ Relational → 📝 SQL Born → 🌐 NoSQL
  (.txt lines)    (tree/graph)     (Edgar Codd)    (MySQL, PG)    (MongoDB)
```

| Era                    | Model                             | Problem it Solved                   | New Problem it Created              |
| ---------------------- | --------------------------------- | ----------------------------------- | ----------------------------------- |
| **1950s** Flat Files   | `.txt` with comma-separated lines | First persistent storage            | Slow, fragile, no querying          |
| **1960s** Hierarchical | Tree structures (IBM IMS)         | Faster navigation                   | Structure change = rewrite all code |
| **1970** Relational    | Tables + declarative queries      | Data independence from code         | Needed a standard language          |
| **1970s** SQL          | Structured Query Language         | Universal database language         | Rigid schema, hard to scale         |
| **2000s** NoSQL        | Documents, key-value, graphs      | Horizontal scaling, flexible schema | No joins, eventual consistency      |

<details>
<summary>📖 <b>Click for deeper history</b></summary>

**Edgar F. Codd (1970)** — An IBM researcher who proposed the relational model: data stored in simple tables (relations), accessed through a declarative language. You tell the DB _what_ you want, not _how_ to get it. This idea is the foundation of MySQL, PostgreSQL, Oracle — and everything else in this document.

**SEQUEL → SQL** — IBM built SEQUEL (Structured English Query Language) to make Codd's model practical. Later renamed SQL. By the 1990s, every major database vendor adopted it.

**The NoSQL movement** — Google (BigTable), Amazon (DynamoDB), and Facebook needed to scale beyond what single-server SQL could handle. They sacrificed joins and rigid schemas for horizontal scalability. "NoSQL" = "Not Only SQL" — it's a complement, not a replacement.

</details>

---

## 3. SQL & CRUD — The Language of Databases

> 💡 **SQL (Structured Query Language)** = a declarative language to talk to relational databases. You say _what_ you want; the DB figures out _how_.

### The 4 CRUD Operations

| Operation  | SQL      | Example                                                    |
| ---------- | -------- | ---------------------------------------------------------- |
| **C**reate | `INSERT` | `INSERT INTO students (name, age) VALUES ('Shravan', 22);` |
| **R**ead   | `SELECT` | `SELECT * FROM students WHERE age > 20;`                   |
| **U**pdate | `UPDATE` | `UPDATE students SET age = 23 WHERE name = 'Shravan';`     |
| **D**elete | `DELETE` | `DELETE FROM students WHERE name = 'Shravan';`             |

> 🔑 Every app you'll ever build — raw JDBC, JdbcTemplate, JPA, Spring Data — ultimately performs CRUD. The frameworks just change **how much SQL you write yourself**.

---

## 4. JDBC — How Java Talks to Databases

### The Core Problem

```
  ┌─────────────────┐                    ┌─────────────────┐
  │  ☕ Java App     │  ── How? ──────→  │  🐬 MySQL DB    │
  │  (runs in JVM)  │                    │  (separate server│
  │                 │                    │   on port 3306)  │
  └─────────────────┘                    └─────────────────┘
       Different process                    Different process
       Different memory                     Different memory
```

> ☕ **Java** and 🐬 **MySQL** are two independent programs. They can only talk over a **network connection**. In the 1990s, every DB vendor had its own proprietary Java library — switching DBs meant rewriting everything. Sun Microsystems created **JDBC** as a universal standard.

### What JDBC Is

> 💡 **JDBC (Java Database Connectivity)** = standard interfaces in `java.sql` package (since JDK 1.1, 1997). Built into Java. Not a framework.

### The Two Pieces

| Piece           | What it is                                                 | Who provides it | Analogy                           |
| --------------- | ---------------------------------------------------------- | --------------- | --------------------------------- |
| **JDBC API**    | Interfaces: `Connection`, `PreparedStatement`, `ResultSet` | Oracle (Java)   | 🔌 The **plug shape** (universal) |
| **JDBC Driver** | `.jar` implementing those interfaces for a specific DB     | DB Vendor       | 🔌 The **adapter** (DB-specific)  |

### Architecture Flow

```
  ☕ YOUR JAVA CODE
       ↓
  📦 JDBC API (java.sql interfaces)
  │  DriverManager  → manages drivers, creates connections
  │  Connection     → represents a DB session
  │  PreparedStatement → sends parameterized SQL (✅ safe)
  │  ResultSet      → holds SELECT results (rows)
       ↓
  🔌 JDBC DRIVER (.jar from DB vendor)
  │  Translates JDBC calls → DB-specific wire protocol
       ↓
  💾 DATABASE (MySQL / PostgreSQL / H2)
```

### JDBC Drivers Reference

| Database   | Maven Artifact      | Driver Class               | Port |
| ---------- | ------------------- | -------------------------- | ---- |
| MySQL      | `mysql-connector-j` | `com.mysql.cj.jdbc.Driver` | 3306 |
| PostgreSQL | `postgresql`        | `org.postgresql.Driver`    | 5432 |
| H2 (test)  | `h2`                | `org.h2.Driver`            | —    |

### JDBC URL Format

```
jdbc:<db-type>://<host>:<port>/<database-name>
```

| Database   | URL Example                                   |
| ---------- | --------------------------------------------- |
| MySQL      | `jdbc:mysql://localhost:3306/student_db`      |
| PostgreSQL | `jdbc:postgresql://localhost:5432/student_db` |
| H2 Memory  | `jdbc:h2:mem:testdb`                          |

### The 5-Step JDBC Workflow

```
  Step 1 → 📦 Load Driver          (automatic since Java 6+)
  Step 2 → 🔗 Get Connection       DriverManager.getConnection(url, user, pass)
  Step 3 → 📝 Create Statement     con.prepareStatement(sql)
  Step 4 → ▶️  Execute SQL          ps.executeUpdate() or ps.executeQuery()
  Step 5 → 🔒 Close Everything     try-with-resources (auto-close)
```

<details>
<summary>📖 <b>Click for step-by-step explanation</b></summary>

- **Step 1** is invisible — Java auto-discovers drivers via `META-INF/services` since Java 6+
- **Step 2** opens a TCP socket to the DB server, authenticates (user/pass), and returns a `Connection` object
- **Step 3** sends SQL to the DB for compilation; `?` placeholders mark where parameters go
- **Step 4** sends parameter values and reads the result — `executeUpdate()` for INSERT/UPDATE/DELETE (returns row count), `executeQuery()` for SELECT (returns `ResultSet`)
- **Step 5** releases the connection so the DB can serve other clients — `try-with-resources` guarantees closure even if an exception occurs

This 5-step ceremony repeats in every DAO method. It works, but it's verbose — which is exactly why JdbcTemplate and JPA were invented.

</details>

---

## 5. Connection Pooling & HikariCP

### The Problem: Connections Are Expensive

Every `DriverManager.getConnection()` call does this:

1. 🌐 **TCP handshake** — opens a network socket
2. 🔑 **Authentication** — checks username/password/permissions
3. 🧠 **Memory allocation** — server reserves buffers for this session

> ⚡ This takes **20–100ms per connection** — far longer than the actual SQL query (~2ms). In a web app handling hundreds of requests/sec, this is **catastrophically slow**.

### The Solution: Connection Pooling

```
  ❌ WITHOUT POOL                          ✅ WITH POOL (HikariCP)
  ──────────────                          ─────────────────────
  Req 1 → open (50ms) → query → close     App starts → pool opens 5 connections
  Req 2 → open (50ms) → query → close     Req 1 → borrow (0.01ms) → query → return
  Req 3 → open (50ms) → query → close     Req 2 → borrow (0.01ms) → query → return
  Total: ~156ms                            Total: ~6ms
```

### HikariCP at a Glance

| Fact               | Detail                                         |
| ------------------ | ---------------------------------------------- |
| **What**           | Fastest JDBC connection pool in Java           |
| **Name**           | Japanese for "light" (光)                      |
| **Default in**     | Spring Boot (auto-included)                    |
| **You configure**  | Nothing for basic use                          |
| **In pure JDBC**   | Not included — you manage connections manually |
| **In Spring Boot** | Built-in from the start                        |

<details>
<summary>📖 <b>Click for how pooling works internally</b></summary>

When your application starts, HikariCP opens a configured number of database connections (default: 10) and keeps them alive in a pool. When your code needs a connection, it **borrows** one from the pool — this is nearly instant because the TCP socket is already open and authenticated. When your code is done, it **returns** the connection to the pool rather than closing it. The connection stays alive, ready for the next request.

This means the expensive operations (TCP handshake, authentication, memory allocation) happen **once at startup**, not on every single request. In Spring Boot, this is all automatic — you never write a single line of pool management code.

</details>

---

## 6. The Evolution: JDBC → JdbcTemplate → JPA → Spring Data

### Why Raw JDBC Wasn't Enough

| 😩 Pain Point         | What it means                                              |
| --------------------- | ---------------------------------------------------------- |
| 🔁 **Boilerplate**    | Same open/close/try-catch ceremony in every method         |
| 🔄 **Manual mapping** | `rs.getInt("id")`, `rs.getString("name")` for every column |
| 📝 **SQL as strings** | No compile-time checks — typos only show up at runtime     |
| 🔌 **Leak-prone**     | Forget to close one connection → cascading failures        |
| 🐌 **No caching**     | Every query hits the DB directly                           |

### The Evolution (Each Solves the Previous Layer's Problems)

```
  📉 MORE BOILERPLATE                              📈 MORE AUTOMATION
  ←─────────────────────────────────────────────────────────────────→

  ┌─────────────┐   ┌─────────────┐   ┌─────────────┐   ┌─────────────┐
  │  Raw JDBC   │ → │ JdbcTemplate│ → │  Hibernate  │ → │ Spring Data │
  │  (1997)     │   │  (2003)     │   │  (2001/JPA) │   │  JPA (2011) │
  └─────────────┘   └─────────────┘   └─────────────┘   └─────────────┘
   You do ALL:        Spring handles:   Hibernate:        Spring generates:
   - Connection       - Connections     - Generates SQL   - ENTIRE
   - SQL              - Exceptions      - Maps objects      implementation
   - Mapping          - Closing         - Caches          - From interface
   - Closing                                                alone
   ~150 lines          ~80 lines        ~40 lines          ~20 lines
```

| Approach            | SQL by you? | Connection by you? |  Mapping by you?  | Lines |
| ------------------- | :---------: | :----------------: | :---------------: | :---: |
| **Raw JDBC**        |   ✅ Yes    |       ✅ Yes       |      ✅ Yes       | ~150  |
| **JdbcTemplate**    |   ✅ Yes    |      ❌ Auto       |   ✅ RowMapper    |  ~80  |
| **JPA / Hibernate** |   ❌ Auto   |      ❌ Auto       | ❌ Auto (@Entity) |  ~40  |
| **Spring Data JPA** |   ❌ Auto   |      ❌ Auto       |      ❌ Auto      |  ~20  |

<details>
<summary>📖 <b>Click for JPA vs Hibernate vs Spring Data JPA explained</b></summary>

**The Object-Relational Mismatch** — Java thinks in objects (`Student`), databases think in tables (rows/columns). This gap is the "impedance mismatch." Raw JDBC forces you to bridge it manually every time.

**JPA (Java Persistence API)** — A _specification_ by Sun/Oracle that defines annotations (`@Entity`, `@Id`, `@Column`) and interfaces (`EntityManager`) for mapping objects to tables. JPA itself is just a document — no runnable code.

**Hibernate** — The most popular _implementation_ of JPA. Created by Gavin King (2001), it was so successful that JPA was modeled after it. Hibernate reads your `@Entity` annotations, builds an internal schema model, and generates SQL automatically. When you call `save(student)`, Hibernate generates `INSERT INTO students ...` and sends it via JDBC.

**The call chain:** `Your code → @Entity annotations → Hibernate → JDBC → Driver → Database`

JDBC never goes away — it just gets buried under layers of abstraction.

**Spring Data JPA** — Sits on top of Hibernate. You define an _interface_ extending `JpaRepository<Student, Long>`, and Spring auto-generates a complete implementation at startup: `save()`, `findAll()`, `findById()`, `deleteById()`, `count()` — all without writing a single line of SQL or implementation code.

</details>

---

## 7. Spring Boot — The Orchestrator

> 💡 **Spring Boot** is not a database technology — it's an opinionated framework that **auto-configures** JDBC, Hibernate, JPA, HikariCP, and more from your dependencies.

### What Spring Boot Auto-Configures

When you add `spring-boot-starter-data-jpa`:

- ✅ Detects the database driver on classpath
- ✅ Creates a `DataSource` with **HikariCP** pool
- ✅ Configures **Hibernate** as JPA implementation
- ✅ Scans for `@Entity` classes and `JpaRepository` interfaces
- ✅ Sets up transaction management

> You provide only **3 things** in `application.properties`: URL, username, password. That's it.

### The Layered Architecture (Used in EVERY Spring Boot project)

```
  HTTP Request
       ↓
  ┌─────────────────────┐
  │  🌐 Controller      │  → receives request, returns JSON
  └────────┬────────────┘
           ↓
  ┌─────────────────────┐
  │  ⚙️ Service          │  → business rules, validation
  └────────┬────────────┘
           ↓
  ┌─────────────────────┐
  │  🗄️ Repository       │  → talks to DB (JdbcTemplate / JPA / Mongo)
  └────────┬────────────┘
           ↓
  ┌─────────────────────┐
  │  💾 Database         │  → MySQL / PostgreSQL / MongoDB
  └─────────────────────┘
```

| Layer      | Annotation        | Rule                               |
| ---------- | ----------------- | ---------------------------------- |
| Controller | `@RestController` | HTTP in/out only. No DB code.      |
| Service    | `@Service`        | Business logic only. No HTTP.      |
| Repository | `@Repository`     | DB access only. No business logic. |

> 🔑 **Each layer talks ONLY to the layer directly below it. Never skip layers.**

---

## 8. NoSQL & MongoDB

> 💡 **MongoDB** = document database. Stores JSON-like documents instead of table rows. No JDBC. No JPA. Its own driver + own Spring Data module.

| Concept           |           SQL (MySQL)            |       NoSQL (MongoDB)       |
| ----------------- | :------------------------------: | :-------------------------: |
| Storage unit      |              Table               |         Collection          |
| Data unit         |               Row                |       Document (JSON)       |
| Schema            |          Fixed columns           |       Flexible fields       |
| Relationships     |       Foreign keys + JOINs       | Embedded docs or references |
| Spring annotation |            `@Entity`             |         `@Document`         |
| Spring repository |         `JpaRepository`          |      `MongoRepository`      |
| Architecture      | Controller → Service → Repo → DB |          **Same!**          |

<details>
<summary>📖 <b>Click for when to use MongoDB vs SQL</b></summary>

**Use SQL (MySQL/PostgreSQL) when:**

- Data has clear, fixed structure (users, orders, products)
- You need relationships between tables (foreign keys, joins)
- Data integrity and ACID transactions are critical
- This covers ~90% of business applications

**Use MongoDB when:**

- Each record can have different fields (product catalogues with varying attributes)
- Schema changes frequently during development
- You need horizontal scaling across many servers
- You're storing semi-structured data (logs, analytics events, IoT sensor data)

</details>

---

## 9. Key Definitions Glossary

| Term                   | Definition                                                                   |
| ---------------------- | ---------------------------------------------------------------------------- |
| **Database**           | Software that stores data on disk with a query interface                     |
| **SQL**                | Structured Query Language — declarative language for relational DBs          |
| **CRUD**               | Create, Read, Update, Delete — the 4 basic operations                        |
| **JDBC**               | Java Database Connectivity — standard API in `java.sql`                      |
| **Driver**             | Vendor `.jar` implementing JDBC interfaces for a specific DB                 |
| **Connection**         | Open network session between Java app and database                           |
| **PreparedStatement**  | Pre-compiled SQL with `?` placeholders — safe from injection                 |
| **ResultSet**          | Object holding rows from a SELECT query                                      |
| **SQL Injection**      | Attack where user input is treated as SQL — prevented by `PreparedStatement` |
| **DAO**                | Data Access Object — class that handles all DB operations for a table        |
| **POJO**               | Plain Old Java Object — fields + getters/setters, nothing else               |
| **try-with-resources** | Java 7+ feature that auto-closes `Connection`, `Statement`, etc.             |
| **Transaction**        | Group of SQL that ALL succeed (commit) or ALL undo (rollback)                |
| **Connection Pool**    | Cache of reusable DB connections (no open/close overhead)                    |
| **HikariCP**           | Fastest JDBC pool — default in Spring Boot                                   |
| **JPA**                | Java Persistence API — specification for object↔table mapping                |
| **Hibernate**          | Most popular JPA implementation — generates SQL from `@Entity`               |
| **Spring Data JPA**    | Auto-generates repository implementations from interfaces                    |
| **JdbcTemplate**       | Spring wrapper for raw JDBC — you write SQL, Spring handles the rest         |
| **ORM**                | Object-Relational Mapping — auto-converting between Java objects and DB rows |

---

---

# 📘 PART B – PURE JDBC PROJECT (NO SPRING BOOT)

---

## 10. Project Setup — Pure JDBC from Scratch

> **What we're building:** A plain Java + Maven project that connects to MySQL
> using raw JDBC. No Spring, no frameworks. Just Java + a driver.

### Step 1 — Install Prerequisites

You need three things installed on your machine:

- **Java 17+** — to compile and run Java code → [adoptium.net](https://adoptium.net)
- **Maven** — to manage dependencies (download the driver jar automatically) → [maven.apache.org](https://maven.apache.org)
- **MySQL 8+** — the database server → [dev.mysql.com/downloads](https://dev.mysql.com/downloads)

### Step 2 — Create the MySQL Database

Open MySQL terminal or MySQL Workbench and run:

```sql
-- ┌─────────────────────────────────────────┐
-- │  Create the database and table first    │
-- └─────────────────────────────────────────┘

CREATE DATABASE IF NOT EXISTS student_db;
USE student_db;

CREATE TABLE IF NOT EXISTS students (
    id    INT            PRIMARY KEY AUTO_INCREMENT,
    name  VARCHAR(100)   NOT NULL,
    email VARCHAR(150)   UNIQUE NOT NULL,
    age   INT            NOT NULL
);
```

### Step 3 — Create the Maven Project

```bash
  mvn archetype:generate "-DgroupId=com.example" "-DartifactId=jdbc-pure-demo" "-DarchetypeArtifactId=maven-archetype-quickstart" "-DinteractiveMode=false"
```

### Step 4 — Add MySQL Driver to pom.xml

```xml
<project>
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.example</groupId>
    <artifactId>jdbc-pure-demo</artifactId>
    <version>1.0-SNAPSHOT</version>

    <properties>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>
    </properties>

    <dependencies>
        <!-- ✅ MySQL JDBC Driver — this is what connects Java to MySQL -->
        <dependency>
            <groupId>com.mysql</groupId>
            <artifactId>mysql-connector-j</artifactId>
            <version>8.3.0</version>
        </dependency>
    </dependencies>
</project>
```

> **Why this dependency?** Java provides the JDBC _interfaces_ (`Connection`, `Statement`),
> but MySQL provides the _implementation_ (the driver). Without this jar, Java cannot talk to MySQL.

### Step 5 — Build

```bash
cd jdbc-pure-demo
mvn clean compile
```

---

## 11. Folder Structure — Pure JDBC

```
jdbc-pure-demo/
│
├── pom.xml                                    ← dependencies (MySQL driver)
│
└── src/main/java/com/example/
    │
    ├── config/
    │   └── DBConnection.java                  ← 🔌 Connection factory
    │                                             WHY: centralise DB credentials
    │                                             so you don't repeat them everywhere
    │
    ├── model/
    │   └── Student.java                       ← 📦 POJO / data carrier
    │                                             WHY: represents one row of the
    │                                             students table as a Java object
    │
    ├── dao/
    │   └── StudentDao.java                    ← 🗄️ Data Access Object
    │                                             WHY: all SQL operations live here
    │                                             keeps DB code separate from logic
    │
    └── App.java                               ← 🚀 Entry point (main method)
                                                  WHY: runs and tests everything
```

### Why this structure?

This follows the **DAO Pattern** — the industry-standard way to organise JDBC code:

- **config/** — DB connection details only. No business logic, no SQL queries.
- **model/** — Java representation of a database row. No DB code, just fields and getters/setters.
- **dao/** — All SQL operations (INSERT, SELECT, UPDATE, DELETE). No printing, no user input.
- **App.java** — Entry point that calls DAO methods and prints results. Orchestrates everything.

> Each layer has exactly one job. This separation makes code easy to read, test, and change.

---

## 12. Implementation — Pure JDBC Full CRUD

### 12.1 — DBConnection.java (Connection Factory)

> **What:** Creates and returns a new database connection.
> **Why:** So every DAO method doesn't have to hardcode the URL/user/password.

```java
package com.example.config;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;

/**
 * 🔌 DBConnection — centralised database connection factory.
 *
 * DriverManager.getConnection() opens a NEW TCP connection
 * to the MySQL server every time it's called.
 *
 * In production, you'd use a Connection Pool (like HikariCP)
 * instead of opening new connections each time.
 */
public class DBConnection {

    // ── DB Credentials ──────────────────────────────────────
    private static final String URL  = "jdbc:mysql://localhost:3306/student_db";
    private static final String USER = "root";
    private static final String PASS = "password";

    // ── Factory Method ──────────────────────────────────────
    public static Connection getConnection() throws SQLException {
        return DriverManager.getConnection(URL, USER, PASS);
    }
}
```

### 12.2 — Student.java (Model / POJO)

> **What:** A plain Java class that mirrors one row of the `students` table.
> **Why:** Instead of passing loose variables (`name`, `email`, `age`) everywhere,
> we wrap them in a **single object** — cleaner, type-safe, reusable.

```java
package com.example.model;

/**
 * 📦 Student — a POJO (Plain Old Java Object).
 *
 * Each field maps to a column in the `students` table:
 *   id    → INT PRIMARY KEY AUTO_INCREMENT
 *   name  → VARCHAR(100)
 *   email → VARCHAR(150) UNIQUE
 *   age   → INT
 */
public class Student {

    private int    id;
    private String name;
    private String email;
    private int    age;

    // ── Constructors ────────────────────────────────────────

    /** Used when READING from DB (id is known) */
    public Student(int id, String name, String email, int age) {
        this.id    = id;
        this.name  = name;
        this.email = email;
        this.age   = age;
    }

    /** Used when INSERTING (id is auto-generated by DB) */
    public Student(String name, String email, int age) {
        this.name  = name;
        this.email = email;
        this.age   = age;
    }

    // ── Getters ─────────────────────────────────────────────
    public int    getId()    { return id;    }
    public String getName()  { return name;  }
    public String getEmail() { return email; }
    public int    getAge()   { return age;   }

    // ── Setters ─────────────────────────────────────────────
    public void setId(int id)        { this.id = id;       }
    public void setName(String name) { this.name = name;   }
    public void setEmail(String email){ this.email = email; }
    public void setAge(int age)      { this.age = age;     }

    // ── toString (for printing) ─────────────────────────────
    @Override
    public String toString() {
        return "Student { id=" + id
             + ", name='" + name + '\''
             + ", email='" + email + '\''
             + ", age=" + age + " }";
    }
}
```

### 12.3 — StudentDao.java (Data Access Object)

> **What:** Contains ALL database operations for the `students` table.
> **Why:** By putting every SQL query inside one class, the rest of your app
> never touches `Connection`, `PreparedStatement`, or `ResultSet` — clean separation.

```java
package com.example.dao;

import com.example.config.DBConnection;
import com.example.model.Student;

import java.sql.*;
import java.util.ArrayList;
import java.util.List;
import java.util.Optional;

/**
 * 🗄️ StudentDao — Data Access Object for the `students` table.
 *
 * Every method follows the same pattern:
 *   1. Write the SQL string with ? placeholders
 *   2. Open Connection + PreparedStatement (try-with-resources)
 *   3. Set the ? values
 *   4. Execute
 *   5. Auto-close (handled by try-with-resources)
 */
public class StudentDao {

    // ── CREATE ──────────────────────────────────────────────
    /**
     * Inserts a new student into the database.
     *
     * executeUpdate() is used for INSERT, UPDATE, DELETE
     * — it returns the number of rows affected.
     */
    public void insert(Student s) throws SQLException {
        String sql = "INSERT INTO students (name, email, age) VALUES (?, ?, ?)";
        //                                                     ↑   ↑   ↑
        //                                   placeholders — filled below

        try (Connection con = DBConnection.getConnection();
             PreparedStatement ps = con.prepareStatement(sql)) {

            ps.setString(1, s.getName());   // 1st ? → name
            ps.setString(2, s.getEmail());  // 2nd ? → email
            ps.setInt   (3, s.getAge());    // 3rd ? → age

            int rows = ps.executeUpdate();
            System.out.println("  ✅ " + rows + " row inserted.");
        }
    }

    // ── READ ALL ────────────────────────────────────────────
    /**
     * Returns every student in the table.
     *
     * executeQuery() is used for SELECT
     * — it returns a ResultSet (a cursor over the rows).
     *
     * rs.next() moves the cursor forward; returns false when no more rows.
     */
    public List<Student> findAll() throws SQLException {
        String sql = "SELECT * FROM students ORDER BY id";
        List<Student> list = new ArrayList<>();

        try (Connection con = DBConnection.getConnection();
             PreparedStatement ps = con.prepareStatement(sql);
             ResultSet rs = ps.executeQuery()) {

            while (rs.next()) {
                list.add(new Student(
                    rs.getInt("id"),          // read column by name
                    rs.getString("name"),
                    rs.getString("email"),
                    rs.getInt("age")
                ));
            }
        }
        return list;
    }

    // ── READ ONE ────────────────────────────────────────────
    /**
     * Finds a student by ID. Returns Optional.empty() if not found.
     *
     * Why Optional? So the caller doesn't get a surprise null.
     */
    public Optional<Student> findById(int id) throws SQLException {
        String sql = "SELECT * FROM students WHERE id = ?";

        try (Connection con = DBConnection.getConnection();
             PreparedStatement ps = con.prepareStatement(sql)) {

            ps.setInt(1, id);

            try (ResultSet rs = ps.executeQuery()) {
                if (rs.next()) {
                    return Optional.of(new Student(
                        rs.getInt("id"),
                        rs.getString("name"),
                        rs.getString("email"),
                        rs.getInt("age")
                    ));
                }
            }
        }
        return Optional.empty();
    }

    // ── UPDATE ──────────────────────────────────────────────
    /**
     * Updates an existing student by ID.
     */
    public void update(Student s) throws SQLException {
        String sql = "UPDATE students SET name = ?, email = ?, age = ? WHERE id = ?";

        try (Connection con = DBConnection.getConnection();
             PreparedStatement ps = con.prepareStatement(sql)) {

            ps.setString(1, s.getName());
            ps.setString(2, s.getEmail());
            ps.setInt   (3, s.getAge());
            ps.setInt   (4, s.getId());     // WHERE clause

            int rows = ps.executeUpdate();
            System.out.println("  ✏️ " + rows + " row updated.");
        }
    }

    // ── DELETE ──────────────────────────────────────────────
    /**
     * Deletes a student by ID.
     */
    public void delete(int id) throws SQLException {
        String sql = "DELETE FROM students WHERE id = ?";

        try (Connection con = DBConnection.getConnection();
             PreparedStatement ps = con.prepareStatement(sql)) {

            ps.setInt(1, id);

            int rows = ps.executeUpdate();
            System.out.println("  🗑️ " + rows + " row deleted.");
        }
    }
}
```

### 12.4 — App.java (Entry Point)

> **What:** The `main()` method — runs and tests every CRUD operation.
> **Why:** This is where we orchestrate calls to the DAO.

```java
package com.example;

import com.example.dao.StudentDao;
import com.example.model.Student;

/**
 * 🚀 App — entry point. Demonstrates full CRUD with pure JDBC.
 */
public class App {

    public static void main(String[] args) throws Exception {

        StudentDao dao = new StudentDao();

        // ── CREATE ──────────────────────────────────────────
        System.out.println("\n━━━ CREATE ━━━");
        dao.insert(new Student("Shravan", "shravan@mail.com", 22));
        dao.insert(new Student("Ravi",    "ravi@mail.com",    25));
        dao.insert(new Student("Priya",   "priya@mail.com",   21));

        // ── READ ALL ────────────────────────────────────────
        System.out.println("\n━━━ READ ALL ━━━");
        dao.findAll().forEach(System.out::println);

        // ── READ ONE ────────────────────────────────────────
        System.out.println("\n━━━ READ BY ID ━━━");
        dao.findById(1).ifPresentOrElse(
            s -> System.out.println("  Found: " + s),
            () -> System.out.println("  Not found.")
        );

        // ── UPDATE ──────────────────────────────────────────
        System.out.println("\n━━━ UPDATE ━━━");
        dao.update(new Student(1, "Shravan Kumar", "shravan@mail.com", 23));

        // ── DELETE ──────────────────────────────────────────
        System.out.println("\n━━━ DELETE ━━━");
        dao.delete(2);

        // ── FINAL STATE ─────────────────────────────────────
        System.out.println("\n━━━ FINAL STATE ━━━");
        dao.findAll().forEach(System.out::println);
    }
}
```

### 12.5 — How to Run

```bash
cd jdbc-pure-demo
mvn clean compile exec:java -Dexec.mainClass="com.example.App"
```

Expected output:

```
━━━ CREATE ━━━
  ✅ 1 row inserted.
  ✅ 1 row inserted.
  ✅ 1 row inserted.

━━━ READ ALL ━━━
Student { id=1, name='Shravan', email='shravan@mail.com', age=22 }
Student { id=2, name='Ravi', email='ravi@mail.com', age=25 }
Student { id=3, name='Priya', email='priya@mail.com', age=21 }

━━━ READ BY ID ━━━
  Found: Student { id=1, name='Shravan', email='shravan@mail.com', age=22 }

━━━ UPDATE ━━━
  ✏️ 1 row updated.

━━━ DELETE ━━━
  🗑️ 1 row deleted.

━━━ FINAL STATE ━━━
Student { id=1, name='Shravan Kumar', email='shravan@mail.com', age=23 }
Student { id=3, name='Priya', email='priya@mail.com', age=21 }
```

---

## 13. Statement vs PreparedStatement

`Statement` and `PreparedStatement` both send SQL to the database, but they work very differently, and that difference has serious security and performance implications.

**`Statement`** takes a fully-formed SQL string and sends it to the database as-is. If you build that string by concatenating user input, an attacker can inject malicious SQL into it. This is called **SQL Injection** — one of the most common and devastating web application vulnerabilities.

**`PreparedStatement`** separates the SQL template from the data. The SQL is sent to the database first with `?` placeholders. The actual values are sent separately and are **always treated as data, never as code**. This makes SQL injection impossible by design.

Beyond security, `PreparedStatement` is also faster for repeated queries because the database compiles the SQL template once and reuses the execution plan. `Statement` recompiles every time.

**Rule: Always use `PreparedStatement`. Never use `Statement` in production code.**

### ❌ BAD — SQL Injection attack possible

```java
// 🚫 NEVER concatenate user input into SQL strings
String name = userInput;  // could be: ' OR '1'='1
String sql = "SELECT * FROM students WHERE name = '" + name + "'";
Statement stmt = con.createStatement();
ResultSet rs = stmt.executeQuery(sql);   // HACKED!
```

### ✅ GOOD — Safe with PreparedStatement

```java
// ✅ ALWAYS use ? placeholders
String sql = "SELECT * FROM students WHERE name = ?";
PreparedStatement ps = con.prepareStatement(sql);
ps.setString(1, name);   // value is escaped automatically
ResultSet rs = ps.executeQuery();  // SAFE
```

---

## 14. Transactions in JDBC (Commit / Rollback)

> **Definition:** A **transaction** groups multiple SQL statements into one atomic unit.
> Either ALL succeed (commit) or ALL are undone (rollback).

### When do you need transactions?

- Transferring money (debit + credit must both happen)
- Creating an order + reducing stock (both or neither)

### Code Example

```java
package com.example;

import com.example.config.DBConnection;
import java.sql.*;

/**
 * 🔄 TransactionExample
 *
 * setAutoCommit(false)  → starts a transaction
 * commit()              → saves all changes
 * rollback()            → undoes all changes if anything fails
 */
public class TransactionExample {

    public static void main(String[] args) {

        try (Connection con = DBConnection.getConnection()) {

            // ── Turn off auto-commit (start transaction) ────
            con.setAutoCommit(false);

            try {
                // Step 1: Increase age of student 1
                PreparedStatement ps1 = con.prepareStatement(
                    "UPDATE students SET age = age + 1 WHERE id = ?");
                ps1.setInt(1, 1);
                ps1.executeUpdate();

                // Step 2: Decrease age of student 3
                PreparedStatement ps2 = con.prepareStatement(
                    "UPDATE students SET age = age - 1 WHERE id = ?");
                ps2.setInt(1, 3);
                ps2.executeUpdate();

                // ── Both succeeded → save ───────────────────
                con.commit();
                System.out.println("✅ Transaction committed.");

            } catch (SQLException e) {
                // ── Something failed → undo everything ──────
                con.rollback();
                System.out.println("❌ Transaction rolled back.");
                e.printStackTrace();
            }

        } catch (SQLException e) {
            e.printStackTrace();
        }
    }
}
```

---

---

# 📙 PART C – JDBC WITH SPRING BOOT (JdbcTemplate)

---

## 15. Project Setup — Spring Boot JDBC

> Now we build the same CRUD app, but with Spring Boot and `JdbcTemplate`.
> You'll see how much boilerplate disappears while still writing your own SQL.

### Step 1 — Go to Spring Initializr

Visit https://start.spring.io and select:

- **Project:** Maven
- **Language:** Java
- **Spring Boot:** Latest stable (e.g. 3.3.x)
- **Group:** `com.example`
- **Artifact:** `jdbc-spring-demo`
- **Dependencies:** **Spring Web**, **JDBC API**, **MySQL Driver**

> ⚠️ Pick **JDBC API**, NOT Spring Data JPA. We're using JdbcTemplate here.

Click **Generate** → unzip → open in IDE.

### Step 2 — pom.xml (auto-generated, verify these)

```xml
<dependencies>
    <!-- 🌐 Web: REST controllers, JSON, embedded Tomcat -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <!-- 🔌 JDBC: JdbcTemplate + HikariCP connection pool -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-jdbc</artifactId>
    </dependency>

    <!-- 🐬 MySQL Driver: lets Java talk to MySQL -->
    <dependency>
        <groupId>com.mysql</groupId>
        <artifactId>mysql-connector-j</artifactId>
        <scope>runtime</scope>
    </dependency>
</dependencies>
```

### Step 3 — application.properties

```properties
# ═══════════════════════════════════════════
#  SERVER
# ═══════════════════════════════════════════
server.port=8080

# ═══════════════════════════════════════════
#  DATASOURCE — tells Spring how to connect
# ═══════════════════════════════════════════
spring.datasource.url=jdbc:mysql://localhost:3306/student_db
spring.datasource.username=root
spring.datasource.password=password
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

# ═══════════════════════════════════════════
#  SQL INIT — create table on startup
# ═══════════════════════════════════════════
spring.sql.init.mode=always
spring.sql.init.schema-locations=classpath:schema.sql
```

### Step 4 — schema.sql (auto-run on startup)

Create `src/main/resources/schema.sql`:

```sql
CREATE TABLE IF NOT EXISTS students (
    id    INT            PRIMARY KEY AUTO_INCREMENT,
    name  VARCHAR(100)   NOT NULL,
    email VARCHAR(150)   UNIQUE NOT NULL,
    age   INT            NOT NULL
);
```

> **Why?** Spring Boot runs this SQL file automatically on startup when `spring.sql.init.mode=always`.

### Step 5 — Run

```bash
./mvnw spring-boot:run
```

---

## 16. Folder Structure — Spring Boot JDBC

```
jdbc-spring-demo/
│
├── pom.xml
│
└── src/main/
    ├── java/com/example/jdbcspringdemo/
    │   │
    │   ├── JdbcSpringDemoApplication.java     ← 🚀 Spring Boot entry point
    │   │                                         WHY: @SpringBootApplication
    │   │                                         starts the app, scans beans
    │   │
    │   ├── model/
    │   │   └── Student.java                   ← 📦 POJO — same as before
    │   │                                         WHY: carries data between layers
    │   │
    │   ├── repository/
    │   │   └── StudentRepository.java         ← 🗄️ DB operations (JdbcTemplate)
    │   │                                         WHY: replaces the DAO from Part B
    │   │                                         Spring injects JdbcTemplate here
    │   │
    │   ├── service/
    │   │   └── StudentService.java            ← ⚙️ Business logic
    │   │                                         WHY: sits between controller
    │   │                                         and repository. Keeps logic clean
    │   │
    │   └── controller/
    │       └── StudentController.java         ← 🌐 REST API endpoints
    │                                             WHY: receives HTTP requests,
    │                                             returns JSON responses
    │
    └── resources/
        ├── application.properties             ← ⚙️ All configuration
        └── schema.sql                         ← 📋 Table creation SQL
```

> **Rule:** Each layer only talks to the layer directly below it. Never skip layers.

---

## 17. Implementation — Spring Boot JDBC Full CRUD

### 17.1 — Student.java (same POJO as before)

```java
package com.example.jdbcspringdemo.model;

public class Student {

    private Integer id;
    private String  name;
    private String  email;
    private Integer age;

    // ── Constructors ────────────────────────────────────────
    public Student() {}

    public Student(String name, String email, Integer age) {
        this.name  = name;
        this.email = email;
        this.age   = age;
    }

    public Student(Integer id, String name, String email, Integer age) {
        this.id    = id;
        this.name  = name;
        this.email = email;
        this.age   = age;
    }

    // ── Getters & Setters ───────────────────────────────────
    public Integer getId()    { return id;    }
    public String  getName()  { return name;  }
    public String  getEmail() { return email; }
    public Integer getAge()   { return age;   }

    public void setId(Integer id)      { this.id = id;       }
    public void setName(String name)   { this.name = name;   }
    public void setEmail(String email) { this.email = email;  }
    public void setAge(Integer age)    { this.age = age;      }
}
```

### 17.2 — StudentRepository.java (JdbcTemplate)

> **What:** Uses `JdbcTemplate` to run SQL.
> **Why JdbcTemplate?** It handles Connection open/close, exception wrapping,
> and parameter binding — you only write the SQL and the row mapper.

```java
package com.example.jdbcspringdemo.repository;

import com.example.jdbcspringdemo.model.Student;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.jdbc.core.RowMapper;
import org.springframework.stereotype.Repository;

import java.util.List;
import java.util.Optional;

/**
 * 🗄️ StudentRepository — uses JdbcTemplate (Spring's JDBC wrapper).
 *
 * @Repository tells Spring: "This is a bean that does DB work."
 * Spring auto-creates an instance and injects JdbcTemplate into it.
 */
@Repository
public class StudentRepository {

    private final JdbcTemplate jdbc;

    // ── Constructor Injection ───────────────────────────────
    // Spring automatically provides JdbcTemplate (configured via
    // application.properties datasource settings).
    public StudentRepository(JdbcTemplate jdbc) {
        this.jdbc = jdbc;
    }

    // ── Row Mapper ──────────────────────────────────────────
    // Converts one ResultSet row → one Student object.
    // Used by every SELECT method below.
    private final RowMapper<Student> rowMapper = (rs, rowNum) -> new Student(
        rs.getInt("id"),
        rs.getString("name"),
        rs.getString("email"),
        rs.getInt("age")
    );

    // ── CREATE ──────────────────────────────────────────────
    public int insert(Student s) {
        String sql = "INSERT INTO students (name, email, age) VALUES (?, ?, ?)";
        return jdbc.update(sql, s.getName(), s.getEmail(), s.getAge());
        //         ↑ update() handles: open con → prepare → execute → close
    }

    // ── READ ALL ────────────────────────────────────────────
    public List<Student> findAll() {
        String sql = "SELECT * FROM students ORDER BY id";
        return jdbc.query(sql, rowMapper);
        //         ↑ query() handles: open → execute → map each row → close
    }

    // ── READ ONE ────────────────────────────────────────────
    public Optional<Student> findById(int id) {
        String sql = "SELECT * FROM students WHERE id = ?";
        List<Student> results = jdbc.query(sql, rowMapper, id);
        return results.stream().findFirst();
    }

    // ── UPDATE ──────────────────────────────────────────────
    public int update(Student s) {
        String sql = "UPDATE students SET name = ?, email = ?, age = ? WHERE id = ?";
        return jdbc.update(sql, s.getName(), s.getEmail(), s.getAge(), s.getId());
    }

    // ── DELETE ──────────────────────────────────────────────
    public int delete(int id) {
        String sql = "DELETE FROM students WHERE id = ?";
        return jdbc.update(sql, id);
    }
}
```

### 17.3 — StudentService.java

> **What:** Business logic layer.
> **Why separate from repository?** Tomorrow you may add validation,
> logging, caching, or call multiple repositories — that logic goes here.

```java
package com.example.jdbcspringdemo.service;

import com.example.jdbcspringdemo.model.Student;
import com.example.jdbcspringdemo.repository.StudentRepository;
import org.springframework.stereotype.Service;

import java.util.List;
import java.util.Optional;

/**
 * ⚙️ StudentService — business logic layer.
 *
 * @Service tells Spring: "This is a bean with business logic."
 */
@Service
public class StudentService {

    private final StudentRepository repo;

    public StudentService(StudentRepository repo) {
        this.repo = repo;
    }

    public int            create(Student s)  { return repo.insert(s);    }
    public List<Student>  getAll()           { return repo.findAll();    }
    public Optional<Student> getById(int id) { return repo.findById(id); }
    public int            update(Student s)  { return repo.update(s);    }
    public int            delete(int id)     { return repo.delete(id);   }
}
```

### 17.4 — StudentController.java

> **What:** REST API — exposes HTTP endpoints.
> **Why?** So any client (browser, Postman, frontend app) can call your backend.

```java
package com.example.jdbcspringdemo.controller;

import com.example.jdbcspringdemo.model.Student;
import com.example.jdbcspringdemo.service.StudentService;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

/**
 * 🌐 StudentController — REST API endpoints.
 *
 * @RestController = @Controller + @ResponseBody
 *   → every method returns JSON (not a view/page).
 *
 * @RequestMapping("/api/students")
 *   → all endpoints in this class start with /api/students
 */
@RestController
@RequestMapping("/api/students")
public class StudentController {

    private final StudentService service;

    public StudentController(StudentService service) {
        this.service = service;
    }

    // POST /api/students          → Create
    @PostMapping
    public ResponseEntity<String> create(@RequestBody Student s) {
        service.create(s);
        return ResponseEntity.ok("Student created ✅");
    }

    // GET /api/students           → Read All
    @GetMapping
    public List<Student> getAll() {
        return service.getAll();
    }

    // GET /api/students/1         → Read One
    @GetMapping("/{id}")
    public ResponseEntity<Student> getById(@PathVariable int id) {
        return service.getById(id)
            .map(ResponseEntity::ok)
            .orElse(ResponseEntity.notFound().build());
    }

    // PUT /api/students/1         → Update
    @PutMapping("/{id}")
    public ResponseEntity<String> update(@PathVariable int id, @RequestBody Student s) {
        s.setId(id);
        service.update(s);
        return ResponseEntity.ok("Student updated ✏️");
    }

    // DELETE /api/students/1      → Delete
    @DeleteMapping("/{id}")
    public ResponseEntity<String> delete(@PathVariable int id) {
        service.delete(id);
        return ResponseEntity.ok("Student deleted 🗑️");
    }
}
```

### 17.5 — Test with curl / Postman

```bash
# ── CREATE ───────────────────────────────────────────────
curl -X POST http://localhost:8080/api/students \
  -H "Content-Type: application/json" \
  -d '{"name":"Shravan","email":"shravan@mail.com","age":22}'

# ── READ ALL ─────────────────────────────────────────────
curl http://localhost:8080/api/students

# ── READ ONE ─────────────────────────────────────────────
curl http://localhost:8080/api/students/1

# ── UPDATE ───────────────────────────────────────────────
curl -X PUT http://localhost:8080/api/students/1 \
  -H "Content-Type: application/json" \
  -d '{"name":"Shravan Kumar","email":"shravan@mail.com","age":23}'

# ── DELETE ───────────────────────────────────────────────
curl -X DELETE http://localhost:8080/api/students/1
```

---

---

# 📕 PART D – JPA & HIBERNATE WITH SPRING BOOT

---

## 18. Spring Data JPA Full CRUD (MySQL)

### Step 1 — Dependencies (pom.xml)

```xml
<dependencies>
    <!-- 🌐 Web: REST + embedded Tomcat -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <!-- 📦 JPA: Hibernate + Spring Data JPA + HikariCP -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>

    <!-- 🐬 MySQL Driver -->
    <dependency>
        <groupId>com.mysql</groupId>
        <artifactId>mysql-connector-j</artifactId>
        <scope>runtime</scope>
    </dependency>
</dependencies>
```

### Step 2 — application.properties

```properties
# ═══════════════════════════════════════════
#  DATASOURCE
# ═══════════════════════════════════════════
spring.datasource.url=jdbc:mysql://localhost:3306/student_db
spring.datasource.username=root
spring.datasource.password=password

# ═══════════════════════════════════════════
#  JPA / HIBERNATE
# ═══════════════════════════════════════════
# ddl-auto options:
#   create      → drop & recreate tables every startup
#   create-drop → create on start, drop on stop
#   update      → alter tables to match entities (dev)
#   validate    → only check, don't change (prod)
#   none        → do nothing
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
```

### Step 3 — Entity

```java
package com.example.demo.entity;

import jakarta.persistence.*;

/**
 * 📦 Student Entity — maps to the `students` table.
 *
 * @Entity   → tells Hibernate "this class = a DB table"
 * @Table    → specifies the exact table name
 * @Id       → marks the primary key
 * @GeneratedValue(IDENTITY) → auto-increment (MySQL handles ID)
 * @Column   → column constraints (optional but recommended)
 */
@Entity
@Table(name = "students")
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 100)
    private String name;

    @Column(nullable = false, unique = true, length = 150)
    private String email;

    @Column(nullable = false)
    private Integer age;

    // ── Constructors ────────────────────────────────────────
    public Student() {}    // required by JPA

    public Student(String name, String email, Integer age) {
        this.name  = name;
        this.email = email;
        this.age   = age;
    }

    // ── Getters & Setters ───────────────────────────────────
    public Long    getId()    { return id;    }
    public String  getName()  { return name;  }
    public String  getEmail() { return email; }
    public Integer getAge()   { return age;   }

    public void setId(Long id)         { this.id = id;       }
    public void setName(String name)   { this.name = name;   }
    public void setEmail(String email) { this.email = email;  }
    public void setAge(Integer age)    { this.age = age;      }
}
```

### Step 4 — Repository

```java
package com.example.demo.repository;

import com.example.demo.entity.Student;
import org.springframework.data.jpa.repository.JpaRepository;

/**
 * 🗄️ StudentRepository — Spring Data JPA magic.
 *
 * By extending JpaRepository<Student, Long>, Spring AUTO-GENERATES:
 *   save()        → INSERT or UPDATE
 *   findAll()     → SELECT *
 *   findById()    → SELECT WHERE id = ?
 *   deleteById()  → DELETE WHERE id = ?
 *   count()       → SELECT COUNT(*)
 *   ... and many more
 *
 * You write ZERO SQL. Hibernate generates it from your @Entity.
 */
public interface StudentRepository extends JpaRepository<Student, Long> {
    // That's it. No implementation needed.
}
```

### Step 5 — Service

```java
package com.example.demo.service;

import com.example.demo.entity.Student;
import com.example.demo.repository.StudentRepository;
import org.springframework.stereotype.Service;

import java.util.List;
import java.util.Optional;

@Service
public class StudentService {

    private final StudentRepository repo;

    public StudentService(StudentRepository repo) {
        this.repo = repo;
    }

    public Student         create(Student s)  { return repo.save(s);        }
    public List<Student>   getAll()           { return repo.findAll();      }
    public Optional<Student> getById(Long id) { return repo.findById(id);   }
    public Student         update(Student s)  { return repo.save(s);        }
    public void            delete(Long id)    { repo.deleteById(id);        }
}
```

### Step 6 — Controller

```java
package com.example.demo.controller;

import com.example.demo.entity.Student;
import com.example.demo.service.StudentService;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api/students")
public class StudentController {

    private final StudentService service;

    public StudentController(StudentService service) {
        this.service = service;
    }

    @PostMapping
    public Student create(@RequestBody Student s) {
        return service.create(s);
    }

    @GetMapping
    public List<Student> getAll() {
        return service.getAll();
    }

    @GetMapping("/{id}")
    public ResponseEntity<Student> getById(@PathVariable Long id) {
        return service.getById(id)
            .map(ResponseEntity::ok)
            .orElse(ResponseEntity.notFound().build());
    }

    @PutMapping("/{id}")
    public Student update(@PathVariable Long id, @RequestBody Student s) {
        s.setId(id);
        return service.update(s);
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<String> delete(@PathVariable Long id) {
        service.delete(id);
        return ResponseEntity.ok("Deleted ✅");
    }
}
```

---

## 19. Switching to PostgreSQL

The beauty of JPA is that switching databases requires **zero code changes**. You change only the driver dependency and the connection URL.

### Swap the dependency

```xml
<!-- Remove mysql-connector-j, add this -->
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <scope>runtime</scope>
</dependency>
```

### Swap the config

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/student_db
spring.datasource.username=postgres
spring.datasource.password=password
```

Entity, Repository, Service, Controller — **all remain exactly the same.** This is the power of the JDBC driver + JPA abstraction working together.

---

---

# 📒 PART E – MONGODB WITH SPRING BOOT

---

## 20. Spring Boot MongoDB Full CRUD

### Step 1 — Dependency

```xml
<!-- Replaces spring-boot-starter-data-jpa + MySQL driver -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-mongodb</artifactId>
</dependency>
```

### Step 2 — Configuration

```properties
spring.data.mongodb.uri=mongodb://localhost:27017/student_db
```

### Step 3 — Document (replaces @Entity)

```java
package com.example.demo.document;

import org.springframework.data.annotation.Id;
import org.springframework.data.mongodb.core.mapping.Document;

/**
 * 📄 StudentDoc — maps to a MongoDB collection called "students".
 *
 * @Document  → tells Spring this is a MongoDB document (like @Entity for JPA)
 * @Id        → the unique identifier (MongoDB generates a string ObjectId)
 */
@Document(collection = "students")
public class StudentDoc {

    @Id
    private String  id;     // MongoDB uses String IDs (ObjectId)
    private String  name;
    private String  email;
    private Integer age;

    // constructors, getters, setters ...
    public StudentDoc() {}

    public StudentDoc(String name, String email, Integer age) {
        this.name  = name;
        this.email = email;
        this.age   = age;
    }

    public String  getId()    { return id;    }
    public String  getName()  { return name;  }
    public String  getEmail() { return email; }
    public Integer getAge()   { return age;   }

    public void setId(String id)       { this.id = id;       }
    public void setName(String name)   { this.name = name;   }
    public void setEmail(String email) { this.email = email;  }
    public void setAge(Integer age)    { this.age = age;      }
}
```

### Step 4 — Repository

```java
package com.example.demo.repository;

import com.example.demo.document.StudentDoc;
import org.springframework.data.mongodb.repository.MongoRepository;

/**
 * Same concept as JpaRepository — but for MongoDB.
 * Auto-generates: save(), findAll(), findById(), deleteById(), etc.
 */
public interface StudentDocRepository extends MongoRepository<StudentDoc, String> {
}
```

### Step 5 — Controller

```java
package com.example.demo.controller;

import com.example.demo.document.StudentDoc;
import com.example.demo.repository.StudentDocRepository;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api/mongo/students")
public class StudentDocController {

    private final StudentDocRepository repo;

    public StudentDocController(StudentDocRepository repo) {
        this.repo = repo;
    }

    @PostMapping
    public StudentDoc create(@RequestBody StudentDoc s) {
        return repo.save(s);
    }

    @GetMapping
    public List<StudentDoc> getAll() {
        return repo.findAll();
    }

    @GetMapping("/{id}")
    public ResponseEntity<StudentDoc> getById(@PathVariable String id) {
        return repo.findById(id)
            .map(ResponseEntity::ok)
            .orElse(ResponseEntity.notFound().build());
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<String> delete(@PathVariable String id) {
        repo.deleteById(id);
        return ResponseEntity.ok("Deleted ✅");
    }
}
```

---

---

# 📓 PART F – FINAL MENTAL MODEL

---

## 21. The Evolution at a Glance — How Everything Connects

This entire document follows a single timeline — the story of how Java developers went from writing 150 lines of boilerplate for every database operation to writing 20 lines with full auto-generation. Here is that progression, compressed:

```
┌──────────────────────────────────────────────────────────────────────┐
│                                                                      │
│  1990s  RAW JDBC          → You do everything manually               │
│            ↓                  (connection, SQL, mapping, close)       │
│                                                                      │
│  2000s  JdbcTemplate      → Spring handles connections & exceptions  │
│            ↓                  (you still write SQL & row mappers)     │
│                                                                      │
│  2001+  Hibernate         → SQL is auto-generated from @Entity       │
│            ↓                  (you still call EntityManager)          │
│                                                                      │
│  2010s  Spring Data JPA   → Even the implementation is auto-generated│
│                               (just define an interface)             │
│                                                                      │
│  ─────────────────────────────────────────────────────────────────── │
│                                                                      │
│  Parallel track:                                                     │
│  2010s  MongoDB + Spring Data Mongo → same pattern, different DB     │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

At every stage, the goal was the same: **let the developer focus on business logic instead of plumbing.** Each layer didn't replace the one below it — it wrapped it. Spring Data JPA uses Hibernate. Hibernate uses JDBC. JDBC uses the driver. The driver talks to the database. Understanding this chain is the mental model that makes everything click.

---

### 🚀 You are NOT a beginner anymore.

You now understand:

- ✔ What databases are and how they evolved (flat files → relational → NoSQL)
- ✔ Why JDBC exists and how it works internally (API + Driver + 5-step workflow)
- ✔ Why connections are expensive and how HikariCP solves it (connection pooling)
- ✔ The pain points of raw JDBC and how each layer (JdbcTemplate → JPA → Spring Data) solves them
- ✔ How to build a full CRUD app with **pure JDBC** (no framework)
- ✔ How to build a full CRUD app with **Spring Boot JDBC** (JdbcTemplate)
- ✔ How to build a full CRUD app with **Spring Data JPA** (Hibernate)
- ✔ How to switch between MySQL / PostgreSQL with zero code changes
- ✔ How MongoDB works differently and where it fits
- ✔ The architecture: Controller → Service → Repository → Database

**Read this twice. Build once. Things will click.** 🔥
