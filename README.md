# agent-skills

Storage for agent skills I use and want to reinstall quickly. Each skill lives in `skills/<category>/<name>/` with a `SKILL.md`; copied skills also carry `SOURCE.md` (upstream link) and the upstream license.

## Skills

| Category | Skill | Source |
| --- | --- | --- |
| design | [baseline-ui](skills/design/baseline-ui) | [ibelick/skills](https://github.com/ibelick/skills) |
| design | [create-design-md](skills/design/create-design-md) | [ibelick/skills](https://github.com/ibelick/skills) |
| design | [extract-taste](skills/design/extract-taste) | [ibelick/skills](https://github.com/ibelick/skills) |
| design | [improve-ui](skills/design/improve-ui) | [ibelick/skills](https://github.com/ibelick/skills) |
| agents | [prune-agent-instructions](skills/agents/prune-agent-instructions) | [@poteto on X](https://x.com/poteto/status/2128595523787431957) |
| agents | [reinvent-sdlc](skills/agents/reinvent-sdlc) | [@ericzakariasson on X](https://x.com/ericzakariasson/status/2132605256504955043) |
| agents | [harness-token-efficiency](skills/agents/harness-token-efficiency) | [@ericzakariasson on X](https://x.com/ericzakariasson/status/2102853511637774551) |
| agents | [distill-standing-rules](skills/agents/distill-standing-rules) | [@kunchenguid on X](https://x.com/kunchenguid/status/2133636717689339941) |
| engineering | [find-10x-speedup](skills/engineering/find-10x-speedup) | [@davidsenra on X](https://x.com/davidsenra/status/2132138745126363163) (Tobi Lütke) |
| engineering | [determinism-techniques](skills/engineering/determinism-techniques) | [@poteto on X](https://x.com/poteto/status/2130046873268334977) |

## Install

Uses the [`skills` CLI](https://github.com/vercel-labs/skills), which links skills into Claude Code, Codex, Cursor and other agents. It finds skills in nested category folders.

```bash
npx skills add DimaPhil/agent-skills --list            # show available skills
npx skills add DimaPhil/agent-skills -g -s <name>      # install one skill globally
npx skills add DimaPhil/agent-skills -g --all          # install every skill for every agent
npx skills update -g                                   # pull newer versions
```

## Add a skill

Put it in `skills/<category>/<name>/SKILL.md` with `name` and `description` frontmatter, and add a row to the table above. For a copied skill, add `SOURCE.md` with the upstream link and keep its license file.
