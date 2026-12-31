# Skills For Not Taking The Agent's Word

The Claude Code skills I use every day to hand work to agents and check what comes back.

An agent produces work faster than anyone can check it. "Done" arrives with green tests and a
confident summary, and the session that did the work is the one grading it. Then the session
ends, and whatever was only said in the conversation goes with it.

Each plugin here fixes one failure I kept hitting in Claude Code, and each does one thing. They
are generic copies of skills I run daily; the usage numbers at the bottom come from my own
session logs.

## Quickstart (30 seconds)

### 1. Add the marketplace

```bash
claude plugin marketplace add Tarcisio-Abbud/claude-skills-public
```

### 2. Install the ones you want

```bash
claude plugin install lens-review@claude-skills-public
claude plugin install wrap-up@claude-skills-public
claude plugin install kickoff@claude-skills-public
claude plugin install cold@claude-skills-public
claude plugin install second-opinion@claude-skills-public
claude plugin install desktop-statusline@claude-skills-public
```

### 3. Restart Claude Code

<details>
<summary><strong>In the desktop app, and updating</strong></summary>

Run the commands above in your computer's terminal; the desktop app reads the same settings. The
plugins show up under **+** next to the message box, in **Plugins**. This works in local
sessions; WSL and SSH sessions do not load plugins.

To update:

```bash
claude plugin marketplace update claude-skills-public
claude plugin update <plugin>@claude-skills-public
```

</details>

## Why These Plugins Exist

Each one came from a failure that kept repeating.

### #1: The Review Read The Code. Nobody Ran It.

**The Problem.** The tests pass, and a reviewer that only read the diff approves. The defect
shows up when the code meets input nobody listed: a default branch that takes in anything
unknown and drops it without a word.

**The Fix:** [`lens-review`](lens-review/). After the commit, one strong subagent attacks the
change from one angle (data, regression or system) by running it on a copy of the data. It
switches each new guard off to see whether any test notices, asks what the code does with input
nobody listed, and returns the list of attacks with the run behind each one. The session
reproduces every finding before fixing it. The lens fires on its own when the change carries
real data or writes to a place where you keep data with no other copy.

I measured it on a 1,534-line change to a tool that rewrites a work queue. One Opus lens found
the 3 blockers that five Sonnet reviewers had found over three rounds, plus 3 more that would
have destroyed data and that they missed. It cost 1.4 to 2.4 times less.

### #2: The Session Ends And What It Knew Is Gone

**The Problem.** Two hours in, there is an unpushed commit, a question left for "later" and a
lesson that exists only in the conversation. Then comes `/clear`, and the next session starts
from zero.

**The Fix:** [`wrap-up`](wrap-up/). It closes the session in six steps, each with a check for
done. A pending item crosses into the next session only with a written reason: a decision only
you can make, work that does not fit, or something a third party holds. Every merge goes through
five verdicts (tests, review, criterion, rollback, issue closure), and the final report is
written for someone who was not there.

[`kickoff`](kickoff/) is its pair. The next session starts by reading what `wrap-up` left
(`NEXT.md`, open issues and PRs, unmerged branches), checks each item against the repo as it is
now, and asks you one question about what to start. `wrap-up` works alone too; `kickoff` is for
when you want the next session to pick up where the last one stopped.

### #3: You Come Back And The Conversation Is A Wall

**The Problem.** You left a long session yesterday. The questions it needs you to answer are
buried in the scroll, and some of what it says is no longer true: a PR was merged, a CI run
failed.

**The Fix:** [`cold`](cold/). It checks the current state of everything the session left open,
then briefs you as a colleague would at a handover: what was done, what moved since your last
message, where it stopped, and each decision waiting on you, with its context, options and a
recommendation.

### #4: The Session Agrees With Itself

**The Problem.** After hours on one decision, the session (and you) see only the arguments you
already had. Asking the same session to review it brings back the same conclusion.

**The Fix:** [`second-opinion`](second-opinion/). A fresh subagent that never saw the
conversation gets only the question and the evidence, forms its own verdict, and then attacks
the session's position. The two argue until they agree or the turn budget runs out.

### #5: The Desktop App Doesn't Show The Context Running Out

**The Problem.** The desktop app runs no status line, so the context window and the 5-hour and
weekly limits that a terminal session shows at a glance are missing there.

**The Fix:** [`desktop-statusline`](desktop-statusline/). A band above the message box shows
the folder, the context used and the 5-hour and weekly limits, in green, yellow or red. It is a
*mod*: code that runs inside Claude Code with your permissions, so read
`desktop-statusline/hooks/register.tsx` before installing if you want to check it. Requires
Claude Code 2.1.286 or newer.

## Reference

**You invoke**

- **[wrap-up](wrap-up/)**: `/wrap-up:wrap-up`, before `/clear` or `/compact`. Ran in 161
  sessions.
- **[kickoff](kickoff/)**: `/kickoff:kickoff`, at the start of a session with no clear task.
  Ran in 16 sessions.
- **[cold](cold/)**: `/cold:cold`, when you return to a session after hours or days away.
- **[second-opinion](second-opinion/)**: `/second-opinion:second-opinion` argues to consensus
  (3 replies at most); `once` gives a single opinion; `consensus 5` allows up to 5. Ran in 107
  sessions.

**The agent invokes when the task fits (or you do)**

- **[lens-review](lens-review/)**: `/lens-review:lens-review`, after committing a change that
  touches real data or a user-data directory. The lens fired in 103 sessions.

**Always on**

- **[desktop-statusline](desktop-statusline/)**: the status band for the desktop app.

The numbers count sessions where the private version of each skill ran, from 2026-09-24 to
2026-12-11; `cold` is newer and has no count. The copies here leave out my private setup (a work
queue, unattended runs); `cold` was synced on 2026-12-31, the others on 2026-12-11.
`lens-review` and `second-opinion` run strong models at high effort (Opus; Fable for
`second-opinion`, with Opus as fallback), so they cost more than an ordinary reply.

---

Made by [Tarcísio Abbud](https://github.com/Tarcisio-Abbud). MIT License.
