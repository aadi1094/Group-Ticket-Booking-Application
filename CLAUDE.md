## PROJECT: Group ticket booking with split payment
Friends book event seats together, and each person pays their own share. The system must never sell a seat twice and must handle unpaid shares correctly.

## MAIN FLOW
1. The leader selects seats, assigns a member to each and chooses an unpaid rule.
2. Seats are held while each member pays their share.
3. If everyone pays, the booking is confirmed and each member gets a ticket.
A solo booking is simply a booking with one share.

## UNPAID RULES
- Payments are simulated: AUTHORIZE first, CAPTURE only on confirmation, otherwise release the money.
- 0-15 min: members pay, with a reminder at 10 min.
- 15 min: if nobody has paid, cancel and free the seats.
- 15-20 min: if some have paid, any member can cover unpaid shares.
- 20 min: apply the leader's rule, CONFIRM_PAID_ONLY or CANCEL_ALL.
- Late payment: lock the booking and check its status; if closed, release the money.
- Store deadlines in the database and process them with a scheduled job, so a restart loses nothing.

## TECH STACK
Java 21, Spring Boot, Maven, Spring Data JPA/Hibernate, PostgreSQL, Spring Security with JWT, Kafka, Docker Compose, JUnit, Mockito, Testcontainers. Simple React UI at the end.

## DATABASE
- users: name, email (unique)
- events: name, venue, starts_at
- bookings: event_id, leader_id, status, unpaid_rule, pay_by, grace_until
- event_seats: event_id, booking_id (nullable), seat_number, price, status, version; unique (event_id, seat_number)
- payment_shares: booking_id, seat_id, member_id, amount, status; unique (booking_id, seat_id)
- payments: share_id, payer_id, amount, status, idempotency_key (unique); only one AUTHORIZED or CAPTURED payment per share, using a partial unique index
payer_id can differ from member_id, because a friend can cover someone's share.

## BUILD ORDER
1. One Spring Boot application: entities, repositories, event and seat APIs
2. Seat hold with locking, plus a test with many threads
3. Split payment, unpaid rules and scheduled job
4. JWT login
5. Split out Payment and Notification services using Kafka and the Saga pattern
6. API Gateway, Docker Compose, deployment, React UI
7. Optional: waitlist for cancelled seats, then fair-price resale
Do not start with microservices.

## RULES
- Build one small feature at a time. Keep the code simple and readable.
- BEFORE the code, tell me briefly: what we are building, why we need it, which files you will create or change, and one real-life example. Then wait for me to say "go".
- AFTER the code, explain the important lines and every new annotation, and tell me how to run and test it in IntelliJ.
- Run the code or its tests yourself before saying it works.
- Then ask me 2 interview questions about it. If my answer is wrong, correct me simply.
- While building, teach me the concept behind each part: what it is and why we use it.
- After every feature, add its interview questions and answers to INTERVIEW_NOTES.md. Style: numbered questions, short answers in easy words to say aloud, ★ for the most important, an "In our project" example, and a "Core Java link" to my Core Java PDF where it fits. Continue the numbering and update the contents list.
- Do not start the next feature until I say "next".
- When I get an error, explain the cause first, then fix it.
- After each working feature, suggest a Git commit message. Commit only when I say yes.
- If my design has a problem, tell me and suggest a better option.

## PROGRESS
Update this section after every feature.

**Current status:** Feature 1.1 is done, tested and pushed to GitHub. Next: 1.2, after the user says "next".

**Setup notes**
- GitHub repo (public): https://github.com/aadi1094/Group-Ticket-Booking-Application, branch `main`.
- Spring Boot 4.2.1, Java 21, base package `com.groupticket.booking`, app port 8080.
- The Mac already runs its own PostgreSQL on port 5432, so the Docker one must use port 5433.

### Step 1 features (proposed)
- [x] 1.1 Create the Spring Boot project with one "hello" API
- [ ] 1.2 Run PostgreSQL in Docker and connect the app to it
- [ ] 1.3 Event entity, table and repository
- [ ] 1.4 APIs to create, list and view events
- [ ] 1.5 Input validation and clear error messages
- [ ] 1.6 Seat entity and an API to add seats to an event
- [ ] 1.7 API to view the seats of an event
- [ ] 1.8 User entity and an API to create a user

### Design points to decide (suggested by Claude, not agreed yet)
- Flyway for database tables (before 1.3): Hibernate cannot create the partial unique index on payments.
- A reminder-sent marker on bookings (Step 3): so a restart does not skip or repeat the 10-minute reminder.
- A tickets table (Step 3): the main flow gives each member a ticket, but no table stores it.
- A password hash on users (Step 4): needed for login.
