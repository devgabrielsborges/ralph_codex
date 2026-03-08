---
name: ralph
description: "Convert PRDs to prd.json format for the Ralph autonomous agent loop. Use when you have an existing PRD and need to convert it to Ralph's JSON format. Triggers on: convert this prd, turn this into ralph format, create prd.json from this, ralph json."
---

# Ralph PRD Converter

Convert existing PRDs to the \`prd.json\` format that Ralph uses for autonomous execution.

## Output Format

\`\`\`json
{
  "project": "[Project Name]",
  "branchName": "ralph/[feature-name-kebab-case]",
  "description": "[Feature description]",
  "userStories": [
    {
      "id": "US-001",
      "title": "[Story title]",
      "description": "As a [user], I want [feature] so that [benefit]",
      "acceptanceCriteria": [
        "Criterion 1",
        "Typecheck passes"
      ],
      "priority": 1,
      "passes": false,
      "notes": ""
    }
  ]
}
\`\`\`

## Story Size: The #1 Rule

Each story must be completable in **ONE Ralph iteration** (one AI context window).
Ralph spawns a fresh instance per iteration with no memory of previous work.

**Right-sized:** Add a DB column, add a UI component, update a server action, add a filter dropdown.
**Too big (split these):** Build the entire dashboard, add authentication, refactor the API.

**Rule of thumb:** If you cannot describe the change in 2-3 sentences, it is too big.

## Story Ordering: Dependencies First

Stories execute in priority order. Earlier stories must not depend on later ones.

1. Schema/database changes (migrations)
2. Server actions / backend logic
3. UI components that use the backend
4. Dashboard/summary views that aggregate data

## Acceptance Criteria: Must Be Verifiable

Each criterion must be checkable by the AI agent, not vague.

**Good:** "Add status column with default 'pending'", "Filter dropdown has options: All, Active, Completed"
**Bad:** "Works correctly", "Good UX", "Handles edge cases"

Always include: \`"Typecheck passes"\`
For testable logic, also: \`"Tests pass"\`
For UI stories, also: \`"Verify in browser"\`

## Conversion Rules

1. Each user story becomes one JSON entry
2. IDs: Sequential (US-001, US-002, ...)
3. Priority: Based on dependency order, then document order
4. All stories: \`passes: false\` and empty \`notes\`
5. branchName: Derive from feature name, kebab-case, prefixed with \`ralph/\`

## Archiving Previous Runs

Before writing a new \`prd.json\`, check if there is an existing one from a different feature.
If \`branchName\` differs: archive the old \`prd.json\` and \`progress.txt\` to \`archive/YYYY-MM-DD-feature-name/\`.

The \`ralph.sh\` script handles this automatically on startup.

## Checklist

- [ ] Previous run archived (if prd.json exists with different branchName)
- [ ] Each story is completable in one iteration
- [ ] Stories ordered by dependency (schema -> backend -> UI)
- [ ] Every story has "Typecheck passes"
- [ ] UI stories have "Verify in browser"
- [ ] Acceptance criteria are verifiable (not vague)
- [ ] No story depends on a later story
