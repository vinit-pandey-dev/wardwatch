# Phase 1: Requirements and Estimation

Project: WardWatch (replace with your chosen name)
Author: Vinit
Status: Draft v1

---

## 1. Functional requirements

Tier: MVP = must work in the first build. Planned = built after the MVP.

| ID | Requirement | Who | Tier |
|---|---|---|---|
| FR-1 | Register with email, password, name, phone, ward | Citizen | MVP |
| FR-2 | Verify email by link | Citizen | MVP |
| FR-3 | Login, refresh token, logout (JWT) | All | MVP |
| FR-4 | Role and ward-based permissions, enforced on the server | All | MVP |
| FR-5 | Change ward once per 90 days, with a log | Citizen | MVP |
| FR-6 | File a complaint: one photo, auto GPS, ward dropdown, category, short description | Citizen | MVP |
| FR-7 | Give each complaint a unique ID | System | MVP |
| FR-8 | Filing is idempotent: a double tap or retry never creates two complaints | System | MVP |
| FR-9 | Flag a complaint if the GPS location does not match the chosen ward | System | MVP |
| FR-10 | Limit complaints per account per day | System | MVP |
| FR-11 | See the ward's complaint list | Officer | MVP |
| FR-12 | Assign, reassign, reject (with reason), mark duplicate | Officer, Admin | MVP |
| FR-13 | See own tasks, start work, resolve with a mandatory after photo | Worker | MVP |
| FR-14 | Reopen a resolved complaint within 7 days, with a new photo | Citizen | MVP |
| FR-15 | Save every status change (who, what, when, note) | System | MVP |
| FR-16 | Reject invalid status changes with an error code | System | MVP |
| FR-17 | Two deadlines: assign within 24h, then resolve by category | System | MVP |
| FR-18 | Scheduled job raises escalation to L1 (overdue, red) and L2 (senior officer) | System | MVP |
| FR-19 | Look up status by complaint ID with limited info | Public | MVP |
| FR-20 | Ward dashboard for residents of that ward | Citizen, Officer | MVP |
| FR-21 | City dashboard for everyone | Public | MVP |
| FR-22 | Public map of open complaints, names hidden | Public | MVP |
| FR-23 | English and Hindi UI | All | MVP |
| FR-24 | Pagination, filters, search | All | Planned |
| FR-25 | Email notifications on status change | Citizen | Planned |
| FR-26 | Mayor view and admin analytics | Mayor, Admin | Planned |
| FR-27 | Duplicate detection (rule, then AI), auto-categorize, help chatbot | System | Planned |

## 2. Non-functional requirements

Every row has a number, so it can be tested.

| Area | Target | How I will check |
|---|---|---|
| Latency | p95 under 300 ms for list APIs; dashboard loads in under 2 s | Load test |
| Photo upload | Under 5 s on 4G (photo resized to about 300 KB on the phone) | Manual test |
| Throughput | About 10 requests per second at peak; load test at 20 RPS (2x headroom) | Load test with 100 concurrent users |
| Availability | 99.5% per month (about 3.6 hours downtime allowed) | Health checks, uptime monitor |
| Durability | A saved complaint is never lost. Daily backups (RPO 24h, restore within 2h) | Backup and restore drill |
| Consistency | Status changes are strongly consistent (one MySQL transaction). Dashboards may be 1 to 5 minutes old | Design review |
| Scalability | App is stateless, so 2 or more instances can run | Run 2 containers behind a proxy |
| Security | BCrypt passwords, JWT access token 15 min, HTTPS, ward-level authorization, rate limits | OWASP checklist (Phase 7) |
| Privacy | Citizen name and contact never appear on public screens | Test cases |
| Usability | Mobile-first, works on slow networks, Hindi and English | Test on a real phone |
| Maintainability | 70%+ service-layer test coverage, CI passes before merge | Coverage report |
| Observability | Logs with request IDs, health endpoint | Review |

Terms:
- p95: 95 out of 100 requests are faster than this number.
- RPO: how much data we can afford to lose.
- RTO: how long we can afford to be down.

## 3. Back-of-the-envelope estimation

### 3.1 Assumptions

| Item | Value | Reason or change by me |
|---|---|---|
| City population | 2,10,000, about 25 wards (about 26,000 people per ward) | My own city size |
| Registered users (design target) | 21,000 (10% of population) | |
| Daily active users (DAU) | 2,100 (10% of registered) | |
| Requests per active user per day | 10 | |
| Public visitors per day | 2,100 visitors, 5 requests each | |
| New complaints per day | 80 average, 250 at monsoon peak | Scaled down from population |
| Status changes per complaint | about 5 | |

### 3.2 Traffic

```
Logged-in requests/day = 2,100 x 10        = 21,000
Public requests/day    = 2,100 x 5         = 10,500
Total                                      = 31,500/day

Average RPS            = 31,500 / 86,400   = ~0.4 RPS
Busy window (80% of traffic in 4 hours):
                         25,200 / 14,400   = ~1.75 RPS
Peak (5x busy window)                      = ~9 RPS (round to 10)

Load test target: 20 RPS (about 100 concurrent users), which is 2x headroom over peak.
```

### 3.3 Reads versus writes

```
Writes/day = 80 complaints + (80 x 5) status changes = ~480
Reads/day  = ~31,500
Read:write = about 65 : 1
```

The system is read-heavy, so caching dashboards makes sense.

### 3.4 Storage

```
Complaints per year = 80 x 365 = 29,200

Photos (before + after, ~300 KB each + ~30 KB thumbnail):
  29,200 x 2 x 330 KB = ~19 GB per year (about 20 GB with reopens)
Without resizing (4 MB raw photos):
  29,200 x 2 x 4 MB   = ~233 GB per year   (about 12x more)

Database (complaint ~1 KB + history ~1 KB, doubled for indexes):
  29,200 x 2 KB x 2   = ~120 MB per year
Users: 21,000 x 0.5 KB = ~10 MB
```

### 3.5 Other numbers

| Item | Estimate |
|---|---|
| Open complaints at any time | 80/day x 5 days open = about 400 |
| Full map payload | 400 x 200 B = 80 KB, so send only the visible map area |
| Overdue-check job | Scans about 400 rows every 5 minutes, trivial with an index on (status, deadline) |
| Notifications | About 400 per day, roughly 1 every 3.5 minutes |
| API data out | 31,500 x 20 KB = about 630 MB per day, so paginate and keep responses small |

## 4. What the numbers mean for the design

> TODO (Vinit): rewrite these 5 points in your own words.

1. MySQL is not the bottleneck. The database grows about 120 MB per year, so one instance is enough. No MongoDB without a real reason.
2. Photos are the biggest data. Store them in cloud storage (Cloudinary), keep only the URL in MySQL, and resize on the phone before upload. This cuts storage about 12 times.
3. Traffic is very small (about 10 RPS at peak). One Spring Boot instance is enough, but the app stays stateless so two can run for availability.
4. Redis and RabbitMQ are not needed for raw speed at this scale. Redis caches read-heavy dashboards and stores rate-limit counters. RabbitMQ keeps a slow or failing email provider from breaking complaint filing, and gives retries. I will measure before and after.
5. Design for the monsoon peak (3x average), not the average day.

## 5. Open items

- Exact numbers will be corrected after the pilot (25 complaints in one ward).
- Photo blurring for privacy is a backlog item.
