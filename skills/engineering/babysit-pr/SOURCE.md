# Source

Merged from three PR-babysitting tools on 2026-12-19:

- [`babysit-pr`](https://github.com/t3dotgg/tstack/tree/b4260d887cf22bd26617cdf86847138577d46414/skills/babysit-pr) from [t3dotgg/tstack](https://github.com/t3dotgg/tstack), MIT license (see `LICENSE`): `scripts/pr-wait` is copied from it, and the waiting, review-comment and base-branch rules are adapted from its `SKILL.md`. Latest upstream: https://github.com/t3dotgg/tstack/tree/main/skills/babysit-pr
- Two private, internal tools: a team plugin's babysit-pr skill (the upfront interview, the round loop, the handle/park/never lists and the stop conditions) and a team watch-pr script (current-head-only verdicts, superseded cancellations, failed-log snippets, timeout means pending). Only ideas were taken; no text or code was copied from them.

Local change to `scripts/pr-wait`: a cancelled check with a same-name sibling on the head is treated as superseded instead of failed.
