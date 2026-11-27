# Handoff: agent-skills

Conventions are in `AGENTS.md` at the root.

## State
- `sync-harness-setup` changes (scripts run in place, auto-gitignore) are ready to commit. Only lightly tested.

## Decisions
- Scripts run from the skill folder, never copied into downstream repos.
- `cheap-orchestration` governs subagents only. The user picks the provider at session start and task boundaries.

## Open questions
- Does `check-agent-harness.sh` fail on bridges that are not gitignored?
- Is the new `.gitignore` line right for nested bases such as `src/`?
- How to load `cheap-orchestration` at session start: `AGENTS.md` line, SessionStart hook, or `CLAUDE.md` import.

## Suggested skills
- `handoff` to refresh this file.
