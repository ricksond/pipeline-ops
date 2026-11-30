# PipelineOps — System Architecture

**Version:** 1.0  
**Status:** Proposed architecture

## 1. Architectural Overview

PipelineOps will initially follow a modular monolith architecture with a separately developed frontend.

The system will consist of:

1. Next.js frontend
2. Rust backend
3. PostgreSQL database
4. Python integration SDK (future component)
5. Supporting infrastructure for caching, messaging, and observability (introduced incrementally)

The objective is to maintain clear boundaries without introducing premature distributed-system complexity.

## 2. High-Level Architecture

```mermaid
flowchart TD
    U[Users and External Clients]

    U --> FE[Next.js Frontend]
    U --> API[Rust REST API]

    FE --> API

    subgraph Backend
        API --> AUTH[Authentication and Authorization]
        API --> PIPE[Pipeline Module]
        API --> EXEC[Execution Module]
        API --> LOG[Execution Logs Module]
        API --> MON[Monitoring and Alerts Module]
    end

    PIPE --> DB[(PostgreSQL)]
    EXEC --> DB
    LOG --> DB
    MON --> DB

    SDK[Python SDK] --> API

    API -.-> OBS[OpenTelemetry]
    OBS --> PROM[Prometheus]
    PROM --> GRAF[Grafana]
```

## 3. Frontend Architecture

**Technology:** Next.js + TypeScript

Responsibilities:

- User authentication interface
- Pipeline registration and management
- Execution history
- Execution log inspection
- Pipeline health dashboard
- Incident and alert views

The frontend communicates with the Rust backend through HTTP REST APIs using JSON.

The frontend must not directly access PostgreSQL.

## 4. Backend Architecture

**Technology:** Rust + Axum + Tokio

The backend is responsible for:

- HTTP API handling
- Authentication and authorization
- Request validation
- Pipeline business logic
- Execution lifecycle management
- Execution log processing
- Database interactions
- Monitoring and incident management
- Background processing
- Application observability

### 4.1 Logical Layers

| Layer | Responsibility |
|---|---|
| Routes | API endpoint definitions |
| Handlers | HTTP request and response processing |
| Services | Business rules and application workflows |
| Repositories | Database access |
| Models | Domain and data structures |
| Middleware | Authentication, rate limiting and request processing |
| Configuration | Environment and application configuration |
| Observability | Logging, metrics and tracing |

The exact Rust module organization will be finalized during backend implementation.

### 4.2 Backend Engineering Requirements

The backend must progressively incorporate:

- Database indexing and query optimization
- Transactions
- Connection pooling
- Idempotency keys
- Pagination
- Authentication and authorization
- Rate limiting
- Request timeouts
- Safe retries and exponential backoff
- Caching
- Background processing and messaging
- Structured logging
- Metrics collection
- Distributed tracing

These capabilities must be implemented and tested against real application use cases.

## 5. Database Architecture

**Technology:** PostgreSQL  
**Database access:** SQLx

Initial logical entities:

- Users
- Pipelines
- Executions
- Execution logs
- Alerts
- Idempotency keys

Database design principles:

1. Use foreign keys to maintain referential integrity.
2. Use transactions for operations requiring atomicity.
3. Introduce indexes based on actual query patterns.
4. Use connection pooling for efficient database access.
5. Use pagination for large historical datasets.
6. Analyze expensive queries with EXPLAIN ANALYZE.
7. Manage schema changes through version-controlled migrations.

The final relational schema will be designed before persistent backend implementation.

## 6. Integration Architecture

External pipeline systems will communicate with PipelineOps through authenticated APIs.

A future Python SDK will simplify integration.

Expected SDK capabilities:

- Register or identify a pipeline.
- Report execution start.
- Report successful completion.
- Report failure details.
- Submit execution logs.
- Handle request retries safely using idempotency keys.

Apache Airflow will be one of the planned integration targets.

PipelineOps will not execute or schedule the external ETL jobs.

## 7. Reliability and Asynchronous Processing

The initial backend will prioritize reliable synchronous API operations and persistent database transactions.

Background processing will be introduced for tasks that should not block API responses.

Potential use cases:

- Incident processing
- Notifications
- Missed-execution detection
- Analytics aggregation
- Event processing

A PostgreSQL-backed transactional outbox will be evaluated for reliable event publication.

Kafka will only be introduced if requirements justify its operational complexity, such as higher event throughput, independent consumers, event replay, or stronger streaming requirements.

## 8. Caching Architecture

Valkey is the preferred initial candidate for local Redis-compatible caching.

Potential use cases:

- Frequently requested pipeline metadata
- Dashboard aggregates
- Other suitable read-heavy queries

Caching will be introduced only after establishing database correctness and measuring performance.

The application must define cache expiration, invalidation, and failure behavior.

PostgreSQL remains the source of truth.

## 9. Security Architecture

Security requirements include:

- Secure password hashing
- Authenticated user sessions or tokens
- Resource-level authorization
- Protected external API credentials
- Environment-based secret configuration
- Input validation
- Rate limiting
- Secure transport in deployed environments

Authorization must be enforced by the backend, not merely by hiding frontend elements.

## 10. Observability Architecture

The system will progressively implement:

### Logging
Structured application logs with request correlation identifiers.

### Metrics
Application metrics including:

- HTTP request count
- Request latency
- HTTP error rates
- Database operation performance
- Execution processing statistics

### Distributed Tracing
OpenTelemetry instrumentation to trace requests across application components.

Prometheus and Grafana will provide local metrics collection and visualization.

## 11. Deployment Architecture

### Local Development

Docker Compose will eventually orchestrate:

- Next.js frontend
- Rust backend
- PostgreSQL
- Additional supporting services as needed

### Kubernetes

A local Kubernetes environment will be introduced after the Docker Compose environment is working.

The deployment will progressively introduce:

- Pods
- Deployments
- Services
- ConfigMaps
- Secrets
- Health probes
- Resource requests and limits
- Scaling and rolling updates

## 12. CI/CD

GitHub Actions will progressively automate:

- Code formatting and linting
- Rust compilation and testing
- Frontend validation and testing
- Database migration validation
- Container image builds
- Deployment-related validation

The development workflow uses feature branches, pull requests into dev, and stable milestone merges into main.

## 13. Architectural Decisions and Alternatives

| Area | Initial decision | Alternatives |
|---|---|---|
| Architecture | Modular monolith | Microservices |
| Frontend | Next.js | Other React frameworks |
| Backend | Rust/Axum | Python/FastAPI |
| Database | PostgreSQL | MySQL |
| SQL access | SQLx | Diesel |
| Caching | Valkey | Redis |
| Messaging | Evaluate PostgreSQL-backed processing first | Kafka, RabbitMQ, NATS |
| Monitoring | Prometheus/Grafana | Managed observability services |

## 14. Architectural Evolution

The architecture will evolve as requirements and operational needs become clearer.

New services, infrastructure, and technologies must have a documented justification.

The project prioritizes understanding, maintainability, correctness, reliability, and cost-effective engineering over unnecessary complexity.