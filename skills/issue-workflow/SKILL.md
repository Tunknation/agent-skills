---
name: "issue-workflow"
description: "Writing, splitting, labelling and tracking issues on a board in any repo: one issue per pull request, checkable acceptance criteria, few labels, board status that follows the branch and PR."
---

# Issues and the board

Use this to write, split, label, pick up or close an issue, and to keep a board true. If the repo has its own rules (AGENTS.md, CONTRIBUTING.md, issue templates or other instruction files), they win where they differ. An issue says why and what done means. The branch and pull request say how.

## 1. What gets an issue
- Work that will become a pull request gets an issue first. A trivial fix (a typo, a version bump) may go straight to a PR.
- An issue is one concrete piece of work with a defined outcome. A loose idea stays in a discussion or document until there is something to build. An investigation counts when its outcome is a written answer.
- Search for an existing issue before creating one. Before creating several at once, show the list and get a yes.

## 2. Writing an issue
- **Title:** short, plain sentence case, naming the outcome or the fault: "Export the report as CSV", "Search ignores the date filter". No type prefix or tags.
- **Body**, unless the repo has a template:
  ```
  ## Problem
  Why this is needed, with one specific example. Not the solution.

  ## Outcome
  What is true once this is done, in the project's own terms.

  ## Acceptance criteria
  - [ ] <a result someone can observe and check>

  ## Out of scope
  What this leaves out, with a link if it is tracked elsewhere.

  ## Notes
  Links to decisions, designs and related issues. "Blocked by #N" if it is.
  ```
- A bug also gives the steps to reproduce, what was expected, what happened, and the version or environment.
- Acceptance criteria are observable results, each clearly true or false, failure cases included. Write the result, not the implementation. Use "given, when, then" where a rule has conditions. Leave out standing practice such as "tests pass". More than about seven: split the issue.
- Keep file paths, function names and code out unless the issue is about that interface. They go stale before the work starts.
- Write for a reader who was not in the conversation. Quote a report in its own words, with a link.
- Never put secrets, credentials or real personal data in an issue.

## 3. Size and splitting
- One issue is one pull request: one goal, small enough to review in one sitting.
- Work that needs several PRs is a parent issue, split into child issues of one PR each. The parent lists them and closes when the last one does. No PR closes it directly.
- Split into thin end-to-end slices that each work on their own, not into layers. A preparing refactor is its own issue and goes first.
- Record order with "Blocked by #N", through the tracker's dependency feature where it has one. Create the blocking issues first.
- No estimates by default: "fits one PR" is the size. If you can't tell whether it fits, split it or investigate first.

## 4. Labels, milestones and assignees
- Keep labels few. A label must change what someone does next, or it goes.
- At most three kinds: type (one per issue, or the tracker's own issue type), area (the part of the system) and exceptions (blocked, needs a decision).
- Each fact lives in one place. With a board, status is the column, not also a label. Priority is the order of the Ready column, not a label.
- A milestone is a phase or release with a goal. A planned issue has exactly one.
- The assignee is whoever is working on it now. Assign yourself when you start, and remove yourself if you stop.

## 5. The board
| Column | An item enters when |
| --- | --- |
| Backlog | it is created |
| Ready | the owner accepts it, the criteria are written, it fits one PR and nothing blocks it |
| In progress | it is assigned and its branch is cut |
| In review | its PR is marked ready for review |
| Done | its PR is merged into `main` and the issue is closed |

- Status follows the branch and the pull request. Never move an item to Done by hand to make the board look right.
- Automate the moves the tracker can make. Make the others yourself as they happen.
- Take the top item of Ready. Don't start from Backlog: the owner decides what is ready and in what order.
- Finish before starting. One item in progress per person, and an item in review comes before new work.
- A blocked item stays in its column, marked blocked, with a comment on what it waits for.
- Where release is a separate step, the repo says whether Done means merged or released.

## 6. From issue to pull request
1. Take the issue: assign yourself and move it to In progress. Read it again. If it is unclear or out of date, ask before building.
2. Cut the branch and open a draft PR early. Its description starts with the closing keyword for the issue (`Closes #N`).
3. A PR that does only part of an issue says `Part of #N`, which does not close it, and names what remains. A PR closes two issues only when they really are one change.
4. If the work changes what the issue asks for, update the issue first and say so in the PR. A dropped criterion moves to a new issue.
5. Before asking for review, check each acceptance criterion against the PR and tick it.
6. Merging closes the issue. Check that it did: closing keywords only work on a PR into the default branch, so a stacked PR closes nothing until it points at `main`.
7. Anything found on the way or left over from review becomes a new, linked issue, not more scope.

## 7. Triage and upkeep
- For a new issue from someone else, ask: is it a duplicate, can it be acted on, is it in scope? If something is missing, ask for the smallest thing that would help. Then give it a type and an area and leave it in Backlog for the owner.
- Close a duplicate with a link to the one that stays, after copying over any new detail.
- Always close with a reason: completed, not planned or duplicate. A clear "not planned" is kinder than an issue left open for years.
- The body is the current truth and the comments are the history. When a discussion settles something, edit the body.
- When you start or finish work, check that the board is true: every open PR has its issue in the right column, and nothing is In progress with no one on it.

## 8. Whose call it is
- The owner decides priority, milestones, what is Ready and what is not planned. Everyone else proposes.
- Never without an explicit ask: create issues in bulk, close or rewrite someone else's issue, reorder Ready, or change milestones or labels.
