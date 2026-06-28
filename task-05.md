# Lab 05 – Migrating Event.ma from a Monolithic Application to a Microservices Architecture

## Objective

Until now, the Event.ma platform has been developed as a single Spring Boot application containing:

* Spring MVC Website
* REST APIs
* Session Authentication
* JWT Authentication
* Administration Dashboard APIs
* PostgreSQL Database

This architecture works perfectly for small and medium-sized applications.

However, as the FIFA World Cup 2030 approaches, millions of visitors will start accessing the platform simultaneously.

At this scale, the monolithic architecture becomes difficult to maintain, deploy, and scale.

In this lab, you will transform Event.ma into a distributed microservices architecture.

By the end of this lab, you will be able to:

* Understand the limitations of monolithic applications
* Understand microservices architecture
* Create multiple Spring Boot services
* Implement service discovery using Eureka
* Implement centralized routing using API Gateway
* Implement synchronous communication between services
* Implement asynchronous communication using Kafka
* Separate business domains into independent services
* Prepare the platform for large-scale deployments

---

# Why Move to Microservices?

Before creating microservices, you must understand why the migration is necessary.

Imagine that ticket reservations open for the World Cup Final.

Within a few minutes:

```text
500,000 users
      |
      v
Ticket Reservation System
```

The ticket module receives an enormous amount of traffic.

However, the hotel module receives much less traffic.

In a monolithic architecture:

```text
Application
   |
   +---- Tickets
   +---- Hotels
   +---- Events
   +---- Users
```

The entire application must be scaled.

This means:

* More servers
* More memory
* More CPU
* Higher costs

even if only the ticket module needs additional resources.

---

# Other Monolithic Problems

## Difficult Deployments

Suppose you fix a bug in the hotel module.

You must redeploy:

```text
Entire Application
```

even though the ticket system was not modified.

---

## Team Collaboration

Imagine several development teams:

```text
Team A → Tickets

Team B → Hotels

Team C → Payments

Team D → Notifications
```

All teams work on the same codebase.

This creates:

* Merge conflicts
* Long deployments
* Difficult maintenance

---

## Fault Isolation

If one module crashes:

```text
Notification Module
```

the entire application may become unavailable.

---

# Microservices Architecture

Instead of one application:

```text
Event.ma
```

you will create several independent services.

Each service will own a specific business domain.

---

# Target Architecture

```text
                API Gateway
                      |
    -------------------------------------
    |        |        |        |        |
    v        v        v        v        v

Account   Ticket   Hotel   Event   Reservation
Service   Service  Service Service Service

                      |
                      v

              Notification Service

                      |
                      v

                    Kafka

                      |
                      v

                 PostgreSQL
```

Each service becomes independent.

---

# Service Responsibilities

## Account Service

Responsible for:

* Users
* Roles
* Authentication
* JWT generation

Database tables:

```text
users
roles
```

---

## Ticket Service

Responsible for:

* Tickets
* Seat Management
* Availability

Database tables:

```text
tickets
```

---

## Hotel Service

Responsible for:

* Hotels
* Room Availability

Database tables:

```text
hotels
```

---

## Event Service

Responsible for:

* Cities
* Stadiums
* Matches
* Events

Database tables:

```text
cities
stadiums
matches
events
```

---

## Reservation Service

Responsible for:

* Reservations
* Booking Management

Database tables:

```text
reservations
```

---

## Notification Service

Responsible for:

* Emails
* SMS
* Future Push Notifications

Database tables:

```text
notification_logs
```

---

# What Happens to the MVC Website?

The MVC website remains.

The website becomes:

```text
Presentation Service
```

Responsibilities:

* SEO pages
* Public website
* Thymeleaf templates
* Landing pages

The website will no longer access the database directly.

Instead:

```text
Presentation Service
        |
        v
REST APIs
        |
        v
Microservices
```

Example:

```text
User visits:

/tickets

Presentation Service
        |
        v
Ticket Service API
        |
        v
JSON Response
        |
        v
Thymeleaf Page
```

---

# Step 1 – Create the Microservices Workspace

Create a new workspace.

Example:

```text
event-ma-microservices
```

Inside:

```text
event-ma-microservices

├── api-gateway
├── discovery-server
├── account-service
├── ticket-service
├── hotel-service
├── event-service
├── reservation-service
├── notification-service
└── presentation-service
```

Each folder contains an independent Spring Boot application.

---

# Step 2 – Create Eureka Discovery Server

Create a new Spring Boot project:

```text
discovery-server
```

Dependencies:

```text
Spring Web

Eureka Server
```

Purpose:

```text
Service Registration
Service Discovery
```

---

# Why Do We Need Eureka?

Without Eureka:

```text
Reservation Service
      |
      v
http://localhost:8083
```

Hardcoded URLs become difficult to maintain.

---

With Eureka:

```text
Reservation Service
      |
      v
TICKET-SERVICE
```

Eureka resolves the actual address.

---

# Step 3 – Register Services in Eureka

Each service registers automatically.

Example:

```text
ACCOUNT-SERVICE

TICKET-SERVICE

HOTEL-SERVICE

EVENT-SERVICE

RESERVATION-SERVICE

NOTIFICATION-SERVICE

PRESENTATION-SERVICE
```

---

# Step 4 – Create API Gateway

Create:

```text
api-gateway
```

Dependencies:

```text
Spring Cloud Gateway

Eureka Discovery Client
```

Purpose:

* Single Entry Point
* Routing
* Future Security
* Future Rate Limiting

---

# Gateway Routing

Example:

```text
/api/accounts/**
        |
        v
ACCOUNT-SERVICE
```

---

```text
/api/tickets/**
        |
        v
TICKET-SERVICE
```

---

```text
/api/hotels/**
        |
        v
HOTEL-SERVICE
```

---

```text
/api/events/**
        |
        v
EVENT-SERVICE
```

---

# Client Access

Instead of:

```text
localhost:8081

localhost:8082

localhost:8083
```

Clients only call:

```text
localhost:8080
```

The gateway routes requests internally.

---

# Step 5 – Migrate Existing Modules

Move code from the monolith.

---

## Account Module

Move:

```text
User

Role

Authentication

Security
```

to:

```text
account-service
```

---

## Ticket Module

Move:

```text
Ticket

Ticket APIs

Ticket Services
```

to:

```text
ticket-service
```

---

## Hotel Module

Move:

```text
Hotel APIs

Hotel Services
```

to:

```text
hotel-service
```

---

## Event Module

Move:

```text
City

Stadium

Match

Event
```

to:

```text
event-service
```

---

## Reservation Module

Move:

```text
Reservation

Reservation APIs
```

to:

```text
reservation-service
```

---

# Step 6 – Service Databases

Each service should own its database.

Example:

```text
account_db

ticket_db

hotel_db

event_db

reservation_db

notification_db
```

This principle is fundamental in microservices.

Never allow services to directly access another service's database.

---

# Step 7 – Synchronous Communication

Some operations require an immediate response.

Example:

Creating a reservation.

Before creating it:

```text
Reservation Service
        |
        v
Account Service
```

must verify that the user exists.

---

Another example:

```text
Reservation Service
        |
        v
Ticket Service
```

must verify ticket availability.

---

Communication type:

```text
REST
HTTP
JSON
```

Using:

```text
OpenFeign
```

or

```text
RestClient
```

---

# Example Flow

```text
User Creates Reservation
        |
        v
Reservation Service
        |
        +---- Account Service
        |
        +---- Ticket Service
        |
        +---- Event Service
        |
        v
Reservation Saved
```

---

# Step 8 – Asynchronous Communication with Kafka

Some operations do not require an immediate response.

Example:

Sending a confirmation email.

---

Bad approach:

```text
Reservation Service
       |
       v
Send Email
       |
       v
Wait
```

The user must wait.

---

Better approach:

```text
Reservation Service
       |
       v
Kafka Topic
       |
       v
Notification Service
```

The reservation completes immediately.

---

# Kafka Topics

Create:

```text
reservation-created

reservation-cancelled

ticket-purchased

user-created
```

---

# Example Flow

```text
Reservation Created
        |
        v
Kafka
        |
        v
reservation-created
        |
        v
Notification Service
        |
        v
Email Sent
```

---

# Step 9 – Create First Kafka Producer

Inside:

```text
reservation-service
```

Publish:

```text
reservation-created
```

events.

Example payload:

```json
{
  "reservationId":1,
  "userId":5,
  "email":"user@example.com"
}
```

---

# Step 10 – Create Kafka Consumer

Inside:

```text
notification-service
```

Consume:

```text
reservation-created
```

events.

When a message arrives:

```text
Generate Email

Log Notification

Send Confirmation
```

---

# Student Exercise

Implement additional Kafka events:

```text
ticket-created

ticket-updated

hotel-created

event-created
```

Create producers and consumers for these events.

---

# Expected Architecture

```text
                     API Gateway
                           |
         -----------------------------------
         |         |        |        |      |
         v         v        v        v      v

      Account   Ticket   Hotel   Event Reservation
      Service   Service  Service Service Service

                           |
                           |
                           v

                    Notification
                       Service

                           |
                           v

                         Kafka

                           |
                           v

                    Eureka Server
```

---

