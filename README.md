# Nexus CRM

A sales copilot for one-person businesses. Product scope is in `PRD.md` and `FEATURES.md`; development rules for AI agents are in `CLAUDE.md`.

## Agent skills

Skills are committed in `.agents/skills/` and pinned in `skills-lock.json`. Claude Code loads them from `.claude/skills/`, which is git-ignored. After cloning, recreate the links (works in PowerShell):

```
npx skills update -p -y
```

This also updates each skill to its latest version; review the diff in `.agents/` before committing it.
