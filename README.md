<div align="center">
  
# 📚 Library-Management-System-Microservices

**A distributed library management backend built with Spring Boot and Spring Cloud, re-architected from a monolithic application.**
 
![Java](https://img.shields.io/badge/Java-21-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.0-6DB33F?style=flat&logo=springboot&logoColor=white)
![Spring Cloud](https://img.shields.io/badge/Spring_Cloud-2025.1-6DB33F?style=flat&logo=spring&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat)

</div>

---

## 📖 Overview
 
This project migrates the [Library Management System monolith](https://github.com/ayaHathout/LibraryManagmentSystem) into independently deployable microservices. Each business service owns its own database, services find each other through Eureka, configuration is served centrally from a Git repository, and all client traffic enters through a single API Gateway.
 
## 🏗️ Architecture
 
```mermaid
flowchart LR
    Client([Client]) --> Gateway[API Gateway<br/>:8086]
 
    Gateway --> Book[Book Service<br/>:8081]
    Gateway --> Borrower[Borrower Service<br/>:8082]
 
    Borrower -- OpenFeign + Resilience4j --> Book
 
    Book --> MySQL[(MySQL<br/>book_service_db)]
    Borrower --> Postgres[(PostgreSQL<br/>borrower_service_db)]
 
    Eureka[Eureka Server<br/>:8761] -. service discovery .- Gateway
    Eureka -.- Book
    Eureka -.- Borrower
 
    Config[Config Server<br/>:8085] -. configuration .- Book
    Config -.- Borrower
    ConfigRepo[(Git Config Repo)] --> Config
```
 
## 🧩 Services
 
| Service | Port | Responsibility | Database |
| --- | --- | --- | --- |
| `config-server` | 8085 | Serves centralized configuration from a [Git repository](https://github.com/ayaHathout/Library-Management-System-Microservices-Config) | — |
| `eureka-server` | 8761 | Service registry and discovery | — |
| `api-gateway` | 8086 | Single entry point, path-based routing, client-side load balancing | — |
| `book-service` | 8081 | Books, authors, categories, and publishers | MySQL |
| `borrower-service` | 8082 | Borrowers, borrowing and returns, overdue tracking, and fines | PostgreSQL |
| `common-lib` | — | Shared exceptions and global error handling | — |
 
## ✨ Key Features
 
- **Database per service:** each service owns its schema and data store (MySQL and PostgreSQL), versioned with **Flyway** migrations.
- **Centralized configuration:** environment-specific properties are pulled from a dedicated Git repository through **Spring Cloud Config**.
- **Service discovery and routing:** services register with **Eureka**, and the **API Gateway** routes requests using load-balanced (`lb://`) URIs.
- **Fault-tolerant communication:** `borrower-service` calls `book-service` through **OpenFeign**, protected by a **Resilience4j** circuit breaker and retry with fallback handling.
- **Borrowing workflow:** availability checks, stock updates on borrow and return, and a 1-week loan period.
- **Automated overdue tracking:** a daily scheduled job marks overdue records and calculates fines (10 per late day).
- **Clean API layer:** DTOs mapped with **MapStruct**, Bean Validation including a custom `@MaxCurrentYear` constraint, and consistent error responses from a shared global exception handler.
- **Documentation and monitoring:** interactive API docs with **Swagger (OpenAPI)** and health and metrics endpoints with **Spring Boot Actuator**.
## 🔄 Borrowing Flow
 
```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant BR as Borrower Service
    participant BK as Book Service
 
    C->>G: POST /borrow-records/borrow
    G->>BR: route via Eureka
    BR->>BK: GET /books/{id} (Feign)
    BK-->>BR: book with available copies
    alt copies available
        BR->>BK: PATCH /books/{id} (decrement copies)
        BR->>BR: save borrow record (status BORROWED, due in 7 days)
        BR-->>C: 201 Created
    else no copies left
        BR-->>C: error: no available copies
    end
```
 
## 🛠️ Tech Stack
 
| Category | Technologies |
| --- | --- |
| Language & Framework | Java 21, Spring Boot 4, Spring Data JPA, Hibernate |
| Spring Cloud | Config Server, Netflix Eureka, Gateway (WebMVC), OpenFeign, LoadBalancer, Circuit Breaker (Resilience4j) |
| Databases | MySQL, PostgreSQL, Flyway |
| Tooling | Maven, Lombok, MapStruct, Springdoc OpenAPI, Spring Boot Actuator |
 
## 📋 API Endpoints
 
All requests go through the gateway at `http://localhost:8086`.
 
| Resource | Endpoints |
| --- | --- |
| Books | `GET` `POST` `/books` · `GET` `PATCH` `DELETE` `/books/{id}` |
| Authors | `GET` `POST` `/authors` · `GET` `PATCH` `DELETE` `/authors/{id}` |
| Categories | `GET` `POST` `/categories` · `GET` `PATCH` `DELETE` `/categories/{id}` |
| Publishers | `GET` `POST` `/publishers` · `GET` `PATCH` `DELETE` `/publishers/{id}` |
| Borrowers | `GET` `POST` `/borrowers` · `GET` `PATCH` `DELETE` `/borrowers/{id}` |
| Borrow Records | `GET` `POST` `/borrow-records` · `GET` `PATCH` `DELETE` `/borrow-records/{id}` |
| Borrowing | `POST` `/borrow-records/borrow` · `POST` `/borrow-records/{id}/return` |
 
Full request and response schemas are available in Swagger UI:
 
- Book Service: `http://localhost:8081/swagger-ui.html`
- Borrower Service: `http://localhost:8082/swagger-ui.html`
## ▶️ Getting Started
 
### Prerequisites
 
- Java 21
- Maven 3.9+
- MySQL 8 and PostgreSQL
### 1. Clone the repository
 
```bash
git clone https://github.com/ayaHathout/Library-Management-System-Microservices.git
cd Library-Management-System-Microservices
```
 
### 2. Create the databases
 
```sql
-- MySQL
CREATE DATABASE book_service_db;
 
-- PostgreSQL
CREATE DATABASE borrower_service_db;
```
 
Flyway creates the tables automatically on startup. Database credentials are configured in the [config repository](https://github.com/ayaHathout/Library-Management-System-Microservices-Config).
 
### 3. Build the shared modules
 
```bash
mvn clean install
```
 
### 4. Start the services in order
 
```bash
cd config-server    && ./mvnw spring-boot:run   # 1. configuration
cd eureka-server    && ./mvnw spring-boot:run   # 2. service registry
cd book-service     && ./mvnw spring-boot:run   # 3. business services
cd borrower-service && ./mvnw spring-boot:run
cd api-gateway      && ./mvnw spring-boot:run   # 4. entry point
```
 
Run each service in its own terminal. Once everything is up, registered instances are visible on the Eureka dashboard at `http://localhost:8761`.
 
## 📁 Project Structure
 
```
Library-Management-System-Microservices
├── api-gateway         # Routing and load balancing
├── config-server       # Centralized configuration
├── eureka-server       # Service discovery
├── book-service        # Catalog domain (MySQL)
├── borrower-service    # Borrowing domain (PostgreSQL)
├── common-lib          # Shared exception handling
└── pom.xml             # Maven aggregator
```
 
## 🗺️ Roadmap
 
- [ ] User service with JWT authentication enforced at the gateway
- [ ] User activity log service
- [ ] Event-driven notifications with RabbitMQ
- [ ] Docker Compose setup to run the whole system with one command
- [ ] CI pipeline with GitHub Actions
## 📄 License
 
This project is licensed under the [MIT License](LICENSE).
 
## 👩‍💻 Author
 
**Aya Hathout** — Java Backend Engineer
 
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/aya-hathout/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/ayaHathout)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:ayahathout1@gmail.com)
 
Feel free to reach out for questions, collaboration, or feedback.
