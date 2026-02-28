# CLAUDE.md

This file provides guidance to AI assistants (Claude and others) working with this repository.

## Repository Status

This repository is currently **empty** — it has been initialized with Git but contains no source code, configuration, or documentation yet.

- **Remote:** `http://local_proxy@127.0.0.1:23796/git/kalas-jpg/Martin`
- **Active branch:** `claude/add-claude-documentation-wtnEC`
- **Git signing:** SSH-based commit signing is enabled and required

## Git Workflow

### Branch Naming

- Feature/AI branches must follow the pattern: `claude/<description>-<sessionId>`
- Never push directly to `main` or `master` without explicit permission

### Committing

```bash
# Stage specific files (avoid git add -A to prevent committing secrets)
git add <file>

# Commit with a descriptive message
git commit -m "feat: describe the change clearly"

# Push with upstream tracking
git push -u origin <branch-name>
```

### Push Rules

- Always use `git push -u origin <branch-name>`
- Branch name must start with `claude/` — pushes to other patterns may fail with HTTP 403
- On network failure, retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s)

## Development Setup

> This section should be updated once the project stack is decided.

Planned steps will likely include:
1. Initialize project (e.g., `npm init`, `cargo init`, `python -m venv`, etc.)
2. Install dependencies
3. Configure linting and formatting
4. Set up tests

## Project Structure

> To be defined as the project grows. Update this section when files are added.

```
Martin/
├── CLAUDE.md          # This file
└── (source files TBD)
```

## Conventions

> These will be established once the project type and language are chosen.
> Update this section with:
> - Language/framework versions
> - Naming conventions (snake_case, camelCase, PascalCase, etc.)
> - File/folder organization patterns
> - Import ordering rules
> - Error handling patterns

## Testing

> To be documented once a test framework is selected.

Typical expectations:
- All new features should have accompanying tests
- Tests must pass before merging
- Run tests before committing

## AI Assistant Guidelines

When working in this repository, AI assistants should:

1. **Read before editing** — Always read a file before modifying it
2. **Minimal changes** — Only change what is directly requested or clearly necessary
3. **No unnecessary files** — Don't create files unless they are required
4. **No over-engineering** — Avoid adding abstractions, helpers, or error handling for hypothetical scenarios
5. **Security** — Never commit secrets, credentials, or `.env` files
6. **Confirm before destructive actions** — Always confirm before force-pushing, resetting, or deleting branches
7. **Update this file** — Keep CLAUDE.md current as the project evolves

## Updating This File

As the project grows, update the relevant sections:
- Add the tech stack and framework once chosen
- Document build commands, test commands, and lint commands
- Add conventions specific to the language/framework used
- Document any non-obvious architectural decisions
