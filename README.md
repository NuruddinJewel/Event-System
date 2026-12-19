# EventHive

**EventHive** is a PostgreSQL-backed event booking database system designed to manage users, scheduled events, and ticket bookings. Event timestamps follow the Dhaka timezone (`UTC+06:00`), and ticket prices and booking totals are recorded in Bangladeshi Taka (`BDT`).

## Table Relationships

- **`users` (1) ──< (N) `events` (`organizer_id` -> `users.id`):** Forward `1:N` / Reverse `N:1` — A user can organize zero or more events. Each event has one organizer and references `users` via `organizer_id`.
- **`users` (1) ──< (N) `bookings` (`attendee_id` -> `users.id`):** Forward `1:N` / Reverse `N:1` — A user can make zero or more bookings as an attendee. Each booking belongs to one user and references `users` via `attendee_id`.
- **`events` (1) ──< (N) `bookings` (`event_id` -> `events.id`):** Forward `1:N` / Reverse `N:1` — An event can receive zero or more bookings, including `confirmed` and `cancelled` records. Each booking is for one event and references `events` via `event_id`.
- **`users` (M) >──< (N) `events` via `bookings` (`attendee_id` & `event_id`):** Attendance is `M:N` — A user can attend many events, and an event can have many attendees through `bookings` (using the last two relationships above). The organizer relationship (`organizer_id`) is separate.

### ERD Summary

- **`users` (`id` PK):** Stores user accounts acting as event organizers and/or attendees.
- **`events` (`id` PK, `organizer_id` FK -> `users.id`):** Stores event details and links each event to one organizer (`1:N` / `N:1`).
- **`bookings` (`id` PK, `event_id` FK -> `events.id`, `attendee_id` FK -> `users.id`):** Stores booking records and bridges `users` and `events` for `M:N` attendance (`1:N` / `N:1` from each parent).

### Schema Overview

- **`users`**: Stores user accounts (`id`, `name`, `email`, `role`) acting as event organizers and/or attendees.
- **`events`**: Stores event details (`id`, `title`, `category`, `date`, `location`, `total_seats`, `available_seats`, `price`, `organizer_id`).
- **`bookings`**: Stores booking records (`id`, `event_id`, `attendee_id`, `tickets_booked`, `total_price`, `status`).