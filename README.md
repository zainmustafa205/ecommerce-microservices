# E-Commerce Microservices Platform

A production-style e-commerce backend built as 6 independent Spring Boot microservices — service discovery, API gateway, authentication, product catalog, order management, and simulated payment processing, all communicating through Eureka and Feign Client.

This repo is the **documentation hub** for the system. It contains no application code — each service lives in its own repository (linked below) with its own detailed README, architecture decisions, and setup guide.

![Java](https://img.shields.io/badge/Java-17-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5.15-brightgreen)
![Spring Cloud](https://img.shields.io/badge/Spring%20Cloud-2024.0.1-blue)
![SQL Server](https://img.shields.io/badge/Database-SQL%20Server-red)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

---

## 📖 Overview

This project simulates how a real e-commerce backend is built at an industrial scale — not as one monolith, but as independently deployable services, each owning its own database, each replaceable and scalable on its own. It was built to demonstrate production-grade backend architecture: service discovery, stateless JWT security validated independently per service, inter-service communication via Feign, saga-style compensating transactions for stock management, and an async payment processing pipeline modeled on real gateway behavior (Stripe-style idempotency and test triggers).

---

## 🏗️ System Architecture

```
                              ┌─────────────────┐
                              │   Eureka Server │
                              │      :8761      │
                              └─────────▲───────┘
                                        │ register/discover
        ┌───────────────────────────────┼────────────────────────────────────────┐
        │                |              │                      │                 |
   ┌────▼─────┐   ┌──────▼───────┐   ┌──▼───────────┐  ┌───────▼───────┐  ┌──────▼─────────┐
   │  Client  │─▶│  API Gateway  │─▶│ user-service │  │product-service│  │  order-service │
   └──────────┘   │    :8080     │   │    :8081     │  │    :8082      │  │     :8083      │
                  └──────────────┘   └──────────────┘  └───────▲───────┘  └───────┬────────┘
                                                               │ Feign            │ Feign
                                                               │ (stock)          │ (payment)
                                                               │                  ▼
                                                        ┌──────┴────────┐  ┌────────────────┐
                                                        │product-service│  │payment-service │
                                                        │    :8082      │  │     :8084      │
                                                        └───────────────┘  └────────────────┘
```

- **Client** talks only to the **API Gateway** (single entry point, `StripPrefix` routing per service)
- Every service registers itself with **Eureka** on startup and discovers peers by name — no hardcoded URLs
- **order-service** calls **product-service** (stock reduce/restore) and **payment-service** (payment initiation) synchronously via **Feign**, with compensating rollback on failure
- **payment-service** resolves payments asynchronously (`@Scheduled`) and calls back into **order-service** using a self-issued service token (no HTTP request context in a scheduled job)

---

## 🧩 Services

| Service | Responsibility | Port | Repo |
|---|---|---|---|
| **eureka-server** | Service discovery & registry | `8761` | [eureka-server](https://github.com/zainmustafa205/eureka-server) |
| **api-gateway** | Single entry point, routing, `StripPrefix` per service | `8080` | [api-gateway](https://github.com/zainmustafa205/api-gateway) |
| **user-service** | Registration, JWT login/issuance, user profile | `8081` | [user-service](https://github.com/zainmustafa205/user-service) |
| **product-service** | Catalog CRUD, pagination/filtering, stock management | `8082` | [product-service](https://github.com/zainmustafa205/product-service) |
| **order-service** | Cart → order, price snapshotting, Feign orchestration | `8083` | [order-service](https://github.com/zainmustafa205/order-service) |
| **payment-service** | Simulated gateway, async processing, idempotency, ledger | `8084` | [payment-service](https://github.com/zainmustafa205/payment-service) |

---

## 🛠️ Tech Stack

- **Language / Framework:** Java 17, Spring Boot 3.5.15
- **Cloud:** Spring Cloud 2024.0.1 — Netflix Eureka, Spring Cloud Gateway (WebFlux), OpenFeign
- **Security:** Stateless JWT (JJWT 0.12.6), validated independently per service, Base64-decoded secret
- **Database:** Microsoft SQL Server — **database-per-service** (each service owns its own schema, no shared DB)
- **Persistence:** Spring Data JPA (Hibernate)
- **Other:** Lombok, `@Valid` request validation, `GlobalExceptionHandler` per service
- **Tooling:** VSCode, Maven, Postman, draw.io

---

## 🔑 Key Architectural Decisions

| Decision | Reasoning |
|---|---|
| **Database-per-service** | Each service owns its data independently — no shared schema, no cross-service DB coupling. Full details differ per service; see each repo's README. |
| **Stateless JWT validated per service (not just at the gateway)** | Every service independently verifies the token rather than trusting an upstream gateway header — defense in depth. `userId` is embedded as a custom claim at token issuance. |
| **Feign for synchronous inter-service calls, with compensating rollback** | Order placement reduces stock synchronously via Feign; if order creation fails downstream, a compensating call restores stock — a saga-style pattern without a message broker. |
| **Price snapshotting at order creation, not cart** | Cart prices can change; an order must lock in the price at the moment of purchase — the correct e-commerce business pattern. |
| **Frontend never sends payment amount directly** | `order-service` exposes `POST /v1/orders/{orderId}/pay` as the authoritative intermediary — it fetches the real order amount server-side before calling `payment-service`. |
| **Async, poll-based payment processing (`@Scheduled`)** | Real payment gateways never resolve instantly. `payment-service` returns `INITIATED` immediately and resolves the outcome moments later via a background processor — designed to be swapped for RabbitMQ/Kafka later with no change to processing logic. |
| **Idempotency key with a DB-level unique constraint** | Prevents duplicate payment processing under concurrent retries — the same pattern Stripe's `PaymentIntent` API uses. |
| **Deterministic test triggers in the simulated gateway** | An amount ending in `.13` forces a guaranteed payment failure — mirroring Stripe's test-card convention, making both success and failure paths reproducible on demand. |
| **`ServiceTokenProvider` for scheduled-context auth** | A `@Scheduled` job has no incoming HTTP request to source a JWT from — it self-issues a short-lived service token to authenticate its callback to `order-service`. |

---

## 🚀 Running the Full System End-to-End

Services **must** be started in this order — each depends on the one before it being registered with Eureka:

```
1. eureka-server     (8761)  →  ./mvnw.cmd spring-boot:run
2. api-gateway       (8080)  →  ./mvnw.cmd spring-boot:run
3. user-service      (8081)  →  ./mvnw.cmd spring-boot:run
4. product-service   (8082)  →  ./mvnw.cmd spring-boot:run
5. order-service     (8083)  →  ./mvnw.cmd spring-boot:run
6. payment-service   (8084)  →  ./mvnw.cmd spring-boot:run
```

Each service requires its own SQL Server database created beforehand (see each repo's README for the exact `CREATE DATABASE` statement and required environment variables — `DB_USERNAME`, `DB_PASSWORD`, `JWT_SECRET`).

> `JWT_SECRET` must be the **identical Base64-encoded value** across `user-service`, `product-service`, `order-service`, and `payment-service` — a mismatch causes silent auth failures across service boundaries.

Verify the system is healthy at `http://localhost:8761` — all six services should appear as `UP`.

---

## 🧭 Example User Journey

A full walkthrough of the system from a client's perspective, routed entirely through the API Gateway (`:8080`):

1. **Register** → `POST /api/users/v1/auth/register` — creates a user in `user-service`'s database
2. **Login** → `POST /api/users/v1/auth/login` — returns a JWT with `userId` embedded as a claim
3. **Browse catalog** → `GET /api/products/v1/products?page=0&size=10&category=electronics` — paginated, filterable product listing from `product-service`
4. **Add to cart** → cart operations in `order-service`, backed by a mutable `Cart` entity
5. **Place order** → `order-service` snapshots current prices, calls `product-service` via Feign to reduce stock, and creates an immutable `Order` in `PENDING` status (rolls back the stock reduction if order creation fails)
6. **Pay for the order** → `POST /api/orders/v1/orders/{orderId}/pay` — `order-service` fetches the authoritative amount itself and forwards it to `payment-service`, moving the order to `PAYMENT_PENDING`
7. **Payment resolves asynchronously** → `payment-service`'s background processor resolves the payment (success/failure, or deterministically fails on amounts ending in `.13`) and calls back into `order-service` with a self-issued service token
8. **Order status updates** → `CONFIRMED → SHIPPED → DELIVERED` (or `CANCELLED`, which triggers a compensating stock restore)

---

## 📄 License

This project is part of a personal portfolio and is available under the MIT License.

## 🔗 All Repositories

- [eureka-server](https://github.com/zainmustafa205/eureka-server)
- [api-gateway](https://github.com/zainmustafa205/api-gateway)
- [user-service](https://github.com/zainmustafa205/user-service)
- [product-service](https://github.com/zainmustafa205/product-service)
- [order-service](https://github.com/zainmustafa205/order-service)
- [payment-service](https://github.com/zainmustafa205/payment-service)
