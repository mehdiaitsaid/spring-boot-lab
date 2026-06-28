# Lab 02.1 – Generating Dummy Data for Development

## Objective

As developers, we often need realistic data to test our application before implementing all business features.

Creating users, cities, stadiums, matches, hotels, tickets, and reservations manually through SQL scripts can quickly become tedious and time-consuming.

In this lab, you will learn how to automatically generate sample data when the application starts in the development environment.

By the end of this lab, you will be able to:

* Understand the CommandLineRunner interface
* Execute code during application startup
* Generate test data automatically
* Use Spring Profiles to separate development and production behavior
* Populate a PostgreSQL database with sample data
* Prepare your application for future testing

---

# Why Generate Dummy Data?

Imagine that your application contains:

* 6 cities
* 10 stadiums
* 50 matches
* 100 hotels
* 500 tickets

Creating all this data manually would take a long time.

Instead, we can automatically create data every time the application starts in the development environment.

This allows you to:

* Test pages quickly
* Validate database relationships
* Demonstrate the application to clients
* Speed up development

---

# Important Rule

Dummy data must never be loaded in production.

For this reason, we will use:

```java
@Profile("dev")
```

The data generator will only execute when the application is started using the development profile.

---

# Step 1 – Create a Seeder Package

Create a new package:

```text
ma.event.seeder
```

This package will contain all classes responsible for generating development data.

Your project structure becomes:

```text
ma.event

├── controller
├── service
├── repository
├── entity
├── exception
├── config
├── seeder
└── EventMaApplication
```

---

# Step 2 – Create a Development Data Loader

Create a class:

```text
DevelopmentDataSeeder
```

Inside:

```text
ma.event.seeder
```

This class will:

* Implement CommandLineRunner
* Run automatically when Spring Boot starts
* Insert sample data into the database

---

# Understanding CommandLineRunner

Spring Boot provides:

```java
CommandLineRunner
```

This interface allows you to execute code immediately after the application has started.

Example:

```java
@Override
public void run(String... args) throws Exception {

}
```

Everything inside this method executes automatically during startup.

---

# Step 3 – Activate the Seeder Only in Development

Add:

```java
@Profile("dev")
```

Example:

```java
@Component
@Profile("dev")
public class DevelopmentDataSeeder implements CommandLineRunner {

}
```

This means:

```text
application-dev.properties
        |
        +---- Seeder Executes
```

But:

```text
application-prod.properties
        |
        +---- Seeder Does NOT Execute
```

This prevents test data from appearing in production.

---

# Step 4 – Inject Repositories

You will need access to repositories in order to save data.

Inject:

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

You may use:

```java
@RequiredArgsConstructor
```

or constructor injection.

---

# Step 5 – Prevent Duplicate Data

If the application starts multiple times, you do not want duplicate records.

Before generating data, check:

```java
if (cityRepository.count() > 0) {
    return;
}
```

This ensures the data is only generated once.

---

# Step 6 – Create Roles

Generate:

```text
USER
ADMIN
```

Example result:

```text
Roles
------
1 USER
2 ADMIN
```

---

# Step 7 – Create Cities

Generate the host cities.

Example:

```text
Casablanca
Rabat
Marrakech
Tangier
Agadir
Fes
```

Store:

```text
name
description
imageUrl
```

Example:

```text
Casablanca
Economic capital of Morocco.
```

---

# Step 8 – Create Stadiums

Create stadiums associated with cities.

Example:

```text
Grand Stade de Casablanca

Prince Moulay Abdellah

Grand Stade de Marrakech

Ibn Batouta
```

Each stadium must belong to a city.

Example relationship:

```text
Casablanca
     |
     +---- Grand Stade de Casablanca
```

---

# Step 9 – Create Hotels

Generate hotels for every city.

Example:

```text
Atlas Sky Hotel

Mogador Palace

Royal Atlantic

Marina Bay Hotel
```

Store:

```text
name
address
stars
availableRooms
pricePerNight
```

Try creating:

```text
5 hotels per city
```

---

# Step 10 – Create Events

Generate events.

Examples:

```text
Fan Zone Casablanca

Moroccan Culture Festival

Opening Ceremony

Closing Ceremony
```

Each event should belong to a city.

---

# Step 11 – Create Matches

Generate several matches.

Examples:

```text
Morocco vs Spain

France vs Brazil

Argentina vs Germany

Portugal vs England
```

Store:

```text
homeTeam
awayTeam
matchDate
phase
```

Assign each match to a stadium.

---

# Step 12 – Create Users

Generate test users.

Examples:

```text
admin@event.ma

user1@event.ma

user2@event.ma

user3@event.ma
```

Store:

```text
firstName
lastName
email
password
phone
```

At this stage, passwords can be stored as plain text because security has not yet been introduced.

Later labs will use:

```java
BCryptPasswordEncoder
```

---

# Step 13 – Create Tickets

Generate tickets for each match.

Example:

```text
Seat A-001

Seat A-002

Seat A-003

Seat B-001

Seat B-002
```

Each ticket belongs to:

```text
One Match
```

Try generating:

```text
100 tickets per match
```

---

# Step 14 – Create Reservations

Generate sample reservations.

Example:

```text
User 1
   |
   +---- Reservation
            |
            +---- Ticket
```

Generate:

```text
10 reservations
```

for testing.

---

# Step 15 – Verify the Database

After starting the application, verify the data.

Expected content:

```text
Roles          : 2
Cities         : 6
Stadiums       : 6
Hotels         : 30
Events         : 12
Matches        : 20
Users          : 10
Tickets        : 2000
Reservations   : 10
```

Your numbers may vary.

---

# Step 16 – Display Data in Thymeleaf

Now that the database contains data, you can begin displaying dynamic information.

Examples:

```text
List all cities

List all hotels

List all matches

Display ticket details
```

This will be the objective of the next lab.

---

# Best Practice

As the project grows, split the seeder into multiple classes.

Example:

```text
seeder

├── RoleSeeder
├── CitySeeder
├── StadiumSeeder
├── HotelSeeder
├── EventSeeder
├── MatchSeeder
├── UserSeeder
└── TicketSeeder
```

A master seeder can then orchestrate all generators.

This approach is easier to maintain than putting thousands of lines inside a single class.

---

# End of Lab

Congratulations!

You have successfully automated the creation of development data.

At this point, every time you start the application using the dev profile, Spring Boot can automatically populate your database with realistic World Cup data.

This makes development, testing, debugging, and demonstrations significantly easier throughout the rest of the Event.ma project.
