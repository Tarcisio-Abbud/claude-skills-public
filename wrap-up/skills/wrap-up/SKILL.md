---
name: wrap-up
description: "Session close before /clear or /compact: resolves what is pending, routes lessons, updates docs, verifies, settles every commit/push/merge in one gate, reports on a fixed template."
disable-model-invocation: true
---

A **wrap-up** leaves the external state (lessons, docs, tests, version control) reflecting what
this session did, so the next session can start clean. Run the steps in order; each ends on a
checkable criterion, and every skipped step is stated. A turn that ends before step 6 names the
steps run and the steps owed, and the next reply resumes at the first owed one.

Two disciplines run through every step. **Resolve the pending item HERE, while the context is
still warm**: only a **survival gate** (step 2) or the versioning gate (step 5) lets it leave the
session unresolved. And the close is a **fixed template** (step 6, `REPORT.md` beside this
file): where a response-style preference disagrees with that structure, the template wins.

Any text typed after the command is the user's message, answered first.

## 1. Inventory the session's changes

Fire the sweep as ONE parallel batch in each repo the session touched: `git fetch`,
`git status`, `git diff --stat`, `git log --branches --not <default> --oneline`, and, if `gh`
exists, the open PRs (`gh pr list --author @me`). Add the items open before this session: the
project's `NEXT.md` on the default branch, or its tracker's open issues; they are the report's
Carried group, and a new item updates one of them rather than duplicating it. Print the
inventory. The fetch leads: a push
from another clone is learned now, not at the gate.

Add what the conversation produced besides code: **facts, decisions, learnings**. Then the
**session findings**: every point the session raised and left unanswered (a bug noticed in
passing, a question the user did not reply to, a doubt about a number). List them, then ask ONE
batched question that settles each one (fix now, carry to step 2, discard), and end the turn
there.

**Done when:** the user saw the touched files, commits, branches, PRs and new facts; every
session finding was fixed, discarded or carried to step 2; each later step is marked
run or skip.

## 2. Route the lessons, and gate what survives

A **lesson** is a durable and **non-obvious** fact from step 1. Route each to the FIRST
destination that applies:

1. **The project's own rule.** If the project's `CLAUDE.md` or `AGENTS.md` says where lessons
   go, follow it.
2. **Auto-memory**, when the harness gave this session auto-memory instructions: one file per
   lesson in the directory they name, with its line in the index they name.
3. **The owning repo's `docs/`** otherwise: the doc that covers the lesson's subject, or a new
   file there, committed through step 5's gate.

In every destination, update rather than duplicate, delete what proved wrong, and turn relative
dates ("yesterday", "next week") into absolute ones.

**Pending work.** An open item may leave this session only through a **survival gate**, and it
records which one in its own text:

| Survival gate | Holds when | Recorded as |
|---|---|---|
| **decision** | it needs a human verdict that cannot be had now | the question, ready to answer |
| **effort** | the work exceeds what is left of this session | what would not fit |
| **dependency** | a third party, a credential or another machine holds it | what is awaited, from whom |

An item that passes none is resolved now; "I will do it later" is not a gate. Each survivor goes
where the project tracks work (its issue tracker, or a `NEXT.md` at the repo root when it has
none), with the condition that will mark it done: a command that can be run, or "the user's
verdict". Write these entries, and any handoff file of step 6, **before** step 5's gate, so
their commit is one of the gate's actions. `NEXT.md` lives on the default branch: an entry
committed only on an unmerged feature branch is invisible to the next session, so the gate
either merges it or the report names the branch that holds it.

**Encode into the system.** A correction the user had to repeat, a manual check, or a
mechanical error fixed once (a fixed pattern, a banned call, a misplaced file) is a signal:
propose its encoding as a skill, a hook, a test or a lint rule.

**Done when:** every lesson sits in its destination, every open item names its survival gate,
and every system signal has an encoding proposed or discarded.

## 3. Update the repo documentation

Runs when the inventory shows changed behaviour or new knowledge. Make the docs reflect the
current implementation: `README`, the project's instruction file (`CLAUDE.md`, `AGENTS.md`),
the glossary, `docs/` and ADRs. No command, count or path may stay stale.

**Done when:** every changed behaviour is reflected in every documentation target, or nothing
doc-relevant changed and that was said.

## 4. Verify

Runs when code changed. **Re-run the suite only when** the check the session already ran was
narrower than the repo's full suite, or the default branch moved after that check, or a commit
landed after it; otherwise cite it: command, commit, result. A re-run uses the runner the
project's manifest names.

**Done when:** the tests pass, re-run or cited, or the failures are reported with their output,
or the skip was stated.

## 5. The versioning gate

Settle every version-control decision NOW. From the inventory, list the pending actions per
repo: uncommitted work, unpushed branches, PRs to open, PRs awaiting merge. When that list is not
empty, **read `GATE.md` beside this file and run it**: it writes each PR's digest, judges the
five verdicts, and asks the user once.

**Done when:** every action was executed or recorded as a pending decision (step 2's table,
gate "decision"), none merely implied; or the list was empty and that was said.

## 6. Close: the report, the handoff, and the next step

**The report follows `REPORT.md` beside this file; read it first.**

**The handoff.** By default the open items of step 2 plus the opening sentence of the next
session are the handoff. Write a handoff file (`HANDOFF.md` in the repo, or where the project
says) only when the understanding the next session needs lives only in this conversation: a task
mid-flight, open hypotheses, a campaign spanning several items. It carries **conclusions, never
a reading list**: objective, state, blockers, next step.

**The next step: recommend ONE path,** with the why in one or two sentences.

- **`/clear`**: the wrap-up ended clean; the state is fully written down, nothing is
  mid-flight, the next task is discrete, and every PR this session opened is merged or recorded
  as a pending decision. Give 1–3 ready sentences to open the next conversation (`REPORT.md`,
  *The opening sentences*).
- **`/compact`**: a live thread resists being written down, such as a half-made negotiation or
  hypotheses still forming. Give the compact pair (`REPORT.md`, *The compact pair*).
- **None (continue)**: only when the user chains a related task at once and the context is
  short enough to beat a clean restart.

**Done when:** the report followed `REPORT.md`, the handoff is at the level its trigger demands,
every open PR is merged or recorded as a pending decision, `git status` is clean or the
Blockers line names what is uncommitted, and the user received ONE recommendation with its justification.
