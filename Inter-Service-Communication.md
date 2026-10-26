# Inter-Service Communication

## Synchronous calls (OpenFeign)

| # | Caller → callee | Endpoint | Purpose |
|---|---|---|---|
| 1 | booking → farmer | `GET /farmers/{id}`, `GET /plots/{id}` | Check the farmer and plot exist before booking |
| 2 | booking → mill | `PUT /slots/{id}/reserve` | Reserve capacity on the slot. **Protected by the Circuit Breaker.** |
| 3 | production → booking | `GET /bookings/{id}` | Check the batch belongs to a confirmed booking |
| 4 | farmer → booking | `GET /bookings?farmerId=` | Show bookings in progress on the dashboard |

Feign clients resolve services by name through Eureka (for example `ms-mill-service`), so no host or port is hard-coded.

## Fault tolerance

The call **booking → mill** is the one we protect, because it is the busiest during the harvest peak and a failure there would lose reservations.

| Setting | Value |
|---|---|
| Timeout | 2 s |
| Circuit Breaker | Opens when 50 % of the last 10 calls fail |
| Fallback | Save the booking as `EN_ATTENTE` and return **503** with the message *"Service des huileries indisponible, réessayez plus tard"* |

Other calls have a timeout and a simple fallback:

| Call | Behaviour when the callee is down |
|---|---|
| farmer → booking (dashboard) | Return 200 with the history only and a note that bookings are temporarily unavailable |
| production → booking | Return 503: the batch cannot be closed until booking answers |
| booking → farmer | Return 503: a booking cannot be created without a valid farmer |

## Asynchronous event (Kafka)

When a mill operator closes a batch, `production-service` publishes **`MillingCompleted`** on the topic `milling-completed`.

```json
{
  "eventId": "8f1c2e0a-5b7d-4e8a-9c21-7d4e5f6a8b90",
  "batchId": 412,
  "bookingId": 1093,
  "farmerId": 57,
  "millId": 3,
  "kg": 640,
  "liters": 112.5,
  "yieldPercent": 17.6,
  "acidity": 0.6,
  "completedAt": "2026-11-18T15:42:00Z"
}
```

| Consumer | What it does |
|---|---|
| `booking-service` | Sets the booking to `TERMINEE` |
| `farmer-service` | Adds kg, liters and yield to the farmer's history for the season |

Each consumer uses its own consumer group, so both receive every event. Consumers should ignore an `eventId` they have already processed, so a redelivered event does not count a harvest twice.
