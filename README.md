# Payment Gateway: Charge, Outbox and Settlement

A Spring Boot and PostgreSQL service modelling the **back end of a payment gateway**: it provisions its accounts in an external ledger, accepts charges from a tenant, records each payment idempotently, and hands the follow-up work (an accounting entry for the ledger) to a **transactional outbox** written in the same database transaction. Settlement and payout records are modelled alongside.

> **Status: early work in progress.** The idempotent charge path and the outbox write exist. The charge flow is still scaffolding taken from a design document, with hard-coded placeholder values, and nothing yet dispatches the outbox. This README records what exists today and what is next. It is a portfolio project on a single service and a single PostgreSQL instance; it has no real card-processor integration and no PCI-DSS claims.

## Why it exists

A gateway sits between a client that wants an answer and systems that fail independently. This project focuses on two reliability problems first:

- a client retries a charge after a timeout, so the gateway must not capture it twice;
- a payment is stored but the message to the next system is lost, so the payment and the message must be written atomically.

## Progress so far

Reconstructed from the commit history and the code:

1. First commit, README drafts and unit tests for payments.
2. Tenant and user registration; charges API started.
3. **Transactional outbox implemented** (table, entity, `SKIP LOCKED` claim query, dead-letter status).
4. Ledger integration: token service, REST client, and an account-setup step that creates the gateway's chart of accounts in the ledger.
5. Testcontainers tests for the ledger client.

## What works today

Legend: ✅ built · 🟡 in progress (partly built) · 🔲 planned

| Capability | Status | Evidence |
|---|---|---|
| REST API: setup, user onboarding, charge, settlement | 🟡 | `PaymentController` under `/api/v1`; charge is the most complete |
| Charge de-duplication with an inbox table: `INSERT ... ON CONFLICT (tenant_id, message_id) DO NOTHING` | ✅ | `InboxRepository`, `PaymentService.charge` |
| Replay returns the stored payment | ✅ | `findByTenantIdAndIdempotencyKey` when 0 rows inserted |
| Unique idempotency keys on payments, payouts and outbox; unique `provider_ref` | ✅ | `V1__init_payment_gateway.sql` |
| Payment, inbox row and outbox row written in one `@Transactional` method | ✅ | `PaymentService.charge` |
| Outbox model (`PENDING` / `SENT` / `DEAD_LETTER`), `next_attempt_at` index, `SKIP LOCKED` claim query | ✅ | `Outbox`, `idx_outbox_pending`, `OutboxRepository` |
| Ledger account provisioning with token refresh on `401` | ✅ | `PaymentService.setup`, `LedgerTokenService`, `LedgerClient` |
| Ledger client and wallet client configured | ✅ | `HttpClientConfig` |
| Ledger-client tests on Testcontainers PostgreSQL | ✅ | `LedgerClientTest` (7) |
| Charge computes ledger lines from the request | 🟡 | currently hard-coded to the design document's example (103.00 / 101.50 / 1.50) |
| Notification to the wallet after capture | 🟡 | written, then commented out in `charge` |
| Outbox dispatcher (poller that sends rows) | 🔲 | no `@Scheduled` consumer in this repo yet |
| Fee calculation | 🔲 | `fee` is taken from the request |
| Webhook signing or verification | 🔲 | not present |
| Payment state machine, provider integration, reconciliation | 🔲 | |
| Redis | 🔲 | dependency and properties present; no code uses it yet |

## Architecture

```mermaid
flowchart TD
    T[Tenant / wallet client] -->|POST /gateway/v1/charges| A[Gateway API]
    A --> DB[(PostgreSQL<br/>payments · payouts · inbox · outbox)]
    S[setup] -->|create accounts| L[External ledger service]
    DB -.dispatcher planned.-> L
    DB -.wallet notification planned.-> W[Wallet webhook]
```

## Charge flow

```mermaid
sequenceDiagram
    participant C as Client
    participant G as Gateway
    participant DB as PostgreSQL

    C->>G: POST /api/v1/gateway/v1/charges (tenantId, idempotencyKey, amount, fee)
    G->>DB: BEGIN
    G->>DB: INSERT inbox (tenant_id, message_id) ON CONFLICT DO NOTHING
    alt 0 rows inserted (duplicate)
        G->>DB: SELECT payment by (tenant_id, idempotency_key)
        G-->>C: stored payment
    else new
        G->>DB: INSERT payment (status CAPTURED)
        G->>DB: INSERT outbox (ledger entry)
        G->>DB: COMMIT
        G-->>C: payment id and status
    end
    Note over DB: Dispatcher to deliver the outbox row is the next piece
```

## Design decisions

| Decision | Alternative rejected | Why |
|---|---|---|
| Inbox row as the idempotency guard with `ON CONFLICT DO NOTHING` | Select, then insert | The database arbitrates concurrent duplicates |
| Return the stored payment on replay | Return an error | A retrying client gets the answer it missed |
| Payment and outbox rows in one transaction | Call the ledger inline | No state where the payment exists but the message is lost |
| `SKIP LOCKED` claim query, attempt cap and dead-letter status | Single poller, unlimited retries | Several instances can drain the outbox; poison messages become visible |
| Tenant-scoped idempotency (`tenant_id`, key) | Global keys | One tenant's keys cannot collide with another's |
| Gateway provisions its own chart of accounts in the ledger | Manual set-up | Repeatable tenant bootstrap |

## API

Base path `/api/v1`.

| Endpoint | Purpose |
|---|---|
| `GET /setup` | Development bootstrap: creates ledger accounts |
| `POST /onboarding/user` | Create a user |
| `POST /gateway/v1/charges` | Create a charge |
| `POST gateway/settlement` | Settlement (mapping lacks a leading slash; confirm the resolved path) |

```bash
curl -X POST http://localhost:8082/api/v1/gateway/v1/charges \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{
    "tenantId": "<tenant-uuid>",
    "idempotencyKey": "d0000000-0000-0000-0000-000000000001",
    "amount": 10000,
    "fee": 300
  }'
```

Amounts are `long` minor units. <!-- VERIFY: auth on /charges, port, remaining request fields. -->

## Work in progress

- **Make the charge flow real.** Build the ledger entry from `request.amount()` and `request.fee()` instead of the hard-coded 10,300 / 10,150 / 150, and generate a fresh ledger idempotency key per charge. The current code reuses one constant key for every charge, so a second charge would hit the unique outbox constraint.
- **Outbox dispatcher:** a `@Scheduled` poller using the existing `SKIP LOCKED` query, with backoff and the dead-letter path.
- **Re-enable the wallet notification** (`charge.captured`) as a second outbox row, signed with HMAC.
- **Tenant handling:** account lookups by name (`findByName`) are not tenant-scoped, and a TODO notes a mismatch between the configured tenant and the request tenant.
- **Ledger path:** the outbox targets `/api/v1/ledgers/transactions`, but the ledger currently exposes `/api/v1/ledger/entries`.

## Known issues (being tracked)

- Charge amounts, ledger idempotency key and account lines are hard-coded (see above).
- No dispatcher, so queued messages are not yet sent.
- `fee` comes from the caller; no server-side fee engine.
- A replay with a different amount and the same key returns the original payment without flagging the mismatch.
- No payment state machine; `status` is set directly to `CAPTURED` without a provider call.
- Endpoint quirks: `gateway/settlement` has no leading slash, the charge path repeats a version prefix, `/setup` is a bootstrap helper.
- The migration contains several `CREATE TABLE payments` statements (likely alternatives left in the file); clean up before relying on a fresh database.
- Database and ledger passwords are in `application.properties`.

## Roadmap

1. Real charge flow, per-charge ledger idempotency key, test that two different charges succeed and a repeated one does not duplicate.
2. Outbox dispatcher, then a fault-injection test (stop the process after commit, restart, message delivered).
3. Server-side fee engine with a test that `fee + net = gross`.
4. Request-hash check on replay.
5. Payment state machine with compare-and-set transitions.
6. Signed notifications to the wallet; reconciliation against a provider settlement file.
7. Secrets to environment variables; CI on every push.

## Testing

```bash
./mvnw test        # Docker required for Testcontainers
```

Current coverage: seven ledger-client tests and a Spring context-load test. The charge path needs its own tests.

## Related projects

Separate repositories this service integrates with: [double_entry_ledger](https://github.com/gregomebije1/double_entry_ledger) and [wallet-engine](https://github.com/gregomebije1/wallet-engine).
