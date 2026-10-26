# Architecture

Clients only talk to the **API Gateway**. The Gateway routes requests to four business services, which find each other through **Eureka** and load their settings from the **Config Server**. Services call each other synchronously with **OpenFeign**, and the end of a pressing is broadcast asynchronously through **Kafka**.

```mermaid
flowchart TB
    C["Clients<br/>farmer · mill operator · admin"] --> GW["API Gateway<br/>/api/**"]

    subgraph infra [Infrastructure]
        EU["Eureka<br/>discovery-server"]
        CFG["Config Server"]
    end

    GW --> F["ms-farmer-service"]
    GW --> B["ms-booking-service"]
    GW --> M["ms-mill-service"]
    GW --> P["ms-production-service"]

    B -->|Feign| F
    F -->|Feign| B
    B ==>|"Feign + Circuit Breaker"| M
    P -->|Feign| B

    F --- FDB[("farmer_db")]
    B --- BDB[("booking_db")]
    M --- MDB[("mill_db")]
    P --- PDB[("production_db")]

    P -. "publishes MillingCompleted" .-> K{{"Kafka"}}
    K -. consumes .-> B
    K -. consumes .-> F
```

**Legend.** Solid arrows are synchronous HTTP calls. The thick arrow is the call protected by the Circuit Breaker. Dotted arrows are Kafka events. Every service also registers with Eureka and reads its configuration from the Config Server; those links are left out to keep the diagram readable.

## Design choices

| Choice | Why |
|---|---|
| **Database per service** | Each service owns its data; no service reads another's tables. |
| **Slot capacity lives in `mill-service`** | One owner for capacity means the decrement can be atomic, which prevents overbooking. |
| **booking orchestrates the reservation** | It validates the farmer and plot, then reserves the slot. That keeps the business flow in one place. |
| **Circuit Breaker on booking → mill** | It is the most critical call during harvest peaks. If mills are unreachable, bookings are kept as pending instead of being lost. |
| **Kafka for `MillingCompleted`** | Pressing is the end of the process. Booking status and farmer history can be updated later without slowing the mill operator down. |

## Booking status

```mermaid
stateDiagram-v2
    [*] --> EN_ATTENTE: mill-service unavailable (fallback)
    [*] --> CONFIRMEE: slot reserved
    EN_ATTENTE --> CONFIRMEE: slot reserved on retry
    CONFIRMEE --> TERMINEE: MillingCompleted received
    EN_ATTENTE --> ANNULEE: cancelled by farmer
    CONFIRMEE --> ANNULEE: cancelled by farmer
    TERMINEE --> [*]
    ANNULEE --> [*]
```
