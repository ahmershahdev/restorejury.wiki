# Architecture

RestoreJury consists of a Kubernetes operator, a framework-independent verdict model, an evidence API, and a React
application served by the API. The backup store and the evidence database are independently configured services.

## Component diagram

```mermaid
flowchart TB
    User[Operator or auditor] --> Web[React dashboard]
    User --> Kube[Kubernetes API]
    IdP[OIDC identity provider] <-->|Sign-in| API[Spring Boot evidence API]
    Web <-->|HTTPS and session or read token| API
    API <-->|Flyway and JDBC| Evidence[(PostgreSQL evidence store)]
    API -->|Changed verdict| Notify[Webhook or SMTP]
    Prom[Prometheus] -->|Internal metrics| API
    Kube <-->|Watch and reconcile| Op[Java Kubernetes operator]
    Store[(S3-compatible backup store)] -->|Read only| Op
    subgraph Run[Isolated run namespace]
        Stage[Bounded staging storage] --> DB[(PostgreSQL or MySQL)]
        DB --> Checks[Read-only SQL checks]
    end
    Op -->|Verified backup| Stage
    Op -->|Restore and check| DB
    Op -->|Authenticated immutable evidence| API
```

The operator watches RestoreTrial and TrialRun resources in its configured namespace. The restore engine and its staging
volume run in a separate namespace for every execution. Only the operator fetches objects from backup storage. The evidence
API uses its own PostgreSQL database configured at deployment, independently of the database under test.

## Resource model

| Kubernetes resource | Responsibility |
| --- | --- |
| `RestoreTrial` | Source, engine, schedule, checks, deadline and data-age query |
| `TrialRun` | Immutable snapshot of the trial definition and one execution's status |
| Run namespace | Restricted database pod, default-deny NetworkPolicy, quota and staging volume |
| Cleanup finalizer | Retry workspace and staging-file removal when a run finishes or is deleted |

API group `restorejury.ahmershah.dev`, version `v1alpha1`. The [CRD definitions](https://github.com/ahmershahdev/restorejury/blob/main/operator/src/main/resources/crds/restorejury.yaml) describe the validated inputs and status fields.

## Restore lifecycle

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Fetching
    Fetching --> Restoring
    Restoring --> Checking
    Checking --> Cleaning
    Pending --> Cleaning: Configuration or deadline error
    Fetching --> Cleaning: Invalid backup or fetch error
    Restoring --> Cleaning: Rejected backup or restore error
    Cleaning --> Cleaning: Retry cleanup or publication
    Cleaning --> Passed: Restore and checks passed
    Cleaning --> Failed: Backup or check failure
    Cleaning --> Error: Trial could not complete
    Passed --> [*]
    Failed --> [*]
    Error --> [*]
```

The reconciler can resume from stored status after a restart. It records phase durations, a bounded activity log, checks
and a reason. When the evidence API is enabled, it saves the completed snapshot in status before publishing it. Terminal
status is recorded after cleanup and evidence acknowledgement. A missing or invalid checksum, invalid backup content or
failed data check can produce `Failed`. Infrastructure, configuration and execution problems produce `Error`.

## Evidence publication

```mermaid
sequenceDiagram
    participant O as Operator
    participant K as Kubernetes API
    participant A as Evidence API
    participant P as PostgreSQL
    participant D as Dashboard
    O->>K: Clean up isolated resources
    O->>K: Persist completed evidence snapshot
    O->>A: POST /internal/v1/evidence
    A->>P: Insert verdict and advance hash chain atomically
    P-->>A: Commit
    A-->>O: Acknowledge
    O->>K: Mark TrialRun terminal
    D->>A: GET /api/v1/runs
    A->>P: Read durable evidence
    A-->>D: Run history and verdicts
```

Duplicate delivery of the same immutable run is idempotent. A changed verdict may create notification entries in the
same transaction. See [Evidence model](https://github.com/ahmershahdev/restorejury/wiki/Evidence-model) for the schema and hash chain.

## Isolation and access

- Workspaces use restricted Pod Security, default-deny networking, resource quotas and bounded backup storage.
- The cluster CNI must enforce NetworkPolicy. The operator's chart admission policy constrains namespace and exec writes.
- Object credentials are scoped to named Secrets and read access to permitted backup keys.
- SQL checks run with a dedicated read-only database user and a five-second statement timeout.
- The API separates ingestion tokens, read tokens and OIDC sessions. Viewer and operator roles read evidence;
  operators can also verify integrity with CSRF protection. TLS is configured at the ingress.
- The public ingress excludes internal ingestion and metrics endpoints.

Continue with [Configuration and API](https://github.com/ahmershahdev/restorejury/wiki/Configuration-and-API) or [Installation](https://github.com/ahmershahdev/restorejury/wiki/Installation).
