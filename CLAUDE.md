# CLAUDE.md

This file provides guidance for AI assistants (Claude Code and others) working in this repository.

---

## Repository Overview

**Project:** ai-claudecode
**Owner:** duncanmcmillan
**Status:** Early-stage / skeleton — only a README exists so far.

This repository is intended to host code related to AI and Claude Code workflows. As the codebase grows, this file should be updated to reflect new structure, tooling, and conventions.

---

## Repository Structure

```
ai-claudecode/
└── README.md      # Project title only — content to be added
```

No source code, configuration files, package manifests, or tooling have been added yet. All decisions about language, framework, and structure remain open.

---

## Git Workflow

### Branch Conventions

- **`master`** — stable, production-ready code. Never commit directly to `master` for feature work.
- **`claude/<slug>-<session-id>`** — AI-generated feature branches. The session ID suffix (e.g. `mlt720mnxpu470a5-YXZZQ`) ties the branch to a specific AI session.

### Making Changes

1. Always develop on a feature branch, never directly on `master`.
2. Use descriptive, imperative commit messages (e.g. `Add user authentication module`, not `stuff`).
3. Keep commits focused — one logical change per commit.
4. Push with tracking: `git push -u origin <branch-name>`.

### Branch Naming for AI Sessions

AI-created branches follow the pattern:

```
claude/<topic>-<session-id>
```

Example: `claude/claude-md-mlt720mnxpu470a5-YXZZQ`

The session ID is appended automatically; do not change it when pushing.

---

## Development Conventions (Defaults Until Overridden)

Since no language or framework has been chosen yet, follow these defaults when adding the first code:

### General

- Prefer simplicity over cleverness. Write the minimum code required.
- Do not add comments for self-evident logic.
- Delete dead code — do not comment it out or rename it with `_unused`.
- Do not add backwards-compatibility shims unless explicitly required.

### Files and Directories

- Keep source code under `src/` (or language-conventional equivalent).
- Keep tests alongside source or under `tests/` — decide once and stay consistent.
- Do not create documentation files (`.md`) beyond those explicitly requested.

### Dependency Management

- Pin dependency versions in lockfiles; commit lockfiles.
- Do not add a dependency for something trivially implementable inline.

### Security

- Never commit secrets, credentials, API keys, or `.env` files.
- Validate all external input at system boundaries.
- Do not introduce SQL injection, XSS, command injection, or other OWASP Top-10 vulnerabilities.

---

## Working with AI Assistants

### Before Making Changes

- Read the relevant file(s) before editing — never modify code you haven't reviewed.
- Use `TodoWrite` to plan multi-step tasks and track progress.

### Commit Messages

Write commit messages in the imperative mood with a short subject line (≤72 chars):

```
Add initial project scaffold

- Set up directory structure
- Add package.json with core dependencies
```

### What Not to Do

- Do not over-engineer. Do not add features beyond what is asked.
- Do not add error handling for scenarios that cannot occur.
- Do not create helper utilities for one-off operations.
- Do not add docstrings or type annotations to code you did not write or change.

---

## Updating This File

Update `CLAUDE.md` whenever:

- A language, framework, or runtime is chosen.
- Build, test, or lint tooling is added.
- New directory conventions are established.
- Non-obvious workflows or gotchas are discovered.

Keep this file accurate. An outdated `CLAUDE.md` is worse than none.
