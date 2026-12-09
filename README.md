# 🏦 Plateforme E-Banking Microservices & Agent AI (Spring Boot / Spring Cloud / Spring AI)

> **Auteur :** **Ilyas SEKHSOUKHI**  
> **Module :** Architecture JEE et Java avancé — Mundiapolis (`org.mundiapolis`)

Ce dépôt contient l'implémentation progressive d'une architecture **Microservices E-Banking** basée sur **Spring Boot** et **Spring Cloud**, évoluant vers l'intégration d'un **Agent AI** avec **Spring AI** et le protocole **MCP (Model Context Protocol)**.

---

## 📚 Références du Projet

- **Présentation du Projet :** [YouTube - Présentation du Projet](https://www.youtube.com/watch?v=ua5XHtSPI3Y)
- **Concepts de base des architectures micro-services :** [YouTube - Concepts de base](https://www.youtube.com/watch?v=o2hUBJXkRgo)
- **Partie 1 du projet :** [YouTube - Partie 1](https://www.youtube.com/watch?v=cdFz3VemT1Q)
- **Partie 2 du projet :** [YouTube - Partie 2](https://www.youtube.com/watch?v=JHvxSZTWSsY)

---

## 📊 État d'avancement du projet

### 🟦 Partie 1 : Architecture Microservices Backend

| Tâche | État | Détails |
| :--- | :---: | :--- |
| Développer le microservice `customer-service` | ✅ Terminé | Port `8056`, base H2 `customer-db`, CRUD REST (`/customers`, `/customers/{id}`), données initiales via `CommandLineRunner`. |
| Développer le microservice `ebank-service` | ✅ Terminé | Port `8057`, base H2 `accounts-db` (console H2 activée), REST (`/accounts`, `/accounts/{id}`), génération UUID et date système. |
| Développer la `gateway-service` | ✅ Terminé | Port `9999`, Spring Cloud Gateway WebFlux avec routage statique (`/customers/**` → `8056`, `/accounts/**` → `8057`). |
| Tester les services Backend avec Swagger-UI / Client REST | ✅ Terminé | Documentation OpenAPI & tests Swagger UI sur `customer-service` et `ebank-service`, tests des routes via la Gateway (`9999`). |
| Communication inter-services avec **OpenFeign** | ⏳ À faire | Modèle `Customer` et champ `@Transient` préparés dans `BankAccount`, intégration Feign à implémenter (`customer` actuellement `null`). |
| Fault Tolerance avec Circuit Breaker (**Resilience4J**) | ⏳ À faire | À intégrer autour de la communication inter-services. |
| Développer le **Discovery Service** (Eureka Server) | ⏳ À faire | Dépendances `eureka-client` déjà ajoutées dans les services (`spring.cloud.discovery.enabled=false` pour le moment). |
| Tests complémentaires avec **Postman** | ⏳ À faire | Tests effectués via navigateur et Swagger-UI ; collection Postman à compléter. |

### 🟪 Partie 2 : Agent AI, Spring AI & MCP

| Tâche | État | Détails |
| :--- | :---: | :--- |
| Développer l'Agent AI basé sur **Spring AI** | ⏳ À faire | Non démarré |
| Exposer les fonctionnalités des micro-services via **MCP** | ⏳ À faire | Non démarré |
| Tester les micro-services via **MCP Client** | ⏳ À faire | Non démarré |
| Connecter le chatbot avec les micro-services via **MCP** | ⏳ À faire | Non démarré |
| Tester le chatbot avec un **client REST** | ⏳ À faire | Non démarré |
| Tester le chatbot avec un **Client Telegram** | ⏳ À faire | Non démarré |
| Tester le chatbot avec un **client Discord** | ⏳ À faire | Non démarré |

---

## 🏗️ Architecture actuelle (implémentée)

```mermaid
flowchart LR
    Client["Client / Navigateur / Swagger-UI"] --> GW["gateway-service (:9999)"]
    GW -->|"/customers/**"| CS["customer-service (:8056)"]
    GW -->|"/accounts/**"| ES["ebank-service (:8057)"]
    CS --> DB1[("H2: customer-db")]
    ES --> DB2[("H2: accounts-db")]
```

---

## 🛠️ Stack Technique

- **Java :** `17`
- **Spring Boot :** `4.2.0`
- **Spring Cloud :** `2026.0.0` (Spring Cloud Gateway WebFlux, Config Client, Eureka Client)
- **Persistance :** Spring Data JPA, H2 Database (en mémoire)
- **Documentation API :** `springdoc-openapi-starter-webmvc-ui` (`3.2.1`)
- **Outils :** Lombok, Spring Boot Actuator, Maven Wrapper (`mvnw`)

---

## 🧩 Structure des modules actuels

| Service | Port | Base de données | Endpoints principaux |
| :--- | :---: | :--- | :--- |
| `customer-service` | `8056` | `jdbc:h2:mem:customer-db` | `GET /customers`, `GET /customers/{id}`, `POST /customers` |
| `ebank-service` | `8057` | `jdbc:h2:mem:accounts-db` | `GET /accounts`, `GET /accounts/{id}`, `POST /accounts` |
| `gateway-service` | `9999` | — | `/customers/**`, `/accounts/**` |

---

## ▶️ Lancement des services (État actuel)

Dans trois terminaux distincts, lancer chaque microservice depuis son répertoire :

1. **Customer Service (`8056`) :**
   ```bash
   cd customer-service
   ./mvnw spring-boot:run
   ```
2. **E-Bank Service (`8057`) :**
   ```bash
   cd ebank-service
   ./mvnw spring-boot:run
   ```
3. **Gateway Service (`9999`) :**
   ```bash
   cd gateway-service
   ./mvnw spring-boot:run
   ```

> **Accès Swagger UI :**
> - `customer-service` : `http://localhost:8056/swagger-ui.html`
> - `ebank-service` : `http://localhost:8057/swagger-ui.html`

---

## 📸 Captures d'écran & Tests réalisés

### 1. Microservice `customer-service` (Port `8056`)

- **Liste des clients (`GET http://localhost:8056/customers`) :**

![Liste des clients - customer-service](Images/1.png)

- **Consultation d'un client par ID (`GET http://localhost:8056/customers/2`) :**

![Client par ID - customer-service](Images/2.png)

- **Tests OpenAPI / Swagger UI (`customer-rest-controller`) :**

![Swagger UI - customer-service](Images/3.png)

---

### 2. Microservice `ebank-service` (Port `8057`)

- **Liste des comptes bancaires (`GET http://localhost:8057/accounts`) :**

![Liste des comptes - ebank-service](Images/4.png)

- **Consultation d'un compte par ID (`GET http://localhost:8057/accounts/{id}`) :**

![Compte par ID - ebank-service](Images/5.png)

- **Tests OpenAPI / Swagger UI (`ebank-rest-controller` - `GET /accounts` & `POST /accounts`) :**

![Swagger UI GET et POST - ebank-service](Images/6.png)

- **Tests OpenAPI / Swagger UI (`ebank-rest-controller` - `POST /accounts` & `GET /accounts/{id}`) :**

![Swagger UI POST et GET by ID - ebank-service](Images/7.png)

---

### 3. API Gateway `gateway-service` (Port `9999`)

- **Routage vers `customer-service` via la Gateway (`GET http://localhost:9999/customers`) :**

![Gateway vers customers](Images/8.png)

- **Routage vers `ebank-service` via la Gateway (`GET http://localhost:9999/accounts`) :**

![Gateway vers accounts](Images/9.png)

---

## 👤 Auteur

**Ilyas SEKHSOUKHI**
