# Contributing to Pivot Care AI

Thank you for your interest in contributing to **Pivot Care AI**! Please read these guidelines carefully before opening an issue or pull request.

By participating in this project, you agree to abide by our [Code of Conduct](CODE_OF_CONDUCT.md).

---

## Community, Discussions & WOCS 2026

We welcome ideas, questions, feature proposals, and architecture conversations! Keep project discussions visible and accessible so everyone can learn from shared context:

- **GitHub Discussions**: Start or join a thread in **[GitHub Discussions](https://github.com/prakharsingh-74/Pivot-Care-AI/discussions)** for ideas, architecture feedback, or self-hosting help.
- **Winter of Code Social (WOCS) 2026**:
  - Make sure you register at **[woc.codesocial.tech](https://woc.codesocial.tech)** so your merged contributions are tracked on the **[WOCS Leaderboard](https://woc.codesocial.tech/leaderboard)**.
  - Join the **[Code Social Discord Server](https://discord.gg/MSTNyRSPYW)** and use our project forum in **`#find-a-project`** (or **`#wocs-help`** for general program support) rather than relying on private DMs.

---

## 1. Issue-First Policy & Claiming Issues (Mandatory)

> **Important:** You must be **assigned** to an open issue before opening a Pull Request.
>
> Our CI workflow ([`.github/workflows/pr-issue-check.yml`](.github/workflows/pr-issue-check.yml)) checks every Pull Request when it is opened or updated. **If no open issue is linked in the PR, or if the linked issue is not assigned to you, your PR will be automatically closed.**

### How to Find or Request an Issue

1. Browse [open issues](https://github.com/prakharsingh-74/Pivot-Care-AI/issues) or [unassigned open issues](https://github.com/prakharsingh-74/Pivot-Care-AI/issues?q=is%3Aissue+is%3Aopen+no%3Aassignee) (check `level 1` for beginner-friendly WOCS tasks).
2. Need to propose a bug fix, feature, or improvement? Open a new issue using the [New Issue template](https://github.com/prakharsingh-74/Pivot-Care-AI/issues/new?template=issue.yml).
3. Comment on the issue asking to be assigned (share a brief note on your approach if helpful).
4. Wait for a maintainer or WOCS mentor to assign the issue to your GitHub username before starting work or opening a PR.

> **Activity note:** If a contributor becomes inactive for an extended period or an issue is no longer relevant, maintainers may reassign or close it so other contributors can pick up available work.

---

## 2. Prerequisites & Local Development Setup

### Requirements & Dependencies

- **Node.js** `>= 20`
- **pnpm** `>= 10.4.1`
- Accounts/keys for [Clerk](https://clerk.com/) (with Organizations enabled), [Convex](https://www.convex.dev/), and [OpenAI](https://platform.openai.com/) (plus optional [AWS](https://aws.amazon.com/) and [Sentry](https://sentry.io/)).

### Setup Steps

Follow the step-by-step [Getting Started](README.md#getting-started) guide in `README.md` to configure Clerk, Convex, and your `.env.local` files (`apps/web/.env.local`, `apps/widget/.env.local`, `packages/backend/.env.local`).

Useful workspace commands (from the repository root):

```bash
pnpm install                     # Install all workspace dependencies
pnpm dev                         # Start all apps & Convex backend in parallel
pnpm lint                        # Run ESLint across all packages
pnpm --filter web typecheck      # Typecheck apps/web
pnpm --filter widget typecheck   # Typecheck apps/widget
pnpm build                       # Build all apps and packages
pnpm format                      # Format .ts, .tsx, and .md files with Prettier
```

---

## 3. Code Style, Conventions & Project Rules

Please review [AGENTS.md](AGENTS.md) before making code changes. Key rules include:

- **Monorepo & Feature Modules**:
  - Organize dashboard features under `apps/web/modules/<feature>/` and widget features under `apps/widget/modules/widget/` (`ui/views/`, `ui/components/`, `hooks/`, `atoms/`, `schemas.ts`, `types.ts`, `constants.ts`).
  - Reuse shared components from `@workspace/ui/components/*` (`packages/ui`) before introducing new UI primitives. If you modify `packages/ui`, verify both `apps/web` and `apps/widget` build cleanly.
  - Use **Jotai** for client UI state and **Zod + React Hook Form** for form validation.
- **Convex 3-Tier API & Multi-Tenant Security (`packages/backend/convex/`)**:
  - `public/` (widget APIs): Always validate `contactSessionId` against `contactSessions` and reject missing or expired sessions.
  - `private/` (dashboard APIs): Always verify `ctx.auth.getUserIdentity()`, `identity.orgId`, and `organizationId === orgId`.
  - `system/`: Internal-only (`internalQuery`, `internalMutation`, `internalAction`).
  - Never manually edit `packages/backend/convex/_generated/`, never store raw third-party credentials in Convex tables (use AWS Secrets Manager via `packages/backend/convex/lib/secrets.ts`), and **never commit `.env.local` files or secrets**.
- **Formatting & Validation**:
  - Use Prettier (`pnpm format`) and keep TypeScript strict with `pnpm lint`, `typecheck`, and `pnpm build` passing.

---

## 4. AI Usage Policy

AI-assisted contributions are **allowed with specific restrictions**:

- You **may** use AI tools to help understand the codebase, draft code, or troubleshoot issues.
- You **must** understand every line of your changes, follow all repository conventions, and test everything locally before submitting.
- Unreviewed or low-effort AI-generated PRs ("AI-slop") will be closed without merge, and abusive AI usage during WOCS may be reported to Team Code Social.

---

## 5. Creating a Pull Request

### Step 1: Fork & Branch

1. Fork the repository.
2. Create a descriptive branch from `main`:
   ```bash
   git checkout -b feat/short-description
   # or
   git checkout -b fix/short-description
   ```

### Step 2: Make & Verify Your Changes

1. Keep your changes focused on the assigned issue.
2. Run formatting, linting, typechecking, and build checks before pushing:
   ```bash
   pnpm format
   pnpm lint
   pnpm --filter web typecheck
   pnpm --filter widget typecheck
   pnpm build
   ```

### Step 3: Fill Out the Pull Request Template

When you open a Pull Request, GitHub automatically loads [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md). Make sure you complete every section:

```markdown
## Linked Issue

Closes #123

## Summary

- Brief explanation of what this PR changes and why.

## Checklist

- [x] The linked issue is assigned to me
- [x] `pnpm lint` passes
- [x] `pnpm build` passes
```

#### Rules for the PR Template & WOCS Labels

- **Linked Issue**: Replace `Closes #` with the actual issue number assigned to you (e.g., `Closes #42`, `Fixes #42`, or `Resolves #42`). Do **not** leave it blank—otherwise the CI check will automatically close the PR.
- **Summary**: Clearly describe the problem solved, approach taken, and include screenshots or screen recordings if UI changed.
- **Checklist**: Verify all items are checked and actually tested locally.
- **WOCS Labels (Maintainers/Mentors)**: Before merging an eligible WOCS PR, maintainers/mentors apply `wocs` and one difficulty label (`level 1` = 2 pts, `level 2` = 5 pts, `level 3` = 11 pts). Once merged, the assigned level is final.

---

## 6. License

By contributing to this repository, you agree that your contributions will be licensed under the [PolyForm Noncommercial License 1.0.0](LICENSE).
