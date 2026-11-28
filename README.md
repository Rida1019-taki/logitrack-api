<div align="center">

# 📦 LogiTrack API
### Enterprise Logistics & Supply Chain Order Management System

[![Java](https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.4.0-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Spring Security](https://img.shields.io/badge/Spring_Security-JWT-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)](https://spring.io/projects/spring-security)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Hibernate](https://img.shields.io/badge/Hibernate-JPA-59666C?style=for-the-badge&logo=hibernate&logoColor=white)](https://hibernate.org/)
[![Maven](https://img.shields.io/badge/Maven-Build-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)](https://maven.apache.org/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)

<p align="center">
  A high-throughput, modular RESTful backend engineered to centralize inventory, streamline customer orders, and provide real-time supply chain analytics with stateless JWT authentication.
</p>

[Key Features](#-key-features) • [System Architecture](#-system-architecture) • [Data Model](#-data-model) • [API Documentation](#-api-documentation) • [Getting Started](#-getting-started) • [Author](#-author)

</div>

---

## 📌 Executive Summary

Modern logistics organizations manage high-frequency inventory movements across distributed warehouses. Disconnected spreadsheets and legacy tools introduce inventory drift, delayed order processing, and tracking blind spots.

**LogiTrack API** is a production-ready backend built with **Spring Boot 3.4** and **Java 21**. It orchestrates the full lifecycle of logistics operations: from customer account management and warehouse catalog indexing to multi-item order fulfillment and real-time inventory threshold alerts.

---

## ✨ Key Features

- 🔐 **Stateless Security & RBAC:** Complete authentication flow leveraging Spring Security and JSON Web Tokens (JWT) with encrypted password storage.
- 📦 **Inventory Intelligence:** Dynamic stock tracking, low-stock threshold alerts (`/low-stock`), and top-selling product analytics (`/top-product`).
- 🛒 **Multi-Item Order Processing:** Transactional order lifecycle handling (`PENDING`, `IN_PROGRESS`, `DELIVERED`, `CANCELLED`) with relational line-item management.
- ⚡ **Optimized Data Queries:** High-performance derived queries and custom JPQL searches for customer order histories, category filtering, and status aggregations.
- 🛡️ **DTO & Validation Layer:** Clear boundary separation between domain models and API contracts, enforcing strict data validation.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    Client["Client / Frontend / Postman"]
    
    subgraph Security ["Security Filter Chain"]
        JWTFilter["JwtAuthenticationFilter"]
        SecurityConfig["Spring Security Config"]
    end
    
    subgraph Controllers ["REST Controller Layer"]
        AuthCtrl["AuthController (/auth)"]
        ClientCtrl["ClientController (/api/clients)"]
        OrderCtrl["CommandeController (/api/commande)"]
        ProductCtrl["ProduitController (/api/products)"]
    end

    subgraph Service ["Service & Business Logic"]
        AuthService["AuthService"]
        ClientService["ClientService"]
        OrderService["CommandeService"]
        ProductService["ProduitService"]
    end

    subgraph Persistence ["Data Access Layer"]
        Repo["Spring Data JPA Repositories"]
        Hibernate["Hibernate ORM"]
    end

    Database[("MySQL / H2 Database")]

    Client -->|HTTPS + Bearer Token| JWTFilter
    JWTFilter --> SecurityConfig
    SecurityConfig --> Controllers
    Controllers --> Service
    Service --> Persistence
    Persistence --> Database
```

---

## 🗄️ Data Model

The domain architecture links customer profiles to multi-item purchase orders via composite line-item associations:

```mermaid
erDiagram
    USER {
        Long id PK
        string username
        string email
        string password
        string role
    }

    CLIENT {
        Long id PK
        string nom
        string email
        string telephone
        string adresse
    }

    COMMANDE {
        Long id PK
        date dateCommande
        string statut
        double montantTotal
        Long clientId FK
    }

    PRODUIT {
        Long id PK
        string nom
        string categorie
        double prix
        int quantiteStock
    }

    LIGNE_COMMANDE {
        Long id PK
        int quantite
        double prixUnitaire
        Long commandeId FK
        Long produitId FK
    }

    CLIENT ||--o{ COMMANDE : "places"
    COMMANDE ||--|{ LIGNE_COMMANDE : "contains"
    PRODUIT ||--o{ LIGNE_COMMANDE : "referenced in"
```

---

## 📡 API Reference

Base URL: `http://localhost:8080`

### 🔑 Authentication (`/auth`)

| Method | Endpoint | Description | Auth Required |
|:---|:---|:---|:---:|
| `POST` | `/auth/register` | Register a new user account | ❌ Public |
| `POST` | `/auth/login` | Authenticate user and receive JWT Bearer token | ❌ Public |

### 👥 Client Management (`/api/clients`)

| Method | Endpoint | Description |
|:---|:---|:---|
| `GET` | `/api/clients` | Retrieve all clients |
| `GET` | `/api/clients/{id}` | Get client details by ID |
| `GET` | `/api/clients/email/{email}` | Find client by email address |
| `GET` | `/api/clients/search?query=` | Search clients by name/keyword |
| `GET` | `/api/clients/count` | Total count of registered clients |
| `POST` | `/api/clients` | Create a new client profile |
| `PUT` | `/api/clients/{id}` | Update existing client details |
| `DELETE` | `/api/clients/{id}` | Remove a client record |

### 📦 Products & Warehouse Inventory (`/api/products`)

| Method | Endpoint | Description |
|:---|:---|:---|
| `GET` | `/api/products` | Retrieve all inventory products |
| `GET` | `/api/products/{id}` | Get product details by ID |
| `GET` | `/api/products/category/{cat}` | Filter products by category |
| `GET` | `/api/products/prix/{prix}` | Filter products by max price threshold |
| `GET` | `/api/products/low-stock` | **Alert:** Get products with critical stock levels |
| `GET` | `/api/products/top-product` | **Analytics:** Identify the most ordered product |
| `GET` | `/api/products/count` | Total number of catalog products |
| `POST` | `/api/products` | Create a new inventory item |
| `PUT` | `/api/products/{id}` | Update product information/stock |
| `DELETE` | `/api/products/{id}` | Delete a product from catalog |

### 🛒 Order Fulfillment (`/api/commande`)

| Method | Endpoint | Description |
|:---|:---|:---|
| `GET` | `/api/commande` | List all system orders |
| `GET` | `/api/commande/{id}` | Retrieve order details with line items |
| `GET` | `/api/commande/client/{clientId}` | Get complete order history for a client |
| `GET` | `/api/commande/status/{statut}` | Filter orders by status (`PENDING`, `DELIVERED`...) |
| `GET` | `/api/commande/recent` | List latest orders |
| `GET` | `/api/commande/count` | Total count of all orders |
| `GET` | `/api/commande/count/{statut}` | Count orders by specific status |
| `POST` | `/api/commande` | Initialize a new order |
| `POST` | `/api/commande/{id}/products` | Add products and quantities to an order |
| `PUT` | `/api/commande/{id}/status` | Update fulfillment state of an order |
| `DELETE` | `/api/commande/{id}` | Cancel/delete an order |

---

## 🚀 Getting Started

### Prerequisites

Ensure you have the following installed:
- **Java Development Kit (JDK) 21**
- **Apache Maven 3.8+**
- **MySQL Server 8.0+**
- **Git**

### Installation Steps

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Rida1019-taki/logitrack-api.git
   cd logitrack-api
   ```

2. **Configure Database Connection:**
   Update your database credentials in `src/main/resources/application.properties`:
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/logitrack?createDatabaseIfNotExist=true&useSSL=false&serverTimezone=UTC
   spring.datasource.username=root
   spring.datasource.password=YOUR_MYSQL_PASSWORD

   spring.jpa.hibernate.ddl-auto=update
   spring.jpa.show-sql=true
   spring.jpa.properties.hibernate.format_sql=true

   # JWT Secret (Base64-encoded)
   app.jwt.secret=404E635266556A586E3272357538782F413F4428472B4B6250645367566B5970
   app.jwt.expiration-ms=86400000
   ```

3. **Build the application:**
   ```bash
   mvn clean install
   ```

4. **Launch the server:**
   ```bash
   mvn spring-boot:run
   ```

The service will start on `http://localhost:8080`.

---

## 🧪 Testing the API

Import the collection into **Postman** or test using `curl`:

```bash
# 1. Register a user
curl -X POST http://localhost:8080/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","email":"admin@logitrack.com","password":"securepassword123","role":"ROLE_ADMIN"}'

# 2. Authenticate
curl -X POST http://localhost:8080/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"securepassword123"}'
```

---

## 👨‍💻 Author

**Rida Taki**  
*Full Stack & Mobile Developer | Java, Spring Boot, React, Flutter*

- 🌐 **Portfolio:** [www.ridataki.dev](https://www.ridataki.dev/)
- 💼 **LinkedIn:** [linkedin.com/in/rida-taki-bb44a8350](https://www.linkedin.com/in/rida-taki-bb44a8350)
- 🐙 **GitHub:** [@Rida1019-taki](https://github.com/Rida1019-taki)
- ✉️ **Email:** [takirida72@gmail.com](mailto:takirida72@gmail.com)

---

<div align="center">
  <sub>Built with ❤️ by Rida Taki. If you found this repository useful, consider giving it a ⭐!</sub>
</div>
