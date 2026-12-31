# cold

**The problem:** you come back to a long session after hours or days away. The decisions it needs from
you are somewhere in the scroll, written for someone who remembered the context. Part of it is
out of date too: a PR was merged, a CI run failed.

**What it does:** `/cold:cold` writes the briefing a colleague would give you at a handover, in
three steps:

1. **Re-measure:** it checks the current state of everything the conversation left open (PRs,
   branches, issues, running jobs). `git fetch` is the only thing it writes.
2. **Brief:** where things stand, in one or two sentences. Then what happened, what moved since
   your last message, where it stopped, and each decision waiting on you, with its context,
   options and a recommendation. If the session produced an answer instead of code, the briefing
   gives the conclusion and why it holds.
3. **Stop:** it ends on the recommended reply, ready to send back. Nothing that waits on you
   runs before you answer.

You can add a message, `/cold:cold did the import fix go out?`, and the briefing is cut to what
you asked. It never invokes itself; you type it.

It works inside the session you are returning to, in any git repo. PRs and issues are checked
through the GitHub CLI (`gh`); without it, the briefing covers the rest. To close a session, use
[`wrap-up`](../wrap-up/); to open a new one from what the last left, use
[`kickoff`](../kickoff/).

## Example (illustrative)

```text
you: /cold:cold
claude: The retry fix is merged, and last night's sync finished. One decision waits on you.

        **What happened**
        You asked why the nightly sync kept failing. One failed request aborted the whole run;
        the HTTP client now retries 3 times, waiting 1s, 2s and 4s (#41).

        **What moved since Tuesday 18:20**
        - The retry fix (#41) was merged on Wednesday.
        - The sync ran last night and finished, the first time in a week.

        **Where it stopped**
        Nothing is running. The branch that makes the retry count configurable is not merged:
        it waits on the decision below.

        **What waits on you**
        1. How many times the client retries before giving up.
           Context: the count becomes the default in the unmerged branch.
           a) Keep 3 (recommended): an outage longer than 7 seconds still fails the run.
           b) Raise to 5, adding waits of 8s and 16s: covers 31 seconds, and a dead API takes
              that long to report.
           Recommendation: a. No outage in the log lasted more than 4 seconds.

        Suggested reply: 1a
```

## Install

```bash
claude plugin marketplace add Tarcisio-Abbud/claude-skills-public
claude plugin install cold@claude-skills-public
```

Then restart Claude Code.

File: `skills/cold/SKILL.md`.

A generic version of the skill I use to return to my own sessions, without my private work
queue. Synced on 2026-12-31.
