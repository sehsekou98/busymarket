# BusyMarket

![CI](https://github.com/sehsekou98/busymarket/actions/workflows/ci.yml/badge.svg)

An event-driven marketplace backend: orders, stock and notifications,
handled without blocking. Built with Spring Boot microservices that
communicate through Kafka, plus an AI assistant service.

> Status: in development. See the roadmap below.

## Architecture

```mermaid
flowchart LR
    Client([Client]) -->|"POST /orders"| Order[Order Service]
    Order -->|"order.created"| Kafka{{Kafka}}
    Kafka -->|"order.created"| Inventory[Inventory Service]
    Inventory -->|"reserved or rejected"| Kafka
    Kafka -->|"result"| Order
    Kafka -->|"result"| Notification[Notification Service]
    Client -->|"chat"| Assistant[Assistant Service]
    Assistant -->|"tool call"| Order
    Assistant -.->|"prompts"| LLM([External LLM API])
    Order --- OrdersDB[(Orders DB)]
    Inventory --- StockDB[(Stock DB)]
```

## Services

| Service | Responsibility | Port |
|---|---|---|
| order-service | Creates orders and tracks their status | 8081 |
| inventory-service | Reserves stock for incoming orders | 8082 |
| notification-service | Sends messages when an order is decided | 8083 |
| assistant-service | AI chat over order data (Spring AI) | 8084 |

Each service owns its own database. Services never read each other's tables;
they communicate only through Kafka events and REST calls.

## Tech stack

Java 21, Spring Boot, Maven (multi-module), Apache Kafka, PostgreSQL, Flyway,
Spring AI, Docker Compose, JUnit, Testcontainers, GitHub Actions.

## Roadmap

- [x] Repository, README and CI
- [ ] Order service
- [ ] Kafka infrastructure with Docker Compose
- [ ] Inventory service
- [ ] Order status updates from inventory results
- [ ] Notification service
- [ ] Reliability: idempotent consumers, retries, dead-letter topics
- [ ] Integration tests with Testcontainers
- [ ] Assistant service with Spring AI
- [ ] API documentation and observability

## Getting started

Instructions will be added with the first running service.

## License

MIT
