# CLAUDE.md

This file provides guidance to AI assistants (Claude and others) working with this repository.

---

## Repository Status

This repository is currently in its **initial setup state**. No source code, configuration, or project files have been added yet. This CLAUDE.md serves as a foundation to be expanded as the project evolves.

---

## Git Workflow

### Branch Naming

- AI-generated branches must follow the pattern: `claude/<task-slug>-<session-id>`
- Never push directly to `main` or `master` without explicit permission
- Always create a feature branch for any change

### Standard Git Operations

```bash
# Create and switch to a new branch
git checkout -b claude/<task-slug>-<session-id>

# Push branch upstream
git push -u origin <branch-name>

# Fetch a specific branch (preferred over full fetch)
git fetch origin <branch-name>
```

### Commit Messages

Write clear, imperative commit messages:

```
Add user authentication module
Fix null pointer in payment processor
Update README with setup instructions
```

- First line: short summary (50 chars or less), imperative mood
- Leave a blank line, then add details if needed
- Reference issue/PR numbers where applicable

### Push Policy

- Only push to the branch you are working on
- If a push fails due to a network error, retry up to 4 times with exponential backoff: 2s, 4s, 8s, 16s
- Never force-push without explicit user approval

---

## Development Setup

> This section should be updated once the project stack is established.

When a technology stack is chosen, document here:
- How to install dependencies
- How to run the project locally
- Required environment variables (with an `.env.example` reference)
- Any required external services or tools

---

## Project Structure

> To be filled in once source files are added.

Document the purpose of each top-level directory and key files as they are created.

---

## Testing

> To be filled in once a test framework is chosen.

Document here:
- How to run the full test suite
- How to run a single test file
- Coverage requirements or targets
- Where test files live relative to source files

---

## Code Style and Conventions

> To be updated once a language/framework is selected.

General principles to follow in the meantime:

- Prefer clarity over cleverness
- Keep functions small and focused on a single responsibility
- Avoid premature abstraction — three similar lines of code is better than a premature helper
- Only add comments where logic is non-obvious; let code be self-documenting otherwise
- Do not add error handling for scenarios that cannot occur
- Validate only at system boundaries (user input, external APIs)

---

## AI Assistant Guidelines

### What to Do

- Read files before editing them; understand existing code before making changes
- Make the minimum change necessary to accomplish the task
- Keep solutions simple and focused — do not add unrequested features or refactors
- Use the established patterns already present in the codebase
- Mark tasks in-progress before starting, and completed immediately after finishing

### What to Avoid

- Do not create new files unless strictly necessary
- Do not add docstrings, comments, or type annotations to code you did not change
- Do not introduce backwards-compatibility shims for code you are removing
- Do not add feature flags or extra configurability for simple changes
- Do not over-engineer — match complexity to the task at hand
- Do not push to any branch other than the one designated for your session

### Security

- Never introduce command injection, XSS, SQL injection, or other OWASP Top 10 vulnerabilities
- Never commit secrets, credentials, or `.env` files with real values
- Validate all input at system boundaries; trust internal framework guarantees

---

## Updating This File

As the project grows, keep this file current:

- Add stack-specific setup instructions when dependencies are chosen
- Document the directory structure once source files are created
- Add test commands once a test framework is in place
- Record any non-obvious architectural decisions or constraints
