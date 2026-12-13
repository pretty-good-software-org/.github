---
last_validated: 2026-12-13T00:00:00Z
project_type: github-org-community-health
---

# Agent Instructions: .github

## Overview

Organization-wide community health files and GitHub organization profile for `pretty-good-software-org`. GitHub
automatically inherits supported root community health files (such as `SECURITY.md` and `PULL_REQUEST_TEMPLATE.md`)
into repositories that do not define their own. `CLAUDE.md` is a minimal pointer to this file.

## Routing

- `profile/README.md` — Public GitHub organization profile page
- `PULL_REQUEST_TEMPLATE.md` — Default PR template inherited across org repositories
- `SECURITY.md` — Organization vulnerability disclosure policy
- `.github/workflows/lint.yml` — Validates UTF-8 encoding, LF line endings, trailing newlines, non-empty Markdown, and
  valid YAML
- `.github/workflows/actions-security.yml` — GitHub Actions workflow security checks

## Invariants & Gotchas

- **Org-wide blast radius:** Edits to `SECURITY.md` or `PULL_REQUEST_TEMPLATE.md` affect every repository in
  `pretty-good-software-org` that lacks a local override.
- **Strict file hygiene:** Every tracked file must be valid UTF-8, use LF line endings (no CRLF), end with a trailing
  newline, and every `.md` / `.yml` file must be non-empty (`lint.yml` fails otherwise).
- **Pinned actions:** Pin all GitHub Actions in `.github/workflows/` to full 40-character commit SHAs.

## Git Workflow

Work on a feature branch (never `main`), verify YAML and Markdown hygiene, commit with Conventional Commits, push, and
open a PR.
