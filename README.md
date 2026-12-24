# 🛡️ Policy-Gate — Dynamic RBAC & Permission Management Backend

**Policy-Gate** is a fine-grained **Role- & Permission-Based Access Control (RBAC/PBAC)** backend built with **Java 17** and **Spring Boot**, featuring JWT authentication, dynamic role/permission assignment, Redis caching, Flyway database migrations, and a full permission-change audit trail.

---

## ✨ Key Features

* **Stateless JWT Authentication:** Registration, login, and token refresh flows powered by Spring Security and **JJWT** (`AuthController`, `JwtAuthenticationFilter`, `JwtUtil`).
* **Dynamic Roles & Permissions:** Full CRUD management of roles (`RoleController`), fine-grained permissions (`PermissionController`), and user assignments (`UserController`).
* **Permission Change Audit Trail:** Every grant/revoke operation is persisted in `PermissionChangeLog` (`PermissionChangeLogRepository`) for security compliance and traceability.
* **Redis Caching:** Caches frequently queried user/role/permission mappings via `RedisConfig` to keep authorization checks fast.
* **Versioned Database Schema:** Managed cleanly via **Flyway** migrations (`V1__init_schema.sql`).
* **Global Exception Handling:** Standardized error responses via `BusinessException`, `ExceptionConstants`, and `GlobalExceptionHandler`.
* **Interactive API Docs:** OpenAPI 3 / Swagger UI out of the box.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Language & Framework** | Java 17, Spring Boot, Spring Web, Spring Security, JJWT |
| **Database & Migrations** | PostgreSQL, Spring Data JPA, Flyway |
| **Caching & Docs** | Redis, Spring Cache, Springdoc OpenAPI 3 (Swagger UI), Lombok |
| **Infrastructure** | Docker Compose |

---

## 📂 Project Structure

```text
src/main/java/com/example/policygate/
├── config/       # RedisConfig
├── controller/   # AuthController, UserController, RoleController, PermissionController
├── entity/       # User, Role, Permission, PermissionChangeLog
├── exception/    # BusinessException, ExceptionConstants, GlobalExceptionHandler
├── mapper/       # UserMapper, RoleMapper, PermissionMapper
├── model/        # Request & Response DTOs
├── repository/   # User, Role, Permission, PermissionChangeLog repositories
├── security/     # SecurityConfig, ApplicationConfig, JwtAuthenticationFilter, JwtUtil
└── service/      # AuthService, UserService, RoleService, PermissionService, CustomUserDetailsService
```

---

## 🚀 Getting Started

### 1. Start PostgreSQL & Redis
```bash
docker compose up -d
```

### 2. Run the Application
```bash
./mvnw spring-boot:run
```

### 3. Open Swagger UI
```text
http://localhost:8080/swagger-ui/index.html
```
