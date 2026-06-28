# Lab 07 – Containerizing and Deploying the Event.ma Platform with Docker Compose

## Objective

At this stage, the Event.ma platform contains:

* Spring Boot Microservices
* Eureka Discovery Server
* API Gateway
* Kafka
* Keycloak
* PostgreSQL Databases
* Prometheus
* Grafana
* Loki

The platform is now feature-complete.

However, running every component manually is not practical.

Imagine starting:

```text
Account Service
Ticket Service
Hotel Service
Event Service
Reservation Service
Notification Service
Discovery Server
API Gateway
Kafka
Keycloak
PostgreSQL
Prometheus
Grafana
Loki
```

one by one every time the server restarts.

This would be difficult to maintain and highly error-prone.

In this lab, you will learn how to package the entire platform using Docker and deploy all services using a single Docker Compose file.

By the end of this lab, you will be able to:

* Dockerize Spring Boot applications
* Create Docker images
* Understand multi-stage Docker builds
* Containerize PostgreSQL
* Containerize Kafka
* Containerize Keycloak
* Containerize Monitoring Tools
* Configure networking between containers
* Deploy a complete microservices platform
* Manage environments using Docker Compose
* Run the entire platform with a single command

---

# Why Docker?

Without Docker:

```text
Java 21
Maven
PostgreSQL
Kafka
Keycloak
Grafana
Prometheus
Loki
```

must be installed manually on every server.

Different versions often cause problems.

---

With Docker:

```text
Application
      +
Dependencies
      +
Runtime
```

are packaged together.

This guarantees that the application behaves the same everywhere.

---



---

# Step 1 – Package Every Spring Boot Service

Before creating Docker images, verify that every service can generate a JAR file.

Example:

```bash
mvn clean package
```

Expected output:

```text
target/account-service.jar
```

Repeat for:

```text
account-service

ticket-service

hotel-service

event-service

reservation-service

notification-service

api-gateway

discovery-server

presentation-service
```

---

# Step 2 – Create a Dockerfile

Each Spring Boot service requires a Dockerfile.

Example structure:

```text
account-service

├── src
├── pom.xml
├── target
└── Dockerfile
```

---

# Why Use Multi-Stage Builds?

A naive image contains:

```text
Maven

Source Code

Dependencies

Compiled JAR
```

Result:

```text
Large Image Size
```

---

Instead, use:

```text
Build Stage
      |
      v
Runtime Stage
```

Only the final JAR is copied into the runtime image.

Benefits:

* Smaller images
* Faster deployment
* Better security

---

# Step 3 – Build Docker Images

Example image names:

```text
eventma/account-service

eventma/ticket-service

eventma/hotel-service

eventma/event-service

eventma/reservation-service

eventma/notification-service

eventma/api-gateway

eventma/discovery-server

eventma/presentation-service
```

---

# Step 4 – Create a Deployment Directory

Create:

```text
deployment
```

Structure:

```text
deployment

├── docker-compose.yml
├── prometheus
├── grafana
├── loki
├── keycloak
└── postgres
```

---

# Why One Docker Compose File?

A single compose file allows you to manage the entire platform.

Start everything:

```bash
docker compose up -d
```

Stop everything:

```bash
docker compose down
```

---

# Step 5 – Create Docker Networks

Create:

```text
eventma-network
```

Purpose:

```text
Service Communication
```

All containers join the same network.

Example:

```text
account-service
      |
      v
postgres-account
```

using container names instead of IP addresses.

---

# Step 6 – Deploy PostgreSQL

Create separate databases.

Example:

```text
account_db

ticket_db

hotel_db

event_db

reservation_db

notification_db

keycloak_db
```

---

# Recommended Approaches

### Development Environment

One PostgreSQL server:

```text
postgres
   |
   +---- account_db
   +---- ticket_db
   +---- hotel_db
   +---- event_db
```

---

### Production Environment

Dedicated database per service.

```text
postgres-account

postgres-ticket

postgres-hotel

postgres-event
```

---

# Step 7 – Deploy Kafka

Deploy:

```text
Kafka
```

and

```text
Kafka UI
```

Kafka UI helps visualize:

```text
Topics

Messages

Consumers

Partitions
```

Example topics:

```text
reservation-created

ticket-purchased

user-created
```

---

# Step 8 – Deploy Keycloak

Deploy:

```text
Keycloak
```

and connect it to:

```text
keycloak_db
```

Import:

```text
event-ma Realm
```

created in the previous lab.

---

# Step 9 – Deploy Eureka

Deploy:

```text
discovery-server
```

First.

Why?

Because every microservice depends on Eureka.

Startup order:

```text
Eureka
     |
     v
Microservices
```

---

# Step 10 – Deploy Microservices

Deploy:

```text
account-service

ticket-service

hotel-service

event-service

reservation-service

notification-service
```

Each service should:

```text
Register with Eureka

Connect to PostgreSQL

Connect to Kafka
```

automatically.

---

# Step 11 – Deploy API Gateway

Deploy:

```text
api-gateway
```

Responsibilities:

```text
Central Entry Point

Routing

Authentication Validation
```

The gateway should start after:

```text
Eureka
```

---

# Step 12 – Deploy Presentation Service

Deploy:

```text
presentation-service
```

Responsibilities:

```text
Public Website

Thymeleaf Pages

SEO Pages
```

This service consumes APIs through the gateway.

---

# Step 13 – Deploy Monitoring Stack

Deploy:

```text
Prometheus

Grafana

Loki
```

---

# Prometheus

Collects metrics from:

```text
Account Service

Ticket Service

Hotel Service

Event Service

Reservation Service

Gateway
```

---

# Grafana

Displays dashboards.

Examples:

```text
CPU Usage

Memory Usage

Request Count

Error Rate

Kafka Metrics
```

---

# Loki

Stores centralized logs.

Example logs:

```text
Reservation Created

Ticket Purchased

Authentication Failed

Kafka Consumer Error
```

---

# Step 14 – Configure Persistent Volumes

Without volumes:

```text
Container Removed
       |
       v
Data Lost
```

---

Create volumes for:

```text
PostgreSQL

Kafka

Keycloak

Grafana

Loki
```

---

Benefits:

```text
Data Persistence

Safer Upgrades

Container Recreation
```

---

# Step 15 – Configure Environment Variables

Never hardcode:

```text
Passwords

Database URLs

Secrets
```

inside source code.

Use:

```text
.env
```

Example values:

```text
DB_USERNAME

DB_PASSWORD

KEYCLOAK_ADMIN

KEYCLOAK_PASSWORD

JWT_SECRET
```

---

# Step 16 – Application Startup Sequence

Recommended startup order:

```text
1. PostgreSQL

2. Kafka

3. Keycloak

4. Eureka

5. Account Service

6. Ticket Service

7. Hotel Service

8. Event Service

9. Reservation Service

10. Notification Service

11. API Gateway

12. Presentation Service

13. Prometheus

14. Grafana

15. Loki
```

---

# Step 17 – Verify Deployment

Verify:

### Eureka Dashboard

All services registered.

Expected:

```text
ACCOUNT-SERVICE

TICKET-SERVICE

HOTEL-SERVICE

EVENT-SERVICE

RESERVATION-SERVICE

NOTIFICATION-SERVICE

API-GATEWAY

PRESENTATION-SERVICE
```

---

### Keycloak

Verify:

```text
Realm

Users

Roles
```

---

### Kafka

Verify:

```text
Topics

Consumers
```

---

### Grafana

Verify dashboards display metrics.

---

### Loki

Verify logs are collected.

---

# Step 18 – Access the Platform

Example URLs:

```text
Gateway:
http://server-ip:8080

Presentation Website:
http://server-ip:8081

Grafana:
http://server-ip:3000

Keycloak:
http://server-ip:8082

Kafka UI:
http://server-ip:8090
```

Ports may vary depending on your configuration.

---

# Student Exercise

Extend the deployment architecture by adding:

```text
Redis

MinIO

Mail Server
```

containers.

Think about:

* Which service would use Redis?
* Which service would use MinIO?
* Which service would send emails?

---

# Final Architecture

```text
                          Users
                             |
                             v

                    Presentation Service

                             |
                             v

                        API Gateway

                             |
 -------------------------------------------------------
 |          |          |          |          |          |
 v          v          v          v          v          v

Account   Ticket    Hotel    Event   Reservation Notification
Service   Service   Service  Service   Service     Service

                             |
                             v

                          Kafka

                             |
                             v

                       PostgreSQL

                             |
                             v

                         Keycloak

------------------------------------------------------------

                    Monitoring Stack

                   Prometheus
                        |
                        v
                     Grafana
                        |
                        v
                       Loki
```

---

# Running the Entire Platform

Once the Docker Compose file is complete:

Start:

```bash
docker compose up -d
```

View logs:

```bash
docker compose logs -f
```

Stop:

```bash
docker compose down
```

Restart:

```bash
docker compose restart
```

At this point, a single command can deploy the entire Event.ma ecosystem.

---

