# wrap-up

**The problem:** a long session with an agent ends with loose ends: a commit that never got
pushed, a question nobody answered, a lesson that exists only in the conversation. Then comes
`/clear` and all of it is gone. The next session rediscovers what was already known, or never
does.

**What it does:** `/wrap-up:wrap-up` closes the session in six steps, each with a checkable
condition for done:

1. **Inventory:** what changed in git and what the conversation decided; one batched question
   settles the points left open.
2. **Lessons and pending items:** each lesson goes where it belongs (the repo's docs or memory).
   A pending item survives the session only with a recorded reason: a **decision** only you can
   make, **effort** that does not fit, or a **dependency** on someone else. "I'll do it later" is
   not a reason. Surviving items go to the issue tracker, or to `NEXT.md` on the default branch
   when the repo has none.
3. **Docs:** the README and docs match what the code does now.
4. **Verify:** runs the tests, or cites the run that already did.
5. **Versioning gate:** every commit, push and merge is decided now. Each PR gets a digest of
   five verdicts (tests, review, criterion, rollback, issue closure), and a merge is recommended
   only with all five green.
6. **Fixed report**, written for someone who was not in the session, and **one** recommended
   next step (`/clear`, `/compact` or continue), with the sentence that opens the next
   conversation.

## Example (illustrative)

```text
you: /wrap-up:wrap-up
claude: Inventory: branch retry-backoff, 1 unpushed commit (retries with backoff in the HTTP
        client), 31 tests green. Open point: cap retries at 3 or 5? The API team answers about
        their rate limit next week. Record it as pending (dependency: API team)?
you: yes
claude: […]
        **Window:** since the session started
        **What changed**
        - fetch() retries a failed request with exponential backoff
          - was: one failed request failed the whole sync
          - now: up to 3 retries, 1s, 2s, 4s apart
          - gain: a brief outage no longer aborts the sync  ·  risk: cap to confirm with the API team
        **1 closed · 0 carried · 0 new · 1 blocked · 0 discarded**
        […]
        Next step: /clear. Nothing is left only in the conversation.
```

## Install

```bash
claude plugin marketplace add Tarcisio-Abbud/claude-skills-public
claude plugin install wrap-up@claude-skills-public
```

Files: `skills/wrap-up/SKILL.md` (the six steps), `GATE.md` (the gate and its five verdicts),
`REPORT.md` (the report template). Its pair, [`kickoff`](../kickoff/), opens the next session
from what this one left.

A lean version of the skill that closes my sessions, without my private work queue. Synced on 2026-12-11.
