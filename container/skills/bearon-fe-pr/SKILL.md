---
name: bearon-fe-pr
description: "Raise a pull request in the Bearon Studio frontend monorepo (bearon-fe-monorepo). Handles branching, syncing with latest main, implementing changes following the repo's coding conventions, and opening a PR with the correct description format. Use when asked to make changes to Bearon FE products or raise a PR in bearon-fe-monorepo."
version: 1.0.0
allowed-tools: ["Bash", "Read", "Write", "Edit", "Glob", "Grep"]
triggers:
  - "bearon.?fe.?pr"
  - "bearon.*pull.?request"
  - "raise.*pr.*bearon"
  - "open.*pr.*bearon"
  - "create.*pr.*bearon"
  - "bearon.*feature"
  - "bearon.*fix"
  - "bearon.*chore"
  - "bearon-fe-monorepo"
  - "bearon.*frontend"
---

# Bearon FE PR Skill

## Description

Implements changes in the Bearon Studio frontend monorepo and raises a pull request. Always works on a separate branch — never commits directly to `main`. Always syncs with the latest `main` before making any changes.

---

## Repo Context

**Location inside container:** `/workspace/extra/bearon-fe-monorepo`

**Stack:**
- Monorepo: Nx (`nx@22`)
- Framework: Next.js (`next@16`) + React (`react@19`)
- Language: TypeScript
- Styling/UI: Tailwind CSS + shadcn/ui + Radix UI
- State/data: TanStack Query, Zustand, React Hook Form, Zod
- Tooling: Biome (lint/format), Jest/Vitest, Storybook
- Package manager: Yarn (`yarn@1.x`)

**Structure:**
```
apps/
  landing-page/   # public landing page
  pos/            # POS, inventory, CRM, HRMS
  site/           # developer-first website builder
  crypto-api/     # crypto/payment/fintech APIs + dashboard
  media/          # media/newsletter aggregation
  ...other apps

libs/
  ui/             # design system, shadcn-based components
  shared/         # cross-app shared modules/components
  utils/          # utility helpers
  config/         # shared config/constants
  docs-gen/       # documentation utilities
```

**Path aliases:**
- `@bearon/ui`, `@bearon/shared`, `@bearon/utils`, `@bearon/config`
- App-scoped: `@bearon/pos/*`, `@bearon/site/*`, etc.

---

## Workflow

### Step 1: Locate the repo

```bash
ls /workspace/extra/bearon-fe-monorepo
```

If the directory does not exist, inform the user that the repo is not mounted and exit.

### Step 2: Configure git credentials

Use the `GH_TOKEN` environment variable to authenticate git over HTTPS. Run this before any git operations:

```bash
git -C /workspace/extra/bearon-fe-monorepo remote set-url origin https://x-access-token:${GH_TOKEN}@github.com/Andreas-Sujono/bearon-fe-monorepo.git
```

If `GH_TOKEN` is empty or unset, inform the user that the GitHub token is not configured and exit.

### Step 3: Sync with latest main

```bash
git -C /workspace/extra/bearon-fe-monorepo checkout main
git -C /workspace/extra/bearon-fe-monorepo pull origin main
```

This must happen before any code changes. If there are uncommitted changes blocking the pull, stash them first:

```bash
git -C /workspace/extra/bearon-fe-monorepo stash
git -C /workspace/extra/bearon-fe-monorepo pull origin main
```

### Step 4: Determine branch name

Based on the nature of the change, choose the correct prefix:
- **New feature:** `feature/<scope>` (e.g., `feature/pos-add-export-csv`)
- **Bug fix:** `fix/<scope>` (e.g., `fix/site-broken-preview`)
- **Chore/maintenance:** `chore/<scope>` (e.g., `chore/update-dependencies`)

The `<scope>` should clearly describe the affected app or lib and the change.

Create and checkout the branch:

```bash
git -C /workspace/extra/bearon-fe-monorepo checkout -b <branch-name>
```

### Step 5: Understand the change scope

Before writing code:

1. Identify which `apps/<product>` or `libs/<name>` is affected.
2. Read existing relevant files to understand current patterns — do not invent new patterns if an existing one works.
3. Check if the change belongs in `libs/` (reusable across apps) or stays in `apps/` (product-specific).
4. Use existing shared libs (`@bearon/ui`, `@bearon/shared`, etc.) before creating new abstractions.

### Step 6: Implement the change

All file paths are under `/workspace/extra/bearon-fe-monorepo/`. Follow these conventions:

- **TypeScript-first:** all code must be typed; avoid `any`.
- **Components:** functional React components; use shadcn/ui + Radix UI primitives from `@bearon/ui` where applicable.
- **Styling:** Tailwind CSS utility classes; follow existing class ordering patterns in the codebase.
- **State/data:** TanStack Query for server state, Zustand for client state, React Hook Form + Zod for forms.
- **Formatting:** Biome handles formatting; match the style of existing files in the same directory.
- **Imports:** use path aliases (`@bearon/ui`, `@bearon/pos/*`, etc.) instead of relative imports across lib/app boundaries.
- **Lib placement:** if the component/utility is reusable across apps, place it in the appropriate `libs/` package.
- **Minimal changes:** keep the diff focused to the requested outcome; do not refactor unrelated code.
- **DO NOT run lint/test/build** — explicitly disabled to avoid resource consumption.

Product-specific risk notes:
- `pos`: prioritize reliability and consistency of business-critical data flows.
- `crypto-api`: prioritize correctness, validation, and safe handling of payment/crypto flows.
- `site`: maintain export integrity and template consistency.
- `media`: optimize ingestion and rendering performance for large content sets.

### Step 7: Commit the changes

Stage only the relevant changed files:

```bash
git -C /workspace/extra/bearon-fe-monorepo add <specific files>
git -C /workspace/extra/bearon-fe-monorepo commit -m "<type>(<scope>): <short description>"
```

Commit message format: `feat(pos): add CSV export button to inventory view`

Types: `feat`, `fix`, `chore`, `refactor`, `docs`, `style`, `test`

### Step 8: Push the branch

```bash
git -C /workspace/extra/bearon-fe-monorepo push origin <branch-name>
```

Never push to `main` directly.

### Step 9: Raise the pull request

Use `gh` CLI with `GH_TOKEN` in the environment:

```bash
GH_TOKEN=${GH_TOKEN} gh pr create \
  --repo Andreas-Sujono/bearon-fe-monorepo \
  --base main \
  --head <branch-name> \
  --title "<type>(<scope>): <description>" \
  --body "$(cat <<'EOF'
## Problem Statement
<What problem does this PR solve? What was the previous state?>

## Implementation Summary
<Concise description of what was changed and why.>

## Affected Apps / Libs
- `apps/<product>` or `libs/<name>`: <what changed>

## Verification Evidence
<Commands run and their results.>

## UI Changes
<Screenshots or video if applicable. Remove section if no UI changes.>

## Migration Notes
<Any behavior or contract changes downstream consumers need to know. Remove section if not applicable.>
EOF
)"
```

After the PR is created, send the PR URL to the user.

---

## Definition of Done

A PR is ready when:
- it meets the requested behavior,
- it respects `apps/` vs `libs/` boundaries,
- it avoids unnecessary regressions to unrelated code,
- it is clearly documented in the PR description.

---

## Common Mistakes

- **Committing to main** — always create a branch first.
- **Skipping `git pull`** — always sync with latest `main` before branching.
- **Forgetting git credential setup** — always run the `remote set-url` step with `GH_TOKEN` before pushing.
- **Using relative imports across app/lib boundaries** — use path aliases.
- **Duplicating logic that belongs in `libs/`** — check shared libs first.
- **Running lint/test/build** — explicitly disabled.
- **Vague PR descriptions** — fill in all sections with concrete details.
