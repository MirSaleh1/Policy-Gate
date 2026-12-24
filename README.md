# Policy-Gate

A policy- and role-based access control (RBAC/PBAC) backend service built with **Java 17**, **Spring Boot**, **Spring Security (JWT)**, **Redis Cache**, **Flyway**, and **PostgreSQL**.

## Tech Stack
- **Core:** Java 17, Spring Boot, Spring Web, Spring Security, JJWT
- **Data & Migrations:** PostgreSQL, Spring Data JPA, Flyway
- **Caching & Docs:** Redis Cache, Springdoc OpenAPI 3 (Swagger UI), Docker Compose

## Quick Start
```bash
docker compose up -d
./mvnw spring-boot:run
```