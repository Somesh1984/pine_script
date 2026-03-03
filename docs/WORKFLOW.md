# WORKFLOW.md
# Safe Workflow (No Mess)

## Branching
- `git checkout -b codex/<short-task-name>`
- Agent sirf isi branch me changes kare.

## Step Loop
1) Plan (3-7 bullets)
2) Implement small change
3) `git diff` review
4) Run tests/lint
5) Next step

## Commit Policy
- Meaningful commits:
  - `feat: ...`
  - `fix: ...`
  - `chore: ...`
- Commit after tests green.