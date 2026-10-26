# Observability

Every service exposes metrics through Spring Boot Actuator (`/actuator/prometheus`). Prometheus scrapes them and Grafana displays them. Requests carry a trace ID across services, so a single booking can be followed from the Gateway to the mill.

## Metrics we track

| Metric | Why it matters | Source |
|---|---|---|
| Bookings per day | Load during the harvest peak | booking |
| Slot occupancy rate per mill | Shows which mills are saturated | mill |
| Circuit Breaker state (closed / open / half-open) | Shows when the mill service is failing | booking (Resilience4j) |
| Bookings saved as `EN_ATTENTE` | How often the fallback is used | booking |
| Kg pressed per day | Mill throughput | production |
| Average oil yield (%) | Quality and season comparison | production |
| Latency of `POST /bookings` (p50, p95) | User-facing responsiveness | gateway, booking |
| Kafka consumer lag on `milling-completed` | Whether history and statuses are up to date | booking, farmer |

## Traces

The trace we watch most is the booking path:

`Gateway → booking → farmer → booking → mill → booking → Gateway`

It shows which hop is slow during peaks and confirms when the Circuit Breaker short-circuits the call to the mill.
