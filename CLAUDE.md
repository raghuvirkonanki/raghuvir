# CLAUDE.md

This file provides guidance to Claude Code (and other AI assistants) when working in this repository.

---

## Repository Status

**Current state:** This repository is newly initialized and empty. No source files, build configuration, or commit history exist yet.

As the project evolves, update each section below to reflect the actual codebase.

---

## Project Overview

> TODO: Describe what this project does, its purpose, and its intended audience.

- **Name:** raghuvir
- **Owner:** raghuvirkonanki
- **Repository:** raghuvirkonanki/raghuvir

---

## Repository Structure

> TODO: Fill in once files are added. Example structure:

```
raghuvir/
├── CLAUDE.md          # This file — AI assistant guidance
├── README.md          # Project documentation (to be created)
└── ...                # Source files, config, tests, etc.
```

---

## Development Workflow

### Branch Convention

- Development happens on feature branches named `claude/<description>-<id>` for AI-driven changes.
- Direct commits to `main`/`master` are discouraged; use pull requests.

### Getting Started

> TODO: Add setup instructions once the project is initialized. Typical steps:

```bash
# Clone the repository
git clone <repo-url>
cd raghuvir

# Install dependencies (fill in the actual command)
# e.g., npm install / pip install -r requirements.txt / cargo build

# Run tests
# e.g., npm test / pytest / cargo test
```

### Making Changes

1. Create or switch to a feature branch.
2. Make changes with small, focused commits.
3. Run tests before committing.
4. Push and open a pull request.

---

## Code Conventions

> TODO: Document conventions once source code exists. Common areas to cover:

- **Language & version:** (e.g., Python 3.11+, Node.js 20+, Rust stable)
- **Formatting:** (e.g., Prettier, Black, rustfmt — run automatically or via `make fmt`)
- **Linting:** (e.g., ESLint, Ruff, Clippy)
- **Naming:** (e.g., snake_case for Python, camelCase for JS)
- **Imports:** (e.g., absolute vs relative, ordering rules)
- **Comments:** Write comments for non-obvious logic; avoid redundant ones.

---

## Testing

> TODO: Describe the test setup once it exists.

- **Framework:** (e.g., Jest, pytest, cargo test)
- **Run all tests:** `<command>`
- **Run a single test:** `<command>`
- **Coverage:** `<command>`

All tests must pass before merging. Do not mark tasks complete if tests are failing.

---

## Build & Deployment

> TODO: Describe build and deployment steps once configured.

- **Build:** `<command>`
- **CI/CD:** (e.g., GitHub Actions — see `.github/workflows/`)
- **Deploy:** (e.g., manual, automated on merge to main)

---

## Key Decisions & Constraints

> TODO: Record architectural decisions and important constraints here as they are made.

- This section helps AI assistants avoid re-litigating past decisions.
- Example: "We use X library instead of Y because of Z."

---

## AI Assistant Guidelines

When working in this repository, please follow these rules:

1. **Read before editing.** Always read a file before modifying it.
2. **No speculation.** Do not invent file paths, APIs, or conventions that don't exist yet.
3. **Minimal changes.** Only change what is necessary to accomplish the task.
4. **No unsolicited improvements.** Do not refactor, add comments, or clean up code beyond the scope of the request.
5. **No new files unless necessary.** Prefer editing existing files over creating new ones.
6. **Security first.** Never introduce command injection, XSS, SQL injection, or other OWASP vulnerabilities.
7. **Branch discipline.** All changes go to the designated feature branch; never force-push without explicit permission.
8. **Update this file.** When the project structure, conventions, or workflow change materially, update the relevant sections in CLAUDE.md.
