# Browser Extension Strategy

## Problem
CLI tool-use only works in agentic/terminal contexts. Users on web-based AI platforms (ChatGPT, Claude, Gemini) need a way to save context without shell access.

## Solution: Marker-Based Extraction

Instead of fragile DOM scraping, we use a **marker-based approach** where the AI outputs context in a known format that the extension can detect.

### Workflow
1. User prompts the AI: *"Save this context for CtxPort"*
2. AI outputs a marked payload:
   ```
   <<<CTXPORT:START>>>
   {
     "name": "taxes-2024",
     "context": "User is filing 2024 taxes. Key decisions: ..."
   }
   <<<CTXPORT:END>>>
   ```
3. Extension detects the marker (passive `MutationObserver` or on-click scan)
4. Shows confirmation toast: "Context ready to save!"
5. User confirms → content is extracted and saved to their CtxPort account

### Why This Approach
- **Zero Fragility**: No dependency on platform-specific DOM structures that change frequently.
- **Universal**: Works on any web-based LLM without per-platform logic.
- **AI-Native**: The AI does the summarization work, consistent with core CtxPort philosophy.

### Marker Format
```
<<<CTXPORT:START>>>
{ "name": "optional-name", "context": "..." }
<<<CTXPORT:END>>>
```
- JSON structure allows optional metadata (name, tags).
- Markers are distinctive enough to avoid false positives.

### Fallback
If no marker is detected, offer manual "select text → save" mode.

### Future: Prompt Injection
Provide a standard prompt snippet users can paste, or integrate with the dashboard to "teach" the format to new conversations.
