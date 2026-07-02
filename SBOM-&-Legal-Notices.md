

**Issue:** [#138 SBOM Automation & Legal Notices UI](https://github.com/amosproj/amos2026ss04-taskorbit-conversational-agent/issues/138)  
**Branch:** `feature/138-sbom-legal-notices-ui`

---

## User story

> As a developer  
> I want the application to automatically generate an SBOM and display the third-party licenses as Legal Notices in the UI  
> So that I can view the open-source licenses and legal credits of the libraries used in the application

---

## Implementation status

| Area | Status |
|------|--------|
| Syft SBOM generation (`scripts/generate-sbom.sh`) | ✅ Done |
| CycloneDX artifact (`Documentation/sbom.cyclonedx.json`) | ✅ Done — 247 components |
| License extraction (`scripts/extract_legal_notices.py`) | ✅ Done |
| Legal Notices UI (footer dialog) | ✅ Done — 245 components shown |
| Unit tests (`test_extract_legal_notices.py`) | ✅ Done — 8/8 passing |
| CI verification (`.github/workflows/verify-sbom.yml`) | ✅ Done |
| Sprint 12 planning BOM (XLSX) | ✅ Done |
| Sprint 12 planning PDF export | ⏳ Manual — export from XLSX before release |
| Add `verify-sbom` as required PR check | ⏳ Optional follow-up |

---

## What is automated vs manual

| Step | Automated? | How |
|------|------------|-----|
| Scan backend + frontend dependencies | ✅ Yes | Syft reads `poetry.lock` + `package-lock.json` |
| Generate CycloneDX SBOM | ✅ Yes | `./scripts/generate-sbom.sh` |
| Extract licenses for UI | ✅ Yes | `extract_legal_notices.py` |
| Display in app footer | ✅ Yes | Bundled at frontend build time |
| Fail PR if artifacts are stale | ✅ Yes | `verify-sbom.yml` on every push/PR |

**License clearing:** blind accept — all dependencies are listed; unknown licenses show as `UNKNOWN` in the UI (not hidden).

---

## How it runs

### Local (developer workflow)

```bash
# Prerequisites: brew install syft
./scripts/generate-sbom.sh
```

This script:

1. Scans `backend/` with Syft (Poetry packages)
2. Scans `frontend/` with Syft (npm packages)
3. Merges both into `Documentation/sbom.cyclonedx.json`
4. Extracts `frontend/src/generated/legal-notices.json` for the UI

**When to run:** after any change to `backend/poetry.lock` or `frontend/package-lock.json`.

**Commit both generated files** together with the lockfile change.

### In the application

- No runtime scan — the frontend imports the committed `legal-notices.json` at build time.
- Users open **Legal Notices** from the app footer to search packages and licenses.

---

## CI/CD — does it run in the pipeline?

**Yes — but as a separate check, not a deploy gate.**

| Workflow | Triggers | What it does |
|----------|----------|--------------|
| `verify-sbom.yml` | Every push + every PR | Re-runs `generate-sbom.sh`, fails if committed artifacts differ |
| `deploy.yml` | After `Start Web Service` on `prod` | Deploy only — does **not** include SBOM verification |

So:

- **On every PR/push:** CI regenerates the SBOM and checks it matches what is committed.
- **On deploy to prod:** SBOM is **not** re-scanned; the frontend image bundles whatever `legal-notices.json` was committed at build time.

### Do we have to run it?

| Situation | Required? |
|-----------|-----------|
| Developer changes dependencies | **Yes** — run `./scripts/generate-sbom.sh` and commit artifacts |
| Normal code change (no lockfile change) | No — existing artifacts stay valid |
| PR merge | CI runs automatically; PR fails if artifacts are stale |
| Production deploy | No extra step — artifacts must already be committed |
| Sprint deliverables | **Manual** — update Bill of Materials in planning XLSX/PDF |

---

## Scope

| Layer | In SBOM / Legal Notices UI? |
|-------|----------------------------|
| Backend (Python / Poetry) | ✅ Yes |
| Frontend (npm / React) | ✅ Yes |
| Terraform providers | ❌ No — separate doc in `terraform/README.md` |

---

## Artifacts

| File | Purpose |
|------|---------|
| `Documentation/sbom.cyclonedx.json` | Full CycloneDX JSON 1.5 SBOM (machine-readable) |
| `frontend/src/generated/legal-notices.json` | License list for the UI |
| `Deliverables/sprint-12/planning-documents.xlsx` | Sprint Bill of Materials sheet |

Current values (as of last regeneration):

- **SBOM components:** 247
- **Legal notices (UI):** 245
- **Last generated:** see `generatedAt` in `legal-notices.json`

---

## Verification

```bash
# Regenerate
./scripts/generate-sbom.sh

# Unit tests
cd backend && poetry run pytest tests/test_extract_legal_notices.py -v

# UI smoke test
cd frontend && npm run dev
# → http://localhost:5173 → footer "Legal Notices"
```

Full checklist: `Documentation/sbom-testing-guide.md`

---

## Acceptance criteria mapping

| # | Criterion | Status |
|---|-----------|--------|
| 1 | SCA tool generates up-to-date SBOM | ✅ Syft → `sbom.cyclonedx.json` |
| 2 | Dependencies scanned with blind accept | ✅ All listed; unknown → `UNKNOWN` |
| 3 | Planning Documents SBOM updated | ✅ Sprint 12 XLSX done; PDF pending export |
| 4 | Legal Notices section/modal in UI | ✅ Footer link + dialog |
| 5 | UI renders auto-generated license info | ✅ Imports `legal-notices.json` |

---

## Related

- In-repo guide: [`Documentation/sbom.md`](sbom.md)
- Implementation plan: [`Documentation/issue-138-sbom-legal-notices-plan.md`](issue-138-sbom-legal-notices-plan.md)
- Testing guide: [`Documentation/sbom-testing-guide.md`](sbom-testing-guide.md)
- [Syft documentation](https://github.com/anchore/syft)

---

## Changelog

| Date | Change |
|------|--------|
| 2026-07-02 | Wiki page created; Sprint 12 BOM updated; automation verified end-to-end |
| 2026-07-01 | Initial SBOM generation + Legal Notices UI merged (#138) |
