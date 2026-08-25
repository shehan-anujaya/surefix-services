# SureFix Lite — Microservices (parent repository)

| | |
|---|---|
| **Student Name** | Shehan Anujaya |
| **Student Number** | __STUDENT_NUMBER__ |
| **Slack Handle** | __SLACK_HANDLE__ |
| **GCP Project ID** | `surefix-eca` |
| **Module** | ITS 2130 – Enterprise Cloud Architecture (HDSE @ IJSE) |

## Project Description

**SureFix Lite** is a cloud-native bug pipeline: a bug is **detected**, a **run** reproduces or fixes it,
and **evidence** files (screenshots, traces, logs) are attached to the run.

This repository is the **services** super-repo; each business microservice is a Git submodule:

| Submodule | Responsibility | Database | Port |
|---|---|---|---|
| [`bug-service`](https://github.com/shehan-anujaya/surefix-bug-service) | Bugs: title, severity, status lifecycle (`NEEDS_INFO → AWAITING_APPROVAL → FIXING → FIXED → CLOSED`) | **PostgreSQL 17 on Cloud SQL** (relational – Spring Data JPA) | 8081 |
| [`run-service`](https://github.com/shehan-anujaya/surefix-run-service) | Detect / Reproduce / Fix runs with append-only logs; validates the bug and updates its status through **bug-service** (Eureka discovery + client-side load balancing) | **Firestore with MongoDB compatibility** (non-relational – Spring Data MongoDB) | 8082 |
| [`evidence-service`](https://github.com/shehan-anujaya/surefix-evidence-service) | Upload / list / download / delete evidence files per run | **Google Cloud Storage bucket** `surefix-eca-evidence` | 8083 |

All services register with Eureka, load their configuration from the Config Server
([`surefix-config`](https://github.com/shehan-anujaya/surefix-config)) and are reached through the
API Gateway. Related repositories: [Platform parent](https://github.com/shehan-anujaya/surefix-platform) ·
[Frontend](https://github.com/shehan-anujaya/surefix-frontend)

### Why two database types
Bugs are structured, relational records with strict fields → PostgreSQL.
Runs are documents that grow (log lines, suspected files) and have no fixed schema → MongoDB API on Firestore.
Binary evidence does not belong in a database → Cloud Storage.

## Technology Stack

- Java 25, Spring Boot 4.0.8, Spring Cloud 2025.1.3 (Config client, Eureka client, LoadBalancer)
- Spring Data JPA + PostgreSQL driver, Spring Data MongoDB, Google Cloud Storage client
- Micrometer Tracing + Zipkin, Spring Boot Actuator (health checks)
- PM2 on Compute Engine VMs (regional managed instance groups with autoscaling)

## Setup / Getting Started

```bash
git clone --recurse-submodules https://github.com/shehan-anujaya/surefix-services.git
```
Local prerequisites: JDK 25, Maven 3.9+, PostgreSQL and MongoDB (e.g. Docker:
`docker run -d -p 5432:5432 -e POSTGRES_USER=surefix -e POSTGRES_PASSWORD=surefix -e POSTGRES_DB=surefix postgres:17`
and `docker run -d -p 27017:27017 mongo:8`), the platform services running (see platform repo), and
`gcloud auth application-default login` for evidence-service (Cloud Storage access).
```bash
cd bug-service      && mvn spring-boot:run
cd run-service      && mvn spring-boot:run
cd evidence-service && mvn spring-boot:run
```
Through the gateway: `http://localhost:8080/api/v1/bugs`, `/api/v1/runs`, `/api/v1/evidence?runId=…`

### Deploy to GCP
Each service is deployed as its own regional managed instance group (2–4 instances, CPU-based
autoscaling, spread across three zones) using the scripts in the platform repository
(`infra/deploy.sh <service>` + `infra/05-migs.sh`) or automatically by the GitHub Actions workflow
in each service repo (Workload Identity Federation → upload jar → rolling replace).
