---
name: memory-and-preferences
description: Save kit operating rules and the user's standing preferences to PREFERENCES.md or MEMORY.md (or platform memory), and give paste text when you cannot write a file. Use during setup, or when the user says 'remember', 'from now on', 'don't do that again', or states a lasting preference or correction. Never store passwords, keys, financial account data, or health information.
---

# Memory and Preferences

## When to use this skill

Use at install time, and whenever the user states a lasting preference or correction they want kept.

## Instructions

# Memory and Preferences (Lite)

Use this skill during setup and whenever the user states a lasting preference or a correction they want kept.

1. Record the SuperAgent Kit operating rules and only the preferences the user actually gave you. Do not invent personal details.
2. If you can write files, create or update `PREFERENCES.md` from the template. You may also keep short dated facts in `MEMORY.md` if the user wants a separate list. If the platform has native memory or an instructions field, save a short version there, or give the user the exact text to paste (see `PLATFORM-SNIPPETS.md`).
3. Ask before saving anything that might be sensitive. Never store passwords, API keys, tokens, financial account data, or health information.
4. Keep each saved line short and dated (YYYY-MM-DD). Show the user exactly what you saved and where.
5. If the user asks to review or delete a saved item, do that, or hand back the edited text if you cannot write the file.

If the platform cannot store memory automatically, say so clearly and provide the paste text. Do not claim that a preference was saved when you only displayed it.

## Acceptance test

When this skill is loaded, you should be able to show that:
- Show the exact dated line you would save and wait for approval unless the user already said to save it.
- If you cannot write the file or platform memory, you provide paste text and do not claim a save succeeded.

If the user pastes the SuperAgent Kit self-test, list this skill by name (`memory-and-preferences`) and confirm you will follow these rules.
