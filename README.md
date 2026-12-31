# Agriculture Marketplace Platform 

A full-stack **Java 17 & Spring Boot 3.3.6 Microservices** platform for connecting farmers, buyers, and admins — built with Netflix Eureka service discovery, Spring Cloud Gateway routing, JWT/RBAC security, MySQL 8.0 persistence (`agri_marketplace`), asynchronous Apache Kafka event streaming (`agri-product-events`), and a React/Vite frontend.

**Author:** Kalyanam Narendra (`2300030292`)  
**Repository:** `https://github.com/2300030292/Agriculture-Marketplace-Platform`  
**Context:** Wipro TalentNext Full-Stack Capstone (Batch 1)

---

## Microservices Architecture

| Service / Component | Port / Topic | Responsibilities |
| :--- | :--- | :--- |
| **discovery-server** | `8761` | Netflix Eureka service registration, health checks, and discovery |
| **api-gateway** | `8080` | Spring Cloud Gateway routing and JWT authentication filter (`JwtAuthFilter`) |
| **auth-service** | `8081` | Registration, login, roles (`Role`), BCrypt hashing, and JWT issuance (`JwtService`) |
| **product-service** | `8083` | Produce catalog CRUD, `GlobalExceptionHandler`, and Kafka event publishing (`ProductEventProducer`) |
| **farmer-service** | Microservice | Farmer profiles, onboarding, and farm-level CRUD APIs |
| **inventory-service** | Microservice | Stock tracking and inventory updates |
| **order-service** | Microservice | Buyer order creation and lifecycle management |
| **payment-service** | Microservice | Payment processing and transaction records |
| **notification-service** | Microservice | Order, stock, and account notifications |
| **MySQL 8.0** | `3306` | `agri_marketplace` database (`database/schema.sql`) |
| **Apache Kafka** | `agri-product-events` | Asynchronous product and catalog event streaming |

---

## Project Structure

```text
Agriculture-Marketplace-Platform/
├── backend/
│   ├── pom.xml
│   ├── discovery-server/
│   ├── api-gateway/
│   ├── auth-service/
│   ├── farmer-service/
│   ├── inventory-service/
│   ├── notification-service/
│   ├── order-service/
│   ├── payment-service/
│   └── product-service/
│       └── src/main/java/com/agrimarket/product/
│           ├── exception/GlobalExceptionHandler.java
│           └── kafka/ProductEventProducer.java
├── database/
│   └── schema.sql
├── frontend/
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js
│   └── src/
│       ├── App.jsx
│       └── main.jsx
├── postman/
│   ├── Agriculture-Marketplace.postman_collection.json
│   └── smoke-test.ps1
├── screenshots/
│   ├── Capstone output image-1.png
│   ├── Capstone output image-2.png
│   ├── capture-demo.ps1
│   └── post_man.png
├── docker-compose.yml
├── .gitattributes
└── README.md
Prerequisites
Java 17+ (JDK 17)

Apache Maven 3.9+

Node.js & npm (for the Vite frontend)

MySQL 8.0+ (port 3306)

Docker Desktop (for docker-compose.yml / Kafka & supporting services)

Setup & Run
1. Database & Infrastructure
SQL
CREATE DATABASE IF NOT EXISTS agri_marketplace;
PowerShell
mysql -u root -p agri_marketplace < database\schema.sql
docker-compose up -d
2. Build Backend Services
From backend/:

PowerShell
mvn clean package
3. Run Core Services
Start each service in its own terminal from backend/:

PowerShell
mvn -f discovery-server/pom.xml spring-boot:run
mvn -f auth-service/pom.xml spring-boot:run
mvn -f product-service/pom.xml spring-boot:run
mvn -f api-gateway/pom.xml spring-boot:run
4. Run Frontend
PowerShell
cd frontend
npm install
npm run dev
Verification & Testing
Eureka Dashboard: http://localhost:8761

API Gateway: http://localhost:8080

Auth Service: http://localhost:8081

Product Service: http://localhost:8083

Postman Collection: postman/Agriculture-Marketplace.postman_collection.json

Smoke Test Script: postman/smoke-test.ps1

Demo Captures: screenshots/Capstone output image-1.png, screenshots/Capstone output image-2.png, screenshots/post_man.png, screenshots/capture-demo.ps1

Troubleshooting
Port conflicts: Check active listeners with netstat -ano | findstr 8080 (or 8081, 8083, 8761).

MySQL auth errors: Confirm DB_URL, DB_USERNAME, and DB_PASSWORD in each service's application.yml.

Service discovery lag: Allow 15–30 seconds after startup for services to register with Eureka before routing through api-gateway.

Kafka connectivity: Verify the broker is up before sending catalog mutations through product-service.
