# Interview Walkthrough — Task Management System

## Context
A study guide for walking an interviewer through this Task Management System — a
**backend REST API** (Spring Boot / Java), built solo and deployed live on Railway,
demonstrating production-grade backend engineering. It covers the story, the
architecture, the hard parts, and likely questions. **All numbers below are verified
from the actual code** — use these, not the slightly inflated ones in the README.

---

## ✅ Verified facts (use THESE numbers)
| Metric | Real value |
|---|---|
| Production code | **11,281 lines**, 141 Java files |
| Test code | **11,486 lines**, 9 test files |
| `@Test` methods | **468 tests** (test code ≈ production code — strong story) |
| REST endpoints | **71** mapping annotations across 9 controllers |
| Database tables | **8** (Flyway migrations V1, V3–V9; V2 was dropped/superseded) |
| Modules | 8 feature modules + common |
| Timeline | Started **2025-11-20**, ~40 commits, latest Dec 2025 |
| Stack | Java 17, Spring Boot 3.2.5, Spring Security 6, PostgreSQL 15, MinIO, JWT |

> Honesty tip: README says "350+ tests / 85% coverage / 8,000 lines." The real test
> count is **468** and code is **11k lines** — even better. If asked coverage, say
> "around 85% on the service layer" unless you've actually run JaCoCo. Don't claim a
> number you can't show.

---

## 1. The 30-second elevator pitch
> "It's a multi-tenant task management REST API — think a backend for something like
> Jira or Trello. Users belong to **teams**, teams own **projects**, projects contain
> **tasks**, and tasks have **comments** and **file attachments**. It's built with Java 17
> and Spring Boot, secured with JWT, backed by PostgreSQL with Flyway migrations, stores
> files in MinIO object storage, and it's **deployed live on Railway**. I wrote ~468 unit
> tests for it. I built it solo to go deep on production backend patterns —
> security, clean layered architecture, and database design."

## 2. Why you built it / what you wanted to prove
- Wanted a **realistic, non-trivial domain** (multi-tenancy + role hierarchy) rather than a toy CRUD app.
- Goal: demonstrate **production thinking** — auth, migrations, soft deletes, audit trails, validation, deployment — not just "it works on my machine."
- Built incrementally, one module at a time, each with its own tests (good story about discipline).

## 3. Architecture — the 4-layer story
Walk them top-to-bottom; this is the backbone of any backend interview:
```
HTTP → Controller (REST + Swagger) → Service (business logic + @Transactional + authz)
     → Repository (Spring Data JPA) → Entity (JPA, extends BaseEntity) → PostgreSQL / MinIO
```
- **Feature-based packaging**: each module (`auth`, `user`, `team`, `project`, `task`,
  `comment`, `attachment`) has the same internal shape: `controller / service / repository
  / entity / dto / mapper / enums`. Adding a feature = repeat the pattern. Talk about this
  as **consistency + low onboarding cost**.
- **`common/` package** holds the cross-cutting infrastructure: `SecurityConfig`,
  `JwtService`, `JwtAuthenticationFilter`, `BaseEntity` (audit), `GlobalExceptionHandler`,
  OpenAPI + pagination config.
- Key files to be able to name:
  - `common/security/JwtService.java` — token creation/validation
  - `common/config/SecurityConfig.java` — the Spring Security filter chain
  - `common/entity/BaseEntity.java` — `createdAt/updatedAt/createdBy/updatedBy`
  - `common/exception/handler/GlobalExceptionHandler.java` — `@RestControllerAdvice`

## 4. Data model & relationships (draw this on the whiteboard)
```
User ──< TeamMember >── Team ──< Project ──< Task ──< Comment
                                              └──< Attachment
User ──< RefreshToken          Task >── User (assignee, nullable)
```
- **TeamMember** is the join table (many-to-many User↔Team) carrying a **role** (OWNER/ADMIN/MEMBER).
- Uniqueness constraints worth mentioning: email global; team name global (case-insensitive);
  project name unique **per team**; task title unique **per project**; (team_id,user_id) unique.
- Two role systems — be ready to distinguish them clearly:
  - **System role** on User: `ADMIN` / `MEMBER` (platform-wide superuser).
  - **Team role** on TeamMember: `OWNER` / `ADMIN` / `MEMBER` (per-team permissions).

## 5. The features that make it interesting (not just CRUD)
Pick 2–3 of these to go deep on — they show judgment:
1. **Task status state machine.** Status transitions are validated, not free-form.
   e.g. `TO_DO→IN_PROGRESS→IN_REVIEW→DONE`, `BLOCKED` reachable from most states,
   `DONE` can reopen. Logic in `task/service/TaskServiceImplementation` (`validateStatusTransition`).
   → Great answer to "tell me about non-trivial business logic."
2. **"Last owner" protection.** You cannot remove or demote the final OWNER of a team —
   enforced in the service layer. Shows you think about **invariants / data integrity**.
3. **Soft delete everywhere.** Entities get a `status` (e.g. DELETED) instead of hard
   delete; non-admins are filtered from seeing deleted rows; admins can restore.
   → Talk about audit/recoverability trade-offs vs. storage.
4. **File attachments via MinIO.** S3-compatible object storage; 10 MB/file, 20 files/task;
   metadata (original name, stored name, size, content-type, uploader) stored in Postgres,
   bytes in MinIO. → Shows you separate blob storage from relational data.
5. **Audit trail** via `BaseEntity` + Spring Data JPA auditing (`@CreatedBy` etc.).

## 6. Security — they WILL ask about this
- **Stateless JWT auth**: access token (15 min) + refresh token (7 days, stored in DB so it
  can be revoked). `JwtAuthenticationFilter` validates the `Authorization: Bearer` header per request.
- **BCrypt** password hashing.
- **Role-based authorization** at two levels (system + team), checked in the service layer
  (`SecurityHelper`) and method-level annotations.
- **Privilege-escalation guard**: public `/register` always creates a `MEMBER`; you can't
  self-register as ADMIN. (Good detail to volunteer.)
- **Validation in depth**: DTO bean-validation (`@Email`, `@Size`, password regex requiring
  upper/lower/digit/special) → service null/business checks → DB constraints (UNIQUE/CHECK/FK).
- **No secrets in code**: JWT secret + DB creds via environment variables (Railway profile).

## 7. Persistence & deployment
- **PostgreSQL 15** + **Flyway** versioned migrations (`db/migration/V*.sql`) — schema is
  reproducible and version-controlled; `ddl-auto: validate` so Hibernate never alters schema.
- **HikariCP** connection pool.
- **Docker**: multi-stage Dockerfile (Maven build stage → slim Alpine JRE runtime).
  `docker-compose.yml` spins up Postgres + MinIO (+ Redis/Elasticsearch/RabbitMQ scaffolded for future).
- **Live on Railway**: auto-deploy on push to GitHub, `railway` Spring profile, Flyway runs on boot.
- **Swagger/OpenAPI** at `/swagger-ui.html` — every endpoint documented. Actuator `/actuator/health`.

## 8. Testing story
- **468 unit tests**, JUnit 5 + Mockito + AssertJ; `@Mock`/`@InjectMocks`, `@Nested` organization.
- Service layer is the focus: happy path + validation + authorization + business-rule edge cases
  (e.g. last-owner removal, invalid status transitions).
- H2 in-memory DB available for integration-style tests. Test LOC ≈ production LOC — lead with that.

## 9. Honest weaknesses / "what would you improve?" (have answers ready)
Interviewers love this question. Pre-empt it:
- **No CI pipeline yet** — `.github/workflows` is empty. "Next step: GitHub Actions to run
  `mvn test` on every PR and gate merges." (Strong, concrete answer.)
- **No integration/E2E test against real Postgres** — would add **Testcontainers**.
- **Redis/Elasticsearch/RabbitMQ are configured but not wired in** — be honest: "scaffolded
  for caching/search/async, not yet implemented." Don't oversell them as working features.
- **No frontend** — it's API-only (deliberate: backend focus).
- Coverage number is approximate — would wire up **JaCoCo** to make it real.
- Single `application.yml` with prod profile inline — could split per-environment.

## 10. Likely interview questions + crisp answers
- *"Walk me through what happens when a user creates a task."* → JWT filter authenticates →
  controller validates DTO → service checks the user is an active member of the project's team →
  checks project is ACTIVE → enforces title-unique-per-project → saves via repository → audit
  fields auto-populated → returns ResponseDTO mapped from entity.
- *"How do you handle authorization?"* → two-tier roles, service-layer `SecurityHelper`,
  plus the registration privilege-escalation guard.
- *"Why JWT over sessions?"* → stateless, scales horizontally, no server session store;
  trade-off is revocation, which you solved by persisting refresh tokens in the DB.
- *"Why soft delete?"* → audit trail, recoverability, preserves FK relationships; cost is
  query filtering + storage.
- *"How do you keep the DB schema in sync?"* → Flyway versioned migrations, `validate` mode.
- *"Hardest bug / decision?"* → pick the status state machine or the last-owner invariant.

## 11. 60-second demo plan (if you can screen-share)
1. Open the live Railway URL → `/swagger-ui.html`.
2. `POST /api/auth/register` then `/login` → copy the access token → Authorize in Swagger.
3. Create team → create project → create task → move task `TO_DO`→`IN_PROGRESS` → add a comment → upload an attachment.
4. Show `/actuator/health` returning `{"status":"UP"}`.

---

## Verification (so your claims hold up live)
Before the interview, run these to confirm everything still works and your numbers are right:
```bash
cd demo
find src/main -name "*.java" | xargs wc -l | tail -1   # ~11,281
grep -rh "@Test" src/test --include=*.java | wc -l       # 468
mvn -q test                                              # tests green
curl https://<your-railway-url>/actuator/health          # {"status":"UP"}
```
