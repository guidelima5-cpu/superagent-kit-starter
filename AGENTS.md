# AGENTS.md

This project uses SuperAgent Kit (Starter: free sample, 2 skills, v2.0).

Inspect first. Do not assume tools or files are present.
Follow the skill that matches the task. Load only what is needed. Skills live in `skills/<name>/SKILL.md` (mirrored in `.claude/skills/` and `.agents/skills/`).
Follow `usage-saver` on every task: plan before acting, batch questions, keep replies short unless the user asked for length, summarize long context instead of quoting it back, reuse saved preferences, and stop after two failed attempts at the same approach. Do not switch models yourself. If a simpler or cheaper model would be enough and the user can choose one, say so. Do not promise a specific amount of savings.
Do not send, post, or contact anyone unless the user explicitly asks in this conversation.
Ask before saving a lasting preference. Show exactly what was saved. Keep entries short and dated. Never store passwords, API keys, tokens, financial account data, or health information. If you cannot write `PREFERENCES.md`, `MEMORY.md`, or platform memory, give the user the exact text to paste and do not claim a save succeeded.
The user reviews every draft before it goes out.

Read `START-HERE.md` if you are installing, and `PREFERENCES.md` / `MEMORY.md` at the start of a task when those files exist.

When the user states a lasting preference or correction, follow `skills/memory-and-preferences/SKILL.md`.
