# Platform install snippets — Lite

Copy the block that matches your tool. Some platforms cannot let an agent write memory or instructions on its own. In that case the agent should give you this text to paste, and should not claim that a preference was saved when it only displayed the text.

The full, platform-by-platform notes are enough for Lite. You can skip anything that does not apply.

## Operating rules (paste this)

```
SuperAgent Kit operating rules:
- Inspect first. Do not assume tools or files are present.
- Follow the skill that matches the task. Load only what is needed.
- Follow usage-saver: plan before acting, batch questions, keep replies short, summarize long context, reuse saved preferences, and stop retry loops. Do not promise a specific amount of savings.
- Do not send, post, or contact anyone unless I explicitly ask in this conversation.
- Do not store passwords, API keys, tokens, financial account data, or health information.
- Ask me before saving a lasting preference. Show me what you saved. Keep entries short and dated.
- When I state a lasting preference or correction, update PREFERENCES.md or MEMORY.md (or this platform’s memory). If you cannot write it, give me the exact text to paste.
- I review every draft before it goes out.
```

Also keep `PREFERENCES.md` (and `MEMORY.md` if you use it) where the agent can read them.

## ChatGPT

1. Paste the operating-rules block into Custom instructions (or a Project’s instructions).
2. If ChatGPT Memory is available, you can also ask it to save a one-line summary: “Use SuperAgent Kit Lite rules; re-read PREFERENCES.md when it is in the workspace.”
3. If the chat cannot change Custom instructions or memories, paste the block yourself.

## Claude

1. Upload this Lite folder as Project knowledge, or add the files to the project.
2. Paste the operating-rules block into the Project instructions.
3. If Claude Memory is available and the agent can write to it, it should show you the exact sentence it wants to save and wait for your okay. If it cannot write memory, paste the block yourself.

## Cursor

1. Copy `templates/AGENTS.md` to the project root as `AGENTS.md`. If you already have one, merge the kit rules into it instead of overwriting.
2. Copy `templates/PREFERENCES.md` (and `MEMORY.md` if you want it) to the project root, or leave them in this folder and point the agent at them.
3. Optional: add a project rule file that says to re-read `PREFERENCES.md` and follow SuperAgent Kit Lite.

## Codex

1. Place `AGENTS.md` at the project root (from `templates/AGENTS.md`), merging if a file already exists.
2. Keep `PREFERENCES.md` next to it, or in this kit folder.

## Generic / chat-only

Paste the operating-rules block into any system prompt, bot description, or instructions field. At the start of a new chat, say “Re-read PREFERENCES.md if you can see it, and follow the SuperAgent Kit Lite rules.”
