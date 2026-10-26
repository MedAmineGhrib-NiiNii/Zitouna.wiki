# Sequence Diagrams

Each team member documents the main scenario of their service. Solid arrows are requests, dashed arrows are responses, and the `alt` block shows the normal case and the error case.

## 1. View the dashboard (ms-farmer-service)

```mermaid
sequenceDiagram
    actor A as Farmer
    participant G as API Gateway
    participant E as Eureka
    participant F as ms-farmer-service
    participant B as ms-booking-service
    A->>G: GET /api/farmers/{id}/dashboard
    G->>E: resolve ms-farmer-service
    E-->>G: farmer instance
    G->>F: GET /farmers/{id}/dashboard
    F->>E: resolve ms-booking-service
    E-->>F: booking instance
    F->>B: GET /bookings?farmerId={id}
    alt booking available
        B-->>F: 200 bookings
        F-->>G: 200 history + bookings in progress
    else booking unavailable (timeout, fallback)
        F-->>G: 200 history only + "bookings temporarily unavailable"
    end
    G-->>A: dashboard
```

## 2. Reserve a slot at a mill (ms-mill-service)

```mermaid
sequenceDiagram
    actor A as Farmer
    participant G as API Gateway
    participant E as Eureka
    participant B as ms-booking-service
    participant M as ms-mill-service
    A->>G: GET /api/mills/{id}/slots?date=
    G->>M: GET /mills/{id}/slots?date=
    M-->>G: 200 slots and remaining capacity
    G-->>A: available slots
    A->>G: POST /api/bookings (slotId, kg)
    G->>B: POST /bookings
    B->>E: resolve ms-mill-service
    E-->>B: mill instance
    B->>M: PUT /slots/{id}/reserve (kg)
    alt enough capacity
        M-->>B: 200 slot reserved
        B-->>G: 201 booking CONFIRMEE
        G-->>A: 201 confirmed
    else slot full
        M-->>B: 409 not enough capacity
        B-->>G: 409 "Slot full, choose another one"
        G-->>A: 409 clear message
    end
```

## 3. Book a milling (ms-booking-service)

```mermaid
sequenceDiagram
    actor A as Farmer
    participant G as API Gateway
    participant E as Eureka
    participant B as ms-booking-service
    participant F as ms-farmer-service
    participant M as ms-mill-service
    A->>G: POST /api/bookings (farmerId, plotId, slotId, kg)
    G->>E: resolve ms-booking-service
    E-->>G: booking instance
    G->>B: POST /bookings
    B->>F: GET /farmers/{id}, GET /plots/{id}
    F-->>B: 200 farmer and plot valid
    B->>M: PUT /slots/{id}/reserve (Circuit Breaker, 2 s timeout)
    alt mill answers
        M-->>B: 200 slot reserved
        B-->>G: 201 booking CONFIRMEE
        G-->>A: 201 confirmed
    else mill down or timeout (fallback)
        B->>B: save booking as EN_ATTENTE
        B-->>G: 503 "Mill service unavailable, try again later"
        G-->>A: 503 booking pending
    end
```

## 4. Close a pressed batch (ms-production-service)

```mermaid
sequenceDiagram
    actor H as Mill operator
    participant G as API Gateway
    participant E as Eureka
    participant P as ms-production-service
    participant B as ms-booking-service
    participant K as Kafka
    participant F as ms-farmer-service
    H->>G: PUT /api/batches/{id}/complete (liters, acidity)
    G->>P: PUT /batches/{id}/complete
    P->>E: resolve ms-booking-service
    E-->>P: booking instance
    P->>B: GET /bookings/{bookingId}
    alt booking CONFIRMEE
        B-->>P: 200 booking
        P->>P: compute yield, save batch
        P-)K: publish MillingCompleted
        P-->>G: 200 batch closed
        G-->>H: 200 batch closed
        K-)B: MillingCompleted → status TERMINEE
        K-)F: MillingCompleted → history updated
    else booking unavailable
        P-->>G: 503 "Cannot close the batch right now, try again"
        G-->>H: 503 clear message
    end
```
