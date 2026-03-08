# Ralph Codex

Autonomous AI agent loop powered by [OpenAI Codex CLI](https://developers.openai.com/codex/cli/). Based on the [Ralph pattern](https://github.com/snarktank/ralph) by Geoffrey Huntley — adapted for Codex with dev container support.

Ralph runs `codex exec`, `gemini-cli exec`, or other AI CLI tools in a loop, picking up one PRD story per iteration until all stories pass. Each iteration is a fresh context instance. Memory persists via git history, `progress.txt`, and `prd.json`.

## Prerequisites

- One of the following AI CLI tools:
  - [OpenAI Codex CLI](https://www.npmjs.com/package/@openai/codex) (default)
  - [Gemini CLI](https://www.npmjs.com/package/@google/generative-ai-cli) for Google's Gemini
  - [Amp](https://github.com/amp-cli/amp) for Anthropic Claude
  - [Claude CLI](https://github.com/anthropics/claude-cli)
- `jq` installed
- A git repository for your project

## Quick Start

### 1. Create a PRD

Use the PRD skill to generate requirements:

```
Load the prd skill and create a PRD for [your feature description]
```

Answer the clarifying questions. Output is saved to `tasks/prd-[feature-name].md`.

### 2. Convert PRD to Ralph format

```
Load the ralph skill and convert tasks/prd-[feature-name].md to prd.json
```

Creates `prd.json` with stories structured for autonomous execution.

### 3. Run Ralph

```bash
./scripts/ralph.sh                  # default: codex, 10 iterations
./scripts/ralph.sh 20               # 20 iterations
./scripts/ralph.sh --tool gemini    # use Gemini CLI
./scripts/ralph.sh --tool amp       # use Amp instead
./scripts/ralph.sh --tool claude    # use Claude CLI
```

**Setting up Gemini CLI:**

```bash
npm install -g @google/generative-ai-cli
exGemini CLI support (install via npm)
- jq, git

Set `CODEX_API_KEY`, `OPENAI_API_KEY`, or `GOOGLE_API_KEY` in your local environment before opening the container, or run the appropriate auth command

## Dev Container

Open this project in VS Code / Cursor with the Dev Containers extension. The container comes pre-installed with:

- Node.js 22
- OpenAI Codex CLI
- jq, git

Set `CODEX_API_KEY` or `OPENAI_API_KEY` in your local environment before opening the container, or run `codex login` inside it.

## How It Works

Each iteration Ralph will:

1. Create/checkout the feature branch from `prd.json` `branchName`
2. Pick the highest priority story where `passes: false`
3. Implement that single story
4. Run quality checks (typecheck, tests)
5. Commit if checks pass
6. Update `prd.json` to mark the story as `passes: true`
7. Append learnings to `progress.txt`
8. Repeat until all stories pass or max iterations reached

## Key Files

| File | Purpose |
|---|---|
| `scripts/ralph.sh` | Bash loop spawning fresh Codex instances |
| `AGENTS.md` | Instructions Codex reads automatically each iteration |
| `prd.json` | User stories with pass/fail status |
| `prd.json.example` | Example PRD format |
| `progress.txt` | Append-only learnings across iterations |
| `skills/prd/` | Skill for generating PRDs |
| `skills/ralph/` | Skill for converting PRDs to JSON |
| `.devcontainer/` | Dev container configuration |

## Installing Skills Globally

**For Codex:**

Copy skills to your Codex config for use across all projects:

```bash
cp -r skills/prd ~/.codex/skills/
cp -r skills/ralph ~/.codex/skills/
```

**For Gemini CLI:**

Link skills to use them across projects:

```bash
# From within this repo
gemini /skills link skills/prd --scope user
gemini /skills link skills/ralph --scope user

# Or link from any location
gemini /skills link /path/to/ralph_codex/skills/prd --scope user
gemini /skills link /path/to/ralph_codex/skills/ralph --scope user

# Verify skills are loaded
gemini /skills list
```

## Critical Concepts

### Fresh Context Per Iteration

Each iteration spawns a new `codex exec` with clean context. The only memory between iterations is git history, `progress.txt`, and `prd.json`.

### Small Tasks

Each PRD story should be small enough to complete in one context window. If a task is too big, Codex runs out of context and produces poor code. Split large features into focused, independently verifiable stories.

### Feedback Loops

Ralph only works with feedback loops: typecheck catches type errors, tests verify behavior, CI must stay green. Broken code compounds across iterations.
