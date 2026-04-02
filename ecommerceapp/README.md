E-Commerce Backend — Spring Boot REST API

Overview This project is a backend system for an e-commerce application
built using Spring Boot. It handles user authentication, product
management, cart operations, order processing, and payment integration.

The goal was to design a clean, production-style backend that follows
good architecture practices and mimics real-world e-commerce systems.

Tech Stack - Java 17 - Spring Boot 3.2 - Spring Security + JWT - Spring
Data JPA (Hibernate) - H2 Database (development) - MySQL (production) -
Stripe API - Maven

Architecture The project follows a layered architecture:

Controller → Service → Repository → Database

-   Controllers handle HTTP requests
-   Services contain business logic
-   Repositories interact with the database

Authentication & Authorization Users can register and login to receive a
JWT token. This token must be included in requests: Authorization:
Bearer

Roles: - ROLE_USER - ROLE_ADMIN

Core Features

User: - Register & login - View profile - Manage cart - Place orders

Product & Category: - View products - Search and filter - Admin can
create/update/delete

Cart: - Add, update, remove items - View total

Orders: - Create order from cart - Track order status

Order lifecycle: PENDING → CONFIRMED → SHIPPED → DELIVERED → CANCELLED

Payments: - Stripe PaymentIntent used - Webhook updates order status

How It Works 1. User logs in 2. Browses products 3. Adds items to cart
4. Places order 5. System checks stock and creates order 6. Stripe
handles payment 7. Webhook updates order

How to Run

git clone cd Assignment mvn clean install mvn spring-boot:run

Access: Swagger: http://localhost:8080/swagger-ui.html H2 Console:
http://localhost:8080/h2-console

Testing Use Postman or Swagger: 1. Register 2. Login 3. Use token 4.
Test APIs

Database Development: H2 (in-memory) Production: MySQL

Project Structure - controller - service - repository - entity - dto -
security - exception

Important Notes - Runs with H2 by default - Stripe optional for
testing - Change JWT secret in production - Soft delete for products

What I Learned - REST API design - JWT authentication - Backend
architecture - Payment integration

Conclusion This project demonstrates a complete backend system for an
e-commerce platform with clean architecture and real-world
functionality.

Future Improvements - Order cancellation with stock restore - Redis
caching - Email notifications - React frontend - Docker support