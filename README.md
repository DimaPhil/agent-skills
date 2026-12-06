# agent-skills

Storage for agent skills I use and want to reinstall quickly. Each skill is a folder `skills/<name>/` with a `SKILL.md`.

## Install

Uses the [`skills` CLI](https://github.com/vercel-labs/skills), which links skills into Claude Code, Codex, Cursor and other agents.

```bash
npx skills add DimaPhil/agent-skills --list            # show available skills
npx skills add DimaPhil/agent-skills -g -s <name>      # install one skill globally
npx skills add DimaPhil/agent-skills -g --all          # install every skill for every agent
npx skills update -g                                   # pull newer versions
```

## Add a skill

Put it in `skills/<name>/SKILL.md` with `name` and `description` frontmatter. For a skill copied from another repository, keep its license file and note the source in the folder.
