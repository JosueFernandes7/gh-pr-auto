# CI/CD Pipeline Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Create 4 GitHub Actions workflows that automate PR creation across the `feature → dev → hml → main` promotion chain, plus semver tagging on merge to main.

**Architecture:** Four independent workflow files, each triggered by a specific branch push event. Deduplication via `gh pr list` before creating any PR. Tagging reads the label from the merged PR to determine semver bump type.

**Tech Stack:** GitHub Actions, `gh` CLI (pre-installed on `ubuntu-latest`), `GITHUB_TOKEN` (no extra secrets needed)

---

## File Map

| File | Action |
|------|--------|
| `.github/workflows/pr-to-dev.yml` | Create (new) |
| `.github/workflows/promote-dev-to-hml.yml` | Create (new) |
| `.github/workflows/promote-hml-to-prd.yml` | Create (new) |
| `.github/workflows/tag-on-merge.yml` | Create (new) |

---

## Task 1: pr-to-dev.yml

Opens a PR from any feature/fix branch to `dev` on every push.

**Files:**
- Create: `.github/workflows/pr-to-dev.yml`

- [ ] **Step 1: Create the workflows directory**

```bash
mkdir -p .github/workflows
```

- [ ] **Step 2: Write the workflow file**

Create `.github/workflows/pr-to-dev.yml` with this exact content:

```yaml
name: PR to dev

on:
  push:
    branches-ignore:
      - dev
      - hml
      - main

permissions:
  contents: write
  pull-requests: write

jobs:
  open-pr:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Create PR to dev
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          BRANCH="${{ github.ref_name }}"
          EXISTING=$(gh pr list --head "$BRANCH" --base dev --state open --json number --jq 'length')
          if [ "$EXISTING" -eq 0 ]; then
            gh pr create \
              --head "$BRANCH" \
              --base dev \
              --title "chore: merge $BRANCH into dev" \
              --body "Automated PR: promoting \`$BRANCH\` to \`dev\`."
          else
            echo "PR already exists for $BRANCH → dev, skipping."
          fi
```

- [ ] **Step 3: Commit**

```bash
git add .github/workflows/pr-to-dev.yml
git commit -m "ci: add workflow to open PR from feature branches to dev"
```

- [ ] **Step 4: Verify**

Push a test branch to the remote and confirm on GitHub Actions that:
1. The workflow appears in the Actions tab under "PR to dev"
2. A PR is opened from the branch to `dev`
3. Pushing again to the same branch does NOT open a duplicate PR

---

## Task 2: promote-dev-to-hml.yml

Opens a PR from `dev` to `hml` on every push to `dev`.

**Files:**
- Create: `.github/workflows/promote-dev-to-hml.yml`

- [ ] **Step 1: Write the workflow file**

Create `.github/workflows/promote-dev-to-hml.yml` with this exact content:

```yaml
name: Promote dev to hml

on:
  push:
    branches:
      - dev

permissions:
  contents: write
  pull-requests: write

jobs:
  open-pr:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Create PR to hml
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          EXISTING=$(gh pr list --head dev --base hml --state open --json number --jq 'length')
          if [ "$EXISTING" -eq 0 ]; then
            gh pr create \
              --head dev \
              --base hml \
              --title "chore: promote dev to hml" \
              --body "Automated PR: promoting \`dev\` to \`hml\`."
          else
            echo "PR already exists for dev → hml, skipping."
          fi
```

- [ ] **Step 2: Commit**

```bash
git add .github/workflows/promote-dev-to-hml.yml
git commit -m "ci: add workflow to open PR from dev to hml"
```

- [ ] **Step 3: Verify**

Push a commit to `dev` and confirm on GitHub Actions that:
1. The workflow runs under "Promote dev to hml"
2. A PR `dev → hml` is opened
3. A second push to `dev` while the PR is open skips creation

---

## Task 3: promote-hml-to-prd.yml

Opens a PR from `hml` to `main` with label `patch`. Creates the semver labels if they don't exist yet.

**Files:**
- Create: `.github/workflows/promote-hml-to-prd.yml`

- [ ] **Step 1: Write the workflow file**

Create `.github/workflows/promote-hml-to-prd.yml` with this exact content:

```yaml
name: Promote hml to prd

on:
  push:
    branches:
      - hml

permissions:
  contents: write
  pull-requests: write

jobs:
  open-pr:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Bootstrap version labels
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          for label in patch minor major; do
            gh label create "$label" --color "#0075ca" \
              --description "Semver bump: $label" 2>/dev/null || true
          done

      - name: Create PR to main
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          EXISTING=$(gh pr list --head hml --base main --state open --json number --jq 'length')
          if [ "$EXISTING" -eq 0 ]; then
            gh pr create \
              --head hml \
              --base main \
              --title "chore: promote hml to prd" \
              --body "Automated PR: promoting \`hml\` to \`main\` (prd).

Default bump: \`patch\`. Change the label to \`minor\` or \`major\` before merging if needed." \
              --label patch
          else
            echo "PR already exists for hml → main, skipping."
          fi
```

- [ ] **Step 2: Commit**

```bash
git add .github/workflows/promote-hml-to-prd.yml
git commit -m "ci: add workflow to open PR from hml to main with patch label"
```

- [ ] **Step 3: Verify**

Push a commit to `hml` and confirm:
1. Workflow runs under "Promote hml to prd"
2. Labels `patch`, `minor`, `major` are created in the repo (GitHub → Issues → Labels)
3. PR `hml → main` is opened with label `patch` applied

---

## Task 4: tag-on-merge.yml

Creates a semver tag when a PR is merged into `main`, using the PR label to determine bump type.

**Files:**
- Create: `.github/workflows/tag-on-merge.yml`

- [ ] **Step 1: Write the workflow file**

Create `.github/workflows/tag-on-merge.yml` with this exact content:

```yaml
name: Tag on merge to main

on:
  pull_request:
    types:
      - closed
    branches:
      - main

permissions:
  contents: write
  pull-requests: write

jobs:
  create-tag:
    if: github.event.pull_request.merged == true
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Determine bump type from PR label
        id: bump
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          PR_NUMBER="${{ github.event.pull_request.number }}"
          LABELS=$(gh pr view "$PR_NUMBER" --json labels --jq '[.labels[].name] | join(",")')
          echo "PR labels: $LABELS"

          if echo "$LABELS" | grep -qw "major"; then
            echo "type=major" >> $GITHUB_OUTPUT
          elif echo "$LABELS" | grep -qw "minor"; then
            echo "type=minor" >> $GITHUB_OUTPUT
          else
            echo "type=patch" >> $GITHUB_OUTPUT
          fi

      - name: Compute next semver tag
        id: tag
        run: |
          LATEST=$(git tag --sort=-v:refname | grep -E '^v[0-9]+\.[0-9]+\.[0-9]+$' | head -n1)

          if [ -z "$LATEST" ]; then
            echo "No existing tag found, using v0.1.0 as first tag"
            echo "new_tag=v0.1.0" >> $GITHUB_OUTPUT
            exit 0
          fi

          MAJOR=$(echo "$LATEST" | cut -d. -f1 | tr -d 'v')
          MINOR=$(echo "$LATEST" | cut -d. -f2)
          PATCH=$(echo "$LATEST" | cut -d. -f3)
          BUMP="${{ steps.bump.outputs.type }}"

          case "$BUMP" in
            major)
              MAJOR=$((MAJOR + 1))
              MINOR=0
              PATCH=0
              ;;
            minor)
              MINOR=$((MINOR + 1))
              PATCH=0
              ;;
            patch)
              PATCH=$((PATCH + 1))
              ;;
          esac

          NEW_TAG="v${MAJOR}.${MINOR}.${PATCH}"
          echo "new_tag=$NEW_TAG" >> $GITHUB_OUTPUT
          echo "Bumping $LATEST → $NEW_TAG (bump type: $BUMP)"

      - name: Create and push tag
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"
          git tag "${{ steps.tag.outputs.new_tag }}"
          git push origin "${{ steps.tag.outputs.new_tag }}"
```

- [ ] **Step 2: Commit**

```bash
git add .github/workflows/tag-on-merge.yml
git commit -m "ci: add workflow to create semver tag on merge to main"
```

- [ ] **Step 3: Verify**

Merge a PR into `main` (with label `patch`) and confirm:
1. Workflow runs under "Tag on merge to main"
2. A new tag (e.g. `v0.0.1`) appears in GitHub → Tags
3. Merge a second PR with label `minor` → tag bumps minor segment, patch resets to 0
4. Merge a third PR with label `major` → tag bumps major segment, minor and patch reset to 0
5. Merge a PR with no recognized label → defaults to `patch` bump

---

## Final Push

After all 4 tasks are done:

- [ ] **Push all commits to remote**

```bash
git push
```

- [ ] **Confirm all 4 workflows appear in GitHub → Actions → Workflows tab**
