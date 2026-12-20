---
name: babysit-pr
description: Drive a GitHub pull request to green unattended - watch CI, review bots and the base branch, fix what is safe, set aside what needs the human, and stop with a full report. Use only when explicitly invoked.
argument-hint: "[pr number or url] [ready] [merge] [extra context, e.g. what to focus on or how to notify me]"
disable-model-invocation: true
---

# Babysit a PR

The goal is a PR the human can pick up without catching up: required checks green on the current head, the review bots the repository relies on have reviewed that head, and every bot comment is fixed, answered or parked. Run without checking in. "Park" means set aside for the human: note it for the final report and keep going on everything else.

## Arguments

All optional. No PR means the PR for the current branch. The standalone words `ready` and `merge` are flags: `ready` opens the PR or marks it ready for review instead of keeping it in draft, and `merge` merges once the goal is met. Those words inside a sentence ("don't merge", "fix the merge conflict") are context, not flags. Everything else is context: priorities, or how to notify the human at the end.

## Before stepping away

Ask everything you need in one round now, while the human is still here, then run without them.

- Find which review bots the repository relies on from the reviews on its last few merged PRs, and confirm them in that round with your finding as the recommended answer.
- If the PR already has human reviewers (requested users or teams, or a submitted review from anyone but the author and bots), warn once that bot replies and pushes will notify them. `gh pr view` hides bots, so use `gh api repos/{owner}/{repo}/pulls/<n>/reviews` and `.../requested_reviewers`.
- If the runtime will stop on permission prompts, say so in one line so the human can allow the needed commands first.
- Get the PR into a reviewable state, doing only what is missing: be on a feature branch, commit with the repository's conventions, push, open the PR as a draft unless `ready` was given, and run the repository's own pre-PR checks once.
- If a review bot only reviews on request and has not been asked, trigger it once. If it reports a rate limit, park it; do not retry.

## Waiting

Use one watcher per PR and never write your own `sleep` or polling loop.

- Prefer the runtime's native PR watcher when it has one (for example T3 Code's `watch_pull_request`). Stop it before handing off or asking a question.
- Otherwise run `scripts/pr-wait` from this skill by its full path, in the background (in Claude Code, under the Monitor tool or as a background shell), from the PR's checkout, always with the PR number, `--repo owner/name` and an explicit `--until`, since the default is `ready`. Pick `--until`: `green` for required checks only (the usual choice); `ready` only when the repository uses Greptile or Macroscope, the two bots it waits for, and no human thread is open, since `ready` also requires every thread resolved; `any-change` to wake on the next event, such as a bot's reply. Exit 0: the condition is met or the PR merged. Exit 1: read the printed line; a failed check, conflict or `BEHIND` starts a round, while a closed PR, unreachable GitHub, or threads that are all parked end the run (see When to stop). Exit 2: bad input, or another watcher already holds this PR; the line names its pid, so stop it if it is your own earlier watcher and restart, otherwise someone else is watching, so stop and report. It prints one line per real event (failed required check, all checks finished, a new comment or review from anyone but the PR author and the `gh` user, a bot finished reviewing, base moved onto this PR's files, `BEHIND` or `DIRTY`), keeps state across restarts, and reports only what arrives after its first run. It reports CodeRabbit but never waits for it, so when CodeRabbit is a bot the repository relies on, confirm its review on the head yourself.
- A wake that needs no action ends silently; never post or print "still waiting". `pr-wait` has no timeout of its own: note when you pushed, and if a required check has not finished about 30 minutes later, stop the watcher and treat it as a blocker. A runtime watcher that times out means pending, not success.
- On GitHub rate limits, check `gh api rate_limit --jq .resources.graphql` and fall back to REST (`gh api repos/{owner}/{repo}/pulls/<n>`, `.../commits/<sha>/check-runs`).

## Each round

1. **Take stock.** Checks and bot verdicts count only on the current head; ignore results for older commits, and never report a verdict for a head that has since moved. Comments and threads count until fixed, answered or parked, however old, including threads GitHub marks outdated. If the goal is met, stop.
2. **Failing checks.** Read the failed logs (`gh run view <run-id> --log-failed`), reproduce locally, and fix when the fix is small and clearly correct. If it looks like a flake or infrastructure, rerun the job once and say which it was. Otherwise park it.
3. **Bot comments.** Verify every finding against the code before changing anything, and read any reviewer configuration the repository ships (such as `.coderabbit.yaml`). Apply small, clearly correct fixes; reply with a reason where the bot is wrong, and do not reopen a point you already answered. After replying, resolve the thread unless the bot resolves its own threads (CodeRabbit does). A bot thread with a human reply in it is a human thread.
4. **Base branch.** `git fetch`; when the PR is `BEHIND` or `DIRTY`, or new base commits touch this PR's files, merge the base branch into the PR branch and resolve conflicts you can resolve safely. Park the rest, and park the update entirely if the repository requires linear history. If another PR made this one obsolete, stop and report it.
5. **Tidy, verify, push once.** Strip dead code and needless comments from the round's fixes, run the repository's checks once, batch the round into one commit and push.
6. **Print a short status:** what this round fixed, what is parked, where checks stand. Then wait again.

Keep the PR small: prove each fix, keep a permanent test only if it meets the repository's testing bar, and prefer deleting or narrowing code. A fix that would grow the PR meaningfully gets parked, not made.

## Handle, park, never

Handle: a CI failure with a small, clearly correct fix; a bot comment you agree with and can fix in a contained edit; a reasoned reply where a bot is wrong; commits, pushes, base merges and the single bot trigger.

Park: sweeping or ambiguous changes, out-of-scope work, a fix you are not confident in, a bot disagreement you cannot call, a sense that the whole approach is wrong, any human comment or review, suggestions to open follow-up issues or post outside this PR, and a rate-limited or lost bot review.

Never: approve, close, or merge unless `merge` was given; reply to or resolve a human's thread; post a top-level PR comment other than the single bot trigger; rebase the branch, force-push or otherwise rewrite pushed history (choosing `--rebase` as the merge method is fine); mark the PR ready unless `ready` was given; re-trigger a bot after its review or retry a rate-limited trigger.

## When to stop

- The goal is met. With `merge`, merge only when nothing is parked and no thread is unresolved; otherwise stop without merging and report why. Before merging, `git fetch` and confirm the head, required checks, requested reviews and unresolved threads are still clean, merge without bypassing branch protection, and confirm it merged. `gh pr merge` needs `--squash`, `--merge` or `--rebase`: use the one the repository allows (`gh repo view --json squashMergeAllowed,mergeCommitAllowed,rebaseMergeAllowed`), and settle it in the upfront round when several are allowed.
- A full round finds nothing new you can address and only parked items remain.
- You hit a blocker that more rounds cannot fix or that further work could make worse: GitHub unreachable or `gh` logged out after a couple of retries; the PR merged or closed under you; the remote branch diverged, or conflicts you cannot resolve safely; a required check that never starts or has not finished after about 30 minutes; the same failure surviving the obvious fix and a single rerun.

End with a full report: what changed, each parked item and why, every bot comment and the call you made on it, and current check status. Notify the human the way they asked, if they did, but never through a PR comment. Stop any watcher you started.
