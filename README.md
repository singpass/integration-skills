# integration-skills

This archive contains the `integration-skills` agent skill package: one folder per skill under `build/`. This README sits beside those folders on purpose: do not copy it into the skills directory, because agents read every file there as instructions.

## Install

Pick the skills directory for your harness from the table, then unzip to a scratch directory and copy only the skill folders into it.

| Harness | User-wide | Single project |
| --- | --- | --- |
| Claude Code | `~/.claude/skills` | `.claude/skills` |
| Kiro | `~/.kiro/skills` | `.kiro/skills` |
| Codex, Cursor, Copilot and other harnesses reading the shared `.agents` convention | `~/.agents/skills` | `.agents/skills` |

```bash
SKILLS_DIR=~/.claude/skills   # replace with a directory from the table
SCRATCH=$(mktemp -d)
unzip integration-skills.zip -d "$SCRATCH"
mkdir -p "$SKILLS_DIR"
for skill in "$SCRATCH"/build/*/; do cp -R "${skill%/}" "$SKILLS_DIR/"; done
```

Skills must sit exactly one level below the skills directory: `<skills-dir>/<skill>/SKILL.md`. Kiro does not follow symlinks, so copy the folders rather than linking them.

## Let your agent install it

Point your coding harness at this README and ask:

> Read README.md in this folder and install every skill folder under `build/` for me in `<harness>`, user-wide or for this project.

## Verify

Start a new session in your harness and check that the skills in `build/` appear in its skill list.
