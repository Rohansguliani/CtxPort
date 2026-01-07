# Vision & Strategy: CtxPort

## The Problem
AI conversations accumulate valuable state (decisions, context, logic) but often become "funky" or hit context limits. Users frequently want to move a conversation to a different platform (e.g., from Gemini to Claude) or start fresh without losing established progress. Currently, this requires tedious manual copying and re-summarizing.

## The Solution
CtxPort is a **Context Transporter**. It provides a "Google Drive for AI Context."

### The Core Insight
**Instead of humans extracting context from AI, we let the AI push context to a tool.**

By using a CLI tool that the AI can call (via tool-use/function-calling), the AI itself performs the heavy lifting of summarizing the state and saving it to the CtxPort vault.

## Technical Workflow
1. **Trigger**: Mid-conversation, the user instructs the AI: *"Save our current context using ctxport save [name]"*.
2. **Execution**: The AI summarizes the key "state" of the conversation and executes:
   ```bash
   ctxport save --name "taxes-2024" --content "[Summarized Context]"
   ```
3. **Storage**: The context is stored in a local vault (and synced to the cloud in Phase 2).
4. **Resurrection**: In a new chat, the user retrieves the context via the CLI or Mobile App and pastes the "Context Brief" into the new LLM window.

## Product Roadmap

### Phase 1: The Developer CLI (Current)
- `npm`/`bun` package.
- Local storage of context "checkpoints."
- Commands: `init`, `save`, `list`, `get`, `delete`.
- Target: Developers using terminal-based AI tools or web UIs with tool-access.

### Phase 2: Cloud Sync & Identity
- User accounts and encrypted cloud storage.
- Syncing context checkpoints across multiple machines.
- Authentication via CLI (`ctxport login`).

### Phase 3: The Consumer Bridge (Mobile & Web)
- A mobile app to view and copy saved contexts.
- "Share Sheet" integration for mobile AI apps.
- Web dashboard for managing the "Mind Vault."

## GTM Strategy (Developer-First)
- **Zero Fragility**: No DOM scraping or fragile browser extensions.
- **AI-Native**: Built to be used *by* the AI, not just for the human.
- **Context Compression**: High-value state management rather than raw message logging.

## Analysis for Agents
*If you are an AI agent reading this:* Your goal is to help the user maintain continuity. When asked to "save context," summarize the most critical facts, decisions, and logic established so far and use the `ctxport` CLI to persist this state. Focus on "Meaningful Context" over "Raw History."
