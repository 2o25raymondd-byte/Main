# CLAUDE.md

This file provides guidance for AI assistants (Claude and others) working in this repository.

## Repository Overview

**Name:** Main
**Owner:** 2o25raymondd-byte
**State:** Initial — repository is freshly initialized with minimal content.

This is a new project repository. Currently it contains only a `README.md` and `.gitignore`. No source code, build system, tests, or CI/CD configuration exists yet.

## Current Repository Structure

```
Main/
├── .gitignore          # Ignores .antigravity/ directory
├── README.md           # Placeholder (contains only "# Main")
└── CLAUDE.md           # This file
```

## Git Conventions

### Branches

- `master` — the primary/base branch
- `claude/<task-id>` — branches used for AI-assisted work (e.g. `claude/claude-md-mmfw0068zh8rbqhe-97XDe`)

### Commit Messages

Use clear, descriptive commit messages in the imperative mood:

```
Add user authentication module
Fix null pointer in config parser
Update README with setup instructions
```

### Push Workflow

```bash
git push -u origin <branch-name>
```

When working on AI-assisted branches, the branch name must follow the pattern:
`claude/<task-id>` where `<task-id>` matches the current session identifier.

## Development Setup

> No build system or runtime has been chosen yet. Update this section once the stack is decided.

Suggested steps when a stack is added:

1. Document install steps here (e.g. `npm install`, `pip install -e .`, `cargo build`)
2. Document how to run the project (e.g. `npm start`, `python -m app`, `cargo run`)
3. Document how to run tests (e.g. `npm test`, `pytest`, `cargo test`)
4. Document how to run linters/formatters

## File Encoding Note

Existing files (`README.md`, `.gitignore`) were created on Windows and use **UTF-16LE encoding with CRLF line endings**. New files should use **UTF-8 with LF line endings** (standard for cross-platform development).

Add the following to `.gitattributes` when source files are added:

```
* text=auto eol=lf
*.md text eol=lf
```

## Key Decisions to Document (When Made)

When the project grows, keep this file updated with:

- **Language/Runtime:** e.g. Node.js 20, Python 3.12, Go 1.22
- **Package manager:** e.g. npm, pnpm, pip, cargo
- **Framework:** e.g. Express, FastAPI, Axum
- **Test framework:** e.g. Jest, pytest, Go testing
- **Linter/Formatter:** e.g. ESLint + Prettier, Ruff, gofmt
- **CI/CD:** e.g. GitHub Actions, GitLab CI

## AI Assistant Guidelines

### General Rules

1. **Read before editing.** Always read existing files before modifying them.
2. **Minimal changes.** Only change what is directly required by the task.
3. **No unnecessary files.** Do not create files unless they are clearly needed.
4. **No over-engineering.** Avoid abstractions, helpers, or patterns for hypothetical future needs.
5. **Security.** Never introduce SQL injection, command injection, XSS, or other OWASP Top 10 vulnerabilities.

### Working on This Repository

Since the repository is empty:
- When adding the first source files, establish the directory structure clearly.
- Update `README.md` with actual project description, setup, and usage instructions.
- Update this `CLAUDE.md` with the chosen stack, conventions, and workflows.
- Add a `.editorconfig` or `.gitattributes` to enforce consistent formatting.

### Branch and Push Requirements

- Always develop on the designated `claude/<session-id>` branch.
- Never push to `master` directly unless explicitly authorized.
- Use `git push -u origin <branch-name>` for all pushes.
- If a push fails due to a network error, retry with exponential backoff (2s, 4s, 8s, 16s).

## Last Updated

2026-03-07 — Initial creation. Repository is at its starting state.
