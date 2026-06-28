# Lab 01 – Creating the Event.ma Project

## Objective

In this first lab, we will create the foundation of the **Event.ma** platform.

At this stage, we will **not** develop any business features. The objective is to prepare a clean and maintainable Spring Boot project structure that will be used throughout the entire laboratory.

### By the end of this lab, students will learn:

- Creating a Spring Boot project
- Understanding Maven project structure
- Configuring PostgreSQL
- Using Spring Profiles
- Separating Development and Production environments
- Organizing packages according to MVC architecture
- Preparing the project for future extensions

---

# Step 1 – Create PostgreSQL Database

Before creating the project, create a database for the application.

### Connect to PostgreSQL

```sql
psql -U postgres
```

### Create the database

```sql
CREATE DATABASE event_ma_db;
```

### Create the application user

```sql
CREATE USER event_user WITH PASSWORD 'event_password';
```

### Grant privileges

```sql
GRANT ALL PRIVILEGES ON DATABASE event_ma_db TO event_user;
```

### Verify

```sql
\l
```

**Expected Result**

```
event_ma_db
```

---

# Step 2 – Create Spring Boot Project

Go to:

> https://start.spring.io

## Project Settings

| Option | Value |
|---------|-------|
| Project | Maven |
| Language | Java |
| Spring Boot | Latest Stable |
| Group | ma.event |
| Artifact | event-ma |
| Name | Event.ma |
| Package | ma.event |
| Packaging | Jar |
| Java | 21 |

---

# Step 3 – Add Dependencies

Select the following dependencies:

## Core

- Spring Web

## View Layer

- Thymeleaf

## Database

- Spring Data JPA
- PostgreSQL Driver

## Validation

- Validation

## Development

- Spring Boot DevTools

---

# Step 4 – Import Project

Open **IntelliJ IDEA**.

Choose:

- **Open Project**
- Select the **event-ma** folder.

Wait until Maven downloads all dependencies.

---

# Step 5 – Clean the Generated Project

Generated structure:

```text
src
└── main
    ├── java
    └── resources
```

We will reorganize it according to enterprise standards.

---

# Step 6 – Create Package Structure

Inside:

```text
src/main/java/ma/event
```

Create the following packages.

## controller

Responsible for handling HTTP requests.

**Future examples**

- HomeController
- AuthController
- ReservationController
- HotelController

---

## service

Business logic layer.

**Future examples**

- UserService
- HotelService
- ReservationService

---

## repository

Database access layer.

**Future examples**

- UserRepository
- HotelRepository

---

## entity

Database models.

**Future examples**

- User
- Role
- Hotel
- Match
- Reservation

---

## dto

Data Transfer Objects.

**Future examples**

- UserDTO
- LoginDTO
- ReservationDTO

---

## exception

Custom exceptions.

**Future examples**

- ResourceNotFoundException
- BusinessException

---

## config

Application configuration classes.

**Future examples**

- SecurityConfig
- WebConfig

---

## util

Helper classes.

**Future examples**

- DateUtil
- FileUtil

---

## enumeration

Enumerations.

**Future examples**

- RoleType
- ReservationStatus

---

---

## validator

Custom validations.

**Future examples**

- PasswordValidator
- EmailValidator

---

## mapper

Entity ↔ DTO conversion.

**Future examples**

- UserMapper
- ReservationMapper

---

## Final Java Structure

```text
src/main/java/ma/event

├── controller
├── service
├── repository
├── entity
├── dto
├── exception
├── config
├── util
├── enumeration
├── validator
├── mapper
└── EventMaApplication.java
```

---

# Step 7 – Organize Resources Folder

Create:

```text
src/main/resources
```

Structure:

```text
resources

├── static
│   ├── css
│   ├── js
│   ├── images
│   └── fonts
│
├── templates
│
├── application.properties
├── application-dev.properties
└── application-prod.properties
```

---

# Step 8 – Main Application Properties

Create:

```text
application.properties
```

Content:

```properties
spring.application.name=event-ma

spring.profiles.active=dev
```

### Explanation

- Defines the application name.
- Activates the Development profile by default.

---

# Step 9 – Development Profile

Create:

```text
application-dev.properties
```

Content:

```properties
################################
# SERVER
################################

server.port=8080

################################
# DATASOURCE
################################

spring.datasource.url=jdbc:postgresql://localhost:5432/event_ma_db
spring.datasource.username=event_user
spring.datasource.password=event_password

################################
# JPA
################################

spring.jpa.hibernate.ddl-auto=update

spring.jpa.show-sql=true

spring.jpa.properties.hibernate.format_sql=true

################################
# THYMELEAF
################################

spring.thymeleaf.cache=false

################################
# LOGGING
################################

logging.level.root=INFO

logging.level.org.springframework.web=DEBUG

logging.level.org.hibernate.SQL=DEBUG

logging.level.org.hibernate.type.descriptor.sql=TRACE
```

### Purpose

- Development environment
- SQL visible in console
- Automatic schema updates
- Thymeleaf auto refresh

---

# Step 10 – Production Profile

Create:

```text
application-prod.properties
```

Content:

```properties
################################
# SERVER
################################

server.port=8080

################################
# DATASOURCE
################################

spring.datasource.url=jdbc:postgresql://localhost:5432/event_ma_db
spring.datasource.username=event_user
spring.datasource.password=strong_production_password

################################
# JPA
################################

spring.jpa.hibernate.ddl-auto=validate

spring.jpa.show-sql=false

################################
# THYMELEAF
################################

spring.thymeleaf.cache=true

################################
# LOGGING
################################

logging.level.root=WARN

logging.level.org.springframework=ERROR
```

### Purpose

- Production environment
- Better performance
- Less logging
- Database structure protected

---

# Step 11 – Verify Project Structure

Final structure:

```text
event-ma

├── src
│
├── main
│   ├── java
│   │
│   └── ma
│       └── event
│           ├── controller
│           ├── service
│           ├── repository
│           ├── entity
│           ├── dto
│           ├── exception
│           ├── config
│           ├── util
│           ├── enumeration
│           ├── constant
│           ├── validator
│           ├── mapper
│           └── EventMaApplication.java
│
│
│   └── resources
│       ├── static
│       │   ├── css
│       │   ├── js
│       │   ├── images
│       │   └── fonts
│       │
│       ├── templates
│       │
│       ├── application.properties
│       ├── application-dev.properties
│       └── application-prod.properties
│
└── pom.xml
```

---

