# CI/CD Pipeline Design

**Date:** 2026-03-29
**Project:** gurus-agents
**Provider:** GitHub Actions

---

## Overview

Automated promotion pipeline using pull requests as the gate between environments. Every code change flows through `feature → dev → hml → main (prd)`, always via PRs created automatically by GitHub Actions. Merges are always manual — humans stay in control of each promotion.

---

## Branch Model

| Branch | Purpose |
|--------|---------|
| `main` | Production (prd) |
| `hml` | Homologation/staging |
| `dev` | Integration/development |
| `*` (any other) | Feature/fix branches |

---

## Promotion Flow

```
feature-x ──push──► PR opened: feature-x → dev
                              ↓ (manual merge)
              dev ──push──► PR opened: dev → hml
                              ↓ (manual merge)
              hml ──push──► PR opened: hml → main  (label: patch)
                              ↓ (manual merge)
             main ──────────────────────────────► semver tag created
```

---

## Workflows

### 1. `pr-to-dev.yml`

- **Trigger:** `push` on any branch except `dev`, `hml`, `main`
- **Action:** Opens PR `{branch} → dev` using `gh pr create`
- **De-duplication:** Checks with `gh pr list` before creating — skips if PR already exists for that branch

### 2. `promote-dev-to-hml.yml`

- **Trigger:** `push` on `dev`
- **Action:** Opens PR `dev → hml`
- **De-duplication:** Same check as above

### 3. `promote-hml-to-prd.yml`

- **Trigger:** `push` on `hml`
- **Action:** Opens PR `hml → main` with label `patch`
- **Label bootstrap:** If label `patch` does not exist in the repo, the workflow creates it automatically (also creates `minor` and `major` labels on first run)

### 4. `tag-on-merge.yml`

- **Trigger:** `pull_request` event — type `closed`, merged into `main`
- **Action:**
  1. Reads label from the merged PR (`patch`, `minor`, or `major`)
  2. Fetches the latest semver tag
  3. Increments the appropriate segment
  4. Creates and pushes the new tag
- **Initial tag:** If no tag exists yet, starts at `v0.1.0`
- **Label fallback:** If PR has no recognized label, defaults to `patch`

---

## Versioning Rules

| Label on PR | Example: current `v1.2.3` | Result |
|-------------|--------------------------|--------|
| `patch` (default) | `v1.2.3` | `v1.2.4` |
| `minor` | `v1.2.3` | `v1.3.0` |
| `major` | `v1.2.3` | `v2.0.0` |

The label is set to `patch` automatically when the PR is created. Anyone merging can change it before merging if the release warrants a different bump.

---

## Permissions

All workflows require the following GitHub Actions permissions:

```yaml
permissions:
  contents: write      # push tags
  pull-requests: write # create PRs and read labels
```

The `GITHUB_TOKEN` provided natively by GitHub Actions is sufficient — no extra secrets needed.

---

## File Structure

```
.github/
  workflows/
    pr-to-dev.yml
    promote-dev-to-hml.yml
    promote-hml-to-prd.yml
    tag-on-merge.yml
```

---

## Out of Scope

- Auto-merge of any PRs (all merges are manual)
- Build, test, or lint steps (not part of this pipeline)
- Deployment steps (not part of this pipeline)
- Branch protection rules (configured manually in GitHub settings)
