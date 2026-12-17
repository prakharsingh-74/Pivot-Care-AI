---
name: convex-multi-tenant-api
description: >-
  Guide for designing Convex database tables, indexes, and public/private/system API
  functions with strict multi-tenant organization isolation and session validation.
  Use when adding or modifying files in packages/backend/convex/.
---

# Convex Multi-Tenant API Skill

Follow this workflow whenever adding tables, queries, mutations, or actions in `packages/backend/convex/`.

## 1. Schema & Indexes (`packages/backend/convex/schema.ts`)

1. Every organization-owned table MUST include `organizationId: v.string()` and `.index("by_organization_id", ["organizationId"])`.
2. Add composite indexes for frequent filtered queries (e.g., `.index("by_status_and_organization_id", ["status", "organizationId"])`) rather than full-table `.filter()` scans.
3. For session-scoped tables, add `.index("by_expires_at", ["expiresAt"])` and check expiry in code.

## 2. Choose the Right API Tier

| Directory | Caller | Auth Mechanism | Export Type |
|---|---|---|---|
| `convex/public/` | `apps/widget` | `contactSessionId` validated & non-expired | `query`, `mutation`, `action` |
| `convex/private/` | `apps/web` | Clerk JWT (`ctx.auth.getUserIdentity()`) + `identity.orgId` | `query`, `mutation`, `action` |
| `convex/system/` | AI tools, schedulers, HTTP routes | Internal only (`internal.*`) | `internalQuery`, `internalMutation`, `internalAction` |

## 3. Standard Auth Guard Patterns

### Private Endpoint Guard (`convex/private/*.ts`)

```ts
const identity = await ctx.auth.getUserIdentity();
if (identity === null) {
  throw new ConvexError({ code: "UNAUTHORIZED", message: "Identity not found" });
}

const orgId = identity.orgId as string;
if (!orgId) {
  throw new ConvexError({ code: "UNAUTHORIZED", message: "Organization not found" });
}

// When reading/modifying a specific record:
const record = await ctx.db.get(args.recordId);
if (!record) {
  throw new ConvexError({ code: "NOT_FOUND", message: "Record not found" });
}
if (record.organizationId !== orgId) {
  throw new ConvexError({ code: "UNAUTHORIZED", message: "Invalid Organization ID" });
}
```

### Public Widget Endpoint Guard (`convex/public/*.ts`)

- In `query` / `mutation`:
  ```ts
  const session = await ctx.db.get(args.contactSessionId);
  if (!session || session.expiresAt < Date.now()) {
    throw new ConvexError({ code: "UNAUTHORIZED", message: "Invalid or expired session" });
  }
  ```
- In `action`: fetch via `ctx.runQuery(internal.system.contactSessions.getOne, { contactSessionId: args.contactSessionId })` and check `expiresAt < Date.now()`.
- Verify any referenced `conversation.contactSessionId === args.contactSessionId` so one visitor cannot access another visitor's thread.

## 4. Actions vs Queries/Mutations

- Never call external APIs (`fetch`, OpenAI, Clerk SDK, AWS SDK, VAPI SDK) inside a `query` or `mutation`; use `action` or `internalAction`.
- Keep database writes atomic inside `mutation` / `internalMutation` invoked via `ctx.runMutation(...)` from actions.
- Schedule non-blocking post-processing (such as `calculateMetricsAndGenerateInsights`) with `await ctx.scheduler.runAfter(0, internal.system...., { ... })`.

## 5. Verification

1. Run `pnpm --filter @workspace/backend setup` (or `npx convex dev --once` inside `packages/backend`) to regenerate `_generated/` types and validate schema/functions against Convex.
2. Run `pnpm --filter web typecheck` and `pnpm --filter widget typecheck` to confirm generated `api` types match all frontend callers.
