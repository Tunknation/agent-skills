# Agent skills

General skills for coding agents, in the SKILL.md format. Each one is meant for any repository, language or tool, and each defers to the repository's own rules where they differ.

## Skills

| Skill | Use it for |
| --- | --- |
| [git-workflow](skills/git-workflow/SKILL.md) | Branching, commits, pull requests, review and merging: GitHub flow, Conventional Commits, small PRs, squash merge. |
| [issue-workflow](skills/issue-workflow/SKILL.md) | Writing, splitting, labelling and tracking issues on a board: one issue per pull request, checkable acceptance criteria. |
| [write-adr](skills/write-adr/SKILL.md) | Writing, superseding or consulting Architecture Decision Records: one decision each, immutable once merged. |
| [write-tests](skills/write-tests/SKILL.md) | Writing, reviewing or repairing automated tests: black-box tests of behaviour, checked fakes before mocks, properties for rules that say never. |

## Install

With the [skills](https://www.npmjs.com/package/skills) command line tool:

```
npx skills add Tunknation/agent-skills --skill git-workflow
```

Repeat `--skill` for each skill you want, or leave it out to choose from a list. `npx skills add Tunknation/agent-skills --list` shows what is available.

To install by hand, copy a skill's folder into your agent's skills folder.

## Layout

Each skill is one folder under `skills/`, holding a single `SKILL.md` with a `name` and a `description` in its front matter. The folder name is the skill's name.
