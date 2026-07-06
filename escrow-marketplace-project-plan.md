# Escrow-Based Freelancing Marketplace — Project Plan

A milestone-based freelancing platform where client funds are held in escrow and released only when work is approved. Built with Spring Boot, secured with Spring Security, and backed by Postgres, Redis, Kafka, RabbitMQ, and Razorpay.

---

## 1. Why this project

Most portfolio ticketing/e-commerce clones are overdone. This project is chosen because it forces genuine distributed-systems thinking — money held in an intermediate state, milestone-based release, disputes, and race conditions on approval — rather than plain CRUD with extra tech sprinkled on top.

---

## 2. Tech stack and what each piece is actually for

| Layer | Tech | Role |
|---|---|---|
| Frontend | React | Client SPA, talks to backend via REST + JWT |
| Backend | Spring Boot | REST API, orchestrates everything |
| Security | Spring Security + JWT | Auth, role-based access, ownership checks |
| Database | PostgreSQL | Source of truth — users, contracts, milestones, transactions |
| Cache / locks | Redis | Read caching + distributed locks on contract state transitions |
| Event log | Kafka | Immutable audit trail of every financial state change |
| Task queue | RabbitMQ | Background jobs — emails, invoices, delayed auto-approve |
| Payments | Razorpay (Route, sandbox) | Escrow-style hold and milestone-based release |
| Containerization | Docker / Docker Compose | Local dev parity + deployment |

---

## 3. Actors

- **Client** — posts projects, funds escrow, approves milestones
- **Freelancer** — applies, submits milestone work, gets paid
- **Admin** — resolves disputes

---

## 4. Contract state machine

This is the core design artifact of the whole project — every other feature hangs off this.

```
CREATED → FUNDED → IN_PROGRESS → MILESTONE_SUBMITTED → APPROVED → RELEASED
                                        │
                                        └──→ DISPUTED → (RELEASED | REFUNDED)
```

Rules to enforce in code (not just docs):
- Cannot submit a milestone on an unfunded contract
- Cannot release money on a `DISPUTED` contract without admin resolution
- Only the client who owns the contract can approve/dispute it
- Only the assigned freelancer can submit milestone work

---

## 5. End-to-end user journey

1. **Client posts a project** — budget, description, milestones. Stored in Postgres. `PROJECT_CREATED` event → Kafka.
2. **Freelancers apply** — listings served from Redis cache. Client picks one, contract is created.
3. **Client funds escrow** — full amount paid via Razorpay, held (not sent to freelancer). Contract → `FUNDED`. `PAYMENT_ESCROWED` event → Kafka (audit log).
4. **Freelancer submits a milestone** — triggers a RabbitMQ job to notify the client asynchronously.
5. **Client reviews**:
   - **Approve** → escrow releases that milestone's portion. `MILESTONE_RELEASED` event → Kafka.
   - **Reject** → freelancer revises, resubmits.
   - **Timeout** → RabbitMQ delayed message auto-approves after N days.
6. **Repeat per milestone** until contract completes.
7. **Dispute path** — contract freezes, goes to admin queue via RabbitMQ, every action logged to Kafka. Admin resolves: partial release, full refund, or full release.

---

## 6. High-level architecture

**Sync path:** React → Spring Boot (Security) → Postgres / Redis
**Async path:** Spring Boot → Kafka (audit events) + RabbitMQ (background jobs) → consumers
**External:** Spring Boot ↔ Razorpay (payment call out, webhook call back in)

*(See the two architecture diagrams shared earlier in this conversation for the visual version.)*

---

## 7. Build plan — layer by layer

Chosen over vertical slices because you're new to this stack: isolating one new technology per phase makes debugging tractable, and each phase becomes a reusable, self-contained skill.

### Phase 0 — Setup
- Install Java 17+, Maven/Gradle, Docker Desktop, Postman
- `docker-compose.yml` for local dev: Postgres, Redis, RabbitMQ, Kafka + Zookeeper
- Spring Initializr: Web, Security, Data JPA, Validation, PostgreSQL Driver, Redis, Kafka, AMQP

### Phase 1 — Core domain (no async yet)
- Entities: `User`, `Contract`, `Milestone`, `Transaction`
- Repositories, services, REST controllers: signup/login, create project, apply, accept freelancer
- Flyway/Liquibase migrations
- ✅ Checkpoint: CRUD works end-to-end in Postman, no security/queues yet

### Phase 2 — Spring Security
- JWT auth (register/login → token)
- Roles: `CLIENT`, `FREELANCER`, `ADMIN`
- `@PreAuthorize` ownership checks
- ✅ Checkpoint: unauthorized requests rejected, roles enforced correctly

### Phase 3 — Redis
- Cache project listings
- Distributed lock (Redisson or `SETNX` + TTL) on approve/dispute actions
- ✅ Checkpoint: fire two concurrent "approve" requests — only one succeeds

### Phase 4 — Razorpay (sandbox)
- Orders API integration for escrow funding
- Webhook endpoint with signature verification (not JWT)
- Wire up the full state machine from section 4
- ✅ Checkpoint: sandbox payment moves contract to `FUNDED`; webhook updates state correctly

### Phase 5 — Kafka
- Producer publishes at every state transition
- One consumer writes events into an `audit_log` table
- ✅ Checkpoint: reconstruct a contract's full history purely from the event log

### Phase 6 — RabbitMQ
- Producer for background jobs: emails, invoice generation
- `@RabbitListener` consumers
- Delayed queue for auto-approve-after-X-days
- ✅ Checkpoint: milestone submission triggers async notification without blocking the API response

### Phase 7 — Dockerize
- Multi-stage `Dockerfile` for the Spring Boot app
- Update `docker-compose.yml` to include the app itself
- ✅ Checkpoint: `docker-compose up` brings up the entire backend from a clean machine

### Phase 8 — Deploy backend
- Postgres → Neon, Redis → Upstash, RabbitMQ → CloudAMQP, Kafka → Upstash Kafka
- Backend → Render (or an Oracle Cloud Always Free VM running everything via Compose)
- Point Razorpay sandbox webhook at the live HTTPS URL

### Phase 9 — React frontend
- Auth pages, project listings, contract dashboard, milestone approval flow, Razorpay checkout widget
- Deploy to Netlify/Vercel, fix CORS against the backend URL

### Phase 10 — Polish for resume
- README with architecture diagrams, setup steps, demo video/GIF
- UptimeRobot pinger if using Render's free tier (prevents cold-start sleep)
- Clean, incremental commit history

---

## 8. Free deployment map

| Component | Free provider | Notes |
|---|---|---|
| Frontend | Netlify / Vercel | No card needed |
| Backend | Render (free web service) | Card needed for $1 verification (refunded); sleeps after 15 min idle |
| Postgres | Neon | No card, doesn't expire |
| Redis | Upstash | 500K commands/month free |
| RabbitMQ | CloudAMQP (Little Lemur) | 1M messages/month free |
| Kafka | Upstash Kafka | No card needed |
| Payments | Razorpay sandbox | Fully free, simulated cards/UPI |

Alternative: self-host the whole backend stack (Postgres, Redis, Kafka, RabbitMQ, app) via Docker Compose on a single **Oracle Cloud Always Free VM** — no cold starts, never expires, more RAM headroom than the multi-provider route.

---

## 9. Resume notes

- Lead with the **state machine** and the **escrow/dispute logic** when describing this project — that's the differentiator, not the tech list.
- Mention *why* each tech is there (Kafka = audit trail, RabbitMQ = background jobs, Redis = locks) rather than just naming them.
- Back up the live link with a short demo video/GIF in the README in case the free-tier instance is asleep or down when someone checks it.
