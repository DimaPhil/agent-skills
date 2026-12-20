---
name: council
description: Run three flagship models from different providers (default Claude Fable 5.2, GPT 6.3 Astra, Gemini 4 Neon) as a council to plan work from issues, review a change until every member is satisfied, or plan, implement and review a batch of issues end to end. Use only when explicitly invoked.
argument-hint: "[plan | review [N] | deliver] [issues, PRs or goal] [models] [notes]"
disable-model-invocation: true
---

# Council

A council is three read-only members, one flagship model from each of three providers, at high effort, given the same brief in parallel. Default members: Claude Fable 5.2, GPT 6.3 Astra and Gemini 4 Neon; use the models the user names instead. If a named model is unavailable, say so and do not substitute one.

Pick the mode from the request:

- **plan**: each member writes a complete implementation plan; you consolidate them into one.
- **review [N]**: members score a change out of 10; fix and rerun until each scores at least N, or, without N, until no member has a confirmed finding of medium severity or higher.
- **deliver**: plan, then implementation subagents open PRs, then a review council on each PR, then a final report.

## Launching members

Send every member the same brief in one turn and run them in parallel. Members change nothing in the repository and post nothing anywhere, even when their runtime would let them; the only file a member writes is its own result, in a temporary folder outside the repository, or it returns the result in its reply and you save it. If a member cannot run, continue with the other two and say so; with fewer than two, stop and ask. Verify each member's output as it arrives, but act only once all three have reported.

**In T3 Code**, every member is a child agent: call `orchestrator_capabilities` once and take each provider instance, model id and effort option from it (`claudeAgent` with `claude-fable-5-2`, option `effort`; `codex` with `gpt-6.3-astra`, option `reasoningEffort`; `antigravity` with `gemini-4-neon`, option `thought_level`). Start each with `delegate_task` (`role: "review"`, `mode: "async"`, `isolation: "shared"`). Do not poll a running member; each completion wakes the thread.

**Elsewhere**, create `OUT=$(mktemp -d)` outside the repository and run each member in the background with its output there:

- Fable 5.2: a read-only subagent with a model override, or `claude -p --model claude-fable-5-2 --effort high --permission-mode plan "<brief>" < /dev/null > "$OUT/fable.md"`.
- Astra 6.3: `codex exec --sandbox read-only -m gpt-6.3-astra -c model_reasoning_effort=high -o "$OUT/astra.md" "<brief>" < /dev/null > "$OUT/astra.log" 2>&1`. Without `< /dev/null` it can wait on stdin forever. Expect about 5 minutes.
- Gemini 4 Neon: `gemini --skip-trust -m gemini-4-neon --approval-mode plan -p "<brief>" < /dev/null > "$OUT/neon.md"`. Without `--skip-trust`, a folder Gemini does not trust silently drops `plan` (read-only) mode and the headless run refuses to start. The CLI has no effort flag.

Skip a member whose CLI is missing or signed out, and say so. To settle a disagreement, send the member a follow-up in the same session (a message to the child agent or subagent; `codex exec resume`; a new run quoting its earlier answer).

## Plan

Brief: the goal; every issue to cover, read in full with comments (`gh issue view <n> --comments`), plus the parent issue or milestone for context; the repository's instruction files. Ask for a complete implementation plan that loses no detail from the issues: each requirement mapped to concrete changes (files, functions, data and migrations), tests and evidence, risks, open questions, order and dependencies, and how to split the work into PRs, including which form a stack.

Consolidate into one plan:

- Take the union of all three, and trace every requirement in every issue to a plan step. A requirement with no step is a gap to fill, not to drop.
- Where members disagree, send each the specific point and the others' positions until they agree. If they still do not, decide, and record the reason in the plan.
- Ask the user only about decisions that are theirs (public API, stored data, architecture, scope). Everything else, settle and state in one line.

Plan mode ends by presenting the consolidated plan and its coverage table; it changes no code.

## Review

On the user's own branch or PR, invoking review authorizes commits and pushes to it, and nothing else on GitHub; on anyone else's, report findings and change nothing. Before the first round, verify unresolved PR comments and known issues and fix the valid ones in code (do not reply on GitHub unless the user asked), skip those in code this change removes anyway, run the repository's checks, and commit, so members see every change.

Pin the revision: `SHA=$(git rev-parse HEAD)` and `BASE=$(git merge-base origin/<base> HEAD)`, where `<base>` is the PR's base or, without a PR, the branch this work will merge into. The checkout may move while members run, so they read files only with `git show $SHA:<path>` and diff only with `git diff $BASE $SHA`.

Brief: the goal and the plan it implements, if any; `SHA` and `BASE`; the repository's quality guide and the instruction files on the changed paths. Focus, in order:

1. The change satisfies the plan, or the goal when there is none.
2. Correctness, regressions, and coverage of cases, including edge and failure cases.
3. Code quality: OOP where the codebase uses it, SOLID, DRY, KISS, YAGNI, no duplication or redundancy, design principles and patterns applied where they fit, low cyclomatic complexity.

Flag low-value or redundant tests. Do not deduct for missing permanent tests on narrow fixes or UI polish that other evidence shows working, such as a reproduction, a recorded run or screenshots. Return a score out of 10 and findings as `file:line` at `SHA`, each with a failure scenario and severity.

Rounds: verify every finding against `SHA`; fix confirmed ones and list rejected ones with a one-line reason; commit, push if a PR exists, and start a fresh round on the new head until each member reaches the target. Fight scope creep: never add tests or helpers only to chase a nit or a higher score, and if review changes start to grow the PR meaningfully, stop and check with the user. After three rounds, stop and report what is still open; in deliver mode this stops only that PR's review.

## Deliver

Invoking deliver authorizes branches, commits and pushes for this work and opening its PRs as drafts (ready only if the user asked).

1. **Plan** with the plan mode above and save the consolidated plan outside the repository, where every later agent can read it. Continue without pausing unless the plan has open decisions for the user.
2. **Implement** with subagents, default GPT 6.3 Astra, one per PR or per stack, each in its own worktree. The plan assigns each implementer the files and areas it owns; work that would touch another implementer's area goes into the same stack instead.
   - In T3 Code, start each as a child agent with write access, taking its options from `orchestrator_capabilities`.
   - Elsewhere, run `codex exec --sandbox workspace-write -m gpt-6.3-astra -c model_reasoning_effort=high -C <worktree> "<brief>" < /dev/null`. That sandbox lets it edit the worktree but not commit, because a worktree's index lives outside it, so the implementer only edits; you commit, push and open its PR. Never widen the sandbox to `danger-full-access` to get around this.
   - Each implementer's brief: its section of the plan, its base branch and whether it stacks (the [`gh stack`](https://github.com/github/gh-stack) extension: `gh stack init`, `gh stack add`, `gh stack submit`, and `gh stack sync` after the base moves), the repository's instruction files, and the user's notes, such as another PR about to land.
3. **Review**: each PR gets the review mode when its implementation is done, and all feedback is processed before moving on. Whoever opened the PR runs its review and is the only one who pushes to it; a subagent that cannot start subagents runs members through the CLIs above.
4. **CI**: wait for each PR's verdict with the runtime's PR watcher. Whoever pushes to the PR fixes failures the change caused, reruns a suspected flake once and says which it was.
5. **Approve**: you, not the implementers, approve each PR once, only after its review reached the target and its CI is green, only if the user asked, and only with the approver account the user named; never with the author's account.
6. **Report**: per issue, the PR, its place in a stack, check status, the council scores, and what is unverified.

Implementers that can commit open and update their own PRs; nobody merges, marks a PR ready or deploys unless the user asked.

## Reporting

Report every round's results in your reply to the user, not on GitHub:

```markdown
## Council review

Rounds: 2

| Member | Round 1 | Round 2 |
| --- | --- | --- |
| Claude Fable 5.2 | 7/10 | 9/10 |
| GPT 6.3 Astra | 8/10 | 10/10 |
| Gemini 4 Neon | 7/10 | 9/10 |
```

Write `no score` when a member omits one; never invent a score. Put the table in a PR description only when the user asks and the repository's PR conventions allow it; never post it as a comment. Name the models that actually ran.

## Example request

> https://github.com/owner/repo/issues/100 is the root milestone. Tackle these Phase 3 issues, create PRs for them, and approve the PRs with my approver account: #101, #102, #103, #104.
>
> Analyze them as a council (Fable 5.2, Astra 6.3, Gemini 4 Neon). Each member builds an implementation plan with every detail, losing none. Then consolidate the three plans into one; send follow-ups to members if they need to agree on something.
>
> Once there is a plan, spawn Astra 6.3 subagents to implement everything and open PRs, stacked with `gh stack` or not, as the plan says. Each implementer, when done, runs a council review (Fable 5.2, Gemini 4 Neon, Astra 6.3) and processes all feedback. Reviews focus on satisfying the plan; on code quality (OOP, SOLID, DRY, KISS, YAGNI, no duplication or redundancy, design principles and patterns, low cyclomatic complexity); and on correctness, regressions and coverage of cases.
>
> When everything is done and tested, report the work. FYI: PR #99 will merge through the merge queue soon; it should not conflict with your pushes.
