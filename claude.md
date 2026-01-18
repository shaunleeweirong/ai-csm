# Claude Development Guidelines

## Core Principles

1. **Think first, then act.** Read the codebase for relevant files before making changes.

2. **Check in before major changes.** Verify the plan with the developer before implementing.

3. **Explain at a high level.** Every step, provide a brief summary of what changed.

4. **Simplicity above all.** Make every task and code change as simple as possible. Avoid massive or complex changes. Every change should impact as little code as possible. Everything is about simplicity.

5. **Maintain documentation.** Keep an `ARCHITECTURE.md` file that describes how the app works inside and out.

6. **No speculation.** Never make claims about code without reading it first. If a file is referenced, read it before answering. Make sure to investigate and read relevant files BEFORE answering questions about the codebase. Never make any claims about code before investigating unless you are certain of the correct answer — give grounded and hallucination-free answers.

---

## Technical Standards

### UI/UX
- Use vanilla HTML, CSS, and JavaScript
- Keep styling clean and professional
- No external UI frameworks (no React, no Shadcn)

### Error Logging
- Include comprehensive error logging
- Provide clear feedback on where the error is and what it's about
- Log key events for debugging (connection status, audio state, errors)
- Use `console.error()` for errors with descriptive messages
- Display user-facing errors in the UI when appropriate

### Code Style
- Keep functions small and focused
- Use descriptive variable and function names
- Comment complex logic
- Prefer readability over cleverness

---

## MCP Response Handling

Any MCP response over 50 lines must be saved to `.context/mcp/`:

```bash
# After large MCP call, save response
echo '{response}' > .context/mcp/{server}/{tool}_$(date +%s).json

# Report summary only, e.g.:
# "Saved 200 lines to .context/mcp/gemini/live_api_1704729600.json"
```

### Directory Structure
```
.context/
└── mcp/
    ├── cookbook/           # google-gemini/cookbook responses
    ├── generative-ai/      # GoogleCloudPlatform/generative-ai responses
    └── context7/           # Context7 library responses
```

---

## Project File Structure

```
/linkedin-ads-ai-assistant
├── index.html              # Main app (single file for MVP)
├── ARCHITECTURE.md         # How the app works
├── README.md               # Setup instructions
├── claude.md               # This file - development guidelines
├── .env.example            # API key template
└── .context/
    └── mcp/                # Saved MCP responses
```

---

## Workflow

1. **Before starting work:** Read relevant files, understand current state
2. **Before making changes:** Explain the plan, get approval for major changes
3. **While making changes:** Keep changes minimal, one thing at a time
4. **After making changes:** Summarize what changed at a high level
5. **Document as you go:** Update ARCHITECTURE.md when structure changes
