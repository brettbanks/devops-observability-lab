# DevOps Observability Lab

> A production-minded DevOps and observability lab demonstrating CI/CD automation, containerized deployments, metrics-driven validation, and incident response — built with a Linux-first, security-conscious workflow.

This repository is intentionally designed to show how systems behave, how failures are detected, and how recovery is validated, not just how tools are installed.

## Why This Project Exists
Modern DevOps, Cloud Security, and Platform Engineering roles require more than familiarity with tools. They require the ability to:

* Design reliable delivery pipelines
* Validate deployments using observability, not assumptions
* Detect and analyze failures
* Recover systems and document lessons learned

This lab demonstrates end-to-end operational thinking, from code commit to post-incident recovery, in a way that can be explained to a hiring manager in under 90 seconds.

## High-Level Architecture

### Platform
* **Ubuntu Linux** (VMware NAT networking)
* Linux-first, CLI-driven workflow

### Core Stack
* Docker & Docker Compose
* GitLab CI (self-hosted runner, Docker executor)
* Local Docker Registry (port 5000)
* Prometheus
* Grafana
* Node Exporter

### Operational Flow
1. Developer commits code
2. GitLab CI pipeline triggers
3. Container image is built
4. Image is pushed to the local Docker registry
5. Deployment is updated via Docker Compose
6. Prometheus and Grafana validate system health
7. Failures are intentionally introduced
8. Impact is observed through metrics and dashboards
9. Recovery is performed and documented
```text.
├── docker-compose.yml       # Main orchestration (App, Prom, Grafana, Node Exporter)
├── .gitlab-ci.yml           # CI Pipeline definition (Build, Test, Deploy)
├── README.md                # This documentation
├── src/                     # Target Workload (Minimal HTTP Service)
│   ├── app.py               # Application logic (metrics, health endpoints)
│   ├── Dockerfile           # Multi-stage build definition
│   └── requirements.txt     # Dependencies
├── config/                  # Observability Configuration
│   ├── prometheus/
│   │   └── prometheus.yml   # Scrape targets definition
│   └── grafana/
│       ├── dashboards/      # JSON dashboard definitions
│       └── provisioning/    # Datasource provisioning
├── scripts/                 # Operational Scripts (CLI-driven workflow)
│   ├── init-registry.sh     # Setup local Docker registry (port 5000)
│   └── chaos.sh             # Trigger intentional failure modes (CPU/Latency)
├── evidence/                # Proof of Work Artifacts
│   ├── build-logs/          # CI execution logs
│   └── metrics-snaps/       # Screenshots of Grafana during failures
└── incidents/               # Incident Response Documentation
    ├── template.md          # Postmortem template
    └── incident-001.md      # Record of first failure/recovery```

## CI/CD Workflow
The CI/CD pipeline prioritizes correctness, determinism, and observability, not speed.

### Pipeline Stages
* **Build** – Build and tag container images using commit SHA
* **Test** – Perform basic smoke checks against the built image
* **Deploy** – Update running services via Docker Compose

### Key Characteristics
* Deterministic image tagging
* Explicit build, test, and deploy stages
* Clear separation between build-time and runtime concerns
* No hidden automation or “magic” steps

This mirrors the structure commonly found in small-to-mid production environments.

## Target Workload
The lab deploys a minimal HTTP service designed specifically for observability and failure testing.

### Workload Characteristics
* Lightweight web API
* Exposes:
    * `/health` – basic liveness check
    * `/metrics` – Prometheus-formatted metrics
* Supports intentional failure modes:
    * Increased CPU usage
    * Artificial latency
    * Process termination

The workload is intentionally simple to keep the focus on system behavior, not application complexity.

## Observability & Monitoring

### Metrics Collection
* Host-level metrics via **Node Exporter**
* Application metrics via **Prometheus** scraping

### Visualization
Grafana dashboards validate:
* CPU and memory usage
* Service availability
* Failure impact and recovery confirmation

Metrics are used as the source of truth for system state — not logs alone, and not assumptions.

## Failure Scenarios & Incident Response
This lab intentionally introduces realistic operational failures, such as:
* Service crashes
* Resource exhaustion
* Misconfiguration

Each incident is treated as a real operational event and includes:
* Detection evidence
* Impact analysis
* Root cause identification
* Recovery actions
* Preventative improvements

See the `/incidents/` directory for documented postmortems.

## Security Considerations
Security decisions are explicit and intentional:
* Local Docker registry prevents public image exposure
* Minimal base images
* Explicit port exposure only
* CI runner isolation using Docker executor
* Clear separation between CI build environment and runtime environment

Security is treated as an operational concern, not a checklist item.

## Evidence & Artifacts
This repository prioritizes proof of work. The `/evidence/` directory contains:
* CI pipeline logs and screenshots
* Registry push verification
* Prometheus and Grafana dashboards
* Incident timelines and recovery validation

Every claim in this repository is backed by observable artifacts.

## Project Constraints & Design Principles
* Linux-first, CLI-driven workflow
* Documentation is as important as code
* No Kubernetes unless explicitly justified
* Focus on clarity, realism, and operational correctness
* Designed to map cleanly to DevOps, Cloud Security, and Platform Engineer roles

## Future Extensions (Intentional, Not Implemented Yet)
These are deliberate next steps, not scope creep:
* Alertmanager integration
* Automated rollback scenarios
* Canary-style deployments
* Kubernetes migration only after full parity with Docker Compose
