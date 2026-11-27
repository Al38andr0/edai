# AI agent skills

**Status:** Initial repository convention. Tool-specific automatic discovery has not yet been verified for every AI coding agent.

This document defines how Everyday AI organises, selects, and applies reusable engineering skills. It is intended to make skill use predictable without assuming that every AI tool discovers the same folders automatically.

## 1. Source of authority

Skills are reusable task guidance. They do not replace or outrank:

1. Applicable security and platform requirements.
2. Repository-wide instructions in `AGENTS.md`.
3. Human-approved feature specifications and recorded project decisions.
4. The task-specific instructions from the human.

A skill may explain how to carry out work, but it cannot grant permission to implement an unapproved feature, change agreed behaviour, weaken security, or skip required tests and review.

## 2. Repository layout

Store each skill in its own directory:

```text
skills/
  README.md
  <skill-name>/
    SKILL.md
    NOTICE.md          # only when attribution/licence notices are required
    references/        # optional supporting material
    scripts/           # optional, only when genuinely needed
```

- Each skill's main entry point must be named `SKILL.md`.
- Use a concise, stable, lowercase directory name.
- Include frontmatter with at least `name` and `description`; keep any additional metadata compatible with the target agent.
- Keep the main skill focused. Put substantial supporting material in `references/` and link to it explicitly.
- Do not add scripts, dependencies, or elaborate structures unless the skill genuinely needs them.
- Preserve third-party attribution and licence terms when adapting external skills.

## 3. Discovery and loading

### Repository-level entry point

AI agents working in this repository must:

1. Read `AGENTS.md` first.
2. Read this skill guide and the catalogue in `skills/README.md`.
3. Identify the skill or skills relevant to the current task.
4. Read the complete `SKILL.md` for each selected skill before applying it.
5. Follow the skill's instructions only within the authority limits in section 1.

For coding, bug-fixing, refactoring, code review, and engineering choices, the `ponytail` skill is the default and must be loaded at the `full` level unless the human selects another level.

Load only skills relevant to the task. Do not load every skill indiscriminately, and do not infer that a skill applies merely because its name resembles a task.

### Tool-specific automatic discovery

Different AI coding tools may require different directory locations or configuration to discover skills automatically. The repository's `skills/<name>/SKILL.md` layout is the canonical source, but it is **not a claim that every tool scans this path automatically**.

- If a tool reads `AGENTS.md`, follow the repository-level entry point above.
- If a tool has a documented skill-discovery mechanism, configure a thin adapter or link to the canonical skill rather than maintaining a second, drifting copy.
- Before claiming automatic discovery works, verify it with that tool using a small, observable test.
- Record each verified tool, required configuration, and test result in the compatibility table below.
- If a tool cannot discover the canonical skill, tell the human and use the documented manual loading method. Do not silently proceed as if the skill had loaded.

| AI tool or agent | Discovery mechanism | Status |
|---|---|---|
| Agents that follow repository `AGENTS.md` | Read `AGENTS.md`, then this guide and the skill catalogue | Repository convention; tool behaviour must still be verified |
| Other tools | To be investigated individually | Not yet verified |

## 4. Selecting skills

- Select the smallest set of skills that materially helps with the task.
- A skill may be required by `AGENTS.md` for a class of work, as Ponytail is for engineering tasks.
- If two skills conflict, do not merge their instructions by guesswork. Apply the authority order in section 1 and ask the human when the conflict changes scope, behaviour, or risk.
- If no relevant skill exists, proceed under `AGENTS.md`; do not invent a new skill just to complete a task.
- Skills are guidance, not executable permissions. They do not authorise access to accounts, secrets, services, or user data.

## 5. Creating and changing skills

Before adding a skill:

1. Identify the repeated task or failure it is intended to improve.
2. Check whether existing repository instructions or skills already cover it.
3. Define its scope, when to use it, when not to use it, and its relationship to `AGENTS.md`.
4. Consider security, privacy, licensing, maintenance cost, and whether the skill introduces unnecessary process.
5. Add the skill and catalogue entry together.
6. Have a human review the new instructions before treating them as established project guidance.

When changing a skill, review its catalogue description and any tool-specific adapters. Keep a single canonical copy wherever possible. Test any discovery configuration that changes.

## 6. Current skill

- [Ponytail](ponytail/SKILL.md) — senior-engineering guidance for the smallest complete, maintainable change. Required for engineering tasks; `full` is the default. Adapted from Dietrich Gebert's Ponytail project; see its [notice](ponytail/NOTICE.md).

## 7. Known limitation

The repository can define a consistent discovery convention, but it cannot force an external AI tool to read repository files or support skills. Reliable automatic loading therefore depends on each tool's documented behaviour and configuration. Until a tool has been tested and recorded here, automatic loading for that tool remains unverified.
