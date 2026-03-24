# CLAUDE.md — AI Assistant Guide for `dasein1/finance`

This file provides context and conventions for AI assistants (e.g. Claude Code)
working in this repository.

---

## Repository Overview

**Repository:** `dasein1/finance`
**Purpose:** Finance-related application/tooling (details to be filled in as the project develops).
**Status:** Initial setup — no source code has been committed yet.

---

## Branch Conventions

| Branch pattern | Purpose |
|---|---|
| `main` | Production-ready code |
| `claude/<description>` | AI-assisted feature/task branches |
| `feature/<description>` | Human-driven feature branches |
| `fix/<description>` | Bug-fix branches |

Always develop on the branch specified in your task. Never push directly to
`main` without an explicit instruction.

---

## Development Workflow

1. **Branch** — create or switch to the appropriate feature branch.
2. **Implement** — make the smallest correct change to satisfy the task.
3. **Commit** — use clear, descriptive commit messages (imperative mood, ≤72 chars subject).
4. **Push** — `git push -u origin <branch-name>`.
5. **Pull Request** — open a PR against `main` with a summary and test plan.

### Commit message format

```
<type>: <short summary>

<optional body explaining why, not what>
```

Types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`.

---

## Code Conventions

> This section will be populated once source files are added to the repository.
> Update it with language, framework, linting, and formatting rules as they are
> established.

Placeholder checklist:
- [ ] Language(s) and runtime versions
- [ ] Package manager and lockfile policy
- [ ] Linter / formatter configuration
- [ ] Test framework and how to run tests
- [ ] Environment variable / secrets management
- [ ] Database migrations (if applicable)

---

## Project Structure

> To be documented once the directory layout is established.

```
finance/
├── CLAUDE.md        ← this file
└── ...              ← source code (TBD)
```

---

## Running the Project

> Add setup, build, and run instructions here once they are known.

```bash
# Example placeholders — replace with real commands
# Install dependencies
# <command>

# Run tests
# <command>

# Start the application
# <command>
```

---

## Key Conventions for AI Assistants

1. **Read before editing.** Always read a file before modifying it.
2. **Minimal changes.** Only change what is required by the task — avoid
   refactoring unrelated code, adding comments, or introducing new abstractions
   unless explicitly asked.
3. **No secrets.** Never commit `.env` files, credentials, or API keys.
4. **No force-push to main.** Destructive git operations require explicit user
   confirmation.
5. **Update this file.** When new patterns, frameworks, or conventions are
   introduced, update the relevant section of CLAUDE.md in the same PR.
6. **Test before pushing.** Run the project's test suite (once defined) and
   ensure it passes before opening a PR.

---

*Last updated: 2026-03-24*
