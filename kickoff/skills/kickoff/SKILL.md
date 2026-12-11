---
name: kickoff
description: "Session opening, the mirror of /wrap-up:wrap-up: gathers the project's pending items, verifies each against reality, triages them, and starts what the user picks."
disable-model-invocation: true
---

A **kickoff** opens the session that `/wrap-up:wrap-up` closed. It builds the **agenda** of
pending items, verifies and triages it, and starts the work the user picks. Run the steps in
order; each ends on a checkable criterion. Any text typed after the command is the user's
message: answer it first, and when it names a task, that task leads the agenda.

## 1. Gather the agenda

Run `git fetch` first, then read the sources in this order:

1. **`NEXT.md` on the default branch** (`git show origin/<default>:NEXT.md`), the file
   `/wrap-up:wrap-up` writes. Also read any `NEXT.md` on an unmerged branch
   (`git log --all --oneline -- NEXT.md`), and say which branch holds it: an entry there is
   invisible from the default branch.
2. **A handoff file** (`HANDOFF.md`, or where the project's `CLAUDE.md` says) when one exists:
   its objective and state lead the agenda.
3. **Open issues and PRs** when `gh` is available and the repo has a remote on a forge:
   `gh issue list --state open`, `gh pr list`.
4. **Unmerged branches and uncommitted work:** `git status`, and
   `git branch --no-merged <default>` with each branch's last commit date.

Repo docs and lesson notes are not agenda sources. List every candidate item once, with its
source; an item that appears in two sources is one item.

**Done when:** the user saw one list of candidate items, each with its source, or the sources
were read and the list is empty, and that was said.

## 2. Verify against reality

Before any item enters the agenda, check its current state: the branch exists and is unmerged,
the issue is still open, the PR is not merged, the test it waits for still fails, the code still
has the behaviour the item describes. An item already resolved leaves the agenda on the spot,
with one line saying what resolved it, and its `NEXT.md` entry is removed in step 5's commit.

**Done when:** every remaining item is confirmed open, and every resolved one is listed with what
resolved it.

## 3. Triage

Each item gets exactly ONE class:

| Class | Criterion |
|---|---|
| **ready** | well specified; an agent can do it now without the user |
| **decision** | missing a choice only the user can make; once decided, it is ready |
| **blocked** | waits on data, an action or a credential only the user has |
| **external** | waits on a third party; at most a reminder |
| **recurring** | not a one-off; it should become a scheduled routine |

`/wrap-up:wrap-up` records a **survival gate** on each item it carries (decision, effort,
dependency): read it, and confirm the class it implies is still true.

**Ask before writing blocked: the user is in the room.** Ask whether they can supply the missing
thing NOW: supplied, the item is ready, with the answer in its text; still missing, blocked
stands. A decision takes the same move: ask the choice, and the item leaves triage ready. An item
too big or foggy to class is not forced into one: propose breaking it down first.

Give each item a size (S, M, L) and say which ones fit in this session.

**Done when:** every item has a class and a size, and every blocked item and decision was asked
out loud.

## 4. Build the menu

Show the **full triaged agenda** first, every item on one line with its class, so the user sees
nothing was lost. Brief each decision in two to four lines taken from what the item already
carries (its text, its done condition, the handoff). Where the item carries no context, the brief
says so: that is a **missing handoff**, not something to reconstruct from memory.

Then ask ONE batched question: the ready and recurring items as options the user may pick
several of, recommended first, each with a one-line brief of what runs and what it produces; each
decision as its own question in the same batch, its options the choices themselves. Blocked and
external items are never options. End the turn.

**Done when:** the whole agenda was shown, every option and decision was briefed, and the user's
reply is in.

## 5. Start the work

The reply IS the authorization: execute without re-confirming.

- A **picked item** starts in this session, the first one now. Before writing code, cut a branch
  from the default branch's tip unless the item names its branch.
- A **decided item** gets its answer written into its `NEXT.md` entry (or its issue), then is
  started like a picked one when the user picked it too.
- A **recurring item** is offered as a routine (a cron job, a CI schedule, a `/loop`); creating
  it is an external effect, so it needs the user's yes in this reply.
- A **resolved item** from step 2 leaves `NEXT.md` in one commit, on a branch, with the message
  naming what resolved each.

Close with: (a) what started, (b) blocked items and what is missing, from whom, (c) external
items and who to chase, (d) the oldest items left standing, one line each naming what they wait
for.

**Done when:** every picked item has started or its first step is done, `NEXT.md` reflects the
agenda after the kickoff (committed, or named as uncommitted in the close), and the close covers
(a) to (d).
