# Engineering audit: Notifications

Audit date: 2026-12-14

## Scope and verdict

**Verdict: NOT READY for production.** This is a source-level audit of the current default branch and commit identified below. It did not access production systems, start containers, or modify application code. The only change in this follow-up is this report.

- Repository: https://github.com/sanjayrockerz/Notifications
- Default branch: `main`
- Audited commit: `da70ba30dd03c0d2f374532c69fa035d4a9ac66d`
- Author/committer date: 2026-01-11 21:19:32 +05:30
- Commit subject: `feat: complete 12 production hardening improvements for Notifications microservice`

The principal blockers are route/authentication miswiring and absent ownership checks, worker provider SDKs not initialized in the worker process, unbounded/concurrent notification claiming, and event/outbox paths that are not started or have unsafe delivery semantics. The Compose deployment references missing assets and includes insecure defaults.

## Prioritized findings

Confidence indicates confidence in the source observation; actual impact can depend on deployment topology and upstream contracts.

### P1 — Auth middleware does not protect registered API routes
**Confidence: High.** `src/routes.ts:6-25` registers business routes at root paths (such as `/devices/register`, `/notifications`). `src/middleware/index.ts:18-23` mounts auth only at `/api`; `src/server.ts:44-52` sets up that middleware before registering those unprefixed routes. Thus registered business routes do not pass through auth. The README documents a different set of `/api/...` endpoints.

**Impact:** The declared handlers are reachable without JWT authentication; documented clients instead hit paths that are not registered. Fixing only the route prefix still requires ownership checks below.

**Remediation:** Apply auth to the real route tree, reconcile paths with a versioned API contract, and exercise every route unauthenticated and authenticated in route tests.

### P1 — Device handlers accept caller identities and do not check ownership
**Confidence: High.** `src/controllers/DeviceController.ts:14-46` accepts request-body `userId` and looks up a device by caller-supplied device ID. Refresh/delete use device ID alone (`src/controllers/DeviceController.ts:49-75`). No principal/device ownership comparison is present.

**Impact:** A caller can register devices for another user, replace a known device''s push token, or deactivate it. These remain authorization flaws even after route middleware is corrected.

**Remediation:** Derive the user from the verified principal; scope every device lookup/update to that owner; prohibit silent device reassignment.

### P1 — JWT principal claim does not match notification controller
**Confidence: High.** `src/middleware/auth.ts:7-14,249-252,394-404` uses `userId`, while `src/controllers/NotificationController.ts:14-19` extracts `req.user.id`.

**Impact:** Tokens generated with the service''s own `userId` contract do not provide the identifier expected by inbox/read handlers; after auth routing is corrected these requests can fail as unauthorized.

**Remediation:** Define one typed principal shape and use it consistently; confirm issuer claims with the upstream identity service.

### P1 — Delivery worker never initializes FCM/APNs
**Confidence: High.** API initialization calls `initializeFirebase` and `initializeAPNs` (`src/server.ts:100-107`). Worker initializes database, Redis, and RabbitMQ only (`src/worker.ts:31-51`). `src/services/PushNotificationService.ts:34-40` merely sets a boolean in its initialize method. Sending uses provider getters which throw unless initialized (`src/config/firebase.ts:80-92`, `src/config/apns.ts:80-85`).

**Impact:** Separate worker processes start without provider SDK credentials and sends fail. API process initialization cannot initialize module state in another process.

**Remediation:** Initialize and validate required provider credentials in each sending process; readiness must reflect provider capability.

### P1 — Delivery claiming is unbounded and polling may overlap
**Confidence: High.** `src/services/DeliveryWorkerService.v2.ts:131-145` runs an async interval without an in-flight guard. `src/services/DeliveryWorkerService.v2.ts:185-245` uses `updateMany` across all eligible records; configured `batchSize` is not applied to that claim. Lease expiry is five minutes by default (`src/services/DeliveryWorkerService.v2.ts:54-60`) and is not renewed during delivery.

**Impact:** A worker can lock a backlog of arbitrary size; overlapping polls can relock records under the same worker ID while prior work continues, causing duplicate sends. A slow send beyond lease expiry can be reclaimed by another worker.

**Remediation:** Atomically claim a bounded batch using unique per-claim lease tokens, prohibit overlapping polls, and renew leases or use bounded timeouts and appropriate lease durations.

### P1 — Outbox relay is unwired and treats unsuccessful publish as success
**Confidence: High.** `src/server.ts:121-134` starts NotificationService, SchedulerService, and CleanupService; it does not start OutboxRelayService or EventHandlerService. Relay polls without claim/lease (`src/services/OutboxRelayService.ts:38-57,75-103`). `MessageQueue.publish` can return false when no channel is available or publish backpressure occurs (`src/config/messageQueue.ts:134-166)); relay awaits but does not check that boolean before marking the outbox record published (`src/services/OutboxRelayService.ts:110-133`). Retry exhaustion logs and skips rather than moving to a DLQ (`src/services/OutboxRelayService.ts:110-153`).

**Impact:** In the API entrypoint, outbox events are not relayed. If relay is run separately, concurrent polls/replicas can duplicate publishes; false publish status can lose events; exhausted records are not operationally dead-lettered.

**Remediation:** Define/start a relay process, atomically claim events, require broker publisher confirms, honor publish failure/backpressure, and persist exhausted records in an inspectable DLQ state.

### P2 — API implementation disagrees with README endpoint contract
**Confidence: High.** `src/routes.ts:6-25` contains device register/refresh/delete, user preferences, inbox, unread count, and read routes. README lists notification send/schedule/delete and user-scoped endpoints plus device list/update routes (`README.md`, API Endpoints section). These are not all registered in current source.

**Impact:** Clients built from README call nonexistent routes or assume different request fields and semantics.

**Remediation:** Establish a source-backed API specification; update docs and add route/schema contract tests.

### P2 — Event paths, topology, and consumer implementation do not align
**Confidence: High for source mismatch; upstream compatibility unknown.** Shared queue config declares exchange `notifications`, queue `notification_queue`, and binding `notification.*` (`src/config/messageQueue.ts:16-25,50-69`). `EventHandlerService` consumes `notification.events` (`src/services/EventHandlerService.ts:46-58`) but is not started by server. `EventConsumerService` declares queues using the queue name as an exchange and binds only `UserFollowed`; its handler validates and logs but contains no notification processing (`src/services/EventConsumerService.ts:26-74`). `EventPublisherService` defaults to exchange `domain-events` (`src/services/EventPublisherService.ts:17-31)); relay routes through shared `notifications` exchange. Event schema version is optional in EventConsumerService (`src/services/EventConsumerService.ts:10-16`).

**Impact:** No single verified producer-to-consumer route is wired by the default API entrypoint; events may be unconsumed, routed to an unexpected queue, or acknowledged after logging only.

**Remediation:** Choose one topology and consumer, align routing keys and exchange declarations, enforce event schema/version, and contract-test against producer payloads.

### P2 — Read receipt state and unread cache are inconsistent
**Confidence: High.** Batch read sets only `readAt`, not `isRead`, and does not invalidate unread-count cache (`src/controllers/NotificationController.ts:177-192`). Single read updates `isRead` and clears cache (`src/controllers/NotificationController.ts:139-175`). Device registration counts `read: false`, while model/inbox uses `isRead` (`src/controllers/DeviceController.ts:44-46`; `src/models/Notification.ts:124-135`).

**Impact:** Batch-marked items can remain unread in queries/counts, cached counts can be stale, and registration can report incorrect unread counts.

**Remediation:** Use one canonical read field and shared mutation logic for single/batch paths with consistent cache invalidation.

### P2 — Health/readiness and internal observability are misleading or exposed
**Confidence: High.** API `/health` unconditionally reports healthy (`src/middleware/healthCheck.ts:111-124`); readiness checks database, Redis, and RabbitMQ but not provider readiness (`src/middleware/healthCheck.ts:197-258`). Worker exposes unauthenticated `/metrics`, `/resources`, and `/stats` (`src/worker.ts:248-284`). EventConsumerService logs raw event bodies (`src/services/EventConsumerService.ts:49-74`).

**Impact:** API can appear healthy when delivery cannot succeed; operational data is reachable wherever worker HTTP port is reachable; event logs may contain user content or secrets.

**Remediation:** Separate liveness from delivery readiness, protect operational endpoints at network/auth layer, and log redacted event identifiers rather than payloads.

### P2 — Compose references missing assets and includes unsafe defaults
**Confidence: High.** Compose API services build `Dockerfile`, but tracked root has only `Dockerfile.worker` (`docker-compose.scale.yml:20-24`). Grafana mounts `./grafana-dashboards`, which is absent (`docker-compose.scale.yml:293-304`). Mongo is configured standalone, not as a replica set (`docker-compose.scale.yml:233-245`), while code includes transaction/session support. Database and broker ports are published; RabbitMQ and Grafana use default admin credentials (`docker-compose.scale.yml:233-272,293-307`).

**Impact:** The documented stack cannot build API images from this repository as checked out. Workarounds still expose infrastructure and weak credentials; transaction assumptions are not met by this Mongo configuration.

**Remediation:** Add/verify API image and dashboard assets; configure secrets, access controls, private ports, and replica-set topology if transactions are required.

### P2 — Device input/model schema mismatch and delivery results are not fully persisted
**Confidence: High.** Registration requires `fcmToken` for both platforms (`src/controllers/DeviceController.ts:7-20`), but Device model requires `appVersion` and `deviceInfo` (`src/models/Device.ts:41-73`) which registration does not supply. Worker aggregates provider success/failure counts and updates notification status, but the shown code does not persist individual provider result entries (`src/services/DeliveryWorkerService.v2.ts:315-363`).

**Impact:** Device saves can fail validation; APNs-only clients lack a suitable registration contract; stored per-device status may not reflect provider outcomes.

**Remediation:** Align platform-specific request and model schemas; persist each device''s result and provider message ID without logging tokens.

### P2 — Tests are mock-heavy; integration tests are excluded; CI not evidenced
**Confidence: High.** Jest excludes paths containing `integration_` (`jest.config.js:1-8`). `tests/setup.ts:1-40` globally mocks Mongoose and configures local service URLs but does not provide real services. No GitHub Actions workflow file was present in the checked-in `.github` tree.

**Impact:** Existing configured tests cannot establish Mongo index/query behavior, real broker routing/ack semantics, provider initialization, or worker concurrency. README test commands and status summaries do not prove passing CI.

**Remediation:** Add reproducible CI for clean install/build, unit tests, and service-backed integration/contract tests; report measured coverage from the actual run.

### P3 — JWT fallback and rotation paths are inconsistent
**Confidence: High.** Missing JWT secret falls back to `default-dev-secret`; production exits only when the variable is absent (`src/middleware/auth.ts:60-78`). Main auth uses rotation-aware verification, while optional auth, generation, and refresh use the primary secret (`src/middleware/auth.ts:295-325,394-404,422-446`). Rotation verification does not require a `kid` claim (`src/middleware/auth.ts:120-146`), and main verification does not constrain issuer/audience.

**Impact:** A deployment that explicitly configures the known fallback remains weak; token acceptance differs across paths during rotation and identity-provider assumptions are unclear.

**Remediation:** Fail closed on absent/weak secrets, centralize JWT validation, enforce accepted algorithms/issuer/audience and key ID policy, and define rotation overlap.

## Architecture and event flow (verified source only)

```text
API process (src/server.ts)
  ├─ MongoDB, Redis, RabbitMQ, Firebase, APNs initialized
  ├─ Express middleware: auth mounted only under /api
  ├─ root business routes registered (for example /notifications)
  └─ NotificationService + SchedulerService + CleanupService
       └─ OutboxRelayService and EventHandlerService are not started

Worker process (src/worker.ts)
  ├─ Mongo connectionPool, Redis, RabbitMQ
  └─ DeliveryWorkerService.v2
       └─ PushNotificationService
            └─ calls Firebase/APNs getters without worker initialization

EventPublisherService (default exchange domain-events)
  └─ writes OutboxEvent
       └─ OutboxRelayService (exists, not started by API)
            └─ shared MessageQueue publishes to exchange notifications
                 └─ binding notification.* → notification_queue

EventHandlerService consumes notification.events (not started by API)
EventConsumerService is separate; current handler validates/logs/acks only
```

## Verified facts vs claims vs unknowns

| Topic | Verified facts | Documentation claim | Unknown |
|---|---|---|---|
| Runtime | TypeScript/CommonJS; package engine `>=18`; build is `tsc` (`package.json`, `tsconfig.json`) | README requires Node 18+ | Runtime versions actually used in deployment |
| API | Routes in `src/routes.ts`; auth mounted on `/api` | README documents different `/api` endpoints | Intended stable API and upstream client contract |
| Auth | JWT payload interface uses `userId`; device handler ownership absent | README says JWT auth and rate limits | Issuer claims, role names, audience, trust boundaries |
| Events | Multiple publisher/consumer implementations, relay unwired | README lists consumed/published event names | Upstream payload/schema, routing, ordering and delivery contract |
| Lifecycle | Mongo notification records, schedule fields, quiet-hours utility, read state | README claims scheduled delivery, cleanup, DLQ, analytics | Product retention, deletion, retries and delivery SLA |
| Storage | Mongoose schemas/indexes; migrations are SQL files; runtime is Mongoose/Mongo | Docs describe migrations, scale, transactional outbox | Migration runner, production DB topology, backup/restore RPO/RTO |
| Providers | API loads Firebase env key and APNs key file | README lists provider setup | Secret manager, worker injection, credential rotation |
| Deployment | Worker Dockerfile exists; Compose references missing API Dockerfile | README gives Docker/scaling instructions | Whether external/private assets are used |
| Operations | Health, metrics, logs, request correlation code exists | Docs describe observability/production readiness | Alert rules, access policy, runbooks, tested restore |
| Tests | Jest integration filename ignore and global Mongo mock | README advertises test and coverage commands | External CI runs, real-service coverage, passing test evidence |

## Test/build/deployment evidence

- Command: `npm ci --ignore-scripts --no-audit --no-fund` — **failed** with npm `EUSAGE`: lockfile out of sync; missing `gcp-metadata@5.3.0` and `gaxios@5.1.3`.
- TypeScript build: **not run** because dependency installation failed.
- Tests: **not run**. Jest configuration excludes `integration_` paths.
- CI: no workflow files present under checked-in `.github/workflows`.
- Docker/Compose: **not run**; static inspection found missing API Dockerfile and Grafana dashboard directory.
- No production systems accessed; no containers started.

## Phased remediation and acceptance criteria

1. **Executable baseline and contract.** Repair lockfile; define API and event contracts; add CI build and route/schema checks.
   **Accept when:** clean install/build succeeds on declared Node versions; registered routes and documented API agree.

2. **Authorization.** Correct auth placement and principal shape; enforce user/device ownership and explicit roles.
   **Accept when:** unauthenticated and cross-user attempts fail; issuer-issued tokens pass valid flows.

3. **Delivery correctness.** Initialize providers in workers; bound claims; prevent poll overlap; renew/expire leases safely; persist per-device results; unify read state.
   **Accept when:** multi-worker tests demonstrate bounded exclusive claims, safe crash/slow-send recovery, and correct provider/read state.

4. **Event reliability.** Select one broker topology; start relay/consumer intentionally; use publisher confirms, claim leases, explicit retry/DLQ, and versioned schemas.
   **Accept when:** contract tests verify each supported event routes once logically, handles duplicates, and recovers failed publish/consume.

5. **Operations/deployment.** Supply complete images/assets; configure secured infrastructure, Mongo replica set if required, readiness, retention, alerts, and restore process.
   **Accept when:** isolated Compose build/start is reproducible; access controls and restore drill meet agreed targets.

## Questions requiring owner/upstream decisions

- What is the upstream JWT issuer and canonical subject claim (`userId`, `id`, or other)? Which issuer/audience/algorithm/roles are valid?
- Which service owns device identity? Can a device transfer owners? Are device IDs secrets or stable identifiers?
- What exact event schema/version, event IDs, routing keys, and producer delivery guarantees are emitted upstream?
- Are notifications created from events, explicit send APIs, or both? What is the idempotency key and deduplication retention period?
- Is duplicate push acceptable after provider acceptance followed by worker crash before persistence?
- What are quiet-hours/timezone, urgent bypass, schedule cancellation, and read receipt product rules?
- What retention/deletion rules apply to bodies, device tokens, events, delivery logs, and application logs? What RPO/RTO is required?
- Which provider credentials must exist in each deployment, and what approved secret management and rotation mechanism is available?

## Audit boundary

No implementation was started. This report records source-level findings for the exact commit above. Owner review and explicit approval of implementation scope are required before implementation.
