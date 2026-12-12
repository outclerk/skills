# skills

Agent skills shared across outclerk projects. This repo is the single source:
change a skill here, never in a project's copy.

| Skill | What it does |
| --- | --- |
| [communication](skills/communication/SKILL.md) | How to reply, write, and work with the people on a project. |

## Use in a project

```sh
npx skills add outclerk/skills
```

This copies the skills into each agent's folder (`.claude/skills/` for
Claude Code; for several agents, one copy in `.agents/skills/` linked from
each) and records the source in `skills-lock.json`. Commit both.

After a change lands here, pull it into a project:

```sh
npx skills update --source outclerk/skills
```

## Add or change a skill

- One folder per skill: `skills/<name>/SKILL.md`, with longer material in
  `skills/<name>/references/`.
- `name` in the frontmatter matches the folder name.
- No em dash or en dash in any file.
