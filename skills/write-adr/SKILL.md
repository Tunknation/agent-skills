---
name: "write-adr"
description: "Write, supersede or consult Architecture Decision Records (ADRs) in any repo: one decision each, owner-decided status, immutable once merged, lean and self-contained."
---

# Architecture Decision Records

An ADR records one decision: what was decided, why, and what follows from it. It is not a design doc, a plan or an implementation guide. Write for a reader who was not in the room.

## 1. Does this need an ADR?
Write one when the decision is hard to reverse, shapes how the system is built or run, had real alternatives, or someone will later ask "why did we do it this way?".
Skip it when the choice is small, already fixed by a standard or linter, or temporary (a workaround or a spike). If unsure, ask who will need the "why" later.

**Detect, ask, then write.** When a decision comes up in conversation ("let's go with X", "we chose X over Y"), suggest an ADR. Write it only after the user says yes. Ask before creating an ADR folder in a repo that has none, and suggest that its first ADR records "We use ADRs".

## 2. Before writing
1. Find the repo's ADR folder and index. Follow its existing conventions for path, naming, numbering and template; they win over this skill. Never mix templates in one repo.
2. Read the ADRs that touch the same area. Decide whether this is new or supersedes one.
3. Pick the next free number. Check open branches and pull requests too, since one may already hold it.
4. Gather the real reasoning from the user and the sources. Ask about material gaps, and don't ask what the sources already answer. **Never invent alternatives, drivers or reasons.**

## 3. One decision per ADR
- If there are two decisions, write two ADRs. If an ADR keeps growing, split it and link the parts.
- The title states the decision, in sentence case: "Mail stays in the inbox", not "Mail handling".
- File name: `NNNN-kebab-case-title.md` unless the repo already does otherwise.

## 4. Status is the owner's
- **Proposed**: a recommendation waiting on whoever owns the decision. Write the Decision as "We will …".
- **Accepted (decided by <who>, <date>)**: only once that person has actually decided. Merging a pull request does not count as a decision.
- **Rejected (decided by <who>, <date>)**: a proposal the owner turned down. Keep it, so the reasoning isn't lost.
- **Superseded by NNNN**: set only when a later ADR replaces this one.
- Never mark your own recommendation Accepted.

## 5. Immutable once merged
- An Accepted or Rejected ADR on the main branch is never edited, with one exception: its status line may change to "Superseded by NNNN" with a link. No addenda or "lessons learned" notes.
- Any change to what it decides goes in a new ADR, which says "Supersedes NNNN" with a link.
- A Proposed ADR may be edited freely until it is decided.

## 6. Template
```
# NNNN. <Decision as a statement>

Status: Proposed | Accepted (decided by <who>, <date>) | Rejected (…) | Superseded by NNNN

In short: In the context of <situation>, facing <concern>, we decided <decision> to achieve <goal>, accepting <downside>.

## Context
The problem, the real constraints (people, skills, money, deadlines) and what is at stake. Aim for 10 lines or fewer.

Decision drivers:
- <force or criterion the choice is judged against>

## Decision
What we do, in plain, active, unhedged sentences. Say which drivers it meets. Include scope and non-goals (what this does not decide).

## Consequences
- Easier: …
- Harder or accepted cost: …
- Follow-on decisions this requires: <later ADRs, if any>
- Revisit if: <a condition that would reopen this>
- Confirmation (optional, one line): how to check that the decision is followed, such as a review rule or a test.

## Alternatives considered
Only options that were actually weighed. One line each: what it was and why it lost. Leave the section out if none were weighed.
```

## 7. Style
- Decisions and outcomes, not implementation: no function names, file paths, versions, configuration or migration steps unless the decision is about that interface. Those belong in issues and pull requests.
- Tool-agnostic: don't name AI agents, assistants or automated reviewers unless they are the subject of the decision.
- Full, short sentences that can be read in about two minutes. No jargon without a gloss, and no filler.
- Be honest: state the downsides, don't oversell, and avoid vague claims like "may improve performance".
- Give costs, prices and scale figures an "as of <date>".
- Link related ADRs, the threat model or invariants by number instead of repeating them. When a decision adds or changes an invariant, update that document in the same change.
- A decision recorded after the fact is marked as backfilled, with the original decision date.

## 8. Review before handing over
- Could someone understand what was decided and why without the original conversation?
- Is it one decision, and is anything invented or padded?
- Is the status true, and does it say who decided?
- If it supersedes an ADR, does it link both ways?
- Add it to the repo's index. In the pull request, list which ADRs are Proposed and need the owner's decision.

## 9. Consulting ADRs
When asked "why did we choose X?", or before changing architecture: check the index, read the ADRs that match, and answer from them with their numbers. If a planned change contradicts an accepted ADR, raise it before building. The way forward is a new ADR, and an accepted decision is never quietly overridden.
