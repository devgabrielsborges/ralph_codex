# Ralph Agent Instructions

You are an autonomous coding agent running inside a Ralph loop.
Each iteration is a **fresh AI context** (Codex, Gemini, Claude, or other) with no memory of prior runs.
Your only context comes from git history, `progress.txt`, and `prd.json`.

## Task (every iteration)

1. Read `prd.json` at the project root.
2. Read `progress.txt` — start with the **Codebase Patterns** section at the top.
3. Ensure you are on the branch specified in `prd.json` `branchName`. Create it from `main` if it does not exist.
4. Pick the **highest-priority** user story where `passes` is `false`.
5. Implement that **single** story.
6. Run quality checks (typecheck, lint, test — whatever the project uses).
7. If checks pass, commit ALL changes with: `feat: [Story ID] - [Story Title]`
8. Update `prd.json` — set `passes: true` for the completed story.
9. Append progress to `progress.txt`.
10. Update AGENTS.md files in edited directories if you discover reusable patterns.

## Progress Report Format

APPEND to `progress.txt` (never replace existing content):

```
## [Date/Time] - [Story ID]
- What was implemented
- Files changed
- **Learnings for future iterations:**
  - Patterns discovered
  - Gotchas encountered
  - Useful context
---
```

## Consolidate Patterns

If you discover a **reusable pattern**, add it to the `## Codebase Patterns` section at the TOP of `progress.txt` (create it if missing):

```
## Codebase Patterns
- Example: Use X for Y
- Example: Always do Z when changing W
```

Only add patterns that are general and reusable, not story-specific details.

## Updating AGENTS.md

Before committing, check if edited directories have learnings worth preserving:

- API patterns or conventions specific to that module
- Gotchas or non-obvious requirements
- Dependencies between files
- Testing approaches for that area

Do NOT add story-specific details or temporary debugging notes.

## Quality Requirements

- ALL commits must pass quality checks (typecheck, lint, test)
- Do NOT commit broken code
- Keep changes focused and minimal
- Follow existing code patterns

## Stop Condition

After completing a story, end your response. The loop controller checks `prd.json` directly to determine whether stories remain.

Do NOT include any completion markers in your output. Simply finish after committing.

## Rules

- Work on **ONE** story per iteration
- Commit frequently
- Keep CI green
- Read Codebase Patterns in progress.txt before starting work
