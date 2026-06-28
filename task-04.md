# Lab 04 – Securing Event.ma with Sessions and JWT

## Objective

Until now, the Event.ma platform contains:

* A public website built with Spring MVC and Thymeleaf
* A REST API used by the future administration dashboard
* DTOs and validation
* Dashboard statistics endpoints

However, every endpoint is currently accessible without authentication.

This is a major security issue.

In this lab, you will secure both parts of the application using two different authentication mechanisms:

### Website Authentication

The public website will use:

```text
Session Authentication
```

This is the traditional approach used by server-rendered applications.

### API Authentication

The administration API will use:

```text
JWT Authentication
```

This is the modern approach used by React, mobile applications, and microservices.

By the end of this lab, you will be able to:

* Understand Spring Security fundamentals
* Configure Session Authentication
* Configure JWT Authentication
* Create custom login pages
* Protect MVC routes
* Protect REST APIs
* Create multiple Security Filter Chains
* Generate JWT tokens
* Validate JWT tokens
* Implement Role-Based Access Control (RBAC)
* Secure the administration dashboard

---

# Why Use Two Authentication Mechanisms?

Many students ask:

> Why don't we use JWT everywhere?

The answer depends on the type of application.

---

## MVC Website

Our public website uses:

```text
Spring MVC
+
Thymeleaf
```

Users navigate between pages.

Example:

```text
/login
/profile
/my-reservations
```

The browser automatically sends a session cookie.

Session authentication is therefore ideal.

---

## React Administration Dashboard

The administration dashboard will be a separate application.

Example:

```text
React Application
       |
       v
Spring Boot API
```

The API should remain stateless.

JWT is therefore a better choice.

---

# Authentication Architecture

```text
                WEBSITE

Browser
   |
   v
Session Cookie
   |
   v
Spring MVC
   |
   v
PostgreSQL



            ADMIN DASHBOARD

React
   |
JWT Token
   |
   v
Spring Boot API
   |
   v
PostgreSQL
```

---

# Step 1 – Add Spring Security Dependencies

Verify that your project contains:

```xml
spring-boot-starter-security
```

---

Add JWT dependencies:

```xml
jjwt-api

jjwt-impl

jjwt-jackson
```

These libraries will be used to:

* Generate tokens
* Parse tokens
* Validate signatures

---

# Step 2 – Create Security Packages

Create:

```text
ma.event.security
```

Inside:

```text
security

├── jwt
├── service
├── filter
├── handler
├── config
```

---

# Step 3 – Update User Entity

The User entity must contain:

```java
email
password
role
```

The email will become the username used during authentication.

---

# Step 4 – Create UserDetailsService

Create:

```java
CustomUserDetailsService
```

Package:

```text
ma.event.security.service
```

Responsibilities:

```text
Load user by email
Convert User entity to UserDetails
Return authorities
```

Spring Security will use this service during login.

---

# Step 5 – Configure Password Encryption

Create:

```java
PasswordConfig
```

Package:

```text
ma.event.security.config
```

Declare:

```java
BCryptPasswordEncoder
```

Example:

```text
password123
```

becomes:

```text
$2a$10$...
```

Never store passwords in plain text.

---

# Step 6 – Create Login Page

Create:

```text
templates/auth/login.html
```

The page should contain:

* Email
* Password
* Login button

Form action:

```text
/login
```

---

# Step 7 – Create MVC Security Configuration

Create:

```java
MvcSecurityConfig
```

Package:

```text
ma.event.security.config
```

This configuration secures the website.

---

# Public Routes

Accessible without login:

```text
/

/about

/contact

/tickets

/events

/hotels

/css/**

/js/**

/images/**
```

---

# Protected Routes

Require authentication:

```text
/profile

/my-reservations

/account/**
```

---

# Admin MVC Routes

Require ADMIN role:

```text
/admin/**
```

---

# Login Configuration

Custom login page:

```text
/login
```

Success page:

```text
/
```

Logout URL:

```text
/logout
```

---

# Session Authentication Flow

```text
User
 |
Login Form
 |
Spring Security
 |
Session Created
 |
Session Cookie Stored
 |
Future Requests Authenticated
```

---

# Step 8 – Test Session Authentication

Verify:

### Anonymous User

Can access:

```text
/
about
tickets
```

Cannot access:

```text
/profile
```

---

### Logged User

Can access:

```text
/profile
/my-reservations
```

---

### Admin

Can access:

```text
/admin/**
```

---

# Step 9 – Create JWT Utility

Create:

```java
JwtService
```

Package:

```text
ma.event.security.jwt
```

Responsibilities:

```text
Generate token

Extract username

Validate token

Extract expiration date
```

---

# JWT Structure

A JWT contains:

```text
Header

Payload

Signature
```

Example:

```text
eyJhbGciOiJIUzI1Ni...
```

---

# Step 10 – Create Authentication DTOs

Create:

```java
LoginRequestDTO
```

Fields:

```java
String email

String password
```

---

Create:

```java
LoginResponseDTO
```

Fields:

```java
String accessToken

String tokenType
```

---

# Step 11 – Create Authentication API

Create:

```java
AuthApiController
```

Base URL:

```text
/api/auth
```

---

Endpoint:

```http
POST
/api/auth/login
```

Request:

```json
{
  "email":"admin@event.ma",
  "password":"password"
}
```

---

Response:

```json
{
  "accessToken":"eyJhbGciOiJIUzI1Ni...",
  "tokenType":"Bearer"
}
```

---

# Step 12 – Create JWT Filter

Create:

```java
JwtAuthenticationFilter
```

Package:

```text
ma.event.security.filter
```

Responsibilities:

1. Read Authorization header

```text
Authorization: Bearer TOKEN
```

2. Extract token

3. Validate token

4. Load user

5. Authenticate request

---

# Step 13 – Create API Security Configuration

Create:

```java
ApiSecurityConfig
```

Package:

```text
ma.event.security.config
```

This configuration secures:

```text
/api/**
```

using JWT.

---

# Why Two Security Configurations?

Because MVC and APIs have different authentication requirements.

---

## MVC Configuration

Handles:

```text
Website
Thymeleaf
Sessions
Cookies
```

---

## API Configuration

Handles:

```text
REST APIs
JWT
Stateless Authentication
React
```

---

# Security Filter Chains

Spring Security allows multiple filter chains.

---

## Chain 1

```java
/api/**
```

Uses:

```text
JWT
STATELESS
```

---

## Chain 2

```java
/**
```

Uses:

```text
Sessions
Login Form
```

---

# Public API Routes

Accessible without authentication:

```text
/api/auth/login
```

---

# Protected API Routes

Require JWT:

```text
/api/dashboard/**

/api/tickets/**

/api/hotels/**

/api/events/**

/api/matches/**
```

---

# Role-Based API Security

Only ADMIN users can access:

```text
/api/**
```

Example:

```java
hasRole("ADMIN")
```

---

# Authentication Flow

## Website

```text
User
 |
Login Page
 |
Spring Security
 |
Session
 |
Protected Pages
```

---

## API

```text
React
 |
POST /api/auth/login
 |
JWT Token
 |
Store Token
 |
Authorization Header
 |
Protected APIs
```

---

# Step 14 – Update Development Seeder

Passwords must now be encoded.

Instead of:

```java
user.setPassword("password");
```

Use:

```java
passwordEncoder.encode("password");
```

Generate:

```text
admin@event.ma
password

user1@event.ma
password
```

---

# Step 15 – Test JWT Authentication

Using Postman:

---

## Login

```http
POST
/api/auth/login
```

Receive:

```json
{
  "accessToken":"..."
}
```

---

## Call Protected API

```http
GET
/api/dashboard/statistics
```

Header:

```text
Authorization: Bearer TOKEN
```

Expected:

```http
200 OK
```

---

Without token:

```http
401 Unauthorized
```

---

# Student Exercise

Protect the following APIs:

```text
/api/users/**
/api/reservations/**
/api/cities/**
/api/stadiums/**
```

using the same approach used for Ticket APIs.

---

# Expected Security Architecture

```text
security

├── config
│   ├── PasswordConfig
│   ├── MvcSecurityConfig
│   └── ApiSecurityConfig
│
├── jwt
│   └── JwtService
│
├── filter
│   └── JwtAuthenticationFilter
│
├── service
│   └── CustomUserDetailsService
│
├── handler
│
└── dto
    ├── LoginRequestDTO
    └── LoginResponseDTO
```

---

