# CLAUDE.md — Digidoppel

This file provides guidance for AI assistants (Claude and others) working in this repository. Update this file as the project evolves.

---

## Repository Overview

**Project:** Digidoppel
**Status:** Early stage / bootstrapping
**Remote:** `ankitgupta-cell/Digidoppel`

> This repository was initialized but contains no source code yet. Once the project is seeded, update this file with accurate descriptions of the tech stack, structure, and workflows.

---

## Codebase Structure

Document the directory layout here once source files exist. Example template:

```
Digidoppel/
├── CLAUDE.md          # This file
├── README.md          # Project overview for humans
├── .github/
│   └── workflows/     # CI/CD pipeline definitions
├── src/               # Application source code
├── tests/             # Test suites
├── docs/              # Additional documentation
└── scripts/           # Build and utility scripts
```

---

## Tech Stack

Document the languages, frameworks, and key libraries once the project is initialized. For each dependency, explain *why* it was chosen.

| Layer | Technology | Notes |
|-------|-----------|-------|
| Language | TBD | |
| Framework | TBD | |
| Database | TBD | |
| Testing | TBD | |
| Linting | TBD | |

---

## Development Setup

### Prerequisites

List all tools that must be installed before development (e.g., Node.js version, Python version, Docker, etc.).

### Initial Setup

```bash
# Clone the repository
git clone <repo-url>
cd Digidoppel

# Install dependencies (update command for the chosen stack)
# npm install        # Node.js
# pip install -e .   # Python
# go mod download    # Go

# Copy environment template
cp .env.example .env
# Edit .env with your local values
```

### Running Locally

```bash
# Start the development server (update for chosen stack)
# npm run dev
# python -m uvicorn main:app --reload
# go run ./cmd/server
```

---

## Development Workflows

### Branching Strategy

- `main` — production-ready code; protected, requires PR review
- `develop` — integration branch for completed features
- `feature/<description>` — feature development branches
- `fix/<description>` — bug fix branches
- `claude/<session-id>` — AI-assisted development branches (this pattern is used by Claude Code)

### Commit Conventions

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <short summary>

Types: feat | fix | docs | style | refactor | perf | test | chore | ci
```

Examples:
```
feat(auth): add JWT refresh token support
fix(api): handle null response from upstream service
docs(readme): update setup instructions
test(user): add unit tests for password validation
```

### Pull Request Process

1. Branch off `develop` (or `main` for hotfixes)
2. Make changes with focused, atomic commits
3. Ensure all tests pass and linting is clean
4. Open a PR with a clear title and description
5. Request review; address feedback before merging
6. Squash-merge or rebase-merge (decide and document team convention here)

---

## Testing

### Running Tests

```bash
# Run the full test suite (update for chosen stack)
# npm test
# pytest
# go test ./...
```

### Test Conventions

- Write tests alongside the code they test (co-locate or mirror directory structure)
- Aim for meaningful coverage of business logic; avoid testing framework internals
- Use descriptive test names: `test_<unit>_<scenario>_<expected_outcome>`
- Mark slow/integration tests so they can be skipped in fast CI runs

### Test Types

| Type | Purpose | Location |
|------|---------|----------|
| Unit | Test individual functions/classes in isolation | `tests/unit/` |
| Integration | Test component interactions | `tests/integration/` |
| E2E | Test full user flows | `tests/e2e/` |

---

## Linting and Formatting

Document the linting and formatting tools once chosen. AI assistants should always run these before committing.

```bash
# Lint (update for chosen stack)
# npm run lint
# ruff check .
# golangci-lint run

# Format (update for chosen stack)
# npm run format
# ruff format .
# gofmt -w .
```

**Rule:** Never commit code that fails lint checks. Configure pre-commit hooks to enforce this automatically.

---

## Environment Variables

Document all environment variables here. Never commit real secrets to the repository.

| Variable | Required | Description | Default |
|----------|----------|-------------|---------|
| `NODE_ENV` | No | Runtime environment | `development` |

Use `.env.example` as a template; `.env` is gitignored.

---

## Key Conventions for AI Assistants

### Reading Code

- Always read existing files before modifying them
- Understand the surrounding context before making changes
- Follow the established patterns in the file you are editing

### Making Changes

- Make the minimal change required to satisfy the request
- Do not refactor, add comments, or clean up unrelated code
- Do not introduce new dependencies without explicit approval
- Preserve existing error handling patterns
- Match the indentation style, naming conventions, and file structure already in use

### Commits

- Commit only the files relevant to the task
- Write clear commit messages using Conventional Commits format
- Never commit `.env`, secrets, or credentials
- Never force-push to `main` or `develop`

### Security

- Never log sensitive data (passwords, tokens, PII)
- Validate all inputs at system boundaries
- Follow OWASP Top 10 guidelines when writing web-facing code
- Use parameterized queries; never interpolate user input into SQL

### What to Avoid

- Do not add features or abstractions beyond what is requested
- Do not create new files unless they are strictly necessary
- Do not guess at undefined requirements; ask for clarification
- Do not amend existing commits unless explicitly instructed

---

## CI/CD

Document the CI/CD pipeline once configured. Typical stages:

1. **Lint** — enforce code style
2. **Test** — run unit and integration tests
3. **Build** — compile or bundle the application
4. **Deploy** — push to staging/production (on merge to `main`)

CI configuration lives in `.github/workflows/`.

---

## Updating This File

This file should be kept current as the project grows. Update it when:

- The tech stack or major dependencies change
- New development workflows are adopted
- Project structure changes significantly
- New conventions are established by the team

The goal is that any AI assistant (or new developer) can read this file and understand how to work effectively in this codebase without needing additional context.
