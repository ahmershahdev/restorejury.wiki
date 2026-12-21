# Development and testing

## Repository layout

| Directory | Responsibility |
| --- | --- |
| `core/` | Pure Java recovery phases, verdict rules and evidence records |
| `operator/` | Java Operator SDK reconcilers, S3 fetch, backup decoding and restore workspaces |
| `api/` | Spring Boot evidence persistence, REST, security, monitoring and notifications |
| `web/` | React and TypeScript dashboard, Vite build, component and browser tests |
| `charts/restorejury/` | Helm chart, generated CRDs, RBAC and workspace policy |
| `bundle/` | OLM bundle and scorecard fixtures |
| `monitoring/` | Prometheus alerts and rule tests |
| `scripts/` | Demo, schema generation, CI checks and production workload tests |

## Prerequisites

Java 21, Node.js 24 LTS, Docker, kubectl, kind and Helm. The Maven wrapper resolves Maven. Build the web assets before
packaging the API, because the executable JAR serves the production dashboard from its own origin.

```sh
cd web
npm ci --ignore-scripts
npm run build
npm run lint
npm run typecheck
npm test
npm run test:coverage
cd ..
./mvnw clean verify
```

On Windows, use `mvnw.cmd clean verify`. Docker must be running for the API's Testcontainers tests to achieve full
coverage. To enforce the operator coverage threshold, run with a working disposable kind cluster:

```sh
RESTOREJURY_KIND_TEST=true ./mvnw clean verify
```

For local web development, set `RESTOREJURY_API_ORIGIN` to your API server's origin and run `npm run dev` from `web/`.
The Vite proxy routes application API and authentication requests to that server.

## Test suites and coverage

| Suite | What is exercised |
| --- | --- |
| Java unit and Testcontainers | Verdict rules, evidence storage, rate limiting, security, failures, notification dispatch |
| Real kind integration | PostgreSQL and MySQL restores, recovery after errors, cleanup and operator integration |
| Web component tests | Dashboard data and session states, filters, report downloads, error handling |
| Playwright + axe | Keyboard navigation, responsive layout, accessible roles and contrast |
| Helm integration | Installed chart and multiple concurrent recovery trials covering all three verdicts |
| Production workload | Real PostgreSQL, Keycloak, API and browser containers, mixed traffic and restart persistence |
| OLM scorecard and Prometheus | Bundle validation, scorecard and alert rules |

JaCoCo reports appear in `core/target/site/jacoco/`, `api/target/site/jacoco/` and `operator/target/site/jacoco/`.
Web reports appear at `web/coverage/index.html`. CI requires 100% line, branch and instruction coverage in Java (the
operator threshold applies to real kind tests) and 100% line, branch, statement and function coverage in web production
source. Shell and Python scripts are exercised by CI but have no measured branch-coverage gate.

```sh
cd web
npm run browser:install -- chromium
npm run test:browser
cd ..
docker build -f api/Dockerfile -t restorejury-api:ci .
bash scripts/test-production.sh
```

The production test provisions synthetic credentials and disposable containers. CI runs the coverage gates and publishes reports
as artifacts. See the [workflow runs](https://github.com/ahmershahdev/restorejury/actions/workflows/ci.yml).

## Contribute

Read [CONTRIBUTING.md](https://github.com/ahmershahdev/restorejury/blob/main/CONTRIBUTING.md) and the
[roadmap](https://github.com/ahmershahdev/restorejury/blob/main/docs/roadmap.md). Changes reach `main` through small,
tested squash-merged pull requests. Report vulnerabilities through the
[security policy](https://github.com/ahmershahdev/restorejury/blob/main/SECURITY.md).
