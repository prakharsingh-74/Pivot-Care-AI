---
name: embeddable-widget-and-voice
description: >-
  Guide for extending the customer-facing chat/voice widget (apps/widget) and the Vite IIFE
  embed script (apps/embed), including Jotai screen state machines, contact sessions, and
  VAPI voice integration. Use when modifying widget screens, voice calls, or embed.ts.
---

# Embeddable Widget & Voice Skill (`apps/widget` + `apps/embed`)

Follow this workflow when adding widget screens, changing session handling, updating VAPI voice behavior, or modifying the embed script.

## 1. Widget State Machine (`apps/widget/modules/widget/`)

- **Screens (`types.ts` & `constants.ts`)**: Screens are typed as `WidgetScreen` (`loading`, `error`, `auth`, `selection`, `inbox`, `chat`, `voice`, `contact`).
- **State (`atoms/widget-atoms.ts`)**:
  - `screenAtom`: Controls which screen `ui/views/widget-view.tsx` renders.
  - `organizationIdAtom`: Populated from `?organizationId=...` query parameter on mount.
  - `contactSessionIdAtomFamily(organizationId)`: Persists `Id<"contactSessions">` in `localStorage` scoped per organization (`${CONTACT_SESSION_KEY}_${organizationId}`).
  - `widgetSettingsAtom` & `vapiSecretsAtom`: Hydrated during the `loading` screen.
- **Adding a New Screen**:
  1. Add the screen name to `WIDGET_SCREENS` in `constants.ts` (and `types.ts` if separate).
  2. Create `ui/screens/widget-<name>-screen.tsx` using `WidgetHeader` / `WidgetFooter` for consistent chrome.
  3. Register the screen in the `screenComponents` map in `ui/views/widget-view.tsx`.

## 2. Contact Sessions & Browser Telemetry

- When creating a session (`api.public.contactSessions.create`), pass browser telemetry metadata (`userAgent`, `language`, `languages`, `platform`, `screenResolution`, `viewportSize`, `timezone`, `timezoneOffset`, `cookiesEnabled`, `referrer`, `currentUrl`) so operators see context in the dashboard.
- Always handle expired/invalid session errors cleanly by clearing `contactSessionIdAtomFamily` and routing back to `auth` or `error`.

## 3. VAPI Voice Integration (`hooks/use-vapi.ts`)

- VAPI public keys are fetched per organization via `api.public.secrets.getVapiSecrets` and stored in `vapiSecretsAtom` (never hardcoded in the widget).
- `widgetSettings.vapiSettings` provides `assistantId` and `phoneNumber`.
- Only show voice / phone options in `widget-selection-screen.tsx` when `hasVapiSecrets` and the corresponding `vapiSettings` fields are configured.

## 4. Embed Loader (`apps/embed/`)

- `apps/embed/config.ts` reads `import.meta.env.VITE_WIDGET_URL || "http://localhost:3001"`.
- `apps/embed/embed.ts` reads `data-organization-id` (required) and `data-position` (`"bottom-right"` | `"bottom-left"`) from `<script>`, injects the launcher button + iframe pointing to `${WIDGET_URL}?organizationId=...`, and handles `postMessage` events (`close`, `resize`, etc.).
- Keep `embed.ts` zero-dependency vanilla TypeScript so the compiled `dist/widget.iife.js` bundle stays lightweight and safe on third-party sites.

## 5. Verification

1. Run `pnpm --filter widget lint` and `pnpm --filter widget typecheck`.
2. Run `pnpm --filter widget build` and `pnpm --filter embed build` to ensure `apps/embed/dist/widget.iife.js` compiles cleanly.
3. Test locally with `apps/widget` on port `3001` (`http://localhost:3001?organizationId=<ORG_ID>`) and `apps/embed` demo (`apps/embed/demo.html`).
