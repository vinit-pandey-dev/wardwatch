# Phase 2: System Design

Project: WardWatch
Author: Vinit
Status: Draft v1 (Spring Boot 3.x, Java 21, MySQL 8, React)

---

## 1. High-level architecture

```mermaid
flowchart LR
    U["Users: citizen, officer, worker, mayor, public<br/>React app, English + Hindi"] -->|HTTPS| LB["Reverse proxy / load balancer<br/>TLS, routing (Nginx locally, Railway edge in cloud)"]
    LB --> A1["Spring Boot instance 1<br/>(stateless)"]
    LB --> A2["Spring Boot instance 2<br/>(stateless)"]
    A1 --> DB[("MySQL<br/>core data, source of truth")]
    A2 --> DB
    A1 --> R[("Redis<br/>cache + rate limits")]
    A2 --> R
    A1 --> MQ{{"RabbitMQ<br/>notification events"}}
    A2 --> MQ
    MQ --> W["Notification consumer<br/>(same app, separate listener)"]
    W --> EM["Email provider"]
    A1 --> IMG["Cloudinary<br/>photo storage + CDN"]
    A2 --> IMG
    A1 --> AI["AI services: Pinecone (vectors),<br/>Gemini/Claude API (Phase 6)"]
    SCH["Scheduler: overdue check every 5 min"] --> DB
    SCH --> MQ
```

Reading the diagram:
- The browser only talks to the proxy. The proxy spreads requests across app instances.
- App instances keep no local state, so any instance can serve any request.
- MySQL is the single source of truth. Redis, RabbitMQ and Pinecone are helpers, and the system must still work (slower) if Redis is down.
- Photos never touch MySQL. Only their URLs do.

### Sequence: filing a complaint

```mermaid
sequenceDiagram
    participant C as Citizen (React)
    participant API as Spring Boot API
    participant ST as Cloudinary
    participant DB as MySQL
    participant MQ as RabbitMQ
    C->>C: Resize photo to ~300 KB, read GPS
    C->>API: POST /api/v1/complaints (JWT, Idempotency-Key, photo, fields)
    API->>API: Validate input, check daily limit, check ward vs GPS
    API->>ST: Upload photo
    ST-->>API: Photo URL
    API->>DB: One transaction: save complaint, photo row, history row, outbox event
    API-->>C: 201 Created + complaint public ID
    MQ-->>API: Outbox publisher sends "complaint.created" event (async)
```

## 2. Monolith, modular monolith or microservices?

| Option | Good | Bad | Verdict |
|---|---|---|---|
| Plain monolith | Fast to build | Becomes tangled, hard to split | No |
| **Modular monolith** | One deployable, one database, clear module boundaries, easy to split later | Needs discipline to keep boundaries | **Yes** |
| Microservices | Independent scaling and deploys | Network failures, distributed transactions, DevOps cost. Needs a team | No. 10 RPS does not justify it |

### Modules (Java packages)

```
com.wardwatch
  auth/          login, refresh tokens, email verification, JWT
  user/          profiles, ward change rules
  ward/          wards, categories, deadlines (reference data)
  complaint/     complaint, lifecycle state machine, assignment, history
  media/         ImageStorageService (Cloudinary implementation)
  notification/  events, outbox, email sending
  escalation/    scheduled overdue checks, escalation levels
  dashboard/     public, ward and mayor read models
  ai/            categorize, duplicates, chatbot (Phase 6)
  common/        error format, base classes, security utilities
  config/        Spring configuration
```

Boundary rules:
1. A module talks to another module only through its public service interface (or an event). It never calls another module's repository.
2. Each module owns its tables. Other modules do not write to them.
3. Cross-module reactions use events. For example, `ComplaintStatusChanged` is published by `complaint` and consumed by `notification`.
4. An ArchUnit test in Phase 8 checks these rules so they do not rot.

```mermaid
flowchart TB
    subgraph APP["WardWatch: one deployable"]
        AUTH[auth] --> USER[user]
        COMPLAINT[complaint] --> WARD[ward]
        COMPLAINT --> MEDIA[media]
        COMPLAINT -. event .-> NOTIF[notification]
        ESC[escalation] --> COMPLAINT
        ESC -. event .-> NOTIF
        DASH[dashboard] --> COMPLAINT
        AI[ai] --> COMPLAINT
        USER --> WARD
    end
```

### How it splits later

| Order | Module to extract | Why first | What changes |
|---|---|---|---|
| 1 | notification | Already event-driven, no shared tables | Becomes its own consumer app reading the same queue |
| 2 | ai | Slow, costly, different scaling | HTTP or queue call replaces the in-process call |
| 3 | dashboard (read side) | Heavy reads | Reads from a replica or its own read store, fed by events |
| Last | complaint core | Hardest, owns the main data | Only if team size or load demands it |

## 3. Database design

### 3.1 Which database for what

| Data | Store | Reason |
|---|---|---|
| Users, wards, complaints, history, tokens | **MySQL** | Relational, needs transactions and constraints. About 120 MB per year |
| Photos | **Cloudinary** (URL in MySQL) | Large binary data does not belong in the database |
| Complaint embeddings (Phase 6) | **Pinecone** | Vector similarity search is its real purpose. Justified only in Phase 6 |
| Cache and rate-limit counters | **Redis** | Fast, expires automatically |
| MongoDB | **Not used** | No document-shaped data. Adding it would only add a second database to maintain |

### 3.2 Location handling
- Store `latitude` and `longitude` as `DECIMAL(9,6)`.
- Duplicate search (Phase 5): filter with a small bounding box on indexed lat/lng, then check exact distance (50 m) in Java or with `ST_Distance_Sphere`.
- Upgrade path: a MySQL `POINT` column with a spatial index.
- Ward detection: each ward has a bounding box (min/max lat/lng) for the MVP. Later, store a GeoJSON polygon and test the point inside it with the JTS library.

### 3.3 Public ID
Complaints have a numeric internal `id` and a random `public_id` such as `WW-7K3F9Q`. Public APIs use only `public_id`. Sequential IDs let anyone guess `WW-1001`, `WW-1002` and scrape the whole system (an IDOR leak).

### 3.4 ER diagram

```mermaid
erDiagram
    WARDS ||--o{ USERS : "has residents"
    WARDS ||--o{ COMPLAINTS : "contains"
    USERS ||--o{ COMPLAINTS : "files as citizen"
    USERS ||--o{ COMPLAINTS : "assigned as worker"
    CATEGORIES ||--o{ COMPLAINTS : "classifies"
    COMPLAINTS ||--o{ COMPLAINT_PHOTOS : "has"
    COMPLAINTS ||--o{ STATUS_HISTORY : "logs"
    COMPLAINTS ||--o{ ESCALATION_LOG : "logs"
    COMPLAINTS ||--o| COMPLAINTS : "duplicate of"
    COMPLAINTS ||--o{ OUTBOX_EVENTS : "emits"
    USERS ||--o{ REFRESH_TOKENS : "owns"
    USERS ||--o{ VERIFICATION_TOKENS : "owns"
    USERS ||--o{ WARD_CHANGE_LOG : "changes ward"

    WARDS {
        bigint id PK
        varchar code UK
        varchar name_en
        varchar name_hi
        decimal min_lat
        decimal max_lat
        decimal min_lng
        decimal max_lng
    }
    USERS {
        bigint id PK
        varchar email UK
        varchar phone UK
        varchar password_hash
        varchar full_name
        varchar role
        bigint ward_id FK
        boolean email_verified
        datetime ward_changed_at
        boolean active
        datetime created_at
    }
    CATEGORIES {
        bigint id PK
        varchar code UK
        varchar name_en
        varchar name_hi
        int resolution_hours
        boolean active
    }
    COMPLAINTS {
        bigint id PK
        varchar public_id UK
        bigint citizen_id FK
        bigint ward_id FK
        bigint category_id FK
        varchar description
        decimal latitude
        decimal longitude
        boolean gps_mismatch
        varchar status
        tinyint escalation_level
        bigint assigned_worker_id FK
        datetime assign_due_at
        datetime assigned_at
        datetime resolve_due_at
        datetime resolved_at
        bigint duplicate_of_id FK
        varchar idempotency_key
        int version
        datetime created_at
        datetime updated_at
    }
    COMPLAINT_PHOTOS {
        bigint id PK
        bigint complaint_id FK
        varchar kind
        varchar url
        varchar thumbnail_url
        varchar storage_ref
        bigint uploaded_by FK
        datetime created_at
    }
    STATUS_HISTORY {
        bigint id PK
        bigint complaint_id FK
        varchar from_status
        varchar to_status
        bigint changed_by FK
        varchar note
        datetime created_at
    }
    ESCALATION_LOG {
        bigint id PK
        bigint complaint_id FK
        tinyint from_level
        tinyint to_level
        datetime created_at
    }
    REFRESH_TOKENS {
        bigint id PK
        bigint user_id FK
        varchar token_hash UK
        datetime expires_at
        boolean revoked
        datetime created_at
    }
    VERIFICATION_TOKENS {
        bigint id PK
        bigint user_id FK
        varchar token_hash UK
        varchar purpose
        datetime expires_at
        datetime used_at
    }
    WARD_CHANGE_LOG {
        bigint id PK
        bigint user_id FK
        bigint from_ward_id FK
        bigint to_ward_id FK
        datetime changed_at
    }
    OUTBOX_EVENTS {
        bigint id PK
        varchar event_type
        varchar aggregate_id
        json payload
        varchar status
        datetime created_at
        datetime published_at
    }
```

Design notes:
- `status` and `kind` are stored as strings (Java enums with `@Enumerated(EnumType.STRING)`). Never use ordinal numbers, because reordering an enum silently corrupts data.
- `resolution_hours` lives in `categories`, so deadlines change without redeploying.
- `version` enables optimistic locking, so two officers assigning the same complaint at once do not overwrite each other.
- `escalation_level` is separate from `status`.
- `outbox_events` is the transactional outbox (see section 5.7).
- Refresh tokens are stored as hashes, never as raw tokens.
- Citizen name and phone are never copied into public read models.

### 3.5 Indexes (each one answers a specific query)

| Table | Index | Query it serves |
|---|---|---|
| complaints | `UNIQUE (public_id)` | Public status lookup |
| complaints | `(ward_id, status, created_at DESC)` | Officer and ward dashboard list |
| complaints | `(citizen_id, created_at DESC)` | "My complaints" |
| complaints | `(assigned_worker_id, status)` | Worker task list |
| complaints | `(status, resolve_due_at)` | Overdue job (resolution deadline) |
| complaints | `(status, assign_due_at)` | Overdue job (not assigned in 24h) |
| complaints | `(category_id, latitude, longitude)` | Duplicate search (bounding box) |
| complaints | `UNIQUE (citizen_id, idempotency_key)` | Safe retries |
| status_history | `(complaint_id, created_at)` | Timeline view |
| users | `UNIQUE (email)`, `UNIQUE (phone)` | Login, one profile per person |
| users | `(ward_id, role)` | Find a ward's officer and workers |
| refresh_tokens | `UNIQUE (token_hash)`, `(user_id)` | Refresh and revoke |
| outbox_events | `(status, created_at)` | Publisher picks pending events |

Rule: do not add an index "just in case". Each index slows writes. In Phase 5 we run `EXPLAIN` before and after.

### 3.6 Migrations
Flyway, plain SQL files in `src/main/resources/db/migration`:
```
V1__create_reference_tables.sql   (wards, categories)
V2__create_users_and_tokens.sql
V3__create_complaints.sql
V4__create_history_and_escalation.sql
V5__create_outbox.sql
V6__seed_wards_and_categories.sql
```
Never edit a migration that has run. Add a new one.

## 4. API design

### 4.1 Conventions
- Base path `/api/v1`. Version in the URL, because it is simple and visible. A breaking change becomes `/api/v2`.
- JSON, plural nouns, English paths.
- Auth: `Authorization: Bearer <access token>`. Access token 15 minutes, refresh token 7 days (rotated on use).
- Status transitions are POST "action" endpoints (`/assign`, `/resolve`). This is a practical choice, because transitions carry rules and extra data.
- `Idempotency-Key` header on `POST /complaints`.
- `Accept-Language` or a `lang` parameter chooses Hindi or English for category and ward names. Error messages use codes.

### 4.2 Endpoints

| Area | Method and path | Who | Notes |
|---|---|---|---|
| Auth | `POST /auth/register` | Public | Email, password, name, phone, ward |
| | `POST /auth/verify-email` | Public | Token from email link |
| | `POST /auth/login` | Public | Returns access and refresh token |
| | `POST /auth/refresh` | Public | Rotates refresh token |
| | `POST /auth/logout` | Logged in | Revokes refresh token |
| User | `GET /users/me` | Logged in | |
| | `PATCH /users/me/ward` | Citizen | Once per 90 days |
| Reference | `GET /wards`, `GET /categories` | Public | Cached for 1 hour |
| Complaints | `POST /complaints` | Citizen | Multipart: photo + fields |
| | `GET /complaints/mine` | Citizen | Paginated |
| | `GET /complaints/{publicId}` | Role-aware | Citizen (own), officer (ward), worker (assigned), admin |
| | `POST /complaints/{id}/assign` | Officer, Admin | Body: worker id |
| | `POST /complaints/{id}/reject` | Officer, Admin | Reason required |
| | `POST /complaints/{id}/duplicate` | Officer, Admin | Body: main complaint id |
| | `POST /complaints/{id}/start` | Assigned worker | |
| | `POST /complaints/{id}/resolve` | Assigned worker | Multipart: after photo + note |
| | `POST /complaints/{id}/reopen` | Filing citizen | Within 7 days, new photo |
| Worker | `GET /worker/tasks` | Worker | Paginated, filter by status |
| Ward | `GET /wards/{wardId}/complaints` | Ward members | Filters: status, category, date, overdue |
| | `GET /wards/{wardId}/dashboard` | Ward members | Cached 1 minute |
| Public | `GET /public/complaints/{publicId}/status` | Public | Limited info, rate limited |
| | `GET /public/city/summary` | Public | Cached 2 minutes |
| | `GET /public/overdue` | Public | Paginated, limited info |
| | `GET /public/map?minLat=..&maxLat=..&minLng=..&maxLng=..` | Public | Only the visible map area |
| Mayor | `GET /mayor/overview` | Mayor | Read-only |
| Ops | `GET /actuator/health` | Public | Health check |

Authorization happens on two levels:
1. **Role check:** is this user an OFFICER?
2. **Resource check:** is this complaint in this officer's ward? A Ward 3 user calling a Ward 7 resource gets 403 (this stops IDOR).

### 4.3 Pagination
- Request: `?page=0&size=20&sort=createdAt,desc`. Default size 20, maximum 50.
- Response envelope:
```json
{
  "content": [ ],
  "page": 0,
  "size": 20,
  "totalElements": 137,
  "totalPages": 7
}
```
- Offset pagination is simple and enough for hundreds of rows. For the public feed at large scale, move to keyset (cursor) pagination, which stays fast on deep pages.

### 4.4 Error format (one shape everywhere)
```json
{
  "timestamp": "2026-12-08T10:15:30Z",
  "status": 409,
  "code": "INVALID_STATUS_TRANSITION",
  "message": "Cannot move complaint from SUBMITTED to RESOLVED",
  "path": "/api/v1/complaints/WW-7K3F9Q/resolve",
  "traceId": "a1b2c3d4",
  "fieldErrors": [
    { "field": "description", "code": "SIZE", "message": "must be at most 500 characters" }
  ]
}
```
The React app maps `code` to a Hindi or English sentence. `message` is for developers. `traceId` appears in the logs, so one error can be traced.

| HTTP status | When |
|---|---|
| 400 | Validation failed |
| 401 | Missing or expired token |
| 403 | Wrong role or wrong ward |
| 404 | Not found (also used instead of 403 when we must not reveal existence) |
| 409 | Invalid transition, or version conflict |
| 413 / 415 | Photo too large / wrong type |
| 429 | Rate limit exceeded |

## 5. Design principles applied to this project

### 5.1 Separation of concerns
`Controller` handles HTTP only. `Service` holds business rules and transactions. `Repository` talks to the database. DTOs cross the API boundary, and entities never leave the service layer. Why: you can change the JSON without touching the database, and you never leak fields such as `password_hash`.

### 5.2 SOLID with examples from this project
| Principle | Example here |
|---|---|
| Single responsibility | `ComplaintService` does lifecycle rules. It does not send emails or upload files |
| Open/closed | New transition rules are added to a transition table, not by editing `if/else` chains |
| Liskov | Any `ImageStorageService` implementation (Cloudinary, local disk in tests) behaves the same |
| Interface segregation | Small interfaces: `ImageStorageService`, `NotificationPublisher`, `IdentityVerifier` |
| Dependency inversion | Services depend on those interfaces, and Spring injects the implementation |

### 5.3 Lifecycle as a transition table
A map from (current status, action) to (allowed roles, next status) in one place. The service asks the table, so rules are easy to read and test:
```java
// Idea only. We write the real code in Phase 4.
Map<Transition, Rule> RULES = Map.of(
    new Transition(SUBMITTED, ASSIGN),    new Rule(ASSIGNED,    Set.of(OFFICER, ADMIN)),
    new Transition(ASSIGNED,  START),     new Rule(IN_PROGRESS, Set.of(WORKER)),
    new Transition(IN_PROGRESS, RESOLVE), new Rule(RESOLVED,    Set.of(WORKER))
);
```

### 5.4 Stateless services
No HTTP sessions. Identity comes from the JWT on every request. Photos live in Cloudinary. Nothing is stored in app memory that another instance would need. Result: add or remove instances freely.

Stateless trap: the scheduler runs on every instance. Two instances would both run the overdue job. Our fix: the job uses an idempotent conditional update (`UPDATE ... SET escalation_level = 1 WHERE escalation_level = 0 AND resolve_due_at < now()`), so a second run changes nothing. A lock library like ShedLock is the alternative.

### 5.5 Caching (cache-aside with Redis)

| Data | Key | TTL | Invalidation |
|---|---|---|---|
| Wards and categories | `ref:wards`, `ref:categories` | 1 hour | Evict when an admin edits |
| City summary | `city:summary` | 2 minutes | TTL only |
| Ward dashboard | `ward:{id}:summary` | 1 minute | TTL only |
| Public map area | `map:{bbox hash}` | 30 seconds | TTL only |
| Complaint detail | not cached | n/a | Needs fresh status |

Rule: cache only read-heavy data where a little staleness is fine. If Redis is down, read from MySQL.

### 5.6 Idempotency
- `POST /complaints` carries an `Idempotency-Key` (a UUID made by the React form). A unique index on `(citizen_id, idempotency_key)` means a retry returns the existing complaint and never creates a second one.
- Status actions are naturally safe: calling `/start` twice returns 409 because the state is already IN_PROGRESS.
- Queue consumers are idempotent too, because RabbitMQ can deliver a message twice.

### 5.7 Async processing and the outbox
Problem: saving to MySQL and publishing to RabbitMQ are two systems. If the app crashes between them, an event is lost.
Solution: **transactional outbox**. In the same MySQL transaction that changes the complaint, insert a row into `outbox_events`. A small publisher reads pending rows, sends them to RabbitMQ and marks them published. Delivery becomes "at least once", and consumers handle duplicates.
- Phase 4: notifications are sent synchronously (simple).
- Phase 5: the outbox plus RabbitMQ, with retries and a dead-letter queue.

### 5.8 Rate limiting (Redis counters)

| Endpoint | Limit | Key |
|---|---|---|
| Login | 5 per minute | IP + email |
| Register | 5 per hour | IP |
| Create complaint | 3 per minute, 10 per day (business rule) | User |
| Public status lookup | 30 per minute | IP |
| Public dashboards and map | 60 per minute | IP |

Response: 429 with a `Retry-After` header. If Redis is down, login limits fail closed in a simple local fallback, and public reads fail open.

### 5.9 Concurrency
Optimistic locking with `@Version`. If two requests change the same complaint, the second gets a 409 and the user refreshes. This is cheaper than locking rows, and conflicts are rare here.

### 5.10 Horizontal scaling
Because the app is stateless, we run N copies behind the proxy. Photos are on a CDN. The bottleneck moves to MySQL, which is handled in section 6.

### 5.11 CAP trade-off (plain words)
During a network failure between parts of the system, we must choose between consistency and availability.
- **Complaint writes choose consistency.** One MySQL primary decides the truth. A status change must never be lost or applied twice.
- **Public dashboards choose availability.** They can be a minute old, and if the cache is stale or Redis is down we still answer.
- We are not building a distributed database, so we rely on MySQL transactions and say so honestly.

## 6. Scaling plan: 100 to 1 million users

Quick math at 1 million registered users: 10% active = 1,00,000 users x 10 requests = 10 lakh requests per day, plus public traffic, about 15 lakh per day. Busy-window average is about 80 RPS, peak about 400 RPS. This is a manageable load with a few instances, a cache and one read replica.

| Stage | What breaks first | What we do |
|---|---|---|
| **100 users** (pilot, one ward) | Nothing | 1 app, 1 MySQL, Cloudinary. No cache needed |
| **21,000 users** (our city) | Dashboard queries repeat | Indexes, Redis cache for dashboards and reference data, 2 app instances, rate limits, queue for notifications |
| **1 lakh users** (large city or several cities) | MySQL read load, slow email calls | One MySQL read replica for dashboards and analytics, scale notification consumers separately, CDN for the React app, connection pool tuning |
| **10 lakh users** | Write load on one primary, large tables, heavy analytics | Pre-computed ward statistics table (read model), archive complaints older than 1 to 2 years, extract notification and AI into services, autoscaling, central logs and metrics, partition or shard by city if multi-city |

Always: measure first, change one thing, measure again.

## 7. Decisions log (copy into `docs/decisions.md`)

| # | Decision | Reason |
|---|---|---|
| D1 | Modular monolith | One team, 10 RPS, need clear boundaries without distributed-system cost |
| D2 | MySQL as the only source of truth | Relational data, transactions, small volume |
| D3 | No MongoDB | No document-shaped data |
| D4 | Pinecone only for embeddings (Phase 6) | Vector search is its real purpose |
| D5 | Random `public_id` | Stops guessing and scraping |
| D6 | Escalation level separate from status | A complaint can be in progress and overdue |
| D7 | JWT access 15 min + refresh 7 days (hashed in DB, rotated) | Stateless access, revocable sessions |
| D8 | Ward-level authorization checked on the server | Prevents IDOR |
| D9 | Photos in Cloudinary, resized on the client | Cuts storage about 12x, keeps DB small |
| D10 | Redis for dashboards and rate limits | Read-heavy, repeated queries |
| D11 | RabbitMQ with transactional outbox | A failing email provider must not break filing, and no events are lost |
| D12 | Overdue job is an idempotent update | Safe with multiple instances |
| D13 | Optimistic locking (`@Version`) | Conflicts are rare, cheaper than row locks |
| D14 | URL versioning `/api/v1` | Simple and visible |
| D15 | Flyway migrations | Versioned, repeatable schema changes |
| D16 | No Aadhaar or voter ID, `IdentityVerifier` interface | Legal and security risk, cannot be verified |

## 8. Open items
- Exact ward bounding boxes (seed 5 to 8 wards from your own city).
- Choose the email provider (Gmail SMTP for dev, a transactional email service for production).
- Confirm the final project name.
