---
name: prd
description: "Generate a Product Requirements Document (PRD) for a new feature. Use when planning a feature, starting a new project, or when asked to create a PRD. Triggers on: create a prd, write prd for, plan this feature, requirements for, spec out."
---

# PRD Generator

Create detailed PRDs that are clear, actionable, and suitable for autonomous implementation by Ralph.

## The Job

1. Receive a feature description from the user
2. Ask 3-5 essential clarifying questions (with lettered options)
3. Generate a structured PRD based on answers
4. Save to `tasks/prd-[feature-name].md`

Do NOT start implementing. Just create the PRD.

## Step 1: Clarifying Questions

Ask only critical questions. Format with lettered options so users can respond with "1A, 2C, 3B":

\`\`\`
1. What is the primary goal?
   A. Option one
   B. Option two
   C. Other: [please specify]
\`\`\`

Focus on: Problem/Goal, Core Functionality, Scope/Boundaries, Success Criteria.

## Step 2: PRD Structure

### 1. Introduction/Overview
Brief description of the feature and the problem it solves.

### 2. Goals
Specific, measurable objectives (bullet list).

### 3. User Stories
Each story must be **small enough to complete in one context window**.

Format:
\`\`\`markdown
### US-001: [Title]
**Description:** As a [user], I want [feature] so that [benefit].

**Acceptance Criteria:**
- [ ] Specific verifiable criterion
- [ ] Another criterion
- [ ] Typecheck/lint passes
- [ ] **[UI stories only]** Verify in browser
\`\`\`

Acceptance criteria must be verifiable, not vague. "Works correctly" is bad. "Button shows confirmation dialog before deleting" is good.

### 4. Functional Requirements
Numbered list: "FR-1: The system must..."

### 5. Non-Goals (Out of Scope)
What this feature will NOT include.

### 6. Technical Considerations (Optional)
Known constraints, dependencies, performance requirements.

### 7. Success Metrics
How success is measured.

### 8. Open Questions
Remaining questions or areas needing clarification.

## Writing for Autonomous Agents

The PRD reader is an AI agent with fresh context each iteration:

- Be explicit and unambiguous
- Provide enough detail to understand purpose and core logic
- Number requirements for easy reference
- Use concrete examples where helpful
- Each story should be completable in one focused session

## Output

- **Format:** Markdown
- **Location:** \`tasks/\`
- **Filename:** \`prd-[feature-name].md\` (kebab-case)

## Checklist

- [ ] Asked clarifying questions with lettered options
- [ ] Incorporated user's answers
- [ ] User stories are small and specific (one context window each)
- [ ] Functional requirements are numbered and unambiguous
- [ ] Non-goals section defines clear boundaries
- [ ] Saved to \`tasks/prd-[feature-name].md\`
