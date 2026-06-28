# Lab 06 – Enterprise Security and Observability for Event.ma Microservices

## Objective

In the previous lab, you transformed Event.ma from a monolithic application into a distributed microservices architecture composed of:

* API Gateway
* Eureka Discovery Server
* Account Service
* Ticket Service
* Hotel Service
* Event Service
* Reservation Service
* Notification Service
* Kafka

The platform is now scalable and distributed.

However, a production-ready microservices architecture requires two additional pillars:

## Security

How can we ensure that:

* Users are authenticated centrally?
* Administrators access only authorized resources?
* Microservices trust each other?
* Internal APIs cannot be called by unauthorized services?
* User identity is propagated across services?

## Observability

How can we:

* Monitor service health?
* Analyze logs?
* Track performance?
* Detect failures?
* Monitor Kafka?
* Diagnose production incidents?

In this lab, you will implement a complete enterprise-grade security and observability platform using:

* Keycloak
* OAuth2
* OpenID Connect
* Service Accounts
* Spring Security
* Spring Boot Actuator
* Prometheus
* Grafana
* Loki

By the end of this lab, you will be able to:

* Implement centralized authentication
* Configure Single Sign-On (SSO)
* Secure API Gateway
* Secure Microservices
* Secure Service-to-Service Communication
* Implement OAuth2 Client Credentials Flow
* Propagate user identities between services
* Monitor microservices using Actuator
* Collect metrics using Prometheus
* Build dashboards using Grafana
* Centralize logs using Loki
* Build a production-ready Spring Cloud architecture

---

# Why Our Current Security Is Not Enough

In Lab 04 you implemented:

```text
JWT Authentication
```

directly inside Spring Boot.

While this is excellent for learning, it becomes difficult to maintain in large systems.

Imagine:

```text
Account Service

Ticket Service

Hotel Service

Event Service

Reservation Service

Notification Service
```

Every service would need:

* User Management
* Password Management
* Role Management
* Token Validation
* Authentication Logic

This creates duplicated code and maintenance overhead.

---

# Introducing Keycloak

Keycloak is an Identity and Access Management (IAM) platform.

Keycloak provides:

* Authentication
* Authorization
* User Management
* Roles
* Single Sign-On
* OAuth2
* OpenID Connect
* JWT Generation

Instead of:

```text
React
   |
   v
Custom JWT Service
```

we will use:

```text
React
   |
   v
Keycloak
   |
   v
JWT Token
   |
   v
API Gateway
```

---

# Security Architecture

```text
                 Users
                   |
                   v

               Keycloak

                   |
                   v

             API Gateway

                   |
 ------------------------------------------------
 |        |         |         |         |         |
 v        v         v         v         v         v

Account Ticket Hotel Event Reservation Notification
Service Service Service Service Service Service
```

Keycloak becomes the central authentication server.

---

# Step 1 – Deploy Keycloak

Add to Docker Compose:

```text
Keycloak

PostgreSQL
```

Keycloak stores:

* Users
* Roles
* Clients
* Permissions
* Service Accounts

inside PostgreSQL.

---

# Step 2 – Create a Realm

Create:

```text
event-ma
```

Realm.

The realm becomes the security boundary of the platform.

Everything related to Event.ma belongs to this realm.

---

# Step 3 – Create Roles

Create:

```text
ROLE_USER

ROLE_ADMIN

ROLE_SUPER_ADMIN
```

These roles will be assigned to users.

---

# Step 4 – Create Users

Create test users:

```text
admin@event.ma

manager@event.ma

user1@event.ma

user2@event.ma
```

Assign appropriate roles.

---

# Step 5 – Create Frontend Clients

Create:

```text
event-ma-react
```

Purpose:

```text
React Dashboard
```

---

Create:

```text
event-ma-gateway
```

Purpose:

```text
API Gateway Authentication
```

---

# Step 6 – Configure API Gateway Security

The API Gateway becomes the first security layer.

Before:

```text
React
   |
   v
Gateway
```

After:

```text
React
   |
   v
Keycloak
   |
JWT
   |
   v
Gateway
```

The gateway validates all incoming JWT tokens.

---

# Authentication Flow

```text
User
 |
Login
 |
Keycloak
 |
JWT
 |
React
 |
Gateway
 |
Microservices
```

---

# Step 7 – Configure Microservices as Resource Servers

Every microservice becomes an:

```text
OAuth2 Resource Server
```

Meaning:

```text
Receive JWT

Validate JWT

Extract Roles

Authorize Requests
```

Each service validates the token independently.

---

# Example

```java
/api/tickets/**
```

Requires:

```text
ROLE_ADMIN
```

---

```java
/api/profile/**
```

Requires:

```text
ROLE_USER
```

---

# Step 8 – Remove Custom JWT Implementation

The following components become unnecessary:

```text
JwtService

JwtAuthenticationFilter

AuthApiController

Custom JWT Authentication Logic
```

Keycloak now handles all authentication.

---

# Part 2 – Securing Service-to-Service Communication

Most tutorials stop after securing users.

Real enterprise systems must also secure communication between services.

---

# Why Secure Internal Communication?

Consider:

```text
Reservation Service
       |
       +---- Ticket Service

       +---- Account Service

       +---- Event Service
```

How can Ticket Service know that a request really comes from Reservation Service?

Without authentication:

```text
Any application inside the network
```

could potentially call internal APIs.

---

# Zero Trust Principle

Never trust requests simply because they originate from the internal network.

Every request must be authenticated.

---

# Step 9 – Create Service Clients

Inside Keycloak create:

```text
reservation-service

ticket-service

account-service

event-service

hotel-service

notification-service

api-gateway
```

Client Type:

```text
Confidential
```

Enable:

```text
Service Accounts
```

---

# Step 10 – OAuth2 Client Credentials Flow

Unlike users, services do not login using:

```text
email
password
```

Instead they use:

```text
client_id
client_secret
```

This is called:

```text
Client Credentials Flow
```

---

# Service Authentication Flow

```text
Reservation Service
       |
       v

client_id
client_secret
       |
       v

Keycloak
       |
       v

Access Token
```

The token represents the service identity.

---

# Step 11 – Create Service Roles

Create:

```text
ROLE_ACCOUNT_SERVICE

ROLE_TICKET_SERVICE

ROLE_EVENT_SERVICE

ROLE_HOTEL_SERVICE

ROLE_RESERVATION_SERVICE

ROLE_NOTIFICATION_SERVICE
```

Assign these roles to service accounts.

---

# Step 12 – Secure Internal APIs

Create dedicated internal endpoints.

Example:

```java
/internal/tickets/reserve

/internal/users/exists

/internal/events/match/{id}
```

These endpoints are not exposed to external users.

---

# Example Authorization

```java
@PreAuthorize("hasRole('RESERVATION_SERVICE')")
```

Only Reservation Service may call:

```text
/internal/tickets/reserve
```

---

# Step 13 – OpenFeign with OAuth2

Current communication:

```text
Reservation Service
       |
       v
Ticket Service
```

using:

```java
OpenFeign
```

Now Feign automatically obtains:

```text
Access Token
```

from Keycloak and adds:

```http
Authorization: Bearer TOKEN
```

to every request.

---

# Step 14 – User Token Propagation

Sometimes a request originates from a user.

Example:

```text
User
 |
Gateway
 |
Reservation Service
 |
Ticket Service
```

Instead of generating a new token, Reservation Service forwards the original user token.

This is called:

```text
Token Propagation
```

Benefits:

* User identity preserved
* Better auditing
* Better tracing

---

# Complete Security Architecture

```text
                     Users
                       |
                       v

                   Keycloak

                       |
                       v

                  API Gateway

                       |
 ------------------------------------------------
 |              |              |                |
 v              v              v                v

Reservation   Ticket       Account         Event
 Service      Service      Service        Service

       \          |          /
        \         |         /
         ----------|--------
                   |
                   v

                Keycloak

         Client Credentials
```

---

# Part 3 – Monitoring and Observability

Security alone is not enough.

We also need visibility into the system.

---

# Example Problem

A customer reports:

```text
Reservation Failed
```

Questions:

* Which service failed?
* Was Kafka available?
* Was PostgreSQL available?
* Was memory exhausted?
* Did an exception occur?

Without monitoring, troubleshooting becomes difficult.

---

# Step 15 – Add Spring Boot Actuator

Add:

```text
Spring Boot Actuator
```

to every service.

Expose:

```text
/actuator/health

/actuator/info

/actuator/metrics

/actuator/prometheus
```

---

# Example

```http
GET /actuator/health
```

Response:

```json
{
  "status": "UP"
}
```

---

# Step 16 – Install Prometheus

Prometheus collects metrics from:

```text
Gateway

Account Service

Ticket Service

Hotel Service

Event Service

Reservation Service

Notification Service
```

using:

```text
/actuator/prometheus
```

---

# Metrics Collected

Examples:

```text
Request Count

Error Count

Response Time

Memory Usage

CPU Usage

JVM Metrics

Kafka Metrics
```

---

# Monitoring Flow

```text
Microservices
      |
      v

Actuator
      |
      v

Prometheus
```

---

# Step 17 – Install Grafana

Grafana visualizes metrics collected by Prometheus.

Create dashboards for:

```text
System Overview

Gateway

Kafka

Reservation Service

Ticket Service
```

---

# Example Panels

Display:

```text
Requests per Minute

Average Response Time

Error Rate

CPU Usage

Memory Usage
```

---

# Step 18 – Install Loki

Logs currently exist inside each service.

Example:

```text
ticket-service.log

reservation-service.log

account-service.log
```

Searching through them is difficult.

---

# Centralized Logging

All services send logs to:

```text
Loki
```

Architecture:

```text
Microservices
      |
      v

    Loki
```

---

# Benefits

Search logs using:

```text
reservationId=100

ERROR

NullPointerException

userId=50
```

across all services.

---

# Step 19 – Connect Grafana and Loki

Grafana becomes the single observability platform.

Grafana can display:

```text
Metrics from Prometheus

Logs from Loki
```

inside the same dashboard.

---

# Step 20 – Create Dashboards

## Platform Dashboard

Display:

```text
Total Requests

Error Rate

Average Response Time
```

---

## JVM Dashboard

Display:

```text
Heap Memory

CPU Usage

Garbage Collection
```

---

## Kafka Dashboard

Display:

```text
Messages Produced

Messages Consumed

Consumer Lag
```

---

## Reservation Dashboard

Display:

```text
Reservations Created

Reservations Cancelled

Tickets Sold
```

---

# Student Exercise

Create additional dashboards:

```text
Hotel Dashboard

Event Dashboard

Account Dashboard
```

using custom metrics exposed by your services.

---

# Final Architecture

```text
                           Users
                             |
                             v

                         Keycloak

                             |
                             v

                        API Gateway

                             |
 ----------------------------------------------------------------
 |            |            |            |            |           |
 v            v            v            v            v           v

Account     Ticket      Hotel       Event     Reservation Notification
Service     Service     Service     Service      Service      Service

                             |
                             v

                           Kafka

                             |
                             v

                      Notification

-----------------------------------------------------------------

                     Security Layer

             OAuth2 + OpenID Connect

             Resource Servers

             Service Accounts

             Client Credentials Flow

             Token Propagation

-----------------------------------------------------------------

                  Observability Layer

                     Actuator

                        |
                        v

                    Prometheus

                        |
                        v

                     Grafana

                        |
                        v

                       Loki
```

---
