# Zitouna

**Zitouna** (زيتونة, "olive tree") is a microservices platform that helps olive growers book milling slots at olive mills and track each batch from weighing to oil.

It is a team project for the **Software Architecture & Microservices** module at SESAME University.

## The problem in one paragraph

During the olive harvest (November to January), every grower in a region wants their olives pressed at the same time. Mills become overloaded and olives wait for days in sacks, which raises acidity and lowers oil quality. Weight, yield and quality are often recorded on paper. Zitouna lets farmers reserve a slot, follow their batch, and keep a record of every season.

## At a glance

| | |
|---|---|
| **Business services** | 4: farmer, mill, booking, production, each with its own PostgreSQL database |
| **Service discovery** | Eureka |
| **Entry point** | Spring Cloud Gateway |
| **Configuration** | Spring Cloud Config Server |
| **Sync calls** | OpenFeign, with a Resilience4j Circuit Breaker on booking → mill |
| **Async events** | Kafka: `MillingCompleted` |
| **Deployment** | Docker Compose, one command |
| **Observability** | Actuator, Prometheus, Grafana, distributed tracing |
| **Stack** | Java 21 · Spring Boot 4.1.1 · Spring Cloud 2025.1.3 |

## Wiki pages

1. [[Context and Requirements]]: who the platform is for, actors, user stories, non-functional requirements
2. [[Architecture]]: overall design and diagram
3. [[Microservices]]: one sheet per service (data, endpoints, dependencies)
4. [[Inter-Service Communication]]: OpenFeign calls, Circuit Breaker, Kafka event
5. [[Sequence Diagrams]]: the main scenario of each service, with its error case
6. [[Configuration and Deployment]]: ports, externalized properties, Docker Compose
7. [[Observability]]: metrics and traces we track
8. [[Team and Roadmap]]: who owns what, project phases

## Status

The project is in **Phase 1** (requirements and architecture). Implementation starts in Phase 2; see [[Team and Roadmap]].
