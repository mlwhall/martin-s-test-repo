# CLAUDE.md

This file documents the repository for AI assistants (e.g., Claude Code).

## Repository Overview

**GitHub:** `mlwhall/martin-s-test-repo`  
**Status:** Minimal/bootstrapped — contains only an empty `README` file. This repository is a blank starting point, likely intended to be built upon.

## Repository Structure

```
martin-s-test-repo/
├── README          # Empty file (placeholder from initial commit)
└── CLAUDE.md       # This file
```

## Branch Conventions

| Branch | Purpose |
|--------|---------|
| `master` | Main branch |
| `claude/<slug>` | Feature/task branches created by Claude Code |

Always develop on the appropriate feature branch and push before considering work complete. Never push directly to `master` without explicit instruction.

## Development Workflows

Since this repository has no code yet, the following applies to any future development:

- **Branch naming:** `claude/<short-description>` for AI-driven work; use conventional names (e.g., `feat/`, `fix/`, `chore/`) for human-driven work.
- **Commit messages:** Write present-tense, imperative summaries (e.g., "Add login page", not "Added login page"). Focus on the *why* over the *what*.
- **Pull requests:** Do not create a PR unless explicitly asked. When creating one, include a summary and a test plan in the body.

## Git Hygiene

- Commit only intentional changes — avoid accidentally staging `.env`, credentials, or large binaries.
- Prefer small, focused commits over large omnibus ones.
- Always push to the feature branch with `git push -u origin <branch-name>`.

## AI Assistant Guidelines

- Do not add features, abstractions, or comments beyond what the task requires.
- Do not create documentation files unless explicitly requested (this file is an exception, explicitly requested by the user).
- Keep responses concise; match scope of changes to the task.
- For any destructive or irreversible git operations (force push, hard reset), confirm with the user first.
- GitHub interactions must use the `mcp__github__*` MCP tools — the `gh` CLI is not available in this environment.
- Allowed repository scope: **`mlwhall/martin-s-test-repo` only**.
