# Evidence model

The evidence API stores completed runs in PostgreSQL. Flyway migrations are maintained in the
[database migration directory](https://github.com/ahmershahdev/restorejury/tree/main/api/src/main/resources/db/migration).

## Entity relationship diagram

```mermaid
erDiagram
    RUN_EVIDENCE ||--o{ NOTIFICATION_OUTBOX : "run_id"
    RUN_EVIDENCE {
        uuid run_id PK
        varchar trial_uid
        varchar namespace
        varchar trial_name
        varchar verdict
        timestamptz finished_at
        jsonb payload
        timestamptz recorded_at
        bigint chain_index UK
        text previous_hash
        text evidence_hash
    }
    NOTIFICATION_OUTBOX {
        uuid run_id PK, FK
        varchar channel PK
        varchar trial_uid
        bigint chain_index
        varchar previous_verdict
        timestamptz available_at
        integer attempts
        uuid lease_token
        timestamptz lease_until
        timestamptz delivered_at
        varchar last_error
    }
    EVIDENCE_CHAIN_HEAD {
        boolean singleton PK
        bigint last_index
        text last_hash
    }
```

The chain head is a singleton table that tracks the latest chain position and hash. Its link to the run history is logical
through the chain position and hash. The database enforces a foreign key only from the notification outbox to run evidence.
Trial identity is stored with each completed run. The list of databases is derived from the latest stored runs, so it does
not require a separate trials table. SQL checks, phase timings, data age and activity events are inside the JSON payload.

## Table responsibilities

| Table | Purpose |
| --- | --- |
| `run_evidence` | Immutable completed run, indexed by trial and completion time, with a globally unique chain position |
| `evidence_chain_head` | Singleton row that serializes chain updates and holds the latest index and hash |
| `notification_outbox` | Per-run and per-channel delivery state with retries and an expiring lease |

## Integrity chain

```mermaid
flowchart LR
    G[Zero hash] --> A[Evidence 1]
    A -->|Hash 1| B[Evidence 2]
    B -->|Hash 2| C[Evidence N]
    C -->|Hash N| H[Chain head]
```

The next SHA-256 digest covers the previous digest bytes followed by the UTF-8 serialized PostgreSQL JSONB payload.
Evidence insertion and the chain head update occur in one database transaction. The verifier walks the chain in order,
checks indexes and hashes, and compares its final position with the stored head. Capture the count and head hash outside
the evidence database for independent audit records.

```sh
java -jar api/target/api-1.0.1.jar verify
```

Run with the evidence database configuration. The command exits with a nonzero status for an invalid chain.
The browser operator role can also verify integrity. Reports include a global verification result and matching database runs
from a consistent database snapshot.

## Notifications

Each newly recorded change in the most recent verdict can enqueue webhook and email delivery work. The composite key is
`(run_id, channel)`. A dispatcher claims expiring leases, processes entries in per-database order, and retries failures
with exponential backoff. Delivery is at-least-once. Webhook consumers can deduplicate via `X-RestoreJury-Event-Id` and
verify the `X-RestoreJury-Signature` HMAC-SHA256 header using the shared secret.

## Dashboard and exports

![Run evidence, checks and activity timeline](https://raw.githubusercontent.com/ahmershahdev/restorejury/main/docs/images/run-evidence.png)

The screenshot uses synthetic database evidence in the packaged API. Run details include timestamps, phase durations,
checks and activity. Date-range reports are JSON or printable HTML, with inclusive UTC dates and limits of 500 runs or
8 MiB of evidence per report.
