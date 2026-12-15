# Contributing to Pivot Care AI

Thank you for your interest in contributing to **Pivot Care AI**! Please read these guidelines carefully before opening an issue or pull request.

By participating in this project, you agree to abide by our [Code of Conduct](CODE_OF_CONDUCT.md).

---

## Community & GitHub Discussions

We are open to ideas, questions, feature proposals, and architecture conversations! Feel free to start or join a thread in **[GitHub Discussions](../../discussions)** before opening an issue or PR—whether you want feedback on an approach, help with self-hosting, or to brainstorm new features.

---

## 1. Issue-First Policy (Mandatory)

> **Important:** You must be **assigned** to an open issue before opening a Pull Request.
>
> Our CI workflow ([`.github/workflows/pr-issue-check.yml`](.github/workflows/pr-issue-check.yml)) checks every Pull Request when it is opened or updated. **If no open issue is linked in the PR, or if the linked issue is not assigned to you, your PR will be automatically closed.**

### How to Get Assigned

1. Browse the [open issues](../../issues) or open a new issue describing the bug or feature.
2. Comment on the issue asking to be assigned.
3. Wait for a maintainer to assign the issue to your GitHub username before starting work or opening a PR.

---

## 2. Local Development Setup

Follow the [Getting Started](README.md#getting-started) guide in `README.md` to set up Clerk, Convex, OpenAI, and your `.env.local` files.

Useful workspace commands (from the repository root):

```bash
pnpm install        # Install all workspace dependencies
pnpm dev            # Start all apps & Convex backend in parallel
pnpm lint           # Run ESLint across all packages
pnpm build          # Build all apps and packages
pnpm format         # Format .ts, .tsx, and .md files with Prettier
```

---

## 3. Creating a Pull Request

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
2. Run formatting, linting, and build checks before pushing:
   ```bash
   pnpm format
   pnpm lint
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

#### Rules for the PR Template
- **Linked Issue**: Replace `Closes #` with the actual issue number assigned to you (e.g., `Closes #42`, `Fixes #42`, or `Resolves #42`). Do **not** leave it blank—otherwise the CI check will automatically close the PR.
- **Summary**: Clearly describe the problem solved, approach taken, and any screenshots if UI changed.
- **Checklist**: Verify all items are checked and actually tested locally.

---

## 4. License

By contributing to this repository, you agree that your contributions will be licensed under the [PolyForm Noncommercial License 1.0.0](LICENSE).
