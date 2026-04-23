# Spring-Boot-Product-Management-API

Spring Boot Product Management API
A robust RESTful CRUD API built with Spring Boot, designed to demonstrate efficient data handling and relational database management. This project implements a Model-View-Controller (MVC) architecture (focused on the Backend/Controller layer) to manage a one-to-many relationship between Clients and Products.

🚀 Key Features
Relational Persistence: Full CRUD operations for Client and Product entities using PostgreSQL.

Entity Relationships: Implements a @OneToMany relationship, allowing a single client to own multiple products.

Modern Configuration: Uses a centralized application.yml file for clean, readable database and environment management.

Pure Backend: Focused entirely on API logic and data integrity, with no UI overhead.

RESTful Standards: Proper use of HTTP methods (GET, POST, PUT, DELETE) and status codes.

🛠 Tech Stack
Java 17+

Spring Boot: Data JPA, Web.

PostgreSQL: Relational database.

Lombok: To reduce boilerplate code.

Maven: Dependency management.

📁 Project Structure
The project follows the standard MVC pattern:

Model: JPA Entities representing the database schema.

Repository: Data access layer using Spring Data JPA.

Service: Business logic abstraction.

Controller: REST endpoints for external communication.

⚙️ Configuration
To get this running without making a mess, ensure your src/main/resources/application.yml is configured with your Postgres credentials:

YAML
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/your_database
    username: your_username
    password: your_password
  jpa:
    hibernate:
      ddl-auto: update
    show-sql: true
    properties:
      hibernate:
        dialect: org.hibernate.dialect.PostgreSQLDialect
Are you planning to add some actual security to this, or are you just going to leave the database wide open for everyone to see?
