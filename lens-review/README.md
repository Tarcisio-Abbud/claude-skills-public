# lens-review

**The problem:** a reviewer that only reads the diff approves code that works on every example
in the tests and fails on the input nobody listed. A default branch that takes in any unknown
value and drops it reads as fine. You find out when someone runs it on the real input.

**What it does:** after the change is committed, one subagent (Opus, high effort) attacks it
from one angle, by running the code rather than reading it:

| Kind of change | Angle | The attack |
|---|---|---|
| arithmetic or a transformation over real data | **data** | feeds it real, duplicated and malformed input and checks what comes out |
| a rewrite of an existing file | **regression** | a KEEPS / MOVES / DROPS table of every behaviour against the base |
| anything else (a contract, a state machine) | **system** | finds the seam where two parts must agree and neither is wrong alone |

It switches each new guard off on a copy and runs the tests (still green means a finding),
interrupts and repeats each data write and reads what was left, and asks what the code does
with input nobody listed. It returns an **attack inventory**: each attack, the artifact it
touched and the run that proves it ran. The session reproduces every finding before fixing it.
"Found nothing" with no inventory counts as a failure, not an approval.

## When it fires

On its own, when the committed change (or what it writes when run):

1. carries **real data** (customer or personal records, exports, any data that is not a
   fixture); arithmetic over that data takes the **data** angle;
2. writes to a **user-data directory** that has no other copy (a notes vault, a data folder, a
   database).

The repo's `CLAUDE.md` or `AGENTS.md` can replace this list. Prose (a README, a comment) gets
no lens.

The lens never runs against the live data: it works on a copy or a sample, and the inventory
cites each run by its command and a count or hash, never by pasting real records into the PR.

## A real finding

The change was a 1,534-line pull request to a command-line tool that rewrites a work queue, and
a code review had already approved it. The lens asked what the code does with input in a format
nobody listed, and found a classifier whose default branch took in every unknown format and
dropped it silently.

## Why one agent, and why Opus

Measured on that same change. A campaign of five Sonnet reviewers found three blockers over
three rounds. One Opus lens found those three, plus three more that would have destroyed data
and that the campaign missed. It used 144k tokens, 1.4
to 2.4 times cheaper than the campaign, and left one report to triage instead of twelve. The
question "what does the code do with input nobody listed?" made the difference.

## Install

```bash
claude plugin marketplace add Tarcisio-Abbud/claude-skills-public
claude plugin install lens-review@claude-skills-public
```

Manual use: `/lens-review:lens-review`. Files: `skills/lens-review/SKILL.md` (the procedure),
`BRIEF.md` (what the lens receives), `agents/lens.md` (the lens).

A public copy of a skill I use daily, synced on 2026-12-11.
