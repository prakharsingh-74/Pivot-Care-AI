---
name: plugin-and-secrets-integration
description: >-
  Guide for adding multi-tenant plugins, storing per-organization credentials securely in
  AWS Secrets Manager, exposing public/private plugin actions, and handling Clerk Svix
  webhooks. Use when integrating external SaaS APIs, plugins, or billing webhooks.
---

# Plugin, Secrets & Webhook Integration Skill

Follow this workflow when integrating external services (e.g., VAPI, CRM, or billing providers) on a per-organization basis.

## 1. Per-Organization Secrets Pattern

Never save third-party API keys or secret tokens directly in Convex database documents.

1. **Schema (`packages/backend/convex/schema.ts`)**:
   - Extend the `plugins.service` union with the new plugin literal (e.g., `v.union(v.literal("vapi"), v.literal("zendesk"))`).
   - Store only `{ organizationId, service, secretName }` in the `plugins` table.
2. **Secret Naming Convention**:
   - Use deterministic namespaced secret IDs such as `tenant/${orgId}/${service}`.
3. **AWS Secrets Manager Helpers (`packages/backend/convex/lib/secrets.ts`)**:
   - Use `upsertSecret(secretName, payload)` inside `internalAction` / `action` to create or update secrets.
   - Use `getSecretValue(secretName)` + `parseSecretString<T>(secret)` to read credentials at runtime.
4. **Public vs Private Exposure**:
   - **`convex/private/plugins.ts` / `private/secrets.ts`**: Clerk-authenticated actions allowing operators to connect, inspect status (masked/connected boolean — never return raw private keys to the browser), or disconnect a plugin.
   - **`convex/public/secrets.ts`**: Expose **only public client-safe keys** (such as VAPI `publicApiKey`) to the widget, never server/private keys.

## 2. Clerk & External Webhooks (`packages/backend/convex/http.ts`)

1. Register new HTTP routes on `httpRouter()` in `packages/backend/convex/http.ts`.
2. **Always verify webhook signatures** before trusting payload data:
   - For Clerk webhooks, verify `svix-id`, `svix-timestamp`, and `svix-signature` headers using `Webhook` from `svix` and `process.env.CLERK_WEBHOOK_SECRET`.
   - Reject missing secrets or invalid signatures with HTTP `400`.
3. Delegate database updates from `httpAction` to `internalMutation` via `ctx.runMutation(internal.system...., { ... })`.

## 3. Dashboard Plugin UI (`apps/web/modules/plugins/`)

- Create a dedicated route under `apps/web/app/(dashboard)/plugins/<service>/page.tsx`.
- Build a connect/disconnect card using `PluginCard` (`apps/web/modules/plugins/components/plugin-card.tsx`), Zod form validation, and a `use-<service>-data.ts` hook calling `api.private.<service>.*`.

## 4. Verification

1. Document any new environment variables in `packages/backend/.env.example` (and `apps/web/.env.example` if needed) without real secrets.
2. Sync Convex (`npx convex dev --once` in `packages/backend`) and verify `pnpm --filter web typecheck` + `pnpm --filter web build`.
3. Test webhook verification locally with signed payloads or Clerk/Svix webhook testing tools.
