# SuperAgent Kit Starter (free sample)

Two skills that make an AI agent spend less of your paid usage on repeating itself:

- **usage-saver**: plan before acting, batch questions, keep replies short, summarize long context, reuse saved preferences, and stop after two failed attempts at the same approach.
- **memory-and-preferences**: save your standing rules once (to `PREFERENCES.md`, `MEMORY.md`, or the platform's memory), so you don't re-type them in every chat.

This can reduce repeated instructions and wasted turns. It does not guarantee a specific amount of savings, and it cannot change your billing plan or switch models by itself.

## Install (about 2 minutes)

**Cursor, Claude Code, Codex, GitHub Copilot, Windsurf/Devin**
Unzip, then open this folder as your project (or copy its contents into your project). `AGENTS.md`, `CLAUDE.md`, and the skill folders in `skills/`, `.claude/skills/` and `.agents/skills/` are where those tools look. Start a new agent session.

**Claude.ai or Gemini**
Upload one zip at a time from `for-upload/` (each contains `skill-name/SKILL.md`). Or paste `AGENTS.md` into a project's instructions.

**ChatGPT**
Paste `chatgpt-custom-instructions.txt` into Settings > Personalization > Custom instructions (it is about 1,070 characters, under the 1,500 limit). Or upload `AGENTS.md` to a Project. Skill zip upload is documented only for eligible workspace plans, not personal Free/Go/Plus/Pro.

**Any other chat**
Paste `AGENTS.md`.

## Check it worked

Open a new chat and paste everything in `SELF-TEST.md`. The agent should list the skills it can see and restate the usage-saver rules.

## What's in this folder

- `skills/` (mirrored in `.claude/skills/` and `.agents/skills/`): the 2 skills
- `for-upload/`: one zip per skill, for Claude.ai and Gemini
- `AGENTS.md`, `CLAUDE.md`: drop-in instruction files
- `chatgpt-custom-instructions.txt`: a paste that fits ChatGPT's limit
- `templates/`: `PREFERENCES.md` and `MEMORY.md` starting points
- `PLATFORM-SNIPPETS.md`: paste text for platforms that can't write files
- `SELF-TEST.md`: the check above
- `LICENSE.txt`

## What this is not

Not a hosted assistant or subscription. Not a promise of a specific amount of savings. Not a zip that auto-installs on every website chat. Not permission for your agent to send, post, or contact anyone for you.

## Want the rest?

The Starter is the core of SuperAgent Kit. The paid versions add more workflows and complete guides:

- **Lite ($5):** 6 skills (adds personal-workstyle, source-brief, document-workflow, minimal-change-coder), the short usage guide, all drop-in files, checks, and optional installers.
- **Full ($10):** 20 skills (adds content, social, claim-safe copy, web design, planning, research, review, MCP safety and more), the complete usage guide, and the MCP guide.

One-time price, no subscription: https://guidelima.gumroad.com/l/superagent-kit

## How this was made

I made this kit for RebookReady and used AI tools to help write and organize the files. The files were reviewed before packaging.
