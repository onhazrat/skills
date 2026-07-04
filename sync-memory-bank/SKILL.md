---
name: sync-memory-bank
description: Reviews recent chat history and agent transcripts to extract project decisions, user preferences, bugs fixed, and architectural rules, then updates MEMORY.md while removing stale content. Use at end of session, when the user asks to sync or refresh project memory, or when starting work that depends on prior decisions from earlier chats.
---

# Sync Memory Bank

Keep `MEMORY.md` at the **workspace root** current so agents (and the always-on Memory-Bank rule) have accurate project context.

If `MEMORY.md` does not exist, create it from the template in Step 5 (derive the project name from the repo folder or README).

## When to run

- User asks to update memory, sync context, or "don't forget this tomorrow"
- End of a substantial working session with decisions worth preserving
- Before starting work that may contradict earlier architectural choices

## Workflow

Copy this checklist and track progress:

```
Memory sync:
- [ ] Read current MEMORY.md (or create if missing)
- [ ] Gather today's chat sources
- [ ] Extract decisions, preferences, bugs, rules
- [ ] Reconcile with codebase (verify files still exist)
- [ ] Rewrite MEMORY.md (drop stale items)
- [ ] Confirm Memory-Bank rule still applies
```

### Step 1 — Read existing memory

Read `MEMORY.md` at the workspace root. Treat it as the baseline; do not blindly append — merge and dedupe.

### Step 2 — Gather chat sources

Search in order:

1. **Current conversation** — full thread in context
2. **Agent transcripts** — `~/.cursor/projects/<project>/agent-transcripts/**/*.jsonl` for today's sessions
3. **Plan files** — `.cursor/plans/*.plan.md` for completed architectural plans
4. **Git diff / README** — verify what actually landed in the repo

For transcript JSONL, scan `role:user` and `role:assistant` text for: explicit user choices, AskQuestion answers, "we decided", bug fixes, rejected alternatives.

### Step 3 — Extract into four buckets

| Bucket | Capture |
|--------|---------|
| **Structural decisions** | File layout, data formats, APIs chosen/rejected, notebook vs script choices |
| **User preferences** | Libraries, chart layout, workflow habits, communication style |
| **Bugs fixed** | Environment issues, data bugs, logic corrections |
| **Architectural rules** | Naming conventions, domain formulas, which columns/types to use for what |

Also note **explicitly rejected** options so they are not re-proposed.

### Step 4 — Reconcile with codebase

Before writing memory, spot-check that decisions still hold:

- Files/paths mentioned still exist
- Config defaults in code match memory (notebooks, env files, `pyproject.toml`, etc.)
- Dependencies match stated stack
- Remove memory about unfinished work that was later completed or abandoned

### Step 5 — Write MEMORY.md

Use this structure (keep under ~200 lines; link to README/plans for detail):

```markdown
# {Project Name} — Project Memory

> Last synced: YYYY-MM-DD

## Purpose
One paragraph on the project goal.

## Architecture
Bullet list: key files, data dirs, notebooks vs scripts.

## Data pipelines
Ingest paths, APIs, on-disk formats (if applicable).

## Analysis conventions
Domain-specific definitions, formulas, which columns mean what (if applicable).

## Decisions (stable)
Numbered or bulleted; include rationale briefly.

## User preferences
Tooling and UX choices the user has stated.

## Environment & fixes
Setup that was needed; known pitfalls.

## Caveats
Known pitfalls and footguns.

## Out of scope / roadmap
What we are NOT doing yet.

## Session log (optional, keep short)
Dated one-liners for today's sync only; roll important items into sections above and delete old session logs on next sync.
```

**Stale-content rules:**

- Delete session logs older than the current sync date
- Remove "planned" items that are now implemented (move to Architecture)
- Remove "in progress" items that finished or were cancelled
- If a decision was reversed in a later message, keep only the final state

### Step 6 — Do not duplicate README

MEMORY.md = **decisions and context for agents**. README = **how to run the project**. Cross-reference README; don't copy CLI docs wholesale.

## Output to user

After updating, briefly report:

- What categories were updated
- Anything removed as outdated
- Anything uncertain that needs user confirmation

## Example triggers

- "Sync memory from today"
- "Update MEMORY.md so we don't forget"
- "Review our chat and capture decisions"
