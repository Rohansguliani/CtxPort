# Technical Plan: CtxPort v1

## Overview
A developer-first CLI tool + web dashboard for saving, syncing, and retrieving AI conversation context.

---

## Core Workflow

### 1. Installation
```bash
npm install -g ctxport
# or
bun install -g ctxport
```

### 2. Authentication
```bash
ctxport login
```
- Opens browser to login/signup page
- OAuth or magic link flow
- Callback to localhost with token (like Vercel/Supabase CLI)
- Token stored locally for subsequent commands

### 3. Saving Context
```bash
ctxport save "Your context blob here..."
# or
ctxport save --name "project-alpha" --content "..."
```
- Context saved to user's cloud account
- AI generates a smart name if not provided (server-side)
- Returns confirmation + context ID

### 4. Retrieving Context
```bash
ctxport list              # show all contexts
ctxport get <id|name>     # retrieve specific context
```

---

## Dashboard Features

### Core Views
- **Chronological list**: Contexts ordered by recency
- **Context detail view**: Click to expand full context

### Actions
- **Copy txt**: One-click copy to clipboard
- **Download txt**: Export as .txt file
- **Delete**: Remove context
- **Rename**: Manual name override

### Smart Features
- **Natural language search**: "Find the context about tax filing" → vector similarity search
- **AI-generated names**: Auto-naming on save, can be manually overridden

### Follow-up Chat (Lightweight)
- Chat interface within context detail view
- Pick AI provider (Groq, OpenAI, Anthropic, etc.)
- **BYOK** (Bring Your Own Key) or use free tier (Groq/Cerebras)
- Chat responses **auto-extend context** with new checkpoints
- Not a ChatGPT competitor — a context-aware notepad with LLM access

---

## Data Model

```
Context {
  id: string
  user_id: string
  name: string              # AI-generated or user-provided
  content: string           # current context blob (latest checkpoint)
  created_at: timestamp
  updated_at: timestamp
  checkpoints: Checkpoint[] # version history
  embedding: vector         # for semantic search
}

Checkpoint {
  id: string
  context_id: string
  content: string
  created_at: timestamp
  source: "cli" | "dashboard" | "extension" | "chat"
}
```

- Every save (CLI, extension, chat followup) creates a new checkpoint
- "Current" context = latest checkpoint
- Full version history, can roll back to any checkpoint

---

## Open Questions

| Question | Options | Decision |
|----------|---------|----------|
| CLI save flow | Immediate API call vs. local-first + background sync | TBD |
| AI naming | Sync (on save) vs. async (background job) | TBD |
| Auth provider | Supabase Auth, Clerk, Auth0, custom | TBD |
| Dashboard stack | Next.js + Supabase, other | TBD |
| Vector search | pgvector (Supabase), Pinecone, Turbopuffer | TBD |
| Free tier limits | X contexts/month, Y searches/month | TBD |

---

## Shelved for Later
- **"Clean up" consolidation**: Auto-merging contexts is risky. Revisit in later phase with preview/confirmation UX.

---

## Phase Summary

| Phase | Scope |
|-------|-------|
| **Phase 1** | CLI + Dashboard (save, list, get, search, basic chat) |
| **Phase 2** | Cloud sync across devices, team sharing |
| **Phase 3** | Mobile app, browser extension, consumer UX |
