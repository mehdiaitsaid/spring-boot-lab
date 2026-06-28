# Lab 03 – Building the Administration API with DTOs and Validation

## Objective

Until now, your application has been built using Spring MVC and Thymeleaf.

The public website allows visitors to browse information about the World Cup, cities, stadiums, hotels, and events.

However, an administration team also needs a way to manage the platform.

In this lab, you will begin building the backend API that will later be consumed by a React administration dashboard.

At this stage, you will focus only on:

* REST APIs
* DTOs
* Validation
* Exception handling
* Dashboard statistics

You will not implement:

* React
* JWT Authentication
* Spring Security
* Role Management

These topics will be covered in later labs.

By the end of this lab, you will be able to:

* Create REST APIs using Spring Boot
* Design DTOs
* Validate incoming requests
* Separate entities from API contracts
* Return proper HTTP responses
* Create administration endpoints
* Build dashboard statistics APIs
* Prepare the backend for React integration

---

# Why Use DTOs?

Many beginners expose JPA entities directly through REST APIs.

Example:

```java
Ticket
```

Returning entities directly is not recommended because:

* Internal fields may be exposed
* Database structure becomes coupled to the API
* Future changes become difficult
* Security risks increase

Instead, we use DTOs.

DTO means:

```text
Data Transfer Object
```

The API exchanges DTOs instead of entities.

---

# API Architecture

The administration API will follow this structure:

```text
Controller
     |
     v
Service
     |
     v
Repository
     |
     v
Database
```

DTOs will be exchanged between the client and the controller.

```text
React
   |
TicketDTO
   |
API Controller
   |
Service
   |
Entity
```

---

# Step 1 – Create API Packages

Create the following packages.

```text
ma.event.controller.api

ma.event.dto

ma.event.mapper

ma.event.exception
```

Your structure becomes:

```text
controller
├── HomeController
├── TicketController

controller.api
├── TicketApiController

dto
mapper
exception
```

---

# Step 2 – Create Ticket DTOs

Instead of using a single DTO, create separate DTOs.

---

## TicketResponseDTO

Used when sending data to the frontend.

Fields:

```java
Long id

String seatNumber

Double price

Long matchId

String matchName
```

---

## CreateTicketDTO

Used when creating a ticket.

Fields:

```java
String seatNumber

Double price

Long matchId
```

---

## UpdateTicketDTO

Used when updating a ticket.

Fields:

```java
String seatNumber

Double price
```

---

# Why Multiple DTOs?

Different operations require different data.

Example:

Creating:

```json
{
  "seatNumber": "A-100",
  "price": 1500,
  "matchId": 1
}
```

Updating:

```json
{
  "seatNumber": "A-101",
  "price": 1800
}
```

Response:

```json
{
  "id": 1,
  "seatNumber": "A-101",
  "price": 1800,
  "matchId": 1,
  "matchName": "Morocco vs Spain"
}
```

---

# Step 3 – Add Validation

Validation ensures that invalid data never reaches the service layer.

---

## CreateTicketDTO Validation

Add:

```java
@NotBlank
private String seatNumber;
```

---

```java
@NotNull
@Positive
private Double price;
```

---

```java
@NotNull
private Long matchId;
```

---

Expected behavior:

Invalid request:

```json
{
  "seatNumber": "",
  "price": -100
}
```

Response:

```json
{
  "errors": [
    "seatNumber must not be blank",
    "price must be positive",
    "matchId is required"
  ]
}
```

---

# Step 4 – Create Ticket Mapper

Create:

```java
TicketMapper
```

Package:

```text
ma.event.mapper
```

Responsibilities:

```text
Ticket Entity
      |
      v
TicketResponseDTO
```

and

```text
CreateTicketDTO
      |
      v
Ticket Entity
```

The mapper centralizes all conversion logic.

---

# Step 5 – Create Custom Exceptions

Create:

```java
ResourceNotFoundException
```

Used when a ticket does not exist.

Example:

```text
Ticket with id 50 not found
```

---

Create:

```java
BusinessException
```

Used when business rules are violated.

Example:

```text
Seat already reserved
```

---

# Step 6 – Create Global Exception Handler

Create:

```java
GlobalExceptionHandler
```

Responsibilities:

Handle:

```java
ResourceNotFoundException

MethodArgumentNotValidException

BusinessException

Exception
```

Return standardized JSON responses.

Example:

```json
{
  "message": "Ticket not found",
  "status": 404
}
```

---

# Step 7 – Create Ticket Administration API

Create:

```java
TicketApiController
```

Package:

```text
ma.event.controller.api
```

Base URL:

```java
/api/tickets
```

---

# Endpoint 1 – Get All Tickets

Method:

```http
GET
```

URL:

```text
/api/tickets
```

Response:

```json
[
  {
    "id": 1,
    "seatNumber": "A-100",
    "price": 1200
  }
]
```

---

# Endpoint 2 – Get Ticket By ID

Method:

```http
GET
```

URL:

```text
/api/tickets/{id}
```

Example:

```text
/api/tickets/5
```

---

# Endpoint 3 – Create Ticket

Method:

```http
POST
```

URL:

```text
/api/tickets
```

Request:

```json
{
  "seatNumber": "A-101",
  "price": 1500,
  "matchId": 1
}
```

Response:

```http
201 CREATED
```

---

# Endpoint 4 – Update Ticket

Method:

```http
PUT
```

URL:

```text
/api/tickets/{id}
```

---

# Endpoint 5 – Delete Ticket

Method:

```http
DELETE
```

URL:

```text
/api/tickets/{id}
```

Response:

```http
204 NO CONTENT
```

---

# Step 8 – Test the API

Use:

```text
Postman
```

or

```text
Insomnia
```

Verify:

* Validation works
* Errors are handled
* Data is stored correctly
* Responses return proper status codes

---

# Student Exercise

Now that you have implemented Ticket APIs, create the APIs for:

---

## Hotel API

Base URL:

```text
/api/hotels
```

Implement:

```text
GET ALL

GET BY ID

CREATE

UPDATE

DELETE
```

Create:

```java
HotelResponseDTO

CreateHotelDTO

UpdateHotelDTO

HotelMapper
```

---

## Event API

Base URL:

```text
/api/events
```

Implement:

```text
GET ALL

GET BY ID

CREATE

UPDATE

DELETE
```

Create:

```java
EventResponseDTO

CreateEventDTO

UpdateEventDTO

EventMapper
```

---

## Match API

Base URL:

```text
/api/matches
```

Implement:

```text
GET ALL

GET BY ID

CREATE

UPDATE

DELETE
```

---

Try to follow exactly the same architecture used for Ticket APIs.

---

# Step 9 – Create Dashboard Statistics API

The administration dashboard needs summary information.

Instead of loading thousands of records, it should display key metrics.

---

Create:

```java
DashboardStatisticsDTO
```

Fields:

```java
Long totalUsers

Long totalTickets

Long totalMatches

Long totalHotels

Long totalEvents

Long totalReservations
```

---

Create:

```java
DashboardApiController
```

Base URL:

```text
/api/dashboard
```

Endpoint:

```http
GET
/api/dashboard/statistics
```

---

Example Response

```json
{
  "totalUsers": 250,
  "totalTickets": 5000,
  "totalMatches": 52,
  "totalHotels": 120,
  "totalEvents": 80,
  "totalReservations": 1800
}
```

---

# Student Challenge

Add additional statistics:

```java
Double totalRevenue

Long availableTickets

Long soldTickets

Long availableRooms
```

Try implementing these metrics yourself using repository queries.

---

# Expected Package Structure

```text
controller.api
├── TicketApiController
├── DashboardApiController

dto
├── TicketResponseDTO
├── CreateTicketDTO
├── UpdateTicketDTO
├── DashboardStatisticsDTO

mapper
├── TicketMapper

exception
├── ResourceNotFoundException
├── BusinessException
├── GlobalExceptionHandler
```

---

