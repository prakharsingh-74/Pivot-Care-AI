---
name: ai-agent-and-rag
description: >-
  Guide for building and extending the @convex-dev/agent support agent, custom AI tools,
  @convex-dev/rag knowledge base ingestion/search, and LLM prompt engineering.
  Use when editing supportAgent, AI tools, RAG indexing, or analytics AI insights.
---

# AI Agent & RAG Skill

Follow this workflow when adding AI capabilities, tools, or knowledge-base workflows in `packages/backend/convex/`.

## 1. Architecture Overview

- **Convex Components (`convex.config.ts`)**: `agent` (`@convex-dev/agent`) and `rag` (`@convex-dev/rag`) are registered via `app.use(...)`.
- **Agent Definition (`system/ai/agents/supportAgent.ts`)**: Uses `openai("gpt-4o")` from `@ai-sdk/openai` and `SUPPORT_AGENT_PROMPT` from `system/ai/constants.ts`.
- **RAG Instance (`system/ai/rag.ts`)**: Uses `openai.embedding("text-embedding-3-small")` (`embeddingDimension: 1536`).
- **Tools (`system/ai/tools/`)**: `search`, `escalateConversation`, `resolveConversation`.

## 2. Creating a New Agent Tool

1. Add a new file in `packages/backend/convex/system/ai/tools/<toolName>.ts`.
2. Define the tool with `createTool` from `@convex-dev/agent` and a strict `zod` `inputSchema`:
   ```ts
   import { createTool } from "@convex-dev/agent";
   import { z } from "zod";
   import { internal } from "../../../_generated/api";

   export const myTool = createTool({
     description: "Clear description of when the model should invoke this tool",
     inputSchema: z.object({
       reason: z.string().describe("Parameter description for the LLM"),
     }),
     execute: async (ctx, args) => {
       if (!ctx.threadId) return "Missing thread ID";
       const conversation = await ctx.runQuery(
         internal.system.conversations.getByThreadId,
         { threadId: ctx.threadId },
       );
       if (!conversation) return "No conversation found";
       // Perform scoped internal mutations/queries using conversation.organizationId
       return "Tool result message";
     },
   });
   ```
3. Register the tool in `supportAgent.generateText(...)` inside `convex/public/messages.ts` under `tools: { ... }`.
4. Document the tool and exact trigger conditions in `SUPPORT_AGENT_PROMPT` (`system/ai/constants.ts`).

## 3. Knowledge Base Ingestion & Search (`@convex-dev/rag`)

1. **Tenant Isolation**: Always pass `namespace: orgId` to `rag.add`, `rag.search`, `rag.getNamespace`, and `rag.list`.
2. **File Upload Flow (`convex/private/files.ts`)**:
   - Authenticate user + extract `orgId`.
   - Store binary file in Convex storage (`ctx.storage.store(...)`) and extract text via `lib/extractTextContent.ts`.
   - Index text with `rag.add(ctx, { namespace: orgId, text, key: filename, title: filename, contentHash, metadata: { storageId, uploadedBy: orgId, filename, category } })`.
3. **File Deletion**: Check `entry.metadata?.uploadedBy === orgId`, delete the blob from `ctx.storage`, and call `rag.deleteAsync(ctx, { entryId })`.
4. **Prompt Grounding**: Keep `SEARCH_INTERPRETER_PROMPT` strict so the agent only reports facts retrieved from `rag.search` and offers human escalation when results are missing.

## 4. Subscription & Status Gating

Before invoking `supportAgent.generateText` in `public/messages.ts`:
- Confirm `conversation.status === "unresolved"` and `subscription?.status === "active"`.
- If escalated or inactive, save the customer's message via `saveMessage(ctx, components.agent, ...)` without triggering AI generation.

## 5. Verification

1. Sync functions with `npx convex dev --once` inside `packages/backend`.
2. Test prompts end-to-end in the widget or `@convex-dev/agent-playground` (`convex/playground.ts`) to confirm tool invocation, RAG citations, and status transitions (`escalated` / `resolved`).
