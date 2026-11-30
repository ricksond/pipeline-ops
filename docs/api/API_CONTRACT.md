# PipelineOps API Contract

**Document status:** Initial design  
**API version:** v1  
**Base path:** `/api/v1`  
**Backend:** Rust + Axum  
**Database:** PostgreSQL

---

## 1. Purpose

This document defines the HTTP API contract for PipelineOps.

PipelineOps is a pipeline observability and reliability platform. It allows users to register pipelines, monitor executions, inspect logs, and identify failures or overdue runs.

PipelineOps does not execute or schedule ETL workloads. External systems such as Apache Airflow and custom Python applications execute pipelines and report their activity to PipelineOps.

This contract defines the endpoints, request and response formats, authentication requirements, validation rules, error responses, pagination behavior, and idempotency requirements.

## 2. API conventions

### 2.1 Base URL and versioning

All endpoints use the `/api/v1` prefix.

Example:

`GET /api/v1/pipelines`

API versioning allows future breaking changes to be introduced without immediately breaking existing integrations.

### 2.2 Data format

- Requests and responses use JSON unless otherwise specified.
- JSON request bodies use `Content-Type: application/json`.
- Timestamps use ISO 8601 / RFC 3339 format in UTC.
- Identifiers are UUIDs serialized as standard UUID strings. Clients should treat them as opaque values and must not construct or infer them.
- Field names use `snake_case`.
- Durations and intervals are expressed in seconds unless specified otherwise.
- Event timestamps supplied by integrations describe when an event occurred; server-managed `created_at` timestamps describe when PipelineOps received the event.
- Completion, failure, and cancellation timestamps must not precede the execution's start timestamp. The server validates reasonable clock-skew and future-time bounds.

Example timestamp:

`2026-11-29T15:30:00Z`

### 2.3 HTTP status codes

| Status | Meaning |
|---|---|
| 200 | Request succeeded |
| 201 | Resource created |
| 202 | Request accepted for asynchronous processing |
| 204 | Request succeeded without a response body |
| 400 | Malformed request |
| 401 | Authentication required or invalid |
| 403 | Authenticated but not authorized |
| 404 | Resource not found |
| 409 | Conflict with current resource state or idempotency key |
| 422 | Request is valid JSON but violates validation rules |
| 429 | Rate limit exceeded |
| 500 | Unexpected server error |
| 503 | Service temporarily unavailable |

## 3. Authentication and authorization

PipelineOps supports two distinct client types.

### 3.1 Dashboard users

Dashboard users authenticate through the Next.js frontend.

The initial design uses server-managed sessions and secure cookies.

Cookie requirements:

- `HttpOnly` to prevent JavaScript from reading the session cookie.
- `Secure` in production so cookies are sent over HTTPS.
- An appropriate `SameSite` policy.
- CSRF protection for state-changing requests where required by the chosen deployment and cookie configuration.

The backend validates the session on protected requests.

### 3.2 External integrations

Automated clients, including Airflow and the future Python SDK, authenticate using revocable API credentials.

Credentials are sent using:

`Authorization: Bearer <api_credential>`

Credentials must be stored securely, shown only when initially issued, and revocable by authorized users.

The database should store a secure credential hash rather than the original secret. Each credential has explicit operation scopes, such as `executions:write` and `logs:write`. In the MVP, a credential is limited to pipelines owned by the user who issued it; scopes do not bypass resource ownership checks.

### 3.3 Authorization

Authentication answers: "Who is making this request?"

Authorization answers: "Is this client allowed to perform this operation on this resource?"

The backend must verify resource ownership or an explicitly granted permission before allowing access.

A client must not be able to access another user's pipelines or executions merely by changing an ID in a URL.

## 4. Authentication endpoints

| Method | Endpoint | Purpose | Success |
|---|---|---|---|
| POST | `/auth/register` | Register a user | 201 |
| POST | `/auth/login` | Authenticate and establish a session | 200 |
| POST | `/auth/logout` | End the current session | 204 |
| GET | `/auth/me` | Retrieve the authenticated user | 200 |
| POST | `/api-credentials` | Create an integration credential | 201 |
| GET | `/api-credentials` | List the user's integration credentials | 200 |
| DELETE | `/api-credentials/{credential_id}` | Revoke an integration credential | 204 |

Registration request:

`POST /api/v1/auth/register`

```json
{
  "email": "user@example.com",
  "password": "example-password"
}
```

Login request:

`POST /api/v1/auth/login`

```json
{
  "email": "user@example.com",
  "password": "example-password"
}
```

Current user response:

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "email": "user@example.com",
  "created_at": "2026-11-29T15:30:00Z"
}
```

Passwords must never be returned in API responses or stored as plaintext.

### 4.1 API credential management

Credential management endpoints require an authenticated dashboard session and operate only on credentials issued by the current user.

- `POST /api/v1/api-credentials` creates a credential. The plaintext secret is returned once in the creation response and must not be stored by the server.
- `GET /api/v1/api-credentials` lists the current user's credentials, including metadata and scopes, but never returns the secret or its hash.
- `DELETE /api/v1/api-credentials/{credential_id}` revokes a credential. Revoked credentials immediately stop authenticating.

Credential creation accepts a human-readable name, optional expiration, and requested scopes. The server validates requested scopes and returns the generated secret only once. The initial supported scopes are `executions:write` and `logs:write`.

## 5. Pipeline endpoints

Pipelines represent registered workloads that external systems execute.

| Method | Endpoint | Purpose | Success |
|---|---|---|---|
| POST | `/pipelines` | Register a pipeline | 201 |
| GET | `/pipelines` | List accessible pipelines | 200 |
| GET | `/pipelines/{pipeline_id}` | Retrieve a pipeline | 200 |
| PATCH | `/pipelines/{pipeline_id}` | Update pipeline details or active status | 200 |

### 5.1 Register a pipeline

`POST /api/v1/pipelines`

Request:

```json
{
  "name": "Retail Sales ETL",
  "description": "Daily retail sales ingestion pipeline",
  "expected_interval_seconds": 86400,
  "overdue_grace_period_seconds": 3600,
  "metadata": {
    "environment": "production",
    "team": "analytics"
  }
}
```

The expected interval represents how frequently the pipeline is expected to run.

For example, `86400` means 24 hours.

The overdue grace period allows additional time before the pipeline is classified as overdue.

The backend must validate that interval and grace-period values are positive and within configured limits.

Response:

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440001",
  "name": "Retail Sales ETL",
  "description": "Daily retail sales ingestion pipeline",
  "expected_interval_seconds": 86400,
  "overdue_grace_period_seconds": 3600,
  "is_active": true,
  "metadata": {
    "environment": "production",
    "team": "analytics"
  },
  "created_at": "2026-11-29T15:30:00Z",
  "updated_at": "2026-11-29T15:30:00Z"
}
```

### 5.2 List pipelines

`GET /api/v1/pipelines`

Supported query parameters:

| Parameter | Purpose |
|---|---|
| `limit` | Maximum number of results |
| `cursor` | Continue from a previous page |
| `is_active` | Filter by active status |

Example:

`GET /api/v1/pipelines?limit=20&is_active=true`

The response contains a list of pipelines and pagination metadata.

### 5.3 Retrieve and update a pipeline

`GET /api/v1/pipelines/{pipeline_id}` retrieves a specific pipeline.

`PATCH /api/v1/pipelines/{pipeline_id}` updates only the supplied fields. The patch may include `is_active: false` to deactivate a pipeline or `is_active: true` to reactivate it.

Example update:

```json
{
  "description": "Updated daily retail ingestion pipeline",
  "expected_interval_seconds": 43200
}
```

A PATCH request must not unintentionally reset fields that were omitted.

### 5.4 Activate and deactivate a pipeline

Pipeline activation is managed through `PATCH /api/v1/pipelines/{pipeline_id}` by setting `is_active` to `false` or `true`. There is no pipeline DELETE endpoint in the MVP.

Deactivation preserves historical executions, logs, and incidents. A deactivated pipeline cannot accept new executions, but its history remains accessible according to the caller's permissions. A pipeline can be reactivated by setting `is_active` to `true`.

## 6. Execution endpoints

An execution represents one individual run of a registered pipeline.

Supported execution statuses:

- `pending`
- `running`
- `completed`
- `failed`
- `cancelled`

The backend is responsible for validating all state transitions.

### 6.1 Start an execution

`POST /api/v1/pipelines/{pipeline_id}/executions`

Required headers:

```http
Authorization: Bearer <api_credential>
Idempotency-Key: <unique-client-generated-key>
Content-Type: application/json
```

Request:

```json
{
  "external_run_id": "airflow-run-20261129-001",
  "started_at": "2026-11-29T15:30:00Z",
  "metadata": {
    "environment": "production"
  }
}
```

`external_run_id` identifies the execution in the external system and may be used to correlate events.

Response:

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440002",
  "pipeline_id": "550e8400-e29b-41d4-a716-446655440001",
  "external_run_id": "airflow-run-20261129-001",
  "status": "running",
  "started_at": "2026-11-29T15:30:00Z",
  "created_at": "2026-11-29T15:30:00Z"
}
```

Success status: `201 Created`.

### 6.2 Complete an execution

`POST /api/v1/executions/{execution_id}/complete`

Request:

```json
{
  "completed_at": "2026-11-29T15:45:00Z",
  "metadata": {
    "records_processed": 12500
  }
}
```

The backend changes the execution status to `completed` and records its completion time. The supplied event timestamp must not precede `started_at` and must satisfy the server's clock-skew and future-time validation rules.

### 6.3 Fail an execution

`POST /api/v1/executions/{execution_id}/fail`

Request:

```json
{
  "failed_at": "2026-11-29T15:45:00Z",
  "error_message": "Database connection timeout",
  "error_code": "DATABASE_CONNECTION_TIMEOUT"
}
```

The backend changes the execution status to `failed` and records the failure details. The supplied event timestamp must not precede `started_at` and must satisfy the server's clock-skew and future-time validation rules.

### 6.4 Cancel an execution

`POST /api/v1/executions/{execution_id}/cancel`

Request:

```json
{
  "cancelled_at": "2026-11-29T15:40:00Z",
  "reason": "Cancelled by external scheduler"
}
```

The backend changes the execution status to `cancelled`. The supplied event timestamp must not precede `started_at` and must satisfy the server's clock-skew and future-time validation rules.

### 6.5 Execution lifecycle rules

The initial transition rules are:

| Current status | Allowed next status |
|---|---|
| pending | running, cancelled, failed |
| running | completed, failed, cancelled |
| completed | None |
| failed | None |
| cancelled | None |

Terminal executions cannot be changed by ordinary status-reporting requests.

A later administrative correction mechanism can be considered separately.

### 6.6 Retrieve executions

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/executions` | List accessible executions |
| GET | `/executions/{execution_id}` | Retrieve execution details |

Supported filters for execution history:

- `pipeline_id`
- `status`
- `started_after`
- `started_before`
- `limit`
- `cursor`

Example:

`GET /api/v1/executions?pipeline_id=550e8400-e29b-41d4-a716-446655440001&status=failed&limit=20`

## 7. Execution logs

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/executions/{execution_id}/logs` | Submit logs |
| GET | `/executions/{execution_id}/logs` | Retrieve logs |

Example log ingestion request:

```json
{
  "entries": [
    {
      "timestamp": "2026-11-29T15:31:00Z",
      "level": "INFO",
      "message": "Started extracting source data"
    },
    {
      "timestamp": "2026-11-29T15:32:00Z",
      "level": "ERROR",
      "message": "Database connection failed"
    }
  ]
}
```

Supported levels initially:

- `DEBUG`
- `INFO`
- `WARN`
- `ERROR`

Log ingestion must validate payload size, entry count, timestamps, and message length.

Log retrieval supports cursor pagination.

## 8. Dashboard endpoint

`GET /api/v1/dashboard/summary`

Returns aggregated information for the authenticated user's accessible pipelines.

Example response:

```json
{
  "pipeline_counts": {
    "total": 12,
    "active": 10,
    "inactive": 2
  },
  "execution_counts": {
    "running": 3,
    "completed": 120,
    "failed": 5,
    "cancelled": 2
  },
  "incident_counts": {
    "open": 2,
    "resolved": 8
  },
  "recent_executions": []
}
```

The dashboard response is an aggregation of existing resources, not a separate source of truth.

## 9. Incident endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/incidents` | List accessible incidents |
| GET | `/incidents/{incident_id}` | Retrieve incident details |
| PATCH | `/incidents/{incident_id}` | Update incident status |

Initial incident types:

- `execution_failure`
- `pipeline_overdue`

Initial incident statuses:

- `open`
- `acknowledged`
- `resolved`

The monitoring process is responsible for detecting failures and overdue pipelines and recording incidents.

For the MVP, a pipeline becomes overdue when the current time passes:

`latest reported execution started_at + expected_interval_seconds + overdue_grace_period_seconds`

A newer reported execution start resets this threshold. If the pipeline has no reported executions yet, its creation time is the initial baseline. A run that started on time but is still running is not overdue under this definition; detecting long-running executions is a separate future condition.

An execution failure and a pipeline overdue condition are distinct incident types. Only one active incident (`open` or `acknowledged`) may exist per failed execution or per overdue pipeline. Once resolved, a later occurrence may create a new incident.

## 10. Cursor pagination contract

List endpoints that may return large datasets use cursor pagination.

Example request:

`GET /api/v1/executions?limit=20&cursor=<opaque_cursor>`

Example response:

```json
{
  "data": [],
  "pagination": {
    "next_cursor": "<opaque_cursor>",
    "has_more": true
  }
}
```

Rules:

- Default page size: 20.
- Maximum page size: 100.
- The server validates the supplied limit.
- The cursor is opaque and must not be interpreted or modified by clients.
- Results use stable ordering.
- Execution history is ordered by `created_at DESC`, with a unique ID as a tie-breaker.
- A missing next cursor indicates that no further page is available.

The backend must validate cursor contents and ensure that pagination does not bypass authorization or filters.

## 11. Idempotency contract

External integration requests that create or modify execution data must use an `Idempotency-Key` header.

The key must be unique within the authenticated integration's scope.

The backend stores:

- The authenticated API credential scope.
- The idempotency key.
- A server-computed fingerprint of the request.
- The operation and relevant resource scope.
- The resulting HTTP status and response.
- Creation and expiry timestamps.

Behavior:

1. A new key processes the operation normally and stores the result.
2. The same key with the same request fingerprint returns the original result.
3. The same key with a different request fingerprint returns `409 Conflict`.
4. Concurrent requests with the same key must not create duplicate operations.
5. Expired records may be removed according to the retention policy.

The fingerprint includes the HTTP method, operation scope, and canonical request content. The server computes it; clients must not submit or control the fingerprint.

For the synchronous MVP, claiming the idempotency key, performing the database operation, and storing the original response happen in one PostgreSQL transaction. These changes commit atomically. If the transaction fails, the key claim and business operation both roll back. Concurrent duplicate requests are serialized by the unique constraint; after the first transaction commits, the duplicate reads and returns the stored response. Reusing the same key with a different fingerprint returns `409 Conflict`.

The initial retention target is at least 30 days. The final policy must account for the maximum supported integration retry window.

Idempotency must be enforced through PostgreSQL uniqueness constraints and transaction-safe processing, not in-memory tracking alone.

Idempotency prevents duplicate API effects; it does not guarantee exactly-once execution of external workloads.

## 12. Standard error response

All API errors use a consistent JSON structure.

Example:

```json
{
  "error": {
    "code": "INVALID_EXECUTION_TRANSITION",
    "message": "A completed execution cannot be changed to failed.",
    "details": null,
    "request_id": "req_123"
  }
}
```

Fields:

- `code`: Stable machine-readable error identifier.
- `message`: Human-readable explanation.
- `details`: Optional structured validation or error information.
- `request_id`: Correlation identifier for troubleshooting.

The API must not expose passwords, credentials, database details, stack traces, or other sensitive internal information.

## 13. Health endpoint

`GET /api/v1/health`

Returns the application health status.

Example:

```json
{
  "status": "ok"
}
```

A future readiness endpoint may separately verify dependencies such as PostgreSQL. Liveness and readiness checks must have distinct meanings.

## 14. Rate limiting, timeouts, and retries

- Authenticated clients are subject to configurable rate limits.
- Rate limits should account for client identity and endpoint sensitivity.
- Rate-limited requests return `429 Too Many Requests`.
- Requests must have bounded server-side timeouts.
- Clients may retry transient failures using bounded exponential backoff with jitter.
- Clients must not blindly retry permanent validation or authorization failures.
- Mutation retries must use the same idempotency key and identical request payload.
- The server must not retry non-idempotent external operations without a defined safety mechanism.

Exact rate limits and timeout values will be established during implementation and testing.

## 15. Security requirements

- Passwords must be securely hashed.
- API credentials must be stored as hashes.
- HTTPS is required in production.
- Protected resources require authentication and authorization.
- Input validation is performed on the server.
- Responses must not expose internal implementation details.
- Sensitive data must not be written to logs.
- State-changing browser requests must receive appropriate CSRF protection.
- API credentials must be revocable and scoped to permitted operations.

## 16. Design decisions and future considerations

| Area | Initial decision |
|---|---|
| Architecture | Modular monolith |
| API style | REST over HTTP |
| API version | `/api/v1` |
| Dashboard authentication | Server-managed sessions and secure cookies |
| Integration authentication | Revocable API credentials |
| Pipeline schedule | Expected interval in seconds |
| Execution history | Cursor pagination |
| Idempotency | PostgreSQL-backed |
| Pipeline activation | `PATCH` updates `is_active`; no DELETE endpoint in MVP |
| Execution lifecycle | Explicit state transitions |
| Primary data store | PostgreSQL |

The following are intentionally deferred:

- Cron expression scheduling.
- Multi-organization tenancy.
- Webhooks and advanced notifications.
- Advanced execution retry and recovery orchestration.
- Bulk log ingestion optimizations.
- Streaming execution updates.
- Advanced API version migration strategy.

## 17. Implementation readiness

This contract is the initial design specification. Before implementation, endpoint schemas and database constraints must be reviewed together.

Implementation will proceed incrementally, with automated tests for:

- Authentication and authorization.
- Request validation.
- Pipeline creation, deactivation, and reactivation.
- API credential creation, listing, scope enforcement, and revocation.
- Execution state transitions.
- Cursor pagination.
- Duplicate request handling.
- Log ingestion and retrieval.
- Incident access and status updates.
- Error response consistency.

The API contract should be updated whenever an intentional API behavior change is introduced.