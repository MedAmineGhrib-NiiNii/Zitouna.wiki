# Microservices

Zitouna has four business services. Each one has a single responsibility and its own PostgreSQL database.

| Service | Responsibility | Database | Owner |
|---|---|---|---|
| `ms-farmer-service` | Farmers, plots and harvest history | `farmer_db` | Mariem Ben Haj Aamar |
| `ms-mill-service` | Mills, capacity and time slots | `mill_db` | Eya Bougeurra |
| `ms-booking-service` | Milling reservations and their status | `booking_db` | Amine Hassanoui |
| `ms-production-service` | Weighing, pressing and oil quality | `production_db` | Med Amine Ghrib |

---

## ms-farmer-service

Manages farmers, their plots and their harvest history.

**Data:** `Farmer`, `Plot` (location, number of trees, variety), `HarvestHistory` (kg and liters per season)

| Method | Path | Description |
|---|---|---|
| `POST` | `/farmers` | Register a farmer |
| `GET` | `/farmers/{id}` | Get a farmer |
| `POST` | `/farmers/{id}/plots` | Add a plot |
| `GET` | `/farmers/{id}/history` | Harvest history per season |
| `GET` | `/farmers/{id}/dashboard` | History plus bookings in progress |

**Calls:** Feign → booking (bookings in progress, for the dashboard). **Consumes:** `MillingCompleted`.

---

## ms-mill-service

Manages mills, their daily capacity and their slots.

**Data:** `Mill`, `Slot` (date, capacity in kg, remaining kg)

| Method | Path | Description |
|---|---|---|
| `GET` | `/mills` | List mills |
| `GET` | `/mills/{id}/slots?date=` | Slots and remaining capacity for a day |
| `PUT` | `/slots/{id}/reserve` | Reserve kg on a slot (atomic decrement) |
| `PUT` | `/slots/{id}/release` | Release kg when a booking is cancelled |

**Calls:** none. It is called by booking.

---

## ms-booking-service

Books a milling slot and follows its status (`EN_ATTENTE` → `CONFIRMEE` → `TERMINEE`, or `ANNULEE`).

**Data:** `Booking` (farmer, slot, estimated kg, status)

| Method | Path | Description |
|---|---|---|
| `POST` | `/bookings` | Create a booking |
| `GET` | `/bookings/{id}` | Get a booking |
| `GET` | `/bookings?farmerId=` | A farmer's bookings |
| `DELETE` | `/bookings/{id}` | Cancel a booking |

**Calls:** Feign → farmer (validate farmer and plot), Feign → mill (reserve slot, behind the Circuit Breaker). **Consumes:** `MillingCompleted`.

---

## ms-production-service

Records weighing, pressing and oil quality for each batch.

**Data:** `Batch` (actual kg, liters, yield %, acidity)

| Method | Path | Description |
|---|---|---|
| `POST` | `/batches` | Open a batch at weighing |
| `PUT` | `/batches/{id}/complete` | Close a batch with liters and acidity |
| `GET` | `/batches/{id}` | Get a batch |
| `GET` | `/batches?farmerId=` | A farmer's batches |

**Calls:** Feign → booking (check the booking is confirmed). **Publishes:** `MillingCompleted`.
