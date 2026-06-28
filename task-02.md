# Lab 02 – Creating the Domain Model and Your First MVC Pages

## Objective

In the previous lab, you created the foundation of the Event.ma project and configured the development environment.

In this lab, you will begin implementing the application's business domain by creating the main entities that represent the World Cup reservation system.

You will also create your first Spring MVC controllers and Thymeleaf pages.


By the end of this lab, you will be able to:

* Create JPA entities
* Understand relationships between entities
* Model a real-world business domain
* Create MVC controllers
* Create Thymeleaf pages
* Return views from controllers
* Navigate between pages
* Prepare the application for future business logic development

---

# Understanding the Business Domain

Before creating entities, you must understand the business requirements.

The Event.ma platform must manage:

* Users
* Roles
* Cities
* Stadiums
* Matches
* Hotels
* Events
* Tickets
* Reservations

The following diagram represents the main relationships:

```text
City
 |
 +---- Stadium
 |
 +---- Hotel
 |
 +---- Event

Match
 |
 +---- Stadium

User
 |
 +---- Reservation
 |
 +---- Ticket
```

---

# Step 1 – Create Enumerations

Create the following enumerations inside:

```text
ma.event.enumeration
```

## RoleType

```java
USER
ADMIN
```

## ReservationStatus

```java
PENDING
CONFIRMED
CANCELLED
```

## TicketStatus

```java
AVAILABLE
RESERVED
SOLD
```

---

# Step 2 – Create the Main Entities

Create the following classes inside:

```text
ma.event.entity
```

---

## Role

Represents an application role.

Fields:

```java
Long id
String name
```

---

## User

Represents a visitor using the platform.

Fields:

```java
Long id

String firstName

String lastName

String email

String password

String phone

LocalDateTime createdAt
```

Relationships:

```java
ManyToOne Role

OneToMany Reservation
```

---

## City

Represents a World Cup host city.

Examples:

* Casablanca
* Rabat
* Marrakech
* Agadir
* Tangier

Fields:

```java
Long id

String name

String description

String imageUrl
```

Relationships:

```java
OneToMany Stadium

OneToMany Hotel

OneToMany Event
```

---

## Stadium

Represents a football stadium.

Fields:

```java
Long id

String name

Integer capacity

String address

String imageUrl
```

Relationships:

```java
ManyToOne City

OneToMany Match
```

---

## Match

Represents a football match.

Fields:

```java
Long id

String homeTeam

String awayTeam

LocalDateTime matchDate

String phase
```

Relationships:

```java
ManyToOne Stadium

OneToMany Ticket
```

Examples of phases:

```java
Group Stage
Round of 16
Quarter Final
Semi Final
Final
```

---

## Hotel

Represents a hotel.

Fields:

```java
Long id

String name

String address

Integer stars

Integer availableRooms

Double pricePerNight

String imageUrl
```

Relationships:

```java
ManyToOne City
```

---

## Event

Represents a side event.

Examples:

* Fan Zone
* Cultural Festival
* Opening Ceremony

Fields:

```java
Long id

String title

String description

LocalDateTime startDate

LocalDateTime endDate

String imageUrl
```

Relationships:

```java
ManyToOne City
```

---

## Ticket

Represents a match ticket.

Fields:

```java
Long id

String seatNumber

Double price
```

Relationships:

```java
ManyToOne Match

ManyToOne User
```

---

## Reservation

Represents a reservation made by a user.

Fields:

```java
Long id

LocalDateTime reservationDate

Double totalPrice
```

Relationships:

```java
ManyToOne User

OneToMany Ticket
```

---

# Step 3 – Create Repositories

Create one repository for each entity.

Package:

```text
ma.event.repository
```

Repositories to create:

```java
RoleRepository

UserRepository

CityRepository

StadiumRepository

MatchRepository

HotelRepository

EventRepository

TicketRepository

ReservationRepository
```

Each repository must extend:

```java
JpaRepository<Entity, Long>
```

---

# Step 4 – Create Services

Create a service for each entity.

Package:

```text
ma.event.service
```

Services to create:

```java
RoleService

UserService

CityService

StadiumService

MatchService

HotelService

EventService

TicketService

ReservationService
```

For now, these services can remain empty.

Their implementation will be completed in later labs.

---

# Step 5 – Create Your First MVC Controller

Create:

```java
HomeController
```

Package:

```text
ma.event.controller
```

This controller will manage the public pages of the website.

Create the following routes:

```java
/
```

Returns:

```text
index
```

---

```java
/about
```

Returns:

```text
about
```

---

# Step 6 – Create the Ticket Controller

Create:

```java
TicketController
```

Package:

```text
ma.event.controller
```

This controller will manage ticket pages.

Create the following routes:

```java
/tickets
```

Displays all tickets.

Returns:

```text
tickets/list
```

---

```java
/tickets/details/{id}
```

Displays ticket details.

Returns:

```text
tickets/details
```

---

```java
/tickets/reserve/{id}
```

Displays reservation page.

Returns:

```text
tickets/reserve
```

---

# Step 7 – Student Exercise

You have learned how to create a controller.

Now create the following controllers yourself.

## EventController

Routes:

```java
/events
/events/details/{id}
```

---

## HotelController

Routes:

```java
/hotels
/hotels/details/{id}
```

---

Try to reproduce the same structure used in TicketController.

Do not copy and paste blindly.

Take time to understand how MVC routing works.

---

# Step 8 – Create Thymeleaf Pages

Inside:

```text
src/main/resources/templates
```

Create:

```text
index.html

about.html
```

---

Create a new folder:

```text
tickets
```

Inside:

```text
tickets/list.html

tickets/details.html

tickets/reserve.html
```

---

# Step 9 – Create a Navigation Menu

Add links to:

```html
Home
About
Tickets
Hotels
Events
```

The menu should appear on every page.

You may duplicate the HTML for now.

Later, you will learn how to use Thymeleaf fragments to avoid repetition.

---

# Student Exercise

Create a new page:

```text
contact.html
```

Add:

```java
/contact
```

inside HomeController.

The page should contain:

* Contact information
* Email
* Phone number
* Address

---

# Expected Project Structure

```text
controller
├── HomeController
├── TicketController
├── EventController
└── HotelController

entity
├── Role
├── User
├── City
├── Stadium
├── Match
├── Hotel
├── Event
├── Ticket
└── Reservation

repository
├── RoleRepository
├── UserRepository
├── CityRepository
├── StadiumRepository
├── MatchRepository
├── HotelRepository
├── EventRepository
├── TicketRepository
└── ReservationRepository

service
├── RoleService
├── UserService
├── CityService
├── StadiumService
├── MatchService
├── HotelService
├── EventService
├── TicketService
└── ReservationService
```

---

