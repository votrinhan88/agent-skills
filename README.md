# agent-skills

Agent skills for Claude Code and similar tools. Each skill is a folder with a `SKILL.md` and any helper files. Nothing here runs by itself. Copy what you need into your project.

## What's here

Skills are in `src/skills/`, grouped by category:

- **harness/**: setup and bridging between coding agents (`sync-harness-setup`, `codex-first`, `claude-pi-bridge`, `skill-eval`, `cheap-orchestration`).
- **productivity/**: working habits and session handoffs (`grill-me`, `handoff`, `todo-list`, `i-have-adhd`)
- **research/**: paper review and summaries (`academic-paper-reviewer`, `summarize-paper`)
- **writing/**: prose style and checks (`asd-ste100`, `avoid-ai-writing`, `consistency-check`, `explainer-voice`, `strategic-narrative`)

Each skill is curated to be self-contained.
`SKILL.md` says what it does and when to use it.

## Installing a skill

Copy one skill folder, without its category, into the folder your agent reads. Most agents read `.agents/skills/`:

```
cp -r src/skills/writing/<skill-name> <your-repo>/.agents/skills/
```

If your agent reads another folder, copy there instead. Check its docs.
Keep the folder name the same as the skill's `name`.

## Locally installed

Linked into this repo for testing (gitignored): `handoff`, `skill-eval`, `sync-harness-setup`, `grill-me`.

## Contributing

Maintainer instructions, including layout, testing and commit conventions, are in [AGENTS.md](AGENTS.md).
