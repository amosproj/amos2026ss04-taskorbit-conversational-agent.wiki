# Cloud Deployment Guide

**Issue:** [#74 Documentation](https://github.com/amosproj/amos2026ss04-taskorbit-conversational-agent/issues/74)

This page covers how TaskOrbit's `prod` environment works on GCP: how CI/CD
authenticates today (and what it's migrating to), how secrets are stored,
how automated cost-saving shutdown works, and how developers authenticate
locally. See [CI/CD Configuration](CiCD-Configuration) for the workflow
mechanics and [Build & Deploy Documentation](Build-and-Deploy-Documentation)
for local dev setup.

All GCP resources are in **`europe-west3`**, hardcoded in both `deploy.yml`
and Terraform's `region` variable default. The optional GPU inference module
(self-hosted Ollama) uses a **separate, independently configurable region**
(e.g. `us-east1` in `terraform.tfvars.example`) because NVIDIA L4
availability constrains where that VM can go — don't conflate the two.

---

## Architecture overview

```
GitHub Actions — deploy.yml
  trigger: workflow_run("Start Web Service") on branch `prod`, or manual dispatch
        │
        │  static key today (GCP_SA_KEY secret) — see "CI/CD authentication" below
        ▼
GCP Service Account (taskorbit-cicd)
        │
        ├── docker build --target prod   (backend, frontend)
        ├── docker build                 (grafana, with provisioning baked in)
        ├── docker push → Artifact Registry (europe-west3-docker.pkg.dev)
        └── gcloud run deploy → Cloud Run, region europe-west3
                │
                ├── taskorbit-backend   — built by deploy.yml
                ├── taskorbit-worker    — reuses the backend image
                ├── taskorbit-frontend  — built by deploy.yml
                └── taskorbit-grafana   — built by deploy.yml

Observability (Cloud Run, provisioned by Terraform — NOT built/pushed by deploy.yml):
        ├── taskorbit-prometheus  — pinned upstream image prom/prometheus:v2.55.0
        └── taskorbit-loki        — pinned upstream image grafana/loki:3.2.0
                (Grafana IS built by deploy.yml — see above)

Optional (gated by enable_gpu_inference, default false):
        └── GCE VM (g2-standard-8 + NVIDIA L4) running Ollama, separate region
```

`deploy.yml` builds and deploys 4 services. Loki and Prometheus are also
Cloud Run services in production, but they run pinned public images
provisioned directly by the `observability` Terraform module — they are not
part of the CI image build/deploy pipeline described above.

---

## CI/CD authentication

### Current state: a static service-account key

`deploy.yml`'s own header comment is explicit about this:

> Authentication uses a GCP service account key stored as a GitHub secret.
> TODO: switch GCP_SA_KEY to Workload Identity (OIDC) after Step 3 IAM is applied.

Both the `build` and `deploy` jobs authenticate via
`google-github-actions/auth@v2` using `credentials_json: ${{ secrets.GCP_SA_KEY }}`
— a base64-encoded JSON key for the `taskorbit-cicd` service account. This is
**not** Workload Identity Federation today, despite the jobs declaring
`permissions: id-token: write` (that permission is provisioned for the
future OIDC switch and is currently unused).

### What's already provisioned for the migration

`terraform/modules/iam` **already defines** Workload Identity Federation:
`google_iam_workload_identity_pool "github"`, an OIDC provider scoped to
this repository via an `attribute.repository` condition, an IAM binding
granting the GitHub principal set access to the `taskorbit-cicd` SA, and an
output `workload_identity_provider` documented as "set as
`GCP_WORKLOAD_IDENTITY_PROVIDER` in GitHub Actions secrets." None of this is
wired into `deploy.yml` yet — treat it as infrastructure that's ready for a
follow-up PR, not as the current behavior.

### Required GitHub Actions secret (current)

| Secret name | Purpose |
|---|---|
| `GCP_SA_KEY` | Base64-encoded JSON key for the `taskorbit-cicd` service account |

### Required GitHub Actions secrets (post-migration, not yet active)

| Secret name | Where to get the value |
|---|---|
| `GCP_WORKLOAD_IDENTITY_PROVIDER` | `terraform output workload_identity_provider` |
| `GCP_SA_EMAIL` | The `taskorbit-cicd` service account email |

### What the `taskorbit-cicd` service account can do

This is broader than a minimal CI/CD deploy identity — it's also used for
Terraform operations against this project, not just image push/deploy:

| Role | Purpose |
|---|---|
| `roles/artifactregistry.writer` | Push Docker images |
| `roles/run.admin` | Deploy Cloud Run services |
| `roles/iam.serviceAccountUser` | Act as the per-service SAs during deploy |
| `roles/secretmanager.secretAccessor` / `roles/secretmanager.admin` | Read and manage secrets |
| `roles/cloudsql.admin` | Manage the Cloud SQL instance |
| `roles/compute.networkAdmin` | Manage VPC/load-balancer resources |
| `roles/iam.securityAdmin` | Manage IAM bindings |
| `roles/storage.admin` | Manage GCS buckets |
| `roles/pubsub.admin` | Manage the Loki log-shipping Pub/Sub topic/subscription |
| `roles/logging.admin` | Manage the Cloud Logging sink |
| `roles/cloudscheduler.admin` | Manage the auto-shutdown scheduler jobs |
| `roles/serviceusage.serviceUsageAdmin` | Enable GCP APIs |

If tightening this to a minimal deploy-only identity (separate from a
Terraform-apply identity) is desired, that's a follow-up hardening task, not
the current state.

---

### What Terraform provisions

9 modules, applied from `terraform/`:

| Module | GCP resources | Key file |
|---|---|---|
| `network` | VPC, subnet, Cloud Router, NAT gateway, VPC connector | `terraform/modules/network/main.tf` |
| `iam` | 5 service accounts (backend, worker, frontend, observability, cicd), Workload Identity pool + provider (unused by CI today), IAM bindings | `terraform/modules/iam/main.tf` |
| `registry` | Artifact Registry repository `taskorbit` (`europe-west3`) | `terraform/modules/registry/main.tf` |
| `database` | Cloud SQL PostgreSQL, **`ZONAL` availability (single-zone, no regional HA — a deliberate cost tradeoff on shared-core)**, point-in-time recovery enabled | `terraform/modules/database/main.tf` |
| `secrets` | 18 app secrets prefixed `taskorbit-` (LLM/STT/TTS/LiveKit/DB/Grafana credentials) | `terraform/modules/secrets/main.tf` |
| `cloud_run` | `backend`, `worker`, `frontend` Cloud Run v2 services + a Global HTTPS load balancer in front of backend/frontend | `terraform/modules/cloud_run/main.tf` |
| `scheduler` | Cloud Scheduler jobs: Cloud SQL stop (22:00 CET) / start (07:00 CET) Mon–Fri | `terraform/modules/scheduler/main.tf` |
| `observability` | `loki`, `prometheus`, `grafana` Cloud Run services, a separate load balancer for Grafana, a GCS log-shipping pipeline (Cloud Logging sink → Pub/Sub → Loki push), plus 3 more secrets (`prometheus-config`, `loki-config`, `promtail-config`) | `terraform/modules/observability/main.tf` |
| `gpu_inference` | Optional GCE VM (`g2-standard-8` + NVIDIA L4) running Ollama + a GCS bucket for model weights. Gated by `enable_gpu_inference` (default `false` — a no-op unless turned on). Uses its own region variable, separate from the main app region. | `terraform/modules/gpu_inference/main.tf` |

Total secrets across both modules: **21** (18 app secrets + 3 observability
config secrets), not the 15 previously documented here — the previous list
also omitted OpenRouter entirely. See [Secrets storage and access](#secrets-storage-and-access) below for the corrected list.

### Deploying manually (break-glass)

If CI/CD is unavailable and you need to deploy urgently:

```bash
# Authenticate as yourself
gcloud auth login
gcloud config set project YOUR_PROJECT_ID

# Build and push
docker build --target prod -t europe-west3-docker.pkg.dev/PROJECT/taskorbit/backend:manual ./backend
gcloud auth configure-docker europe-west3-docker.pkg.dev
docker push europe-west3-docker.pkg.dev/PROJECT/taskorbit/backend:manual

# Deploy
gcloud run deploy taskorbit-backend \
  --image europe-west3-docker.pkg.dev/PROJECT/taskorbit/backend:manual \
  --region europe-west3
```

This uses your own `gcloud` identity, not the CI/CD service account — you
need at least `roles/artifactregistry.writer` and `roles/run.admin` on the
project (or ask an admin to grant them temporarily).

---

## Secrets storage and access

### Where secrets live

All sensitive values are stored in **GCP Secret Manager** under the prefix
`taskorbit-`. 18 are provisioned by `terraform/modules/secrets/`, and 3 more
(Prometheus/Loki/Promtail config) by `terraform/modules/observability/`.
They are never embedded in container images, environment files, or source
code.

| Secret Manager ID | What it holds |
|---|---|
| `taskorbit-database-url` | PostgreSQL connection string |
| `taskorbit-livekit-url` / `-livekit-api-key` / `-livekit-api-secret` | LiveKit Cloud credentials |
| `taskorbit-deepgram-api-key` / `-deepgram-model` / `-deepgram-language` | Deepgram (STT or TTS, per agent) |
| `taskorbit-elevenlabs-api-key` / `-elevenlabs-voice-id` / `-elevenlabs-model` | ElevenLabs (STT or TTS, per agent) |
| `taskorbit-openai-api-key` / `-openai-model` | OpenAI provider |
| `taskorbit-google-api-key` / `-google-model` | Google Gemini provider |
| `taskorbit-openrouter-api-key` / `-openrouter-model` | OpenRouter provider |
| `taskorbit-grafana-admin-password` / `-grafana-admin-user` | Grafana admin login |
| `taskorbit-prometheus-config` | Prometheus scrape config YAML (observability module) |
| `taskorbit-loki-config` | Loki storage config YAML (observability module) |
| `taskorbit-promtail-config` | Promtail config (observability module) |

Ollama's `OLLAMA_BASE_URL` / `OLLAMA_MODEL` are passed as **plain env
vars**, not secrets — deliberately, to avoid a dependency cycle between the
`secrets`, `gpu_inference`, and `iam` modules (see the comment in `main.tf`).

### How Cloud Run services access secrets

Secrets are injected as **environment variables at runtime** via the Cloud
Run service definition, not baked into the image. Each Cloud Run service has
a service account with `roles/secretmanager.secretAccessor`. Cloud Run
fetches the latest secret version on each new instance start — it does
**not** hot-reload a running instance when a new version is added.

To update a secret value without redeploying:

```bash
echo -n "new-value" | gcloud secrets versions add taskorbit-openai-api-key --data-file=-
# The new value takes effect on the next Cloud Run instance start.
# Force a new revision (zero-downtime rolling update):
gcloud run services update taskorbit-backend --region europe-west3 --no-traffic
gcloud run services update-traffic taskorbit-backend --region europe-west3 --to-latest
```

### Rotating secrets

Terraform has `lifecycle { ignore_changes = [secret_data] }` on secret
versions so you can rotate keys without Terraform drift. To force Terraform
to overwrite a secret (e.g. after a tfvars change), taint the version:

```bash
terraform taint 'module.secrets.google_secret_manager_secret_version.versions["openai-api-key"]'
terraform apply
```

---

## Automatic shutdown for idle cost savings

Cloud Run services scale to zero automatically when there is no traffic —
no configuration is needed. The **worker** is typically the exception,
running with a nonzero `min_instances` to keep the LiveKit connection warm
(configurable via `worker_min_instances`).

Cloud SQL does **not** scale automatically and bills continuously for vCPU
and RAM even at `ZONAL` (single-zone, no-HA) tier. Cloud Scheduler jobs stop
and start the instance around business hours:

| Job | Schedule (CET/CEST) | Action |
|---|---|---|
| `taskorbit-sql-stop` | 22:00 Mon–Fri | Sets Cloud SQL `activationPolicy=NEVER` (stops billing for compute) |
| `taskorbit-sql-start` | 07:00 Mon–Fri | Sets Cloud SQL `activationPolicy=ALWAYS` (restarts the instance) |

The jobs call the Cloud SQL Admin REST API directly using an OAuth2 token
from the scheduler's service account. No custom code or Cloud Functions are
required.

### Checking current Cloud SQL state

```bash
gcloud sql instances describe taskorbit-postgres --format="value(settings.activationPolicy)"
# ALWAYS = running, NEVER = stopped
```

---

## Local developer authentication

Developers working locally use **Application Default Credentials (ADC)** —
no service-account key is required for this path (it's separate from the
CI/CD service account discussed above).

### One-time setup

```bash
gcloud auth login
gcloud auth application-default login
gcloud config set project YOUR_PROJECT_ID
```

### Accessing Secret Manager locally

```bash
gcloud secrets versions access latest --secret=taskorbit-database-url
gcloud secrets list --filter="name ~ taskorbit"
```

### Connecting to Cloud SQL locally

```bash
curl -o cloud-sql-proxy https://storage.googleapis.com/cloud-sql-connectors/cloud-sql-proxy/v2.14.2/cloud-sql-proxy.linux.amd64
chmod +x cloud-sql-proxy

./cloud-sql-proxy PROJECT:europe-west3:taskorbit-postgres --port=5432

psql "host=127.0.0.1 port=5432 dbname=taskorbit user=taskorbit"
```

> Note: this is the Cloud SQL proxy port for connecting to the **production**
> database. It's unrelated to the local `docker-compose` Postgres, which
> exposes host port **5435** — see
> [Build & Deploy Documentation](Build-and-Deploy-Documentation).

### Required IAM for local access

| Role | Purpose |
|---|---|
| `roles/secretmanager.secretAccessor` | Read secrets via gcloud / ADC |
| `roles/cloudsql.client` | Connect via Cloud SQL Auth Proxy |
| `roles/run.viewer` | View Cloud Run service status |

---

## Production Observability

### Prometheus (metrics scraping)

Prometheus runs as a Cloud Run service (`taskorbit-prometheus`, pinned image
`prom/prometheus:v2.55.0`) and scrapes both the backend and worker via their
public HTTPS Cloud Run URLs.

**Why public URLs instead of internal:** backend and worker both hold
`INGRESS_TRAFFIC_ALL` with `allUsers` as `roles/run.invoker`, so Prometheus
can reach `/metrics` without a token. Do not add a `credentials_file` or
`authorization` block to the Prometheus config — the GKE-only token path
does not exist on Cloud Run.

**Config management:** the scrape config is stored in Secret Manager as
`taskorbit-prometheus-config`.

```bash
# 1. Update the secret via Terraform (preferred — keeps state consistent)
terraform apply -target=module.observability

# 2. Redeploy Prometheus to pick up the new secret version
gcloud run services update taskorbit-prometheus \
  --region=europe-west3 --project=amos-taskorbit
```

> Cloud Run fetches secret versions at instance startup — creating a new
> secret version does **not** automatically reload a running instance.
> Redeploy to be certain.

### Loki (log aggregation)

In production there is no Docker daemon — Promtail cannot mount
`/var/run/docker.sock` the way it does locally. Instead:

1. Cloud Run stdout → **Cloud Logging** (automatic)
2. A Cloud Logging sink filters `taskorbit-backend` and `taskorbit-worker` log entries
3. The sink publishes to a Pub/Sub topic
4. A Pub/Sub push subscription delivers to Loki's push endpoint with an OIDC token

### Grafana (dashboards)

Grafana runs on Cloud Run behind its own dedicated load balancer (separate
from the backend/frontend load balancer). Its image **is** built and pushed
by `deploy.yml` (unlike Loki/Prometheus, which run pinned upstream images).
Anonymous access is disabled in production — log in with credentials from
Secret Manager:

```bash
gcloud secrets versions access latest --secret=taskorbit-grafana-admin-user
gcloud secrets versions access latest --secret=taskorbit-grafana-admin-password
```

The Grafana image bakes in provisioning files from
`infra/grafana/provisioning/` (datasources + dashboard JSON).

### Observability service ingress summary

| Service | Ingress | Public IAM | Why |
|---|---|---|---|
| `taskorbit-backend` | `INGRESS_TRAFFIC_ALL` | `allUsers` invoker | Frontend API calls + Prometheus scrape |
| `taskorbit-worker` | `INGRESS_TRAFFIC_ALL` | `allUsers` invoker | Prometheus scrapes `/metrics` on port 8001 |
| `taskorbit-frontend` | `INGRESS_TRAFFIC_ALL` | `allUsers` invoker | End-user browser access |
| `taskorbit-prometheus` | `INGRESS_TRAFFIC_ALL` | `allUsers` invoker | Grafana queries Prometheus |
| `taskorbit-loki` | `INGRESS_TRAFFIC_ALL` | `allUsers` invoker | Pub/Sub push + Grafana queries |
| `taskorbit-grafana` | `INGRESS_TRAFFIC_ALL` | `allUsers` invoker | Browser access (login form handles auth) |

All six confirmed against `terraform/modules/cloud_run/main.tf` and
`terraform/modules/observability/main.tf`.

---

*See also: [CI/CD Configuration](CiCD-Configuration) · [Build & Deploy Documentation](Build-and-Deploy-Documentation) · [System Architecture](System-Architecture)*
