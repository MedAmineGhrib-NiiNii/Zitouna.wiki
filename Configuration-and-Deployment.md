# Configuration and Deployment

> The ports and property values below are the **planned** setup from Phase 1. Update this page if they change during implementation.

## Components and ports

| Component | Port | Notes |
|---|---|---|
| `discovery-server` (Eureka) | 8761 | Dashboard at `http://localhost:8761` |
| `config-server` | 8888 | Serves the configuration of every service |
| `api-gateway` | 8080 | Single public entry point |
| `ms-farmer-service` | 8081 | Database `farmer_db` |
| `ms-mill-service` | 8082 | Database `mill_db` |
| `ms-booking-service` | 8083 | Database `booking_db` |
| `ms-production-service` | 8084 | Database `production_db` |
| Kafka | 9092 | Topic `milling-completed` |
| Prometheus | 9090 | Scrapes `/actuator/prometheus` |
| Grafana | 3000 | Dashboards |

## Gateway routes

| Public route | Target service |
|---|---|
| `/api/farmers/**`, `/api/plots/**` | `ms-farmer-service` |
| `/api/mills/**`, `/api/slots/**` | `ms-mill-service` |
| `/api/bookings/**` | `ms-booking-service` |
| `/api/batches/**` | `ms-production-service` |

Targets use the `lb://<service-name>` scheme, so the Gateway resolves instances through Eureka.

## Externalized properties (Config Server)

| Property | Example value | Used by |
|---|---|---|
| Feign connect and read timeouts | 2000 ms | booking, production, farmer |
| Circuit Breaker failure threshold | 50 % | booking |
| Circuit Breaker sliding window | 10 calls | booking |
| Time the breaker stays open | 10 s | booking |
| Milling price per kg | 0.25 TND | production |
| Minimum booking quantity | 100 kg | booking |
| Extra virgin acidity limit | 0.8 % | production |
| Database URLs and credentials | per service | all |

Example for `ms-booking-service.yml` in the config repository:

```yaml
spring:
  cloud:
    openfeign:
      circuitbreaker:
        enabled: true
      client:
        config:
          ms-mill-service:
            connect-timeout: 2000
            read-timeout: 2000

resilience4j:
  circuitbreaker:
    instances:
      millService:
        sliding-window-size: 10
        failure-rate-threshold: 50
        wait-duration-in-open-state: 10s

zitouna:
  booking:
    min-quantity-kg: 100
```

## Running locally

Prerequisites: Docker and Docker Compose, Java 21 and Maven for building.

```bash
# build every service
mvn clean package -DskipTests

# start the whole platform
docker compose up -d

# check that everything registered
open http://localhost:8761
```

Start order is handled by Compose health checks: databases and Kafka first, then the Config Server, then Eureka, then the business services and the Gateway.
