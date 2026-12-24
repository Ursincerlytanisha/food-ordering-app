# Food Ordering REST API

A stateless RESTful backend for a food-delivery platform built with **Java**, **Spring Boot**, **Spring Security (JWT)**, and **MongoDB**. Designed with a clean layered architecture and tested directly via **cURL** from the command line.

## Core Features

* **Authentication & Security:** User registration and login with BCrypt password hashing and stateless JWT authentication (`Authorization: Bearer <token>`).
* **Address Management:** Save and retrieve delivery addresses scoped to the authenticated user.
* **Restaurant & Menu Catalog:** Browse active restaurants and view their available products (seeded automatically on startup if the database is empty).
* **Shopping Cart:** Add, view, and remove items; automatically handles restaurant switching.
* **Order Processing & COD Pricing:** Places Cash on Delivery (COD) orders with server-side calculation from live database prices. Free delivery applies on subtotals of ₹500 or more; otherwise, a flat delivery charge (e.g., ₹40) is added. Also provides order history for the logged-in user.

## Pricing Rule (Server-Side)

Totals are computed inside `OrderService` directly from MongoDB `Product` prices—never trusted from the client request:

* **Subtotal ≥ ₹500:** Delivery charge is `₹0` (Free delivery).
* **Subtotal < ₹500:** Flat delivery charge (e.g., `₹40`) is added to the subtotal.
* **Payment Method:** `COD` (Cash on Delivery).

Each saved `Order` document stores `subtotal`, `deliveryCharge`, `totalAmount`, and `paymentMethod` separately so receipts remain accurate even if menu prices change later.

## Tech Stack

* **Language:** Java
* **Framework:** Spring Boot (Web, Data MongoDB, Validation, Security)
* **Database:** MongoDB (NoSQL)
* **Build Tool:** Apache Maven
* **Auth:** JSON Web Tokens (JJWT) + BCrypt

## Project Structure

```text
food-app/
├── pom.xml
└── src/main/
    ├── java/com/food/
    │   ├── FoodApplication.java        # Main Spring Boot entry point
    │   ├── config/                     # SecurityConfig, MongoConfig
    │   ├── controller/                 # REST endpoints
    │   ├── dto/
    │   │   ├── request/                # Incoming JSON records + validation
    │   │   └── response/               # Outgoing JSON records
    │   ├── exception/                  # Custom exceptions & GlobalExceptionHandler
    │   ├── model/                      # MongoDB @Document classes
    │   ├── repository/                 # Spring Data MongoRepository interfaces
    │   ├── security/                   # JwtService & JwtAuthenticationFilter
    │   └── service/                    # Business logic & DataSeeder
    └── resources/
        └── application.yml             # Port, MongoDB URI, and JWT config