---
name: distill-standing-rules
description: Review the choices the user made in recent agent sessions (default the past 7 days), find consistent patterns, and propose high-precision deterministic rules or standing directions so agents stop asking for the same decisions. Built to run weekly. Use only when explicitly invoked or from a scheduled run.
disable-model-invocation: true
---

# Distill standing rules from my choices

A choice is a decision the user made: an answer to an agent's question, an approved or denied permission, plan or tool call, a correction or redirect ("no, do X instead"), an edit to agent output, a review comment, an approval, merge or close.

## Step 1: interview for inputs

Check what exists first, so each question offers a recommended answer. Ask all of them in one round, through the runtime's question tool when it has one, with the recommended option first and marked as recommended. In an unattended run, use the recommended values. Either way, state the inputs used at the top of the report.

- **Window.** Recommend the past 7 days, or the time since the previous report if one is found where this skill last wrote.
- **Sources.** Recommend every source below that has activity in the window, and offer to narrow to one project:
  - Claude Code transcripts: `~/.claude/projects/<project>/*.jsonl`
  - Codex sessions: `~/.codex/sessions/`
  - GitHub reviews and comments: `gh search prs --reviewed-by=@me --updated=">YYYY-MM-DD"` and `--commenter=@me`
  - Any task tracker, decision log or board the user names.
- **Output.** Recommend "report only; I approve each rule". Alternative: "apply the rules I approve to their homes".

Inspect a source's format before parsing it at scale; transcript schemas differ between tools and versions.

## Step 2: run the prompt

Replace "past 7 days" with the chosen window:

> analyze choices i've made in the past 7 days, identify consistent patterns/principles that emerge, and propose deterministic rules or standing directions so i don't need to repeat the same choices moving forward. optimize for precision so every skip would be of high confidence

## Report

For each proposed rule give: the rule, its home, the supporting choices (count, dates and a one-line paraphrase of each), any counterexamples, and confidence. Drop a pattern that has a counterexample unless the rule can be scoped to exclude it.

- Prefer deterministic homes (a permission allow or deny rule, a hook, a lint or CI check, a script) over prose; use instruction files (`CLAUDE.md`, `AGENTS.md`) or memory only for judgment a check cannot make.
- Read the existing rules first, and propose an edit rather than a duplicate or a contradiction.
- Paraphrase; never quote secrets, credentials or other people's private messages from transcripts.
