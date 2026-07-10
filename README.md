# shipyard-config-server

Centralized Spring Cloud Config for [Shipyard AI](https://github.com/Darshan4852/shipyard-ai). Served to the microservices by its Spring Cloud Config Server (`config-service`).

| File | Used by |
|---|---|
| `application.yml` | Every service: Eureka, actuator, JWT key, JPA defaults, Kubernetes service URLs (`k8s` profile) |
| `api-gateway.yml` | Gateway routes, internal-route blocking, public (unauthenticated) routes |
| `account-service.yml` | Port/context path, `account_db`, Stripe keys, frontend URL, Stripe price IDs for seeded plans |
| `workspace-service.yml` | Port/context path, `workspace_db`, Redis, Kafka, MinIO, preview namespace/domain |
| `intelligence-service.yml` | Port/context path, `intelligence_db`, OpenAI-compatible AI settings, Kafka, SSE timeout |

Each file has a default section for local development and a `k8s` profile section for the cluster.

## Secrets

No secret values are stored here. Every secret is an `${ENV_VAR}` placeholder resolved by the service at runtime: from `.env` locally, from the `app-secrets` Kubernetes Secret in the cluster.

| Variable | Purpose |
|---|---|
| `JWT_SECRET` | HS256 signing key (32+ characters) |
| `ACCOUNT_DB_PASSWORD`, `WORKSPACE_DB_PASSWORD`, `INTELLIGENCE_DB_PASSWORD` | Database passwords locally (`DB_PASSWORD` on Kubernetes) |
| `MINIO_ROOT_USER`, `MINIO_ROOT_PASSWORD` | MinIO credentials |
| `AI_API_KEY` | LLM provider key (`AI_BASE_URL`, `AI_MODEL` optional) |
| `STRIPE_API_KEY`, `STRIPE_WEBHOOK_SECRET` | Stripe |

## Using it

- **Git backend (default):** `config-service` clones this repo (branch `main`) on startup.
- **Local folder:** clone this repo next to `shipyard-ai` and run `config-service` with `SPRING_PROFILES_ACTIVE=native`; it reads `../../shipyard-config-server/` (override with `CONFIG_NATIVE_LOCATION`).

Check what a service receives:

```bash
curl -s http://localhost:8888/account-service/default | jq
curl -s http://localhost:8888/workspace-service/k8s | jq
```
