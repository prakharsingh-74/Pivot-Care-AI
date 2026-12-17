---
name: monorepo-qa-and-release
description: >-
  Checklist and commands for validating changes across the pnpm + Turborepo monorepo
  (linting, typechecking, building, Convex schema sync, formatting, and PR readiness).
  Use before finishing any significant change or preparing a pull request.
---

# Monorepo QA & Release Skill

Run these checks from the repository root before opening a PR or finalizing a multi-package task.

## 1. Sync Convex Backend (If `packages/backend` Changed)

```bash
cd packages/backend
npx convex dev --once
```

Confirm schema validation succeeds and `packages/backend/convex/_generated/` types are updated without manual edits.

## 2. Run Formatting, Linting & Typechecking

```bash
pnpm format                  # Prettier on *.ts, *.tsx, *.md
pnpm lint                    # Turborepo ESLint across all packages
pnpm --filter web typecheck  # tsc --noEmit in apps/web
pnpm --filter widget typecheck
```

Note: `packages/ui` enforces `eslint . --max-warnings 0`. Fix all warnings in shared UI components.

## 3. Run Full Monorepo Build

```bash
pnpm build
```

This runs `turbo build` across `apps/web`, `apps/widget`, `apps/embed`, and workspace packages (`@workspace/ui`, `@workspace/math`, etc.).

- When releasing `apps/embed` for self-hosting, verify:
  ```bash
  VITE_WIDGET_URL=https://your-widget-domain.com pnpm --filter embed build
  ```
  and inspect `apps/embed/dist/widget.iife.js`.

## 4. Environment & Security Audit

1. Verify no `.env.local` files or API keys (`sk-...`, `whsec_...`, AWS keys) are staged (`git status` / `git diff`).
2. Confirm new required env vars are documented in `.env.example` and `README.md`.
3. Confirm new `convex/private/` endpoints verify `identity` + `orgId`, and `convex/public/` endpoints validate `contactSessionId` + expiry.

## 5. PR Readiness Check

Per `CONTRIBUTING.md` and `.github/workflows/pr-issue-check.yml`:
1. Ensure the target GitHub issue is **open** and **assigned** to the PR author.
2. Fill out `.github/PULL_REQUEST_TEMPLATE.md` with `Closes #<issue-number>`.
