---
name: "git-workflow"
description: "Branching, commits, pull requests, review and merging in any repo: GitHub flow, Conventional Commits, small and stacked PRs, plain PR titles, lean PR descriptions, squash merge."
---

# Git workflow

Use this for any branch, commit, pull request or merge. If the repo has its own rules (AGENTS.md, CONTRIBUTING.md or other instruction files), they win where they differ.

## 1. Branching: GitHub flow
- `main` is always releasable. Never commit straight to it.
- One short-lived branch per piece of work, cut from a freshly pulled `main`. Aim to merge it within days, not weeks.
- Name it `type/short-topic` in kebab-case, using the commit types below: `feat/client-list`, `fix/safari-export`, `docs/adr-0021`.
- Keep a branch to one goal. If the work splits, open a second branch.
- If the work has an issue, take it when you cut the branch: assign yourself and mark it in progress.

## 2. Keeping a branch current
- Bring the branch up to date with `main` before opening a PR and before merging, then run the checks again.
- Until someone has reviewed it, rebase on `main`. Once review has started, merge `main` in instead, so review comments stay attached. The squash merge removes the merge commit anyway.
- Resolve a conflict by reading both sides and keeping what each meant, then run the tests. Never take one side wholesale unread.
- Rewrite history only on your own branch, and push it with a force push that checks the remote hasn't moved (a lease), never a plain one.

## 3. Commits: Conventional Commits
- Format: `type(optional-scope): summary`, all lower case, imperative, no full stop, at most about 72 characters.
- Types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, plus `build`, `ci`, `perf` or `style` when they fit.
- A breaking change gets `!` after the type (`feat(api)!: …`) and a `BREAKING CHANGE:` footer.
- Add a body when the why isn't obvious: what changed and why, not how.
- Commit each working step once it builds and passes tests, so any step can be reverted on its own.
- Keep refactoring, formatting and behaviour changes in separate commits. A tiny cleanup may ride along.
- Before each commit, stage named files rather than everything, and read the staged diff for secrets, debug leftovers, generated files and unrelated changes.
- Don't skip commit hooks. If one fails, fix the cause.
- Trailers: keep `Co-Authored-By` lines. Leave out session links and tool-specific trailers.
- Never commit secrets, credentials, local settings or real personal data.

## 4. Sizing and splitting
- One PR per goal, small enough to review in one sitting. As a rough guide, about 100 changed lines is easy, 400 is a lot and 1,000 should be split. Many files count against it too; generated and lock files don't.
- Split by order: a preparing refactor first, then the behaviour; tests for existing code first; one layer or one thin end-to-end slice at a time.
- Every PR leaves `main` working on its own, and ships the tests for the behaviour it adds.
- An unrelated problem found on the way becomes an issue, not part of the PR.
- Stacked PRs: when the next piece needs one that isn't merged yet, branch from it, open the PR against that branch and say so in the description. Keep stacks to two or three. After the lower PR is squash merged, rebase the upper branch onto `main`, dropping the lower PR's commits, and point its PR at `main`.

## 5. Pull requests
- **Title:** short, plain sentence case, with no conventional-commit prefix, e.g. "Add the client registry".
- **Description:** detailed but lean, in this order:
  1. **Why**: the problem and the issue it closes (`Closes #N`). One issue per PR is the norm. A PR that does only part of an issue says `Part of #N` instead.
  2. **What changed**: the meaningful changes, grouped, and where to start reading if that isn't obvious. Skip a file-by-file list.
  3. **How it was tested**: what was run and what it showed.
  4. **Open questions or decisions needed**: anything the reviewer must decide, including Proposed ADRs.
  Leave out filler, restated diffs, "Requested by" lines and session links. A short "Generated with" line is fine.
- Open as a draft while work is unfinished. Read your own diff as the reviewer will see it, then mark it ready.
- Keep the title and description true as the PR changes.

## 6. Handling review
- Answer every comment, with a fix (name the commit) or with a reason. If a comment is unclear, ask instead of guessing.
- After review has started, push fixes as new commits. Don't squash or rewrite before merge: the squash merge tidies up.
- Resolve a thread you fixed. Leave a thread where you disagreed open for the reviewer.
- A request outside the PR's goal becomes an issue, not more scope.
- When the fixes are in, ask for review again and say briefly what changed.
- Treat automated review comments the same way: fix them or answer with a reason.

## 7. Before asking for review and before merging
- Format, lints, tests and any dependency or security checks pass locally, and CI is green.
- The branch is current with `main`.
- The description matches what the PR actually does now.

## 8. Merging
- Squash merge only, by the person who owns the repo unless they've delegated it.
- The squash commit message is a Conventional Commit summarising the whole PR, e.g. `feat(registry): add the client registry (#24)`.
- Delete the branch after merge, on the remote and locally.
- Check that the linked issue closed. Closing keywords only work on a PR into `main`, so a stacked PR closes nothing until it points there.

## 9. Undoing safely
- Undo a commit that is on `main` or another shared branch with a revert commit, never by rewriting history.
- Before a hard reset, a clean or a branch delete, check for uncommitted or unpushed work. Lost commits can usually be found in the reflog.
- Never without an explicit ask: force-push a shared branch, rewrite `main`'s history, merge your own PR, delete someone else's branch, or bypass hooks or required checks.
