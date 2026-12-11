# kickoff

**The problem:** a new session starts blank. What the last one left pending sits in a file, an
issue or an unmerged branch, and some of it was already resolved since. Starting from memory
means redoing settled work or missing the item that mattered.

**What it does:** `/kickoff:kickoff` opens the session in five steps:

1. **Gather:** `NEXT.md` on the default branch (where [`wrap-up`](../wrap-up/) writes when the repo
   has no issue tracker), any
   `NEXT.md` on an unmerged branch, a handoff file, open issues and PRs, unmerged branches and
   uncommitted work. One list, each item with its source.
2. **Verify:** each item is checked against the repo as it is now. One that is already resolved
   leaves the list with a line saying what resolved it.
3. **Triage:** each item gets one class (ready, decision, blocked, external, recurring) and a
   size. Before calling anything blocked, it asks whether you can supply the missing piece now.
4. **Menu:** the whole agenda on screen, then one batched question: what to start, and each
   decision as its own choice.
5. **Start:** your reply is the go-ahead. It starts the first item on a fresh branch, writes the
   decisions into `NEXT.md`, and closes with what started, what is blocked and on whom, and the
   oldest items still waiting.

It never invokes itself; you type it. It works best after `wrap-up`, but it reads any repo with
issues, PRs or branches.

## Install

```bash
claude plugin marketplace add Tarcisio-Abbud/claude-skills-public
claude plugin install kickoff@claude-skills-public
```

File: `skills/kickoff/SKILL.md`.

A lean version of the skill that opens my sessions, without my private work queue. Synced on
2026-12-11.
