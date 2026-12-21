# Configuration and API

## RestoreTrial fields

The [resource schema](https://github.com/ahmershahdev/restorejury/blob/main/operator/src/main/resources/crds/restorejury.yaml)
validates these fields. The [Operations](https://github.com/ahmershahdev/restorejury/wiki/Operations) guide provides a complete example.

| Field | Purpose |
| --- | --- |
| `source.bucket`, `source.key`, `source.region` | S3-compatible stored object |
| `source.endpoint` | Optional custom object-store endpoint |
| `source.sha256` | SHA-256 digest of the stored object before decoding |
| `source.credentialSecret` | Secret containing read-only AWS-compatible credentials |
| `source.compression` | `None` (default) or `Gzip` |
| `source.encryptionSecret` | Optional Tink keyset Secret in the trial namespace |
| `engine`, `engineVersion` | `PostgreSQL` or `MySQL` and compatible database image version |
| `schedule` | Five-field cron expression. If omitted, execute once per resource generation |
| `timeZone` | IANA time zone, default `UTC` |
| `concurrencyPolicy` | `Forbid` (default) skips overlapping runs, `Allow` permits isolated overlaps |
| `timeLimitSeconds` | Execution deadline, with retryable cleanup |
| `checks` | Named read-only query and expected output string |
| `dataAgeQuery` | Optional read-only query returning one integer Unix timestamp in seconds |

Missed cron ticks coalesce into one execution after operator restart. For PostgreSQL, `dataAgeQuery` can use
`SELECT EXTRACT(EPOCH FROM MAX(updated_at))::bigint FROM accounts`; for MySQL with whole-second timestamps, use
`SELECT UNIX_TIMESTAMP(MAX(updated_at)) FROM accounts`. Invalid or future timestamps produce `Error`.

For encrypted backups, use a Tink streaming AEAD JSON keyset (`tink-keyset.json`) with AES256_GCM_HKDF_1MB and empty
associated data. Compress before encrypting when using both. Decoded backups are bounded to 2 GiB, and the staged data
is verified again before restoration.

## API and operator environment

Use Kubernetes Secrets to supply credentials. See [Installation](https://github.com/ahmershahdev/restorejury/wiki/Installation) for deployment examples.

| Variable | Purpose |
| --- | --- |
| `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD` | Evidence PostgreSQL connection |
| `RESTOREJURY_INGEST_TOKEN` | API ingestion bearer token, at least 32 characters |
| `RESTOREJURY_READ_TOKEN` | Separate machine read token |
| `RESTOREJURY_EVIDENCE_ENDPOINT` | Operator's full internal ingestion URL |
| `RESTOREJURY_EVIDENCE_TOKEN` | Operator token matching the API ingestion token |
| `RESTOREJURY_METRICS_REFRESH` | Metrics refresh interval, default `30s` |
| `RESTOREJURY_OIDC_GROUPS_CLAIM` | Signed ID token group claim, default `groups` |
| `RESTOREJURY_OIDC_VIEWER_GROUP` | Viewer group, default `restorejury-viewer` |
| `RESTOREJURY_OIDC_OPERATOR_GROUP` | Operator group, default `restorejury-operator` |
| `RESTOREJURY_RATE_READ` | Requests per minute, default `600` |
| `RESTOREJURY_RATE_INGEST` | Requests per minute, default `300` |
| `RESTOREJURY_RATE_AUTH` | Requests per minute, default `120` |
| `RESTOREJURY_RATE_INTEGRITY` | Requests per minute, default `6` |
| `RESTOREJURY_NOTIFY_WEBHOOK` | HTTPS webhook destination |
| `RESTOREJURY_NOTIFY_WEBHOOK_SECRET` | Shared signature secret, at least 32 bytes |
| `RESTOREJURY_NOTIFY_EMAIL` | SMTP recipient |
| `RESTOREJURY_NOTIFY_EMAIL_FROM` | SMTP sender |
| `RESTOREJURY_NOTIFY_POLL` | Queue poll interval, default `5s` |

Configure SMTP host, port, authentication and credentials through Spring Boot. STARTTLS is required by default.
For OIDC, configure a client registration and provider named `restorejury` with `openid` scope and the HTTPS callback
`/login/oauth2/code/restorejury`. The signed ID token determines access. Session cookies are Secure, HttpOnly and
SameSite=Lax by default.

## REST API

The [OpenAPI YAML](https://github.com/ahmershahdev/restorejury/blob/main/api/src/main/resources/openapi.yaml) describes the
request and response schemas.

| Method | Route | Purpose |
| --- | --- | --- |
| GET | `/api/v1/trials` | Recorded databases and latest verdicts |
| GET | `/api/v1/trials/{uid}` | Latest recorded trial summary |
| GET | `/api/v1/runs` | Completed run evidence |
| GET | `/api/v1/runs/{id}` | Full evidence for one run UUID |
| GET | `/api/v1/verdicts` | Verdict summaries |
| GET | `/api/v1/reports/{uid}` | JSON or printable HTML date-range report |
| GET | `/api/v1/openapi.yaml` | OpenAPI contract |
| POST | `/api/v1/integrity/verify` | Verify the chain (operator session and CSRF token) |
| GET | `/session` | Browser session role and CSRF token |
| POST | `/internal/v1/evidence` | Internal immutable evidence ingestion |
| GET | `/actuator/prometheus` | Internal Prometheus scrape endpoint |

Read routes accept the machine read token or authorized viewer/operator sessions. The internal ingestion endpoint uses its
own bearer token. Metrics use the read token. List endpoints support keyset pagination with a maximum of 100 rows. Run and
verdict lists support trial and verdict filters. The API returns HTTP 429 with `Retry-After` when rate-limited. The
integrity endpoint uses the OIDC subject for authenticated sessions, while other limits use direct peer addresses.

Example report request (provide the configured token securely through your environment):

```sh
curl --fail --header "Authorization: Bearer $RESTOREJURY_READ_TOKEN" \
  'http://localhost:8080/api/v1/reports/TRIAL_UID?from=2026-12-01&to=2026-12-31&format=json'
```

Replace `TRIAL_UID` with an actual trial UID. Dates are inclusive in UTC. Use `format=html` for printing.
