# CI / CD — TaskOrbit Conversational Agent

**Issue:** [#74 Documentation](https://github.com/amosproj/amos2026ss04-taskorbit-conversational-agent/issues/74)

This document is the team-facing guide to the GitHub Actions pipeline. It
covers what each workflow does, how to reproduce its checks locally, how to
debug a red build, and how to extend the pipeline. There are **7** workflow
files, not 3 — an earlier draft of this page only documented the two lint
workflows and the smoke test. See [Cloud Deployment](Cloud-Deployment) for
the full deployment/infrastructure story behind `deploy.yml`.

---

## Where the workflow files live

| File | Badge label | What it does |
|---|---|---|
| `.github/workflows/backend-lint.yml` | **Backend Linting** | install → ruff check → ruff format --check → pytest |
| `.github/workflows/frontend-lint.yml` | **Frontend Linting** | `npm ci` → ESLint → Prettier `--check` |
| `.github/workflows/start-web-service.yml` | **Start Web Service** | Smoke test — boot FastAPI + curl `/health`; build the frontend bundle |
| `.github/workflows/validate-agent-configs.yml` | **Validate agent configs** | Runs `scripts/validate_agent_configs.py` against PR changes |
| `.github/workflows/verify-sbom.yml` | **Verify SBOM** | Regenerates the CycloneDX SBOM + frontend legal notices, fails if committed artifacts are stale |
| `.github/workflows/benchmark.yml` | **Benchmark Environment** | Issue #86 — builds the benchmark image, dry-runs both pipeline configs, validates output structure |
| `.github/workflows/deploy.yml` | **Deploy to GCP** | Builds images and deploys to Cloud Run — see [Cloud Deployment](Cloud-Deployment) |
| `.github/actions/backend-bootstrap` | _(composite)_ | Python + Poetry + cache + `poetry install` |
| `.github/actions/frontend-bootstrap` | _(composite)_ | Node + npm cache + `npm ci` |

Each top-level workflow has its own status badge in the repository
[`README.md`](../README.md). Workflows are independent of each other — a
regression in one doesn't block the others from running, which makes
failures easier to localise on the PR checks page.

---

## When each pipeline runs

Unlike an earlier version of this page claimed, **not every workflow runs on
every push**. Triggers differ per workflow:

| Workflow | Trigger |
|---|---|
| Backend Linting | Every push, every PR, any branch |
| Frontend Linting | Every push, every PR, any branch |
| Start Web Service | Every push, any branch (`branches: ["**"]`) |
| Validate agent configs | PR opened / synchronize / reopened |
| Verify SBOM | Push to `main` or `prod`, every PR, manual `workflow_dispatch` |
| Benchmark Environment | Push to `feature/benchmarking-environment`, manual `workflow_dispatch` |
| Deploy to GCP | `workflow_run` — fires after **Start Web Service** completes successfully on branch **`prod`** — plus manual `workflow_dispatch` |

There are no `paths:` filters on the lint/smoke workflows — every push and PR
on any branch runs all three of them, so the team always sees the same,
predictable core checks. Inside each workflow, jobs are chained with
`needs:` so a broken stage short-circuits the run.

Each workflow has its own `concurrency` group so a fresh push to the same
branch cancels the previous in-flight run for that workflow only.

---

## What the core pipelines do

Each of the three always-on workflows checks out the repo and uses the
shared bootstrap composite (Python+Poetry+venv cache, or Node+npm cache) at
the start of every job.

```mermaid
flowchart LR
  subgraph BL [Backend Linting workflow]
    direction LR
    B1[1 Install] --> B2[2 Lint] --> B3[3 Format] --> B4[4 Tests]
  end
  subgraph FL [Frontend Linting workflow]
    direction LR
    F1[1 Install] --> F2[2 Lint] --> F3[3 Format]
  end
  subgraph WS [Start Web Service workflow]
    direction LR
    W1[Backend boot &#43; /health]
    W2[Frontend production build]
  end
```

### Backend Linting (`backend-lint.yml`)

| Job id (for `act -j`) | Display name | What it runs |
|---|---|---|
| `install` | 1. Install | Bootstrap + import smoke check |
| `lint` | 2. Lint (ruff check) | Bootstrap + `ruff check .` |
| `format` | 3. Format (ruff format) | Bootstrap + `ruff format --check` |
| `tests` | 4. Tests (pytest) | Bootstrap + `pytest` |

- Python `3.11` matches `backend/.python-version` and `backend/Dockerfile`.
- `ruff` is configured in `backend/pyproject.toml` (`[tool.ruff]`).
- `pytest` configuration lives in `[tool.pytest.ini_options]`. All current
  tests use mocks for LiveKit/Postgres, so no real services or secrets are
  required in CI.

### Frontend Linting (`frontend-lint.yml`)

| Job id (for `act -j`) | Display name | What it runs |
|---|---|---|
| `install` | 1. Install | Bootstrap + tool versions |
| `lint` | 2. Lint (ESLint) | Bootstrap + `npm run lint` |
| `format` | 3. Format (Prettier --check) | Bootstrap + `npm run format:check` |

- Node `20` LTS.
- ESLint flat config in `frontend/eslint.config.js`, Prettier config in
  `frontend/.prettierrc.json`, ignore lists in `frontend/.prettierignore`.
- The lint step fails on **errors** only. Warnings are printed but do not
  fail the build. To gate on a specific warning, raise its severity to
  `error` in the flat config.
- No test step — there is no frontend test suite yet.

### Start Web Service (`start-web-service.yml`)

A smoke-test pipeline that proves both halves of the stack actually
*start* — not just lint clean.

| Job id (for `act -j`) | Display name | What it runs |
|---|---|---|
| `backend` | Backend — boot & /health | Boots `taskorbit-api` on `127.0.0.1:8000`, polls `/health`, asserts `"status":"ok"`, then tears down |
| `frontend` | Frontend — production build | `npm run build` (`tsc -b && vite build`); checks `dist/index.html` exists |

- The backend job runs with `APP_ENV=production` so `uvicorn` does **not**
  enable auto-reload.
- `/health` does not touch the database, so this smoke test does not
  require Postgres or any other external service.
- On failure, the API log is uploaded as a workflow artifact
  (`backend-smoke-api-log`) for offline inspection.

### Validate agent configs (`validate-agent-configs.yml`)

Runs `python3 scripts/validate_agent_configs.py` on every PR
(opened/synchronize/reopened) to catch malformed agent configuration JSON
before it merges.

### Verify SBOM (`verify-sbom.yml`)

Installs Syft `v1.38.2`, runs `./scripts/generate-sbom.sh` to regenerate
`Documentation/sbom.cyclonedx.json` and
`frontend/src/generated/legal-notices.json`, then runs
`git diff --exit-code` against both files. If regeneration produces a diff,
the committed artifacts are stale and the job fails with a message telling
the author to re-run the script and commit. See
[SBOM & Legal Notices](SBOM-&-Legal-Notices).

### Benchmark Environment (`benchmark.yml`)

Issue #86. Validates the benchmarking harness (build → dry-run both pipeline
configs → check `results.jsonl`/`index.csv` structure → upload `results/` as
an artifact) using `--dry-run` so no provider API keys are needed in CI.
Real provider runs happen locally or in scheduled jobs, not in this
workflow. See [Component Benchmarking](Component-Benchmarking).

### Deploy to GCP (`deploy.yml`)

Builds and deploys to Cloud Run after the smoke test passes on `prod`. This
is documented in full in [Cloud Deployment](Cloud-Deployment) — including
the current static-key GCP authentication and the pending Workload Identity
migration — rather than duplicated here.

---

## Caching

| Layer | Cached path | Key |
|---|---|---|
| Backend pip wheels | `~/.cache/pip` | Managed by `actions/setup-python` (`cache: pip`) |
| Backend Poetry venv | `backend/.venv` | `poetry-v1-${{ hashFiles('backend/poetry.lock') }}` |
| Frontend npm registry | `~/.npm` | Managed by `actions/setup-node` (`cache: npm`) |

The `.venv` cache key includes the lockfile hash, so changing
`backend/poetry.lock` automatically invalidates the cache. If a cache ever
gets poisoned (e.g. a partial install), bump the `v1` segment in the cache
key in `.github/actions/backend-bootstrap/action.yml`.

---

## Pre-commit hooks (recommended)

The repository ships a [`pre-commit`](https://pre-commit.com/) config at
[`.pre-commit-config.yaml`](../.pre-commit-config.yaml) that runs the same
lint/format checks **automatically on every `git commit`**, scoped to the
files you actually staged.

What runs on commit:

- **Generic hygiene** — trim trailing whitespace, fix end-of-file newline,
  check YAML/TOML, check for merge conflict markers, block large files
  (>1 MB).
- **Backend** — `ruff --fix` and `ruff format` for staged `.py` files under `backend/`.
- **Frontend** — `eslint --fix` and `prettier --write` for staged
  `.ts`/`.tsx`/`.css` files under `frontend/`, using the project's own
  `frontend/node_modules/.bin/` binaries.

### One-time setup (Poetry-based, recommended)

`pre-commit` is already declared in `backend/pyproject.toml`'s dev
dependencies (`pre-commit = "^4.0.0"`), so `poetry install` in `backend/` is
the only install you need.

```bash
cd backend && poetry install --with dev && cd ..
poetry -C backend run pre-commit install
cd frontend && npm install && cd ..
```

After the second command, every `git commit` automatically runs the hooks
against the files you staged. Hooks that auto-fix (ruff, prettier, eslint)
write the corrected file to disk; the commit aborts so you can re-stage and
re-run `git commit`.

### Alternative: install pre-commit standalone

```bash
pip install --user pre-commit          # system Python
brew install pre-commit                # macOS Homebrew
pipx install pre-commit                # if you use pipx
```

Then run `pre-commit install` from the repo root.

### Useful commands

```bash
poetry -C backend run pre-commit run --all-files      # run every hook against the whole repo
poetry -C backend run pre-commit run ruff --all-files  # run a single hook
poetry -C backend run pre-commit autoupdate            # bump rev pins in .pre-commit-config.yaml
git commit --no-verify                                 # bypass hooks (use sparingly)
```

> Note: bypassing with `--no-verify` is fine for emergency commits, but CI
> still runs the same checks on the PR, so the failure shifts there.

---

## Run the same checks locally

### Backend

```bash
cd backend
poetry install --with dev
poetry run ruff check .
poetry run ruff format --check .
poetry run pytest

# Auto-fix:
poetry run ruff check --fix .
poetry run ruff format .
```

### Frontend

```bash
cd frontend
npm ci
npm run lint
npm run format:check

# Auto-fix:
npm run lint -- --fix
npm run format
```

### SBOM

```bash
./scripts/generate-sbom.sh
git diff --exit-code Documentation/sbom.cyclonedx.json frontend/src/generated/legal-notices.json
```

### Agent config validation

```bash
python3 scripts/validate_agent_configs.py
```

---

## Troubleshooting common failures

| Symptom in the failed job | Likely cause | Fix |
|---|---|---|
| `ruff check` reports errors | New code violates a lint rule | Run `poetry run ruff check --fix .` then commit. |
| `ruff format --check` exits non-zero | A file in the diff isn't ruff-formatted | Run `poetry run ruff format .` and commit. |
| `pytest` fails on a single test | Genuine regression | Reproduce locally with `poetry run pytest tests/path/to/test_file.py::test_name -x -vv`. |
| `pytest` fails on `ModuleNotFoundError` | A new dep was added but `poetry.lock` wasn't committed | Commit the updated `poetry.lock`. |
| `eslint` complains about `Could not find config file` | `frontend/eslint.config.js` deleted or moved | Restore the flat config; ESLint v9 requires it. |
| `prettier --check` flags many files | A new contributor's editor isn't running Prettier | Run `npm run format` once and commit. |
| `npm ci` fails with `lock file out of sync` | `package.json` changed without re-running `npm install` | Run `npm install`, commit `package-lock.json`. |
| Cached venv looks stale | A force-pushed `poetry.lock` collided with an older cache key | Bump the `v1` token in `.github/actions/backend-bootstrap/action.yml`. |
| `Verify SBOM` fails on `git diff --exit-code` | SBOM/legal-notices artifacts weren't regenerated after a dependency change | Run `./scripts/generate-sbom.sh` and commit the result. |
| `Validate agent configs` fails | A PR changed agent config JSON in a way that fails schema validation | Run `python3 scripts/validate_agent_configs.py` locally and fix the reported config. |
| `poetry: command not found` after the install step | `~/.local/bin` not on PATH | Already handled — the workflow appends it to `$GITHUB_PATH`. |
| Start Web Service: `API never became healthy` | FastAPI crashed on import or failed to bind `:8000` within 30s | Download the `backend-smoke-api-log` artifact. Reproduce locally with `cd backend && APP_ENV=production poetry run taskorbit-api --host 127.0.0.1 --port 8000`. |
| Start Web Service: `npm run build` fails on a TypeScript error | A new `.ts`/`.tsx` change introduces a type error | Reproduce locally with `cd frontend && npm run build`. |
| `Deploy to GCP` fails to authenticate | `GCP_SA_KEY` secret missing, expired, or rotated | Check **Settings → Secrets and variables → Actions**; see [Cloud Deployment](Cloud-Deployment) for the current auth model. |
| Pre-commit hook auto-fixed files and the commit aborted | Expected — ruff/prettier/eslint rewrite the file so you can review the fix | `git add -u` and re-run `git commit`. |

If a step's logs aren't enough to diagnose the issue, click the failing job
and download the run logs as an artifact for offline inspection.

---

## How to extend the pipeline

### Add type checking (recommended next step)

The projects already configure type checkers; they just aren't gated yet.

Backend — add a job between `format` and `tests` in `backend-lint.yml`:

```yaml
  typecheck:
    name: "3b. Type-check (mypy)"
    runs-on: ubuntu-latest
    needs: format
    steps:
      - uses: actions/checkout@v4
      - uses: ./.github/actions/backend-bootstrap
        with:
          python-version: ${{ env.PYTHON_VERSION }}
          poetry-version: ${{ env.POETRY_VERSION }}
      - name: Type-check with mypy
        working-directory: backend
        run: poetry run mypy src
```

Frontend — add a job after `format` in `frontend-lint.yml`:

```yaml
  typecheck:
    name: "4. Type-check (tsc)"
    runs-on: ubuntu-latest
    needs: format
    steps:
      - uses: actions/checkout@v4
      - uses: ./.github/actions/frontend-bootstrap
        with:
          node-version: ${{ env.NODE_VERSION }}
      - name: Type-check with tsc
        working-directory: frontend
        run: npm run type-check
```

> Note: `npm run build` in **Start Web Service** already runs `tsc -b`, so a
> TypeScript regression fails there too. A dedicated `typecheck` job just
> gives faster feedback.

### Add a frontend test job

```yaml
  tests:
    name: "4. Tests"
    runs-on: ubuntu-latest
    needs: format
    steps:
      - uses: actions/checkout@v4
      - uses: ./.github/actions/frontend-bootstrap
        with:
          node-version: ${{ env.NODE_VERSION }}
      - name: Run unit tests
        working-directory: frontend
        run: npm test -- --run
```

…and update this document to mention the new step.

### Switch `deploy.yml` to Workload Identity Federation

`deploy.yml` currently authenticates with the static `GCP_SA_KEY` secret.
`terraform/modules/iam` already provisions a Workload Identity pool + OIDC
provider for this (output `workload_identity_provider`) — the workflow just
hasn't been switched over yet. This is the highest-value next change to this
pipeline; see [Cloud Deployment](Cloud-Deployment) for the target auth model.

### Branch protection — merges require CI to pass

The default branch (`main`) is protected via GitHub's branch-protection
settings (**Settings → Branches → main**) so that a pull request can be
merged only after CI has passed and at least one reviewer has approved. The
required status checks are:

- `Backend Linting / 4. Tests (pytest)`
- `Frontend Linting / 3. Format (Prettier --check)`
- `Start Web Service / Backend — boot & /health`
- `Start Web Service / Frontend — production build`

> **Why these four checks?** Each workflow chains its stages with `needs:`,
> so the terminal job only goes green when every earlier stage did.
> Requiring just the last job of each chain effectively requires the entire
> pipeline, and dodges name collisions between the two lint workflows (both
> have a job called `1. Install`).
>
> `deploy.yml`, `benchmark.yml`, `validate-agent-configs.yml`, and
> `verify-sbom.yml` are intentionally **not** in this list — they either
> target `prod` specifically (deploy), run only on a feature branch
> (benchmark), or gate a narrower concern (config validation, SBOM
> freshness) than "can this PR merge to main."

---

## Quick reference

```bash
# Backend Linting workflow
cd backend
poetry install --with dev
poetry run ruff check . && poetry run ruff format --check . && poetry run pytest

# Frontend Linting workflow
cd frontend
npm ci
npm run lint && npm run format:check

# Start Web Service workflow
cd backend && APP_ENV=production poetry run taskorbit-api --host 127.0.0.1 --port 8000 &
curl -fsS http://127.0.0.1:8000/health    # expect {"status":"ok",...}
kill %1
cd ../frontend && npm run build           # tsc + vite build

# Verify SBOM workflow
./scripts/generate-sbom.sh
git diff --exit-code Documentation/sbom.cyclonedx.json frontend/src/generated/legal-notices.json

# Validate agent configs workflow
python3 scripts/validate_agent_configs.py
```

If those commands pass locally, the always-on part of the pipeline will be
green. `deploy.yml` and `benchmark.yml` aren't reproducible this way — see
[Cloud Deployment](Cloud-Deployment) and
[Component Benchmarking](Component-Benchmarking) respectively.
