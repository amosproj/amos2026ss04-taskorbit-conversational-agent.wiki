# Cloud Deployment Guide

This page covers how TaskOrbit's production environment works on GCP: how CI/CD authenticates, how secrets are stored, how automated cost-saving shutdown works, and how developers authenticate locally.

---

## Architecture overview

```
GitHub Actions (push to main)
        │
        │  OIDC token (no stored key)
        ▼
GCP Workload Identity ──► CI/CD Service Account
        │
        ├── docker build --target prod
        ├── docker push → Artifact Registry
        └── gcloud run deploy → Cloud Run
                │
                ├── taskorbit-backend   (INGRESS_TRAFFIC_ALL, allUsers invoker)
                ├── taskorbit-worker    (INGRESS_TRAFFIC_ALL, allUsers invoker — /metrics scraped by Prometheus)
                └── taskorbit-frontend  (INGRESS_TRAFFIC_ALL, allUsers invoker)
                        │
                        ├── Cloud SQL PostgreSQL 16 (private IP)
                        └── Secret Manager (API keys)

Observability (Cloud Run):
        ├── taskorbit-prometheus  (scrapes backend + worker /metrics via public URLs)
        ├── taskorbit-loki        (receives logs via Cloud Logging → Pub/Sub push)
        └── taskorbit-grafana     (login-protected dashboard at grafana.<domain>)
```

---

## CI/CD authentication

### How it works — Workload Identity Federation

The CI/CD pipeline **never stores a long-lived service-account JSON key**. Instead it uses [Workload Identity Federation](https://cloud.google.com/iam/docs/workload-identity-federation) with GitHub's OIDC provider:

1. GitHub Actions generates a short-lived OIDC token signed by `https://token.actions.githubusercontent.com`.
2. The `google-github-actions/auth` action exchanges that token with GCP's Workload Identity Pool.
3. GCP validates the token's `assertion.repository` claim against an `attribute_condition` that restricts access to this repository only — tokens from any other repository are rejected.
4. GCP issues a short-lived access token scoped to the `taskorbit-cicd` service account.
5. All subsequent `gcloud` and `docker` commands in the job use that token.

The token expires when the job ends. No credential needs to be rotated or revoked.

### Required GitHub Actions secrets

Go to **Settings → Secrets and variables → Actions** in the GitHub repository and add:

| Secret name | Where to get the value |
|---|---|
| `GCP_PROJECT_ID` | Your GCP project ID (e.g. `my-project-123`) |
| `GCP_WORKLOAD_IDENTITY_PROVIDER` | `terraform output workload_identity_provider` |
| `GCP_SA_EMAIL` | `terraform output cicd_service_account_email` |

Run these after the first `terraform apply`:

```bash
cd terraform
terraform output workload_identity_provider
terraform output cicd_service_account_email
```

### What the CI/CD service account can do

The `taskorbit-cicd` SA has exactly these roles (principle of least privilege):

| Role | Purpose |
|---|---|
| `roles/artifactregistry.writer` | Push Docker images |
| `roles/run.admin` | Deploy Cloud Run services |
| `roles/iam.serviceAccountUser` | Act as the per-service SAs during deploy |
| `roles/secretmanager.secretAccessor` | Read secrets during build if needed |

It cannot create or delete infrastructure — Terraform is the only path for that.

---

### What Terraform Provisions

For reference, this table maps each Terraform module to the GCP resources it creates:

| Module | GCP resources | Key file |
|---|---|---|
| `network` | VPC, subnet, Cloud Router, NAT gateway, VPC connector | `terraform/modules/network/main.tf` |
| `iam` | 5 service accounts, Workload Identity pool + provider, IAM bindings | `terraform/modules/iam/main.tf` |
| `registry` | Artifact Registry repository `taskorbit` (europe-west1) | `terraform/modules/registry/main.tf` |
| `database` | Cloud SQL PostgreSQL 16, private IP only, regional HA, PITR backups | `terraform/modules/database/main.tf` |
| `secrets` | 15 Secret Manager secrets prefixed `taskorbit-` | `terraform/modules/secrets/main.tf` |
| `cloud_run` | 3 Cloud Run v2 services + Global HTTPS load balancer | `terraform/modules/cloud_run/main.tf` |
| `scheduler` | Cloud Scheduler jobs: SQL stop (22:00 CET) / start (07:00 CET) Mon–Fri | `terraform/modules/scheduler/main.tf` |
| `observability` | Prometheus + Loki + Grafana on Cloud Run, GCS bucket for logs | `terraform/modules/observability/main.tf` |


### Deploying manually (break-glass)

If CI/CD is unavailable and you need to deploy urgently:

```bash
# Authenticate as yourself
gcloud auth login
gcloud config set project YOUR_PROJECT_ID

# Build and push
docker build --target prod -t europe-west1-docker.pkg.dev/PROJECT/taskorbit/backend:manual ./backend
gcloud auth configure-docker europe-west1-docker.pkg.dev
docker push europe-west1-docker.pkg.dev/PROJECT/taskorbit/backend:manual

# Deploy
gcloud run deploy taskorbit-backend \
  --image europe-west1-docker.pkg.dev/PROJECT/taskorbit/backend:manual \
  --region europe-west1
```

---

## Secrets storage and access

### Where secrets live

All sensitive values are stored in **GCP Secret Manager** under the prefix `taskorbit-`. They are provisioned by `terraform/modules/secrets/` and are never embedded in container images, environment files, or source code.

| Secret Manager ID | What it holds |
|---|---|
| `taskorbit-database-url` | PostgreSQL connection string (Unix socket path for Cloud Run) |
| `taskorbit-livekit-url` | LiveKit Cloud WSS URL |
| `taskorbit-livekit-api-key` | LiveKit API key |
| `taskorbit-livekit-api-secret` | LiveKit API secret |
| `taskorbit-deepgram-api-key` | Deepgram STT key |
| `taskorbit-elevenlabs-api-key` | ElevenLabs TTS key |
| `taskorbit-openai-api-key` | OpenAI LLM key |
| `taskorbit-google-api-key` | Google Gemini key |
| `taskorbit-grafana-admin-password` | Grafana admin login password |
| `taskorbit-prometheus-config` | Prometheus scrape config YAML |
| `taskorbit-loki-config` | Loki storage config YAML |

### How Cloud Run services access secrets

Secrets are injected as **environment variables at runtime** via the Cloud Run service definition (not baked into the image). Each Cloud Run service has a service account with `roles/secretmanager.secretAccessor`. Cloud Run fetches the latest secret version on each new instance start.

To update a secret value without redeploying:

```bash
echo -n "new-value" | gcloud secrets versions add taskorbit-openai-api-key --data-file=-
# The new value takes effect on the next Cloud Run instance start.
# Force a new revision (zero-downtime rolling update):
gcloud run services update taskorbit-backend --region europe-west1 --no-traffic
gcloud run services update-traffic taskorbit-backend --region europe-west1 --to-latest
```

### Rotating secrets

Terraform has `lifecycle { ignore_changes = [secret_data] }` on secret versions so you can rotate keys without Terraform drift. To force Terraform to overwrite a secret (e.g. after a tfvars change), taint the version:

```bash
terraform taint 'module.secrets.google_secret_manager_secret_version.versions["openai-api-key"]'
terraform apply
```

---

## Automatic shutdown for idle cost savings

Cloud Run services already scale to zero automatically when there is no traffic — no configuration is needed. The **worker** is the exception: it holds `min_instances=1` to keep the LiveKit WebSocket open permanently.

Cloud SQL does **not** scale automatically and bills continuously for vCPU and RAM. Cloud Scheduler jobs stop and start the instance around business hours:

| Job | Schedule (CET/CEST) | Action |
|---|---|---|
| `taskorbit-sql-stop` | 22:00 Mon–Fri | Sets Cloud SQL `activationPolicy=NEVER` (stops billing for compute) |
| `taskorbit-sql-start` | 07:00 Mon–Fri | Sets Cloud SQL `activationPolicy=ALWAYS` (restarts the instance) |

The jobs call the Cloud SQL Admin REST API directly using an OAuth2 token from the `taskorbit-scheduler` service account. No custom code or Cloud Functions are required.

### Disabling auto-shutdown

Set `enable_auto_shutdown = false` in `terraform.tfvars` and run `terraform apply`.

### Scaling the worker overnight (optional)

If 24/7 voice availability is not required, set `scale_worker_overnight = true`. The scheduler will reduce the worker's `minInstanceCount` to 0 at 22:00 and back to 1 at 07:00. This drops any active LiveKit rooms during the off-hours window.

### Checking current Cloud SQL state

```bash
gcloud sql instances describe taskorbit-postgres --format="value(settings.activationPolicy)"
# ALWAYS = running, NEVER = stopped
```

---

## Local developer authentication

Developers working locally use **Application Default Credentials (ADC)** — no service-account key is required.

### One-time setup

```bash
# Install the gcloud CLI if not already installed
# https://cloud.google.com/sdk/docs/install

# Log in and set up ADC
gcloud auth login
gcloud auth application-default login
gcloud config set project YOUR_PROJECT_ID
```

### Accessing Secret Manager locally

```bash
# Read a secret (e.g. to check the current DB URL)
gcloud secrets versions access latest --secret=taskorbit-database-url

# List all taskorbit secrets
gcloud secrets list --filter="name ~ taskorbit"
```

### Connecting to Cloud SQL locally

Use the Cloud SQL Auth Proxy to get a local TCP socket that behaves identically to the Unix socket used by Cloud Run:

```bash
# Install the proxy
curl -o cloud-sql-proxy https://storage.googleapis.com/cloud-sql-connectors/cloud-sql-proxy/v2.14.2/cloud-sql-proxy.linux.amd64
chmod +x cloud-sql-proxy

# Run it (uses your ADC automatically)
./cloud-sql-proxy PROJECT:europe-west1:taskorbit-postgres --port=5432

# Connect with psql in another terminal
psql "host=127.0.0.1 port=5432 dbname=taskorbit user=taskorbit"
```

### Running the backend locally against Cloud SQL

```bash
# Get the DB password from Secret Manager
DB_URL=$(gcloud secrets versions access latest --secret=taskorbit-database-url)

# Run the Cloud SQL proxy in the background, then start the API
./cloud-sql-proxy PROJECT:europe-west1:taskorbit-postgres --port=5432 &
DATABASE_URL="postgresql://taskorbit:PASSWORD@localhost:5432/taskorbit" \
  poetry run taskorbit-api
```

### Required IAM for local access

Your personal Google account needs these roles on the project (ask a project admin to grant them):

| Role | Purpose |
|---|---|
| `roles/secretmanager.secretAccessor` | Read secrets via gcloud / ADC |
| `roles/cloudsql.client` | Connect via Cloud SQL Auth Proxy |
| `roles/run.viewer` | View Cloud Run service status |

---

## Production Observability

### Prometheus (metrics scraping)

Prometheus runs as a Cloud Run service (`taskorbit-prometheus`) and scrapes both the backend and worker via their public HTTPS Cloud Run URLs.

**Why public URLs instead of internal:** The worker holds `INGRESS_TRAFFIC_ALL` (not `INGRESS_TRAFFIC_INTERNAL_ONLY`) so Prometheus can reach `/metrics` on port 8001. Both services have `allUsers` as `roles/run.invoker` — no auth token is needed in the scrape config. Do not add a `credentials_file` or `authorization` block to the Prometheus config; the path `/var/run/secrets/google/token` is GKE-only and does not exist on Cloud Run.

**Config management:** The Prometheus scrape config is stored in Secret Manager as `taskorbit-prometheus-config`. To update it:

```bash
# 1. Update the secret via Terraform (preferred — keeps state consistent)
terraform apply -target=module.observability

# 2. Redeploy Prometheus to pick up the new secret version
gcloud run services update taskorbit-prometheus \
  --region=europe-west3 --project=amos-taskorbit

# Alternative: hot-reload without redeploying (only works if the volume-mounted
# file has already refreshed, which is not guaranteed on Cloud Run)
curl -X POST https://<prometheus-cloud-run-url>/-/reload
```

> Cloud Run fetches secret versions at instance startup — creating a new secret version does **not** automatically reload a running instance. Redeploy to be certain.

### Loki (log aggregation)

In production there is no Docker daemon — Promtail cannot mount `/var/run/docker.sock`. Instead:

1. Cloud Run stdout → **Cloud Logging** (automatic)
2. A Cloud Logging sink filters `taskorbit-backend` and `taskorbit-worker` log entries
3. The sink publishes to the `taskorbit-loki-logs` Pub/Sub topic
4. A Pub/Sub push subscription delivers to `https://<loki-url>/loki/api/v1/push` with an OIDC token

**Known limitation:** Pub/Sub push wraps each message in a base64 envelope. Loki's `/loki/api/v1/push` endpoint expects its own stream JSON format. This means logs delivered via direct Pub/Sub → Loki push may not be parsed correctly. The long-term fix is a Promtail Cloud Run service with a `gcplog` Pub/Sub source that handles the envelope format.

### Grafana (dashboards)

Grafana runs at `https://grafana.<domain>` behind its own load balancer. Anonymous access is **disabled** in production. Log in with the credentials stored in Secret Manager:

```bash
gcloud secrets versions access latest --secret=taskorbit-grafana-admin-user
gcloud secrets versions access latest --secret=taskorbit-grafana-admin-password
```

Prometheus and Loki datasource URLs are injected as environment variables (`PROMETHEUS_URL`, `LOKI_URL`) by Terraform at deploy time — they point to the Cloud Run service URIs. The Grafana image bakes in provisioning files from `infra/grafana/provisioning/` (datasources + dashboard JSON); no manual setup is needed after deploy.

### Observability service ingress summary

| Service | Ingress | Public IAM | Why |
|---|---|---|---|
| `taskorbit-backend` | `INGRESS_TRAFFIC_ALL` | `allUsers` invoker | Frontend API calls + Prometheus scrape |
| `taskorbit-worker` | `INGRESS_TRAFFIC_ALL` | `allUsers` invoker | Prometheus scrapes `/metrics` on port 8001 |
| `taskorbit-frontend` | `INGRESS_TRAFFIC_ALL` | `allUsers` invoker | End-user browser access |
| `taskorbit-prometheus` | `INGRESS_TRAFFIC_ALL` | `allUsers` invoker | Grafana queries Prometheus |
| `taskorbit-loki` | `INGRESS_TRAFFIC_ALL` | `allUsers` invoker | Pub/Sub push + Grafana queries |
| `taskorbit-grafana` | `INGRESS_TRAFFIC_ALL` | `allUsers` invoker | Browser access (login form handles auth) |

> **TODO:** Once a domain + load balancer is fully configured, revert backend, worker, and frontend to `INGRESS_TRAFFIC_INTERNAL_LOAD_BALANCER`. Observability services can remain `INGRESS_TRAFFIC_ALL` or be put behind the same LB.
