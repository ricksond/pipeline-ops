# PipelineOps Database Schema

**Document status:** Initial design  
**Database:** PostgreSQL  
**Database access:** SQLx (Rust)  
**Architecture:** Relational database  
**Primary identifier strategy:** UUID  
**Timestamp strategy:** `TIMESTAMPTZ`, stored and communicated in UTC

---

## 1. Purpose

This document defines the initial relational database design for PipelineOps.

The database is the source of truth for:

- User accounts and dashboard sessions.
- External API credentials.
- Registered pipelines.
- Pipeline execution history.
- Execution logs.
- Reliability incidents.
- Idempotency records.

The schema is designed around the API contract in `docs/api/API_CONTRACT.md`.

PipelineOps does not execute or schedule external workloads. It stores and analyzes execution information reported by external systems.

## 2. Database design principles

### 2.1 Relational structure

Each table has one primary responsibility. Relationships are established using primary keys and foreign keys.

### 2.2 Data integrity

Important business rules are enforced through:

- `NOT NULL` constraints.
- Primary keys.
- Foreign keys.
- Unique constraints and indexes.
- Check constraints.
- Transactions.

Application validation in Rust complements database constraints; it does not replace them.

### 2.3 Identifier strategy

Use PostgreSQL `UUID` identifiers for primary keys.

Example:

`550e8400-e29b-41d4-a716-446655440000`

UUIDs provide globally unique identifiers without requiring clients to know database sequence values.

PostgreSQL can generate identifiers using `gen_random_uuid()`.

### 2.4 Timestamp strategy

Use `TIMESTAMPTZ` for timestamps.

Application and API timestamps use UTC and RFC 3339 formatting.

Examples:

- `created_at`
- `updated_at`
- `started_at`
- `finished_at`
- `expires_at`

Database defaults should use `CURRENT_TIMESTAMP` where appropriate. PostgreSQL does not automatically change an `updated_at` column on row updates. Rust update operations must set `updated_at` explicitly, or a database trigger must be introduced; the implementation will choose one consistent approach.

### 2.5 JSON data

Use PostgreSQL `JSONB` for flexible metadata fields.

JSONB is appropriate for optional metadata that varies between pipelines or executions.

It should not replace relational columns for information that needs consistent validation, joins, filtering, or indexing.

---

## 3. Entity relationship overview

```mermaid
erDiagram
    USERS ||--o{ SESSIONS : has
    USERS ||--o{ API_CREDENTIALS : issues
    USERS ||--o{ PIPELINES : owns
    API_CREDENTIALS ||--o{ IDEMPOTENCY_KEYS : scopes
    PIPELINES ||--o{ EXECUTIONS : has
    EXECUTIONS ||--o{ EXECUTION_LOGS : contains
    PIPELINES ||--o{ INCIDENTS : experiences
    EXECUTIONS o|--o{ INCIDENTS : may_cause

    USERS {
        uuid id PK
        text email
        text password_hash
        timestamptz created_at
        timestamptz updated_at
    }

    SESSIONS {
        uuid id PK
        uuid user_id FK
        text token_hash
        timestamptz expires_at
        timestamptz revoked_at
        timestamptz created_at
    }

    API_CREDENTIALS {
        uuid id PK
        uuid user_id FK
        text name
        text token_hash
        timestamptz last_used_at
        timestamptz expires_at
        timestamptz revoked_at
        text[] scopes
        timestamptz created_at
    }

    PIPELINES {
        uuid id PK
        uuid owner_id FK
        text name
        text description
        integer expected_interval_seconds
        integer overdue_grace_period_seconds
        boolean is_active
        jsonb metadata
        timestamptz created_at
        timestamptz updated_at
    }

    EXECUTIONS {
        uuid id PK
        uuid pipeline_id FK
        text external_run_id
        text status
        timestamptz started_at
        timestamptz finished_at
        text error_message
        text error_code
        jsonb metadata
        timestamptz created_at
        timestamptz updated_at
    }

    EXECUTION_LOGS {
        uuid id PK
        uuid execution_id FK
        text level
        text message
        timestamptz timestamp
        timestamptz created_at
    }

    INCIDENTS {
        uuid id PK
        uuid pipeline_id FK
        uuid execution_id FK
        text type
        text status
        text description
        timestamptz opened_at
        timestamptz resolved_at
        timestamptz created_at
        timestamptz updated_at
    }

    IDEMPOTENCY_KEYS {
        uuid id PK
        uuid credential_id FK
        text key
        text request_hash
        text operation_scope
        integer response_status
        jsonb response_body
        uuid resource_id
        timestamptz created_at
        timestamptz expires_at
    }
```

---

## 4. Table definitions

### 4.1 `users`

Stores registered PipelineOps dashboard users.

| Column | Type | Constraints | Purpose |
|---|---|---|---|
| `id` | UUID | Primary key | User identifier |
| `email` | TEXT | Not null | User email |
| `password_hash` | TEXT | Not null | Secure password hash |
| `created_at` | TIMESTAMPTZ | Not null, default now | Creation timestamp |
| `updated_at` | TIMESTAMPTZ | Not null, default now | Last update timestamp |

Rules:

- Email addresses must be normalized consistently.
- Email addresses must be unique without regard to letter case.
- Passwords must never be stored as plaintext.
- Password hashing should use a dedicated password-hashing algorithm.

A unique index on `LOWER(email)` enforces case-insensitive uniqueness.

### 4.2 `sessions`

Stores dashboard authentication sessions.

| Column | Type | Constraints | Purpose |
|---|---|---|---|
| `id` | UUID | Primary key | Session identifier |
| `user_id` | UUID | Foreign key to users, not null | Session owner |
| `token_hash` | TEXT | Unique, not null | Hash of session token |
| `expires_at` | TIMESTAMPTZ | Not null | Session expiration |
| `revoked_at` | TIMESTAMPTZ | Nullable | Revocation timestamp |
| `created_at` | TIMESTAMPTZ | Not null, default now | Creation timestamp |

Rules:

- Store a hash of the session token, not the original token.
- A session is valid only if it has not expired or been revoked.
- Sessions must be revocable on logout.
- Expired sessions can be cleaned up by a background process.

The foreign key to `users` uses `ON DELETE CASCADE`, because sessions should not survive deletion of their account.

### 4.3 `api_credentials`

Stores credentials for external integrations.

| Column | Type | Constraints | Purpose |
|---|---|---|---|
| `id` | UUID | Primary key | Credential identifier |
| `user_id` | UUID | Foreign key to users, not null | Credential owner |
| `name` | TEXT | Not null | Human-readable credential name |
| `token_hash` | TEXT | Unique, not null | Hash of secret credential |
| `last_used_at` | TIMESTAMPTZ | Nullable | Last successful use |
| `expires_at` | TIMESTAMPTZ | Nullable | Optional expiration |
| `revoked_at` | TIMESTAMPTZ | Nullable | Revocation timestamp |
| `scopes` | TEXT[] | Not null, default empty array | Permitted API operations |
| `created_at` | TIMESTAMPTZ | Not null, default now | Creation timestamp |

Initial scopes include `executions:write` and `logs:write`. Scopes limit the operations a credential may perform; they do not replace ownership checks. In the MVP, a credential may access only the issuing user's pipelines.

Rules:

- The original secret is shown only when initially issued.
- The database stores only its secure hash.
- Revoked or expired credentials cannot authenticate.
- Each credential belongs to a user.
- Credentials are revocable and may have an optional expiration.
- Credential scopes restrict permitted operations.
- Resource ownership is still checked for every request; credentials cannot access another user's pipelines.

### 4.4 `pipelines`

Stores registered pipeline definitions.

| Column | Type | Constraints | Purpose |
|---|---|---|---|
| `id` | UUID | Primary key | Pipeline identifier |
| `owner_id` | UUID | Foreign key to users, not null | Pipeline owner |
| `name` | TEXT | Not null | Pipeline name |
| `description` | TEXT | Nullable | Description |
| `expected_interval_seconds` | INTEGER | Not null, greater than zero | Expected execution interval |
| `overdue_grace_period_seconds` | INTEGER | Not null, greater than or equal to zero | Additional overdue tolerance |
| `is_active` | BOOLEAN | Not null, default true | Whether new executions are accepted |
| `metadata` | JSONB | Not null, default empty object | Flexible pipeline metadata |
| `created_at` | TIMESTAMPTZ | Not null, default now | Creation timestamp |
| `updated_at` | TIMESTAMPTZ | Not null, default now | Last update timestamp |

Rules:

- Each pipeline belongs to one user.
- Expected intervals must be positive.
- Grace periods cannot be negative.
- Deactivated pipelines remain in the database.
- Deactivated pipelines cannot accept new executions.
- Metadata is for additional attributes, not core relational fields.

The `owner_id` relationship will support authorization checks.

### 4.5 `executions`

Stores individual pipeline execution records.

| Column | Type | Constraints | Purpose |
|---|---|---|---|
| `id` | UUID | Primary key | Execution identifier |
| `pipeline_id` | UUID | Foreign key to pipelines, not null | Parent pipeline |
| `external_run_id` | TEXT | Nullable | Identifier from external system |
| `status` | TEXT | Not null, constrained values | Execution status |
| `started_at` | TIMESTAMPTZ | Nullable initially | Execution start |
| `finished_at` | TIMESTAMPTZ | Nullable | Execution finish |
| `error_message` | TEXT | Nullable | Failure description |
| `error_code` | TEXT | Nullable | Machine-readable failure code |
| `metadata` | JSONB | Not null, default empty object | Execution-specific metadata |
| `created_at` | TIMESTAMPTZ | Not null, default now | Record creation |
| `updated_at` | TIMESTAMPTZ | Not null, default now | Last update |

Allowed statuses:

- `pending`
- `running`
- `completed`
- `failed`
- `cancelled`

Rules:

- Each execution belongs to one pipeline.
- The API start endpoint creates an execution directly in `running`; `pending` is reserved for a future workflow that registers an execution before it starts.
- `finished_at` is null while the execution is nonterminal.
- Completed, failed, and cancelled executions must have a finish timestamp.
- Failed executions should contain failure details.
- Terminal executions cannot be changed through ordinary reporting operations.
- Execution duration is derived from `started_at` and `finished_at`; it does not need to be stored as a separate authoritative value.
- `external_run_id`, when supplied, must be unique within its pipeline. Enforce this with a partial unique index on `(pipeline_id, external_run_id)` where `external_run_id IS NOT NULL`.

The database should enforce valid status values using a CHECK constraint.

The application service will enforce valid state transitions. A CHECK constraint alone cannot guarantee that a row was changed through an allowed previous-to-next transition.

**Note:** The API's start endpoint creates a running execution. The pending state is reserved for future use cases where an execution is registered before it actually starts.

### 4.6 `execution_logs`

Stores diagnostic messages associated with executions.

| Column | Type | Constraints | Purpose |
|---|---|---|---|
| `id` | UUID | Primary key | Log entry identifier |
| `execution_id` | UUID | Foreign key to executions, not null | Parent execution |
| `level` | TEXT | Not null, constrained values | Severity |
| `message` | TEXT | Not null | Log message |
| `timestamp` | TIMESTAMPTZ | Not null | Original event timestamp |
| `created_at` | TIMESTAMPTZ | Not null, default now | Ingestion timestamp |

Supported levels:

- `DEBUG`
- `INFO`
- `WARN`
- `ERROR`

Two timestamps are intentionally used:

- `timestamp`: when the external system says the event occurred.
- `created_at`: when PipelineOps stored the record.

This distinction helps investigate delayed log delivery.

Logs should be immutable after ingestion in the initial implementation. Corrections or retention policies can be considered separately.

### 4.7 `incidents`

Stores reliability incidents detected by PipelineOps.

| Column | Type | Constraints | Purpose |
|---|---|---|---|
| `id` | UUID | Primary key | Incident identifier |
| `pipeline_id` | UUID | Foreign key to pipelines, not null | Affected pipeline |
| `execution_id` | UUID | Nullable foreign key to executions | Related execution, if applicable |
| `type` | TEXT | Not null, constrained values | Incident category |
| `status` | TEXT | Not null, constrained values | Incident state |
| `description` | TEXT | Not null | Incident details |
| `opened_at` | TIMESTAMPTZ | Not null | Detection time |
| `resolved_at` | TIMESTAMPTZ | Nullable | Resolution time |
| `created_at` | TIMESTAMPTZ | Not null, default now | Record creation |
| `updated_at` | TIMESTAMPTZ | Not null, default now | Last update |

Initial incident types:

- `execution_failure`
- `pipeline_overdue`

Initial statuses:

- `open`
- `acknowledged`
- `resolved`

Rules:

- An incident belongs to a pipeline.
- An execution-failure incident can reference the execution that failed.
- An overdue incident may have no execution reference.
- Resolved incidents retain their history.
- `resolved_at` is populated when the incident is resolved.

Active incidents are those with status `open` or `acknowledged`. Partial unique indexes must prevent duplicate active incidents for the same condition:

- At most one active `execution_failure` incident per execution.
- At most one active `pipeline_overdue` incident per pipeline.

A resolved incident does not prevent a later incident for the same execution or pipeline. The application must ensure that the incident's type and nullable `execution_id` are consistent.

### 4.8 `idempotency_keys`

Stores the results of previously processed integration requests.

| Column | Type | Constraints | Purpose |
|---|---|---|---|
| `id` | UUID | Primary key | Record identifier |
| `credential_id` | UUID | Foreign key to API credentials, not null | Client scope |
| `key` | TEXT | Not null | Client-generated idempotency key |
| `request_hash` | TEXT | Not null | Fingerprint of request |
| `operation_scope` | TEXT | Not null | Operation and resource scope |
| `response_status` | INTEGER | Not null | Original HTTP status |
| `response_body` | JSONB | Not null | Original response |
| `resource_id` | UUID | Nullable | Created or affected resource |
| `created_at` | TIMESTAMPTZ | Not null, default now | Creation timestamp |
| `expires_at` | TIMESTAMPTZ | Not null | Expiration timestamp |

A unique constraint must exist on:

`(credential_id, key)`

Rules:

1. The first request claims the key and processes the operation.
2. The resulting status and response are stored.
3. A duplicate request with the same key and same fingerprint returns the original result.
4. A duplicate key with a different fingerprint returns `409 Conflict`.
5. Concurrent duplicate requests must not create multiple executions.
6. Expired records may be cleaned up according to the retention policy.

The fingerprint must be computed by the server and account for the HTTP method, operation scope, and canonical request content. The server must not trust a fingerprint supplied by the client.

The MVP uses synchronous transaction-based processing. The idempotency claim, business operation, and stored response are committed atomically in one database transaction. If the transaction fails, all of these changes roll back. A concurrent request using the same key is serialized through the unique constraint; after the first transaction commits, the duplicate reads and returns the stored response. A separately committed `in_progress` state is not required for this synchronous design.

The initial retention target is at least 30 days, subject to the supported client retry window.

---

## 5. Relationships and deletion behavior

| Parent | Child | Relationship | Deletion policy |
|---|---|---|---|
| Users | Sessions | One-to-many | Cascade |
| Users | API credentials | One-to-many | Revoke or cascade according to account deletion policy |
| Users | Pipelines | One-to-many | Preserve history; account deletion requires an explicit policy |
| API credentials | Idempotency keys | One-to-many | Retain until expiry or credential cleanup policy |
| Pipelines | Executions | One-to-many | Restrict physical deletion |
| Executions | Execution logs | One-to-many | Restrict physical deletion |
| Pipelines | Incidents | One-to-many | Restrict physical deletion |
| Executions | Incidents | One-to-many, optional relationship | Preserve incident history |

Pipelines and executions should not be physically deleted during ordinary user operations.

The initial product behavior is deactivation, not destructive deletion.

Account deletion and data retention will require a separate explicit policy.

---

## 6. Index strategy

Indexes should be selected based on the queries the application actually performs.

Initial proposed indexes:

| Table | Index | Reason |
|---|---|---|
| users | Unique index on `LOWER(email)` | Case-insensitive login lookup |
| sessions | Unique index on `token_hash` | Session lookup |
| sessions | Index on `(user_id, expires_at)` | Session cleanup and user session lookup |
| api_credentials | Unique index on `token_hash` | Credential authentication |
| api_credentials | Index on `user_id` | Credential management |
| pipelines | Index on `(owner_id, created_at DESC, id DESC)` | List a user's pipelines |
| executions | Partial unique index on `(pipeline_id, external_run_id)` where `external_run_id IS NOT NULL` | Prevent duplicate external run identifiers within a pipeline |
| executions | Index on `(pipeline_id, created_at DESC, id DESC)` | Cursor pagination by pipeline |
| executions | Index on `(created_at DESC, id DESC)` | Global execution history |
| executions | Index on `(pipeline_id, status, created_at DESC, id DESC)` | Filter executions by pipeline and status |
| execution_logs | Index on `(execution_id, timestamp DESC, id DESC)` | Retrieve logs for an execution |
| incidents | Partial unique index on `execution_id` for active `execution_failure` incidents | Prevent duplicate active failure incidents |
| incidents | Partial unique index on `pipeline_id` for active `pipeline_overdue` incidents | Prevent duplicate active overdue incidents |
| incidents | Index on `(pipeline_id, status, opened_at DESC)` | Retrieve pipeline incidents |
| incidents | Index on `(status, opened_at DESC)` | Retrieve open incidents |
| idempotency_keys | Unique constraint on `(credential_id, key)` | Prevent duplicate operations |
| idempotency_keys | Index on `expires_at` | Expired record cleanup |

These are initial candidates, not a claim that every index is necessary.

We will later use `EXPLAIN ANALYZE` and representative data to measure query performance and revise the index strategy.

Indexes improve some reads but add storage and write overhead.

---

## 7. Cursor pagination and database ordering

Execution history is ordered by:

1. `created_at DESC`
2. `id DESC`

The ID provides a deterministic tie-breaker when timestamps match.

A conceptual SQL query for the first page:

```sql
SELECT *
FROM executions
WHERE pipeline_id = $1
ORDER BY created_at DESC, id DESC
LIMIT $2;
```

For subsequent pages, the cursor identifies the last record from the previous page:

```sql
SELECT *
FROM executions
WHERE pipeline_id = $1
  AND (created_at, id) < ($2, $3)
ORDER BY created_at DESC, id DESC
LIMIT $4;
```

The comparison uses the same ordering columns to retrieve records after the cursor in descending order.

The actual implementation must also preserve all requested filters and authorization constraints in every page query. A cursor must never allow a caller to retrieve records outside their authorized resource set.

The server will validate and decode the opaque cursor. Clients must not construct or modify cursor contents.

---

## 8. Transaction boundaries

Transactions protect related database operations.

### 8.1 Starting an execution

The operation must coordinate:

1. Verify the API credential, its scopes, and its issuing user's ownership of the pipeline.
2. Verify that the pipeline exists and is active.
3. Begin a database transaction and claim the idempotency key.
4. Create the execution.
5. Store the original response against the idempotency key.
6. Commit the transaction.

The idempotency claim, execution creation, and stored response must be part of the same transaction. If any database operation fails, the entire transaction rolls back. A concurrent request with the same key waits on the unique constraint; after the first transaction commits, it reads and returns the original response. If the request fingerprint differs, it returns a conflict.

### 8.2 Completing or failing an execution

The operation must:

1. Verify access to the execution.
2. Verify the current status permits the requested transition.
3. Update the status and finish timestamp.
4. Store any relevant failure details.
5. Commit the transaction.

Incident creation will eventually be coordinated with execution failure processing. If we later publish events to external message consumers, a transactional outbox may be required to prevent database changes and message publication from becoming inconsistent.

### 8.3 Resolving an incident

The operation must:

1. Verify the caller's permission.
2. Verify the incident is not already resolved.
3. Update its status.
4. Record the resolution timestamp.
5. Commit the transaction.

---

## 9. Data integrity rules

The database must enforce:

- Unique user emails, case-insensitively.
- Unique session token hashes.
- Unique API credential hashes.
- API credential scopes stored as a non-null array.
- Valid execution statuses.
- Valid incident types and statuses.
- Positive expected execution intervals.
- Nonnegative grace periods.
- Valid foreign-key relationships.
- Unique idempotency keys within credential scope.
- Unique external run IDs within a pipeline when supplied, using a partial unique index.
- At most one active execution-failure incident per execution.
- At most one active pipeline-overdue incident per pipeline.
- Valid timestamps and required fields.

The application must additionally enforce:

- Ownership and authorization, including the issuing user's ownership boundary for API credentials.
- Credential scope checks.
- Timestamp validation: a finish timestamp must not precede its start timestamp; event timestamps must be validated against reasonable clock-skew and future-time bounds.
- Allowed execution state transitions.
- Valid request payloads.
- Idempotency request fingerprint matching.
- Credential expiration and revocation.
- Business rules for incident lifecycle.

---

## 10. Deferred design decisions

The following are intentionally not part of the initial schema:

- Organizations and complex multi-tenancy.
- Role-based permission tables beyond the initial ownership model.
- Cron expression schedules.
- Separate background job and event tables.
- Notification delivery records.
- Webhook subscriptions.
- Advanced log partitioning and archival.
- Cache tables.
- Data warehouse analytics tables.

These should be introduced when real requirements justify them.

---

## 11. Implementation plan

Database implementation will proceed incrementally.

1. Configure PostgreSQL locally.
2. Introduce SQLx and database connectivity.
3. Create the initial migration.
4. Implement and test user and authentication persistence.
5. Implement pipeline persistence.
6. Implement execution persistence and lifecycle constraints.
7. Implement execution logs.
8. Implement idempotency with PostgreSQL uniqueness and transactions.
9. Implement incidents and overdue detection.
10. Add and benchmark indexes using realistic query patterns.

Each migration will be version-controlled and tested.

Database schema changes must be made through migrations rather than manual production database edits.

The Rust application must use SQLx connection pooling and parameterized queries.

---

## 12. Open questions for implementation review

Before the first migration, confirm:

- Exact maximum values for expected intervals and grace periods.
- Whether log retention should be configurable.
- The account deletion and historical-data retention policy.
- Whether execution event reporting should support out-of-order delivery.
- The final cursor encoding and integrity strategy.

### 12.1 Overdue detection semantics

For the MVP, overdue detection is based on the most recently reported execution start time:

`latest started_at + expected_interval_seconds + overdue_grace_period_seconds`

If the current time passes that threshold without a newer execution starting, the pipeline is overdue. If a pipeline has no reported executions yet, use its `created_at` as the initial baseline for this calculation. A run that started on time but has not finished is not overdue under this definition. Long-running execution detection is a separate future monitoring condition.

Execution event timestamps such as `started_at` and `finished_at` represent when the external event occurred. `created_at` represents when PipelineOps received and stored the record. Keep these meanings separate. Validate event timestamps, including that a finish time does not precede its start time, and define reasonable limits for clock skew and future timestamps during implementation.

The schema should be reviewed against the API contract before implementation begins.