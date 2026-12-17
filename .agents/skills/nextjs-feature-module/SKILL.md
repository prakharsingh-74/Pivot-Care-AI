---
name: nextjs-feature-module
description: >-
  Guide for building feature modules and App Router pages in apps/web using Next.js 16,
  Clerk authentication/organizations, @workspace/ui components, React Hook Form + Zod,
  Jotai state, and Convex real-time hooks. Use when adding dashboard pages or UI modules.
---

# Next.js Feature Module Skill (`apps/web`)

Follow this pattern when creating or extending pages and modules in `apps/web`.

## 1. Module Directory Convention

Create a self-contained folder under `apps/web/modules/<feature>/`:

```text
apps/web/modules/<feature>/
├── schemas.ts                  # Zod form/validation schemas
├── types.ts                    # Shared feature types
├── constants.ts                # Constants & option lists
├── atoms.ts                    # Jotai atoms (if needed)
├── hooks/                      # Custom React hooks (Convex queries/mutations)
├── components/                 # Reusable feature components
└── ui/
    ├── views/<feature>-view.tsx
    ├── components/
    └── layouts/
```

Keep `apps/web/app/(dashboard)/<route>/page.tsx` thin: import and render the `<FeatureView />` from `@/modules/<feature>/ui/views/...`.

## 2. Routing & Clerk Auth Guard (`apps/web/proxy.ts`)

- Next.js 16 in this repo uses `apps/web/proxy.ts` (`clerkMiddleware`) rather than `middleware.ts`.
- All routes not listed in `isPublicRoute` (`/`, `/sign-in(.*)`, `/sign-up(.*)`) automatically enforce `auth.protect()`.
- Authenticated users without an active organization are redirected to `/org-selection` unless the route matches `isOrgFreeRoute`.
- If adding a new public marketing or callback route, update `isPublicRoute` in `apps/web/proxy.ts`.

## 3. UI & Forms Conventions

1. **Shared Primitives**: Import buttons, dialogs, inputs, tables, sidebars, charts, and toasts (`sonner`) from `@workspace/ui/components/*`.
2. **Forms**: Use `react-hook-form` with `@hookform/resolvers/zod` and `<Form>` components from `@workspace/ui/components/form`.
3. **Real-Time Data**:
   - Use `useQuery`, `usePaginatedQuery`, `useMutation`, and `useAction` from `convex/react` with `api.private.<module>.<fn>`.
   - Handle `undefined` (loading) and empty states gracefully using `@workspace/ui` skeletons/empty states.
4. **Subscription Gating (`billing`)**:
   - For Pro/paid features in the dashboard, follow the pattern in `apps/web/modules/billing/` (`pricing-table.tsx` / `<Protect>` from `@clerk/nextjs`) and verify server-side via `subscriptions` in Convex.

## 4. Verification

1. Run `pnpm --filter web lint`.
2. Run `pnpm --filter web typecheck`.
3. Run `pnpm --filter web build` to verify Next.js App Router bundling and SSR/RSC boundaries.
