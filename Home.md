<p align="center">
  <img src="https://raw.githubusercontent.com/ahmershahdev/restorejury/main/web/public/favicon.svg" width="88" alt="RestoreJury logo">
</p>
<h1 align="center">RestoreJury</h1>
<p align="center"><strong>Automated database backup restore testing on Kubernetes</strong></p>
<p align="center">
  <a href="https://github.com/ahmershahdev/restorejury">Repository</a> ·
  <a href="https://github.com/ahmershahdev/restorejury/releases/tag/v1.0.1">v1.0.1</a> ·
  <a href="https://restorejury.ahmershah.dev/">Dashboard</a> ·
  <a href="https://artifacthub.io/packages/helm/restorejury/restorejury">Artifact Hub (Helm)</a> ·
  <a href="https://artifacthub.io/packages/olm/restorejury-operator/restorejury">Artifact Hub (OLM)</a> ·
  <a href="https://ahmershah.dev/projects/restorejury">Project portfolio</a>
</p>

A completed backup job confirms that a backup was written. RestoreJury tests whether the stored backup can be
restored and whether the recovered data satisfies your SQL checks. It runs PostgreSQL and MySQL trials in isolated
Kubernetes namespaces and records durable, verifiable recovery evidence.

![RestoreJury recovery overview with synthetic trial data](https://raw.githubusercontent.com/ahmershahdev/restorejury/main/docs/images/recovery-overview.png)

## Get started

| Guide | What you will learn |
| --- | --- |
| [Kind demo](https://github.com/ahmershahdev/restorejury/wiki/Kind-demo) | Run one successful and one broken backup in a disposable cluster |
| [Installation](https://github.com/ahmershahdev/restorejury/wiki/Installation) | Deploy the Helm chart, configure credentials, TLS and OIDC, or install with OLM |
| [Operations](https://github.com/ahmershahdev/restorejury/wiki/Operations) | Write and schedule restore trials, inspect results, monitor and export evidence |
| [Troubleshooting](https://github.com/ahmershahdev/restorejury/wiki/Troubleshooting) | Diagnose restore, cleanup, API and notification failures |

## Technical reference

| Guide | What you will find |
| --- | --- |
| [Architecture](https://github.com/ahmershahdev/restorejury/wiki/Architecture) | Components, trust boundaries, run lifecycle and evidence publication |
| [Evidence model](https://github.com/ahmershahdev/restorejury/wiki/Evidence-model) | PostgreSQL ERD, schema, integrity chain and notifications |
| [Configuration and API](https://github.com/ahmershahdev/restorejury/wiki/Configuration-and-API) | Trial fields, configuration variables, REST endpoints and roles |
| [Development and testing](https://github.com/ahmershahdev/restorejury/wiki/Development-and-testing) | Module structure, local toolchain, tests, coverage and CI |
| [Release verification](https://github.com/ahmershahdev/restorejury/wiki/Release-verification) | Signed artifacts, SBOMs, checksums and registry references |

## Portfolio and engineering writeups

- [Project page](https://ahmershah.dev/projects/restorejury) covers screenshots, engineering and package links.
- [Narrated walkthrough](https://ahmershah.dev/projects/restorejury/walkthrough-720.mp4) shows the synthetic evidence dashboard in 1:34.
- [Case study](https://ahmershah.dev/blogs/restorejury-case-study-database-restore-verification) covers the design, failure scenarios and lessons learned.
- [Engineering article](https://ahmershah.dev/blogs/a-backup-is-only-as-good-as-its-restore) explains what recovery testing proves and where verification breaks.

The portfolio pages are deployed independently of the RestoreJury repository.

## Release status

v1.0.1 is available. The [roadmap](https://github.com/ahmershahdev/restorejury/blob/main/docs/roadmap.md) tracks
all milestones. The [Helm chart](https://artifacthub.io/packages/helm/restorejury/restorejury) and
[OLM operator](https://artifacthub.io/packages/olm/restorejury-operator/restorejury) are registered on Artifact Hub.
Artifact Hub indexes repositories periodically; the packages are directly available from GHCR.

RestoreJury validates existing PostgreSQL and MySQL backups in temporary environments. Taking backups, restoring into
production, whole-cluster recovery and other database engines are outside the scope of v1.0.0.
