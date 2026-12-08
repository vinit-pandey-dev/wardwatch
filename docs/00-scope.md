# Phase 0: Scope, Roles, Lifecycle and Access Rules

Project: Civic Issue Reporting and Resolution Platform (working name: `wardWatch`)
Author: Vinit
Status: Phase 0 complete (v1)

---

## 1. Problem statement

In many Indian towns, citizens do not know where to complain about civic problems (garbage, potholes, water leaks, blocked drains). When they do complain, there is no portal to track the status, and nobody knows what to do if the complaint is never resolved. Some people also feel too lazy or too busy to go to the Nagar Nigam office.

**Pitch:** A platform where a citizen reports an issue with one photo (GPS location is picked up automatically), the ward officer assigns a worker, everyone can track the status, overdue complaints are shown in red on a public dashboard, and still-unresolved ones escalate to a senior officer.

## 2. Target users and roles

| Role | Scope | Needs | Key actions |
|---|---|---|---|
| CITIZEN | Own ward | Report easily, track progress | Register, file complaint (photo, GPS, ward, short description), get complaint ID, track status, reopen within 7 days |
| WORKER | Assigned tasks | Know what to fix and where | See assigned tasks, mark IN_PROGRESS, upload "after" photo to mark RESOLVED |
| OFFICER | One ward | Control of the ward | See ward complaints, assign or reassign worker, reject spam, mark duplicates, see ward dashboard |
| ADMIN | Whole city (senior officer) | Handle escalations | Everything an officer can do in every ward, handle L2 escalations, manage categories, deadlines and wards |
| MAYOR | Whole city, read-only | Visibility | View city analytics, L2 escalations, ward ranking. Cannot change anything |

Design note: the most senior role (MAYOR) has the most visibility but no write power.

## 3. Complaint lifecycle

```mermaid
stateDiagram-v2
    [*] --> SUBMITTED
    SUBMITTED --> ASSIGNED: Officer assigns worker
    SUBMITTED --> REJECTED: Officer rejects (spam or invalid)
    SUBMITTED --> MERGED: Marked duplicate of another complaint
    ASSIGNED --> ASSIGNED: Officer reassigns
    ASSIGNED --> IN_PROGRESS: Worker starts
    IN_PROGRESS --> RESOLVED: Worker uploads after photo
    RESOLVED --> REOPENED: Citizen disagrees (within 7 days)
    REOPENED --> ASSIGNED: Officer reassigns
    REJECTED --> [*]
    MERGED --> [*]
```

### Transition rules

| From | To | Who | Condition |
|---|---|---|---|
| SUBMITTED | ASSIGNED | OFFICER (that ward) or ADMIN | Worker chosen |
| SUBMITTED | REJECTED | OFFICER or ADMIN | Reason is required |
| SUBMITTED | MERGED | OFFICER or ADMIN | Must point to the main complaint |
| ASSIGNED | ASSIGNED | OFFICER or ADMIN | Reassign to another worker |
| ASSIGNED | IN_PROGRESS | The assigned WORKER | None |
| IN_PROGRESS | RESOLVED | The assigned WORKER | "After" photo is mandatory |
| RESOLVED | REOPENED | The CITIZEN who filed it | Within 7 days, new photo required |
| REOPENED | ASSIGNED | OFFICER or ADMIN | Deadline clock restarts |

Every other transition is invalid and the API returns an error. Every change is saved in a status history table (who, what, when, note).

Workers cannot decline an assignment in the MVP. Only the officer can reassign. The assigned worker's name and status are always visible on the dashboard.

## 4. Deadlines and escalation

Escalation is NOT a status. It is a separate field (`escalation_level`), because a complaint can be IN_PROGRESS and overdue at the same time.

### Two deadlines

1. **Assignment deadline:** the officer must assign within 24 hours of SUBMITTED. This closes a loophole: if the clock only started at assignment, an unassigned complaint would never escalate.
2. **Resolution deadline:** the clock starts when the officer assigns. The deadline depends on category and is stored in a table, not hardcoded.

| Category | Resolution deadline (default) |
|---|---|
| Water leak | 24 hours |
| Garbage | 48 hours |
| Drainage | 72 hours |
| Pothole / road | 7 days |

### Escalation levels

| Level | Meaning | What happens |
|---|---|---|
| L0 | Normal | Handled by the ward officer |
| L1 | Overdue | Complaint turns red and appears on the city public dashboard |
| L2 | Still unresolved 2 days after L1 | Moves to ADMIN (senior officer) and appears in the Mayor view |

A scheduled job (`@Scheduled`, every 5 minutes) finds overdue complaints and raises the level. This is taught in Phase 5.

## 5. Dashboards and access rules

| Dashboard | Who can open it | What it shows |
|---|---|---|
| Ward dashboard | Logged-in citizens of that ward, plus that ward's officer and workers | Open complaints with photo, location, status, assigned worker, overdue (red) items, ward stats. Names hidden |
| City dashboard | Everyone, no login | All wards side by side: open vs resolved, average resolve days, ward ranking, city-wide overdue list (ward, category, days overdue only) |
| Mayor view | MAYOR role, read-only | L2 escalations, trends, worst-performing wards |
| Status lookup | Everyone, by complaint ID | Limited info: status, category, ward, last update. No personal data |

### Rules
- The citizen's name and contact are never shown on any public screen.
- A user's ward is self-declared at registration and stored as a claim in the JWT.
- A ward change is allowed once per 90 days and is logged.
- If the GPS location does not match the chosen ward, the complaint is flagged for the officer.
- The server enforces ward access on every request. Hiding a menu in React is not security. A Ward 3 user calling Ward 7's endpoint must get 403 (this prevents IDOR; it is resource-level authorization, not just role checks).
- Public endpoints are paginated and rate limited.

## 6. Registration and identity

- Fields: email (verified by link), password, name, phone, ward.
- One profile per person: unique email, unique phone, daily complaint limit per account.
- **No Aadhaar and no voter ID.** Reasons: Indian rules restrict private parties from collecting Aadhaar, the app cannot verify it without an authorized provider, and a leak would expose very sensitive data.
- Identity checks sit behind an `IdentityVerifier` interface. A real deployment would plug in DigiLocker or the municipality's own citizen database.
- Passwords are hashed (BCrypt). Secrets come from environment variables.

## 7. MVP (must have)

| Feature | Why it is essential |
|---|---|
| Register and login with JWT and refresh tokens, 5 roles | Everything depends on knowing who the user is |
| English and Hindi UI | Many citizens are more comfortable in Hindi |
| File complaint: one photo, GPS location, ward dropdown, short description | The core action, and it must be quick |
| Complaint ID and status lookup by ID | Fixes the "no way to track" problem |
| Officer: ward complaint list, assign, reassign, reject | The municipality side of the workflow |
| Worker: see tasks, update status, upload after photo | Proof that work was done |
| Status history | Accountability and audit trail |
| Deadlines, overdue detection, escalation L0 to L2 | The main differentiator |
| Ward dashboard and city dashboard | Transparency |
| Public map of open complaints (names hidden) | Transparency and visual impact |

## 8. Planned after the MVP

| Feature | Phase |
|---|---|
| Pagination, filters, search, DB indexing | 5 |
| Redis cache for dashboards, rate limiting | 5 |
| RabbitMQ async notifications | 5 |
| Rule-based duplicate merge (same category, within 50 m, last 14 days) | 5 |
| Embedding-based duplicate detection, auto-categorize, help chatbot | 6 |
| Admin analytics, worker performance | 5 and later |
| Security hardening, tests, CI/CD, Railway deployment | 7 to 9 |

## 9. Out of scope (and why)

| Not building | Reason |
|---|---|
| Mobile app | One web app is enough, and the web UI can be mobile responsive |
| Payments | No payment is part of the problem |
| SMS and OTP | Costs money and needs provider setup. Email is enough |
| Aadhaar or voter ID collection | Legal and security risk (see section 6) |
| Real government integration | Not available to a student project |
| Multi-city (multi-tenancy) | Adds design complexity without helping the core story |
| Upvotes and comments | Not needed for the workflow. Possible later |
| Face and number plate blurring | Listed as a backlog item for photo privacy |

## 10. Success metrics

| # | Metric | Target | How I will measure it |
|---|---|---|---|
| 1 | Time to file a complaint | Under 60 seconds | Stopwatch test with 5 people |
| 2 | Pilot in one ward | 25 test complaints, measure resolution rate and average days | Friends and family as citizens, clearly labelled as a pilot, never presented as real municipal data |
| 3 | Complaint list API speed | p95 under 300 ms at 100 concurrent users | Load test (k6 or JMeter) |
| 4 | Duplicate detection accuracy | 80% or more | 30 hand-made complaint pairs (15 duplicates, 15 not), compare rule-based and AI results |

Engineering rules (pass or fail): no secrets in Git, CI passes before merging to `main`, 70% or more test coverage on the service layer.

## 11. Assumptions and open items

- City size for estimation: about 2.1 lakh people (2,10,000), about 25 wards
- Seed 5 to 8 wards with simple boundaries for the MVP.
- Public photos may show faces or number plates. Blurring or review is a backlog item.
- Open: exact deadline values and the L2 delay (2 or 3 days) may change after the pilot.
- Pace: about 8 hours per week for 12 weeks.
