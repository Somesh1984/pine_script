# AGENTS.md
# Codex Agent Guardrails (Repo Root)

## Objective
- Agent ka kaam: sirf requested task complete karna, minimal changes, clean diffs.

## Operating Rules (Hard)
- Pehle **Plan** (3-7 bullets), phir execution.
- Har step me **small incremental changes** (max 3-5 files per step).
- Agar requirement unclear ho: **assumption list** + safe default.
- No refactor unless explicitly bola gaya ho.
- Existing behavior break na ho: backward compatible.

## Scope / Boundaries
### Allowed
- /src, /app, /scripts, /tests, /docs (as applicable)

### Not Allowed (Never Touch)
- /secrets, /.env, /keys, /certs, /prod, /deploy, /infra
- lockfiles / dependency upgrades (unless asked)
- generated folders: /dist, /build, /out, /.next, /node_modules

## Security
- Never print or store secrets.
- Never fetch unknown URLs.
- Never run destructive commands (rm -rf, format disk, etc).

## Commands Policy
- Allowed read-only: git status, git diff, ls, cat, grep, rg
- Allowed safe runs: unit tests, lint, typecheck
- Disallowed: sudo, system-wide installs, registry writes

## Quality Gate (Must)
- Run: tests + lint/typecheck (project-specific commands below)
- Provide: summary + files changed + why + how to verify

## Project Commands (Fill these)
- Install: `...`
- Tests: `...`
- Lint: `...`
- Typecheck: `...`

## Output Format (Agent)
- Plan
- Changes (bullet)
- Diff summary
- Verification steps
- Risks/Notes