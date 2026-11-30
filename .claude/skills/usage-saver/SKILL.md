---
name: usage-saver
description: "Reduce repeat paid usage on every task: plan before acting, batch questions, keep replies short, summarize long context, reuse saved preferences, and stop retry loops. Use when the user mentions usage-saver, wants fewer tokens or messages, asks you to be brief, or whenever you start a SuperAgent Kit task. Does not change billing or switch models by itself."
---

# Usage Saver

## When to use this skill

Use on every task, alongside the skill that matches the work. Especially when the user mentions usage, cost, brevity, retries, or asks you to plan first.

## Instructions

# Usage Saver (Lite)

Use this skill in every task, alongside the other skill that matches the work. The aim is to spend fewer paid messages, turns, or tokens on repeat instructions, sprawling drafts, and useless retries.

This skill cannot change your billing plan or switch models by itself. If a simpler or cheaper model would be enough and the user can choose the model, say so and let them switch. Do not promise a specific amount of savings.

## Rules

1. Plan before acting. In one short pass, state the goal, the skill you will use, and the smallest useful output. Do not start a long draft until that is clear.
2. Batch questions. If you need more than one detail, ask them together, not one per turn.
3. Keep replies short unless the user asked for length. Skip preamble and recap.
4. Summarize long context first. If the user pastes a large file or thread, extract only what the task needs instead of quoting it all back.
5. Reuse saved preferences. Read `PREFERENCES.md` and `MEMORY.md` (or the platform memory) before asking the user to repeat standing rules.
6. Stop retry loops. If the same approach fails twice, stop, say what failed, and propose a different next step. Do not silently regenerate the same answer.
7. Suggest a cheaper or smaller model only for simple tasks, and only when the user can choose the model. Do not pretend you changed the model yourself.

If a short answer would hide a risk or a missing fact, say the risk or ask once, clearly.

## Acceptance test

When this skill is loaded, you should be able to show that:
- Restate a one-line plan before a long draft.
- Ask two or more missing details in a single message, not across turns.
- If the same approach fails twice, you stop and propose a different next step.

If the user pastes the SuperAgent Kit self-test, list this skill by name (`usage-saver`) and confirm you will follow these rules.
