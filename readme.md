

# Introduction

## Event.ma – FIFA World Cup Morocco 2030 Reservation Platform

The company **Event.ma** has been selected to design and develop the official reservation and event management platform for the FIFA World Cup Morocco 2030.

The platform must allow millions of visitors from around the world to:

-   Discover upcoming and historical matches
    
-   Explore host cities
    
-   View stadium information
    
-   Reserve match tickets
    
-   Book hotels
    
-   Register for side events and activities
    
-   Manage their accounts and reservations
    
-   Receive notifications and confirmations
    
-   Make online payments
    

Initially, the platform will be developed as a traditional Spring Boot MVC application suitable for small and medium traffic volumes. However, as the event approaches and millions of users begin accessing the system simultaneously, the architecture must evolve into a scalable microservices ecosystem capable of handling thousands of requests per second while ensuring reliability, security, observability, and maintainability.

Throughout this lab, students will progressively transform the system from a simple monolithic application into a modern enterprise-grade distributed architecture using Spring Boot, Spring Cloud, Kafka, Keycloak, Docker, Kubernetes-ready practices, and cloud-native monitoring tools.

---

# General Objectives

At the end of this lab, students will be able to:

-   Build modern web applications using Spring Boot
    
-   Design MVC applications with Thymeleaf
    
-   Develop REST APIs
    
-   Secure applications using Spring Security
    
-   Implement Session-based authentication
    
-   Implement JWT authentication
    
-   Use JPA and Hibernate for persistence
    
-   Design relational databases with PostgreSQL
    
-   Develop React administration dashboards
    
-   Understand monolithic architecture limitations
    
-   Design and implement microservices
    
-   Implement synchronous and asynchronous communication
    
-   Use Spring Cloud ecosystem
    
-   Secure distributed systems
    
-   Monitor applications in production
    
-   Handle high-traffic workloads
    
-   Apply DevOps best practices
    

---

# Learning Path

The lab is divided into progressive phases.

---

# Phase 1 — Spring Boot Fundamentals

## Goal

Learn the basics of Spring Boot development.

### Concepts

-   Java 21
    
-   Maven
    
-   Spring Boot
    
-   Dependency Injection (IoC)
    
-   Spring Beans
    
-   Configuration Properties
    
-   Profiles
    
-   Logging
    

### Deliverables

-   Create Event.ma project
    
-   Configure PostgreSQL
    
-   Configure Maven
    
-   Configure application.properties
    

---

# Phase 2 — MVC Architecture with Thymeleaf

## Goal

Develop a complete monolithic web application.

### Concepts

-   Spring MVC
    
-   Controllers
    
-   Services
    
-   Repositories
    
-   DTOs
    
-   Thymeleaf
    
-   Form Validation
    

### Features

### Public Website

-   Home page
    
-   About World Cup 2030
    
-   Match listing
    
-   Host cities listing
    
-   Stadium listing
    
-   Hotels listing
    
-   Event listing
    

### User Space

-   Registration
    
-   Login
    
-   Logout
    
-   Profile Management
    
-   Reservation History
    
-   Account Settings
    

### Reservation System

-   Ticket Reservation
    
-   Hotel Reservation
    
-   Event Reservation
    

### Authentication

-   Session Authentication
    
-   Cookie-based Session Management
    

### Database

PostgreSQL

Tables:

-   users
    
-   roles
    
-   matches
    
-   cities
    
-   stadiums
    
-   hotels
    
-   events
    
-   reservations
    
-   tickets
    

---

# Phase 3 — Spring Data JPA & Hibernate

## Goal

Master enterprise persistence.

### Concepts

-   Entities
    
-   Relationships
    
-   JPQL
    
-   Native Queries
    
-   Pagination
    
-   Sorting
    
-   Transactions
    
-   Lazy Loading
    
-   Eager Loading
    
-   Optimistic Locking
    

### Features

-   Advanced search
    
-   Reservation history
    
-   Statistics
    
-   Reporting
    

---

# Phase 4 — Spring Security

## Goal

Secure the monolithic application.

### Concepts

-   Spring Security
    
-   Session Authentication
    
-   Password Encoding

    

### Roles

-   USER
    
-   ADMIN
    
-   SUPER\_ADMIN
    

### Features

-   Role-based Access
    
-   Protected Routes
    
-   Custom Login Page
    
-   Remember Me
    
-   CSRF Protection
    

---

# Phase 5 — REST API Development

## Goal

Expose business functionalities through REST APIs.

### Concepts

-   REST Architecture
    
-   JSON
    
-   DTO Mapping
    
-   Validation
    
-   Exception Handling
    

### Features

API Endpoints:

```
/api/matches  
/api/cities  
/api/stadiums  
/api/hotels  
/api/events  
/api/reservations
```

---

# Phase 6 — React Administration Dashboard

## Goal

Separate administration from public website.

### Architecture

```
React  
    |  
REST API  
    |  
Spring Boot  
    |  
PostgreSQL
```

### Concepts

-   React
    
-   React Router
    
-   Axios
    
-   State Management
    
-   Protected Routes
    

### Features

Admin can manage:

-   Users
    
-   Matches
    
-   Cities
    
-   Stadiums
    
-   Hotels
    
-   Events
    
-   Reservations
    

---

# Phase 7 — JWT Authentication

## Goal

Secure REST APIs.

### Why?

Session Authentication is suitable for MVC applications.

REST APIs require:

-   Stateless Authentication
    
-   Scalability
    
-   Mobile Applications
    
-   Frontend Separation
    

### Concepts

-   JWT
    
-   Access Token
    
-   Refresh Token
    

### Architecture

```
React  
    |  
 JWT  
    |  
Spring Boot API
```

---

# Phase 8 — Monolithic Architecture Limitations

At this point the application works correctly.

However, several problems appear.

## Scalability Problem

Ticket reservations receive massive traffic.

Example:

```
100,000 users  
trying to reserve  
500 tickets  
at the same time
```

The entire application becomes overloaded.

---

## Deployment Problem

A small modification in:

-   Hotel module
    

requires redeploying:

-   Ticket module
    
-   User module
    
-   Event module
    

and the entire application.

---

## Technology Limitation

Every module must use:

-   Same language
    
-   Same framework
    
-   Same database
    

---

## Fault Isolation Problem

If payment crashes:

```
Whole application may become unavailable
```

---

## Team Productivity Problem

Many teams working on the same codebase create:

-   Merge conflicts
    
-   Long releases
    
-   Difficult maintenance
    

---

# Phase 9 — Microservices Migration

The application is decomposed into independent services.

## Microservices

### Account Service

Responsible for:

-   Registration
    
-   Authentication
    
-   Users
    
-   Roles
    

---

### Ticket Service

Responsible for:

-   Tickets
    
-   Availability
    
-   Seat allocation
    

---

### Hotel Service

Responsible for:

-   Hotels
    
-   Rooms
    
-   Availability
    

---

### Event Service

Responsible for:

-   Matches
    
-   Stadiums
    
-   Side events
    

---

### Order Service

Responsible for:

-   Reservations
    
-   Orders
    

---

### Payment Service

Responsible for:

-   Payments
    
    

---

### Notification Service

Responsible for:

-   Emails
    
-   SMS
    
-   Push notifications

-   Built in notifications
    

---

### Presentation Service

Keeps:

-   Thymeleaf website
    
-   SEO pages
    
-   Public content
    

---

# Phase 10 — Service Discovery with Eureka

## Problem

Services have dynamic addresses.

## Solution

Use:

Netflix Eureka

### Benefits

-   Dynamic discovery
    
-   Automatic registration
    
-   Load balancing support
    

---

# Phase 11 — API Gateway

## Problem

Clients should not access services directly.

## Solution

Use:

Spring Cloud Gateway

### Responsibilities

-   Routing
    
-   Authentication
    
-   Rate Limiting
    
-   Logging
    
-   Security
    

---

# Phase 12 — Inter-Service Communication

## Synchronous Communication

Used when immediate response is required.

Example:

```
Order Service  
    |  
    v  
Account Service
```

Technologies:

-   RestTemplate
    
-   OpenFeign
    


---

## Asynchronous Communication

Used when immediate response is not required.

Example:

```
Order Created  
      |  
      v  
Kafka Topic  
      |  
      v  
Notification Service
```

Technology:

Apache Kafka

Benefits:

-   Loose coupling
    
-   Reliability
    
-   Scalability
    

---

# Phase 13 — Security with Keycloak

## Problem

Managing authentication across many services is difficult.

## Solution

Use:

Keycloak

### Features

-   Single Sign-On (SSO)
    
-   OAuth2
    
-   OpenID Connect
    
-   JWT Issuance
    
-   Centralized Authentication
    

### Architecture

```
React  
   |  
Keycloak  
   |  
API Gateway  
   |  
Microservices
```

---

# Phase 14 — Monitoring & Observability

## Actuator

Use:

Spring Boot Actuator

Provides:

-   Health Checks
    
-   Metrics
    
-   Info Endpoints
    

---

## Prometheus

Use:

Prometheus

Collects:

-   CPU
    
-   Memory
    
-   Request Count
    
-   Latency
    

---

## Grafana

Use:

Grafana

Displays:

-   Dashboards
    
-   Real-time Metrics
    
-   Alerts
    

---

## Loki

Use:

Grafana Loki

Provides:

-   Centralized Logs
    
-   Distributed Tracing Preparation
    

---

# Phase 15 — Production Readiness

### Concepts

-   Docker
    
-   Docker Compose
    
-   CI/CD
    
-   Configuration Management
    
-   Secrets Management
    
-   Health Checks
    
-   Resilience Patterns
    
-   Circuit Breakers
    
-   Retry Mechanisms
    

### Spring Cloud Components

-   Config Server
    
-   Eureka Server
    
-   Gateway
    
-   OpenFeign
    
-   Resilience4j
    

---

# Final Learning Outcomes

By completing this lab, students will have built a complete enterprise platform and learned:

1.  Core Spring Framework
    
2.  Spring Boot
    
3.  MVC Architecture
    
4.  Thymeleaf
    
5.  PostgreSQL
    
6.  Spring Data JPA
    
7.  Hibernate
    
8.  Spring Security
    
9.  REST APIs
    
10.  React Integration
    
11.  JWT Authentication
    
12.  Microservices Design
    
13.  Spring Cloud
    
14.  Eureka
    
15.  API Gateway
    
16.  OpenFeign
    
17.  Kafka
    
18.  Keycloak
    
19.  Monitoring & Observability
    
20.  Docker & DevOps
    
21.  Distributed Systems Fundamentals
    
22.  High Scalability Architecture
    
23.  Event-Driven Architecture
    
24.  Production-Grade Enterprise Development
    

