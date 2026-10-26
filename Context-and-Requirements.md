# Context and Requirements

## Context

Small olive growers bring their harvest to a nearby mill (*huilerie*) to have it pressed into oil. The harvest is concentrated between November and January, so mills are saturated and growers queue for days. Olives that wait too long ferment, their acidity rises, and the oil may lose its *extra virgin* grade (acidity ≤ 0.8 %).

Zitouna coordinates growers and mills: it shows free slots, takes reservations without overbooking, records what each batch produced, and keeps a history per farmer and per season.

## Actors

| Actor | What they do |
|---|---|
| **Farmer** | Registers plots, books milling slots, follows batches, checks history |
| **Mill operator** | Sets daily capacity and slots, records weighing and pressing results |
| **Administrator** | Manages accounts and the list of mills |

## User stories

1. As a **farmer**, I want to register my plots (number of trees, variety), so that I can estimate my harvest.
2. As a **farmer**, I want to see free slots at the mills, so that I can choose the earliest one.
3. As a **farmer**, I want to book a milling slot, so that I don't wait at the mill with my olives.
4. As a **mill operator**, I want to set my daily capacity, so that I am never overbooked.
5. As a **mill operator**, I want to record a batch's weight, liters and acidity, so that the farmer gets a reliable record.
6. As a **farmer**, I want to follow my booking's status until pressing is done, so that I know when to collect my oil.
7. As a **farmer**, I want a dashboard with my harvest history per season (kg, liters, yield), so that I can compare seasons.

## Non-functional requirements

| Requirement | Target |
|---|---|
| **Availability** | If `mill-service` is down, a booking does not fail abruptly: it is saved as `EN_ATTENTE` (pending) or the client gets a clear 503 message. |
| **Responsiveness** | A failed inter-service call answers in under 2 seconds, thanks to timeouts and the Circuit Breaker. |
| **Consistency** | A booking never exceeds a slot's capacity; the decrement is atomic inside `mill-service`. |
| **Decoupling** | The end of a pressing is propagated by a Kafka event; an outage of `farmer-service` does not block batch recording. |
| **Deployment** | The whole platform starts with `docker compose up`. |
