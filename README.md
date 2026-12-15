<p align="center">
  <img src="apps/web/public/logo-transparent.svg" alt="Pivot Care AI Logo" width="110" />
</p>

<h1 align="center">Pivot Care AI</h1>

<p align="center">
  <strong>Open-source, AI-powered customer support platform</strong> with an embeddable chat &amp; voice widget, RAG knowledge base, smart human escalation, and a multi-tenant operator dashboard.
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-PolyForm%20Noncommercial%201.0.0-blue.svg" alt="License: PolyForm Noncommercial 1.0.0" /></a>
  <a href="https://nextjs.org/"><img src="https://img.shields.io/badge/Next.js-16-black?logo=next.js" alt="Next.js" /></a>
  <a href="https://www.convex.dev/"><img src="https://img.shields.io/badge/Backend-Convex-F3722C" alt="Convex" /></a>
  <a href="https://clerk.com/"><img src="https://img.shields.io/badge/Auth-Clerk-6C47FF" alt="Clerk" /></a>
  <a href="https://pnpm.io/"><img src="https://img.shields.io/badge/pnpm-10.4+-F69220?logo=pnpm" alt="pnpm" /></a>
  <a href="https://turbo.build/"><img src="https://img.shields.io/badge/Monorepo-Turborepo-EF4444?logo=turborepo" alt="Turborepo" /></a>
</p>

<p align="center">
  ⭐ <em>Help us reach more people and grow the Pivot Care AI community. Star this repo!</em>
</p>

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Tech Stack](#tech-stack)
- [Monorepo Structure](#monorepo-structure)
- [Architecture](#architecture)
- [Getting Started](#getting-started)
- [Self-Hosting](#self-hosting)
- [Embedding the Widget](#embedding-the-widget)
- [Development Commands](#development-commands)
- [Contributing](#contributing)
- [Code of Conduct](#code-of-conduct)
- [License](#license)

---

## Overview

**Pivot Care AI** is a multi-tenant customer support SaaS platform built as a Turborepo monorepo. Organizations can embed a lightweight chat and voice widget on any website, upload knowledge base documents for Retrieval-Augmented Generation (RAG), and manage live customer conversations from a real-time operator dashboard.

When a customer starts a chat, an AI support agent (`@convex-dev/agent` + OpenAI GPT-4o) handles inquiries automatically. If the customer expresses frustration or requests a human, the AI seamlessly escalates the conversation to a human operator—disabling automated replies until an operator resolves or re-opens the thread.


<h2 align="center">Demo Video</h2>

<p align="center">
  <a href="https://youtu.be/w_cj7Pse-c4">
    <img src="https://img.youtube.com/vi/w_cj7Pse-c4/maxresdefault.jpg" alt="Pivot Care AI Demo Video" width="720" />
  </a>
</p>

<p align="center">
  🎥 <a href="https://youtu.be/w_cj7Pse-c4"><strong>See Pivot Care AI in Action</strong></a>
</p>

---

## Key Features

- **AI-First Support**: Automated customer responses powered by OpenAI GPT-4o via `@convex-dev/agent` with tool calling.
- **Knowledge Base & RAG**: Upload files in the dashboard (`/files`) and index them with `@convex-dev/rag` (`text-embedding-3-small`) so the AI agent can search organization-specific documentation.
- **Smart Escalation & Resolution**:
  - `escalateConversation` tool automatically hands off to human operators when frustration or a human request is detected.
  - `resolveConversation` tool closes conversations when the user's issue is resolved.
- **Real-Time Operator Dashboard (`apps/web`)**:
  - Live conversation inbox with status filtering (`unresolved`, `escalated`, `resolved`).
  - AI-assisted reply drafting (`enhanceResponse`) to polish operator responses.
  - Analytics (`/analytics`), widget customization (`/customization`), knowledge base management (`/files`), integrations (`/integrations`), billing (`/billing`), and VAPI plugin setup (`/plugins/vapi`).
- **Embeddable Chat & Voice Widget (`apps/widget` + `apps/embed`)**:
  - Drop-in IIFE script (`embed.ts`) that renders an isolated widget iframe on any site.
  - Multi-screen customer flow: `loading` → `auth` (24-hour contact session with browser metadata) → `selection` → `inbox` / `chat` / `voice` / `contact`.
  - Real-time voice support powered by [VAPI](https://vapi.ai/) (`@vapi-ai/web`).
- **Multi-Tenant Isolation**: Organization-scoped data isolation via Clerk Organizations, with per-organization plugin secrets stored securely in AWS Secrets Manager.

---

## Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| **Monorepo** | pnpm workspaces + Turborepo | Workspace management & task orchestration |
| **Frontend** | Next.js 16 (App Router), React 19 | Operator dashboard & widget apps |
| **UI & Styling** | shadcn/ui, Radix UI, Tailwind CSS 4 | Shared component library (`packages/ui`) |
| **State Management** | Jotai | Atomic client-side state |
| **Backend & DB** | Convex | Real-time database, queries, mutations, actions & HTTP routes |
| **AI & RAG** | `@convex-dev/agent`, `@convex-dev/rag`, Vercel AI SDK (`ai`), OpenAI | Conversational agent, embeddings & draft enhancement |
| **Authentication** | Clerk (`@clerk/nextjs`, `@clerk/backend`) | Multi-tenant auth, organizations & subscription webhooks |
| **Voice** | VAPI (`@vapi-ai/web`, `@vapi-ai/server-sdk`) | In-widget voice calls |
| **Secrets** | AWS Secrets Manager (`@aws-sdk/client-secrets-manager`) | Per-organization plugin credential storage |
| **Monitoring** | Sentry (`@sentry/nextjs`), Vercel Analytics | Error tracking & web analytics |

---

## Monorepo Structure

```text
Pivot care AI/
├── apps/
│   ├── web/                  # Operator Dashboard & Landing Page (Next.js 16 · Port 3000)
│   ├── widget/               # Customer Chat & Voice Widget (Next.js 16 · Port 3001)
│   └── embed/                # Embeddable JS Script (Vite IIFE · Port 3002)
├── packages/
│   ├── backend/              # Convex Backend (schema, public/private/system APIs, AI agent & RAG)
│   ├── ui/                   # Shared shadcn/ui + Radix component library
│   ├── math/                 # Shared utility package
│   ├── eslint-config/        # Shared ESLint configuration
│   └── typescript-config/    # Shared TypeScript configuration
├── package.json              # Root workspace scripts
├── pnpm-workspace.yaml       # Workspace definitions (apps/*, packages/*)
├── turbo.json                # Turborepo pipeline configuration
└── LICENSE                   # PolyForm Noncommercial License 1.0.0
```

---

## Architecture

### Monorepo Architecture

```mermaid
graph TB
    subgraph "Applications (apps/)"
        WEB["🌐 apps/web<br/><i>Operator Dashboard</i><br/>Next.js · Port 3000"]
        WIDGET["💬 apps/widget<br/><i>Embeddable Chat Widget</i><br/>Next.js · Port 3001"]
        EMBED["🔗 apps/embed<br/><i>Embeddable JS Library</i><br/>Vite · Port 3002"]
    end

    subgraph "Shared Packages (packages/)"
        BACKEND["⚙️ packages/backend<br/><i>Convex Backend</i><br/>Database · API · AI"]
        UI["🎨 packages/ui<br/><i>Shared UI Components</i><br/>60+ shadcn components"]
        MATH["🔢 packages/math<br/><i>Utility Functions</i><br/>add, subtract"]
        ESLINT["📏 packages/eslint-config<br/><i>Shared ESLint Rules</i>"]
        TSCONFIG["📐 packages/typescript-config<br/><i>Shared TS Config</i>"]
    end

    WEB -->|"@workspace/backend"| BACKEND
    WEB -->|"@workspace/ui"| UI
    WEB -->|"@workspace/math"| MATH
    WIDGET -->|"@workspace/backend"| BACKEND
    WIDGET -->|"@workspace/ui"| UI
    WIDGET -->|"@workspace/math"| MATH
    WEB -.->|"dev dependency"| ESLINT
    WEB -.->|"dev dependency"| TSCONFIG
    WIDGET -.->|"dev dependency"| ESLINT
    WIDGET -.->|"dev dependency"| TSCONFIG
    EMBED -.->|"dev dependency"| ESLINT
    EMBED -.->|"dev dependency"| TSCONFIG

    style WEB fill:#1e40af,color:#fff
    style WIDGET fill:#7c3aed,color:#fff
    style EMBED fill:#0891b2,color:#fff
    style BACKEND fill:#059669,color:#fff
    style UI fill:#d97706,color:#fff
    style MATH fill:#6b7280,color:#fff
    style ESLINT fill:#374151,color:#fff
    style TSCONFIG fill:#374151,color:#fff
```

### High-Level System Architecture

```mermaid
graph LR
    subgraph "End Users"
        CUSTOMER["👤 Customer<br/>(Website Visitor)"]
        OPERATOR["👨‍💼 Operator<br/>(Support Agent)"]
    end

    subgraph "Frontend Applications"
        WIDGET_APP["💬 Widget App<br/>Next.js (Port 3001)"]
        DASH_APP["🌐 Dashboard App<br/>Next.js (Port 3000)"]
    end

    subgraph "Auth & Identity"
        CLERK["🔐 Clerk<br/>Auth + Organizations"]
    end

    subgraph "Backend (Convex)"
        subgraph "Public API"
            PUB_CONV["conversations"]
            PUB_MSG["messages"]
            PUB_CS["contactSessions"]
            PUB_ORG["organizations"]
        end
        subgraph "Private API"
            PRIV_CONV["conversations"]
            PRIV_MSG["messages"]
        end
        subgraph "System (Internal)"
            SYS_CONV["conversations"]
            SYS_CS["contactSessions"]
            AI_AGENT["🤖 AI Agent<br/>(OpenAI GPT-4o)"]
        end
        DB[("📦 Convex DB<br/>conversations<br/>contactSessions<br/>users")]
    end

    subgraph "External Services"
        OPENAI["🧠 OpenAI"]
        VAPI["🎙️ VAPI Voice"]
        SENTRY["📊 Sentry"]
    end

    CUSTOMER --> WIDGET_APP
    OPERATOR --> DASH_APP
    DASH_APP <--> CLERK
    WIDGET_APP --> PUB_CONV & PUB_MSG & PUB_CS & PUB_ORG
    DASH_APP --> PRIV_CONV & PRIV_MSG
    PUB_MSG --> AI_AGENT
    PRIV_MSG --> OPENAI
    AI_AGENT --> OPENAI
    AI_AGENT --> SYS_CONV
    PUB_CONV & PUB_MSG & PUB_CS & PRIV_CONV & PRIV_MSG --> DB
    WIDGET_APP -.-> VAPI
    DASH_APP -.-> SENTRY

    style CUSTOMER fill:#3b82f6,color:#fff
    style OPERATOR fill:#8b5cf6,color:#fff
    style AI_AGENT fill:#f59e0b,color:#fff
    style DB fill:#10b981,color:#fff
```

### Conversation Lifecycle

```mermaid
stateDiagram-v2
    [*] --> unresolved: Conversation created
    unresolved --> escalated: AI detects frustration or user requests human
    unresolved --> resolved: AI detects closure or operator resolves
    escalated --> unresolved: Operator re-opens
    escalated --> resolved: Operator resolves
    resolved --> unresolved: Operator re-opens
```

## ⭐️ Star the Repository

<p align="center">
  <img src="https://github.com/user-attachments/assets/aaf769b6-e1fa-4879-92e0-02fd87cd1f0c" alt="Star Pivot Care AI" width="720" />
</p>

## Getting Started

### Prerequisites

- **Node.js** `>= 20`
- **pnpm** `>= 10.4.1` (`corepack enable` or `npm install -g pnpm`)
- Accounts on:
  - [Clerk](https://clerk.com/) (Authentication & Organizations)
  - [Convex](https://www.convex.dev/) (Backend & Database)
  - [OpenAI](https://platform.openai.com/) (GPT-4o & Embeddings)
  - *(Optional)* [AWS](https://aws.amazon.com/) (Secrets Manager for VAPI plugin credentials)
  - *(Optional)* [Sentry](https://sentry.io/) (Error tracking)

### 1. Clone & Install

```bash
git clone https://github.com/prakharsingh-74/Pivot-Care-AI.git
cd Pivot-Care-AI
pnpm install
```

### 2. Configure Clerk

1. Create an application in the [Clerk Dashboard](https://dashboard.clerk.com/).
2. Enable **Organizations** in the Clerk sidebar.
3. Go to **JWT Templates** → **New Template** → select **Convex**, and copy the **Issuer URL**.
4. *(Optional, for billing/subscription sync)* Go to **Webhooks** → **Add Endpoint**, point it to `https://<your-convex-site-url>/clerk-webhook`, subscribe to `subscription.updated`, and save the signing secret (`whsec_...`).

### 3. Configure Convex Backend

1. Authenticate with Convex and initialize your deployment:

   ```bash
   cd packages/backend
   npx convex login
   npx convex dev --once
   ```

2. In the [Convex Dashboard](https://dashboard.convex.dev/) under **Settings → Environment Variables**, add:

   | Variable | Description |
   |---|---|
   | `CLERK_JWT_ISSUER_DOMAIN` | Clerk Convex JWT Template Issuer URL |
   | `CLERK_SECRET_KEY` | Clerk secret key |
   | `CLERK_WEBHOOK_SECRET` | Clerk webhook signing secret (if using webhooks) |
   | `OPENAI_API_KEY` | OpenAI API key for the support agent & RAG |
   | `AWS_ACCESS_KEY_ID` | *(Optional)* AWS access key for Secrets Manager |
   | `AWS_SECRET_ACCESS_KEY` | *(Optional)* AWS secret key for Secrets Manager |
   | `AWS_REGION` | *(Optional)* AWS region (e.g. `us-east-1`) |

### 4. Configure Local Environment Files

Copy each `.env.example` to `.env.local` in its respective directory and fill in your values:

- **`apps/web/.env.local`** (from [apps/web/.env.example](apps/web/.env.example)):
  - `NEXT_PUBLIC_CONVEX_URL`
  - `NEXT_PUBLIC_CLERK_FRONTEND_API_URL`
  - `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`
  - `CLERK_SECRET_KEY`
  - `NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in`
  - `NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up`
  - `NEXT_PUBLIC_CLERK_SIGN_IN_FALLBACK_REDIRECT_URL=/`
  - `NEXT_PUBLIC_CLERK_SIGN_UP_FALLBACK_REDIRECT_URL=/`
  - `SENTRY_AUTH_TOKEN` *(optional)*

- **`apps/widget/.env.local`** (from [apps/widget/.env.example](apps/widget/.env.example)):
  - `NEXT_PUBLIC_CONVEX_URL`

- **`packages/backend/.env.local`** (from [packages/backend/.env.example](packages/backend/.env.example)):
  - `CONVEX_DEPLOYMENT` (auto-populated by `npx convex dev`)

### 5. Run the Development Environment

From the repository root:

```bash
pnpm dev
```

This starts all workspaces via Turborepo:

| Service | Local URL |
|---|---|
| **Operator Dashboard (`apps/web`)** | `http://localhost:3000` |
| **Customer Widget (`apps/widget`)** | `http://localhost:3001` |
| **Embed Script (`apps/embed`)** | `http://localhost:3002` |
| **Convex Backend (`packages/backend`)** | Syncs in background |

To test the widget directly, open `http://localhost:3001?organizationId=YOUR_CLERK_ORG_ID`.

---

## Self-Hosting

You can self-host Pivot Care AI on your own VPS, Docker host, or cloud platform (such as Vercel for the Next.js apps + Convex Cloud or a self-hosted Convex backend).

> **Note:** Under the [PolyForm Noncommercial License 1.0.0](LICENSE), self-hosting is permitted for **non-commercial** purposes only.

### 1. Deploy the Backend (`packages/backend`)

- **Option A — Convex Cloud (Recommended)**:
  ```bash
  cd packages/backend
  npx convex deploy
  ```
  Set your production environment variables (`CLERK_JWT_ISSUER_DOMAIN`, `CLERK_SECRET_KEY`, `CLERK_WEBHOOK_SECRET`, `OPENAI_API_KEY`, and optional AWS credentials) in the Convex Dashboard for your production deployment.

- **Option B — Self-Hosted Convex**:
  Run the official [self-hosted Convex backend](https://github.com/get-convex/convex-backend) via Docker, then point `CONVEX_SELF_HOSTED_URL` / `NEXT_PUBLIC_CONVEX_URL` to your instance and deploy functions with `npx convex deploy`.

### 2. Build & Run the Next.js Apps (`apps/web` & `apps/widget`)

Both `apps/web` (dashboard) and `apps/widget` (customer widget) are standard Next.js 16 applications and can be hosted on any Node.js `>= 20` environment behind a reverse proxy (Nginx, Caddy, Cloudflare) with HTTPS:

```bash
# Install dependencies and build
pnpm install --frozen-lockfile
pnpm --filter web build
pnpm --filter widget build

# Start in production (or manage with pm2 / systemd)
pnpm --filter web start      # Default port 3000
pnpm --filter widget start   # Default port 3001
```

Make sure to configure production `.env` variables for each app:
- **`apps/web`**: `NEXT_PUBLIC_CONVEX_URL`, Clerk production keys (`NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY`, `NEXT_PUBLIC_CLERK_FRONTEND_API_URL`), and optional `SENTRY_AUTH_TOKEN`.
- **`apps/widget`**: `NEXT_PUBLIC_CONVEX_URL`.
- **Clerk Dashboard**: Add your production dashboard domain to Clerk's allowed origins/redirect URLs and update the `/clerk-webhook` endpoint URL to your production Convex site URL.

### 3. Build & Host the Embed Script (`apps/embed`)

Set `VITE_WIDGET_URL` to the public URL of your self-hosted `apps/widget` deployment before building so the generated IIFE script points to your widget:

```bash
VITE_WIDGET_URL=https://widget.yourdomain.com pnpm --filter embed build
```

Upload or serve the compiled `apps/embed/dist/widget.iife.js` file from any static host, CDN, or reverse proxy.

---

## Embedding the Widget

Build the embeddable script (`apps/embed`) and include it on any webpage with your Clerk Organization ID:

```html
<script
  src="https://your-embed-host/widget.iife.js"
  data-organization-id="org_xxxxxxxxxxxxx"
  data-position="bottom-right"
></script>
```

Supported attributes:
- `data-organization-id` *(required)*: Your Clerk organization ID.
- `data-position` *(optional)*: `bottom-right` (default) or `bottom-left`.

---

## Development Commands

Run from the repository root:

| Command | Description |
|---|---|
| `pnpm dev` | Start all apps and backend in parallel via Turborepo |
| `pnpm build` | Build all apps and packages |
| `pnpm lint` | Run ESLint across all workspaces |
| `pnpm format` | Format `.ts`, `.tsx`, and `.md` files with Prettier |

---

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a Pull Request.

- **Issue-First Policy**: Every PR must reference an open issue assigned to you (e.g., `Closes #123`). PRs without a linked, assigned issue are **automatically closed** by CI.
- **Checks**: Run `pnpm lint` and `pnpm build` before submitting your PR.

All contributions are licensed under the same license as this repository.

---

## Code of Conduct

This project adheres to the [Contributor Covenant Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code.

---

## License

This project is licensed under the **PolyForm Noncommercial License 1.0.0** — see the [LICENSE](LICENSE) file for full details.

- **Allowed**: Non-commercial reproduction, modification, and sharing with attribution to **Prakhar Singh**.
- **Restricted**: Commercial use (selling, licensing, hosting as a paid service, or distributing as part of a commercial product) is not permitted without separate permission.
