---
name: lens-review
description: "One adversarial subagent attacks a committed change from one angle, by running it. Use when a committed diff, or what it writes when run, carries real data (amounts and records included) or writes to a user-data directory, or when the user asks for a lens."
---

A **lens** is a subagent that attacks a committed change (the **slice**) from one angle. The
**parent** is the session that acts on the findings. The lens fires **once**, on the committed
slice, before whatever review the repo already owes the change. It does not replace that review.

## 1. Decide whether it fires

The lens covers code and the data that code writes. Prose (a README, a comment, a doc) takes no
lens. A report a human reads gets no lens: the reader is the review.

**Trigger items.** If the repo's `CLAUDE.md` or `AGENTS.md` names its own trigger items, use
them. Otherwise these are the defaults; either one fires the lens:

1. **Real data.** The diff, or what it writes when run, carries real records: customer, bank,
   ledger, registry or personal data, not fixtures. Arithmetic over them (rounding, allocation,
   reconciliation of amounts) takes the `data` angle (§2).
2. **User-data directory.** The diff writes, moves or deletes files in a place the user keeps
   data that has no other copy (a notes vault, a data folder, a database, a memory directory).

Judge the trigger per diff, not per file: a mixed file counts only what changed. Measure against
the slice's **base**, the point the work branched from: `git diff <base>...HEAD`, after
confirming `<base>` resolves. Three dots exclude the working tree, so commit first.

A hit item fires the lens, unless the parent declines it in one line as worth less than it
costs. Two **exemptions** cancel every item they answer, each stated in one line in the PR.
A decline or an exemption is also told to the user in the same turn, one line naming the item
hit:

- A behaviour-preserving refactor with mutation proved (enumerated tests, no vacuous kill: a mutant the suite kills
  for a reason other than the behaviour it changed). It
  answers every item except the user-data one.
- A change whose every finding could only be a nit (§3).

No item hit: the repo's own review is the whole review.

**Done when:** the PR (or, with no PR, the commit message or the conversation) carries either
the firing receipt (§2) or the reason the lens did not fire.

## 2. Fire the lens

Check that the window fits (§5). Announce the **firing receipt**: the item hit, the base, the
estimated cost (yardstick: one measured lens cost ~100 subagent tokens per changed line, 144k on
1,534 lines). Fire **one** `Agent` with `subagent_type: "lens-review:lens"`. That definition
pins `model: opus` and `effort: high`. The parent fires it directly, because the findings must
land in the parent's context.

Pick the angle from the slice's class. A slice matching two rows, or none cleanly, takes
`system`.

| Slice class | Angle |
|---|---|
| arithmetic or a transform over real data | **data** |
| a rewrite of an existing file | **regression** |
| anything else, a contract or a state machine included | **system** |

Hand the lens the block in `BRIEF.md` (beside this file), filled in, carrying its angle's attack
line.

**Done when:** the report is in, or the lens died and §5 hands it off.

## 3. Grade and correct

Reproduce each finding first: a lens's grades err in both directions. Then grade it by
**impact** against the base; the size of the fix is not a grade. A **nit** changes nothing a
reader or a run depends on. Everything else is a **defect**, a one-character boundary bug
included. Fix nits on the spot and list them.

A finding that also reproduces at the **base** is the repo's backlog, not this slice's: note it
on the slice's issue, or in the repo's `docs/findings.md`, and move on.

A mismatch between what the code does and what its words say is graded by the **wrong side**. A
wrong run is a code defect; stale words are prose, fixed on the spot like a nit.

Defects force a **correction batch**: fix each one, or reject it with a reason specific to that
finding. The correction batch goes to the repo's own review, never to a second lens; its brief
carries the invariant each finding violated, because the spec of a repair is the finding. Where
the repo names no review, the parent re-runs each finding's reproduction and the full suite on
the fixed head and pastes both.

**A repeated mechanism is a design signal.** Two findings violating the same guard, or a
correction that writes the same statement in one more place, means the next instance is already
written. A design signal blocks the merge until the mechanism is consolidated into a single
source. Where the code handles money or records, stop and put the signal to the user (the two
instances and the single source proposed) before consolidating; elsewhere the parent
consolidates and says so.

**Done when:** every finding carries a grade the parent reproduced, and a fix, a rejection, or a
backlog note.

## 4. Close

The lens ships an **attack inventory**:

- the attacks run, the artifact each one touched, and the run that shows it ran;
- the trigger item on the firing receipt, and the attack that answers it;
- every finding: its guard or invariant, its grade (both, when the parent's differed), and its
  fix, its recorded rejection, or its backlog note.

A lens that found nothing ships the inventory too: the artifacts prove the work. An empty or
one-line inventory is a failure, not approval. Merge stays with the user.

Cite each run by its command and a count or a hash; never paste real records into the
inventory, which lands where others read it.

**Done when:** the inventory is in the PR body (or one comment on the slice's issue; with neither,
in the conversation), rejections first, every finding in it.

## 5. Window and handoff

**The lens and the review of its correction batch may not cost more context window together than
the implementation they review.** Where the lens alone would breach that ceiling, the slice takes
the repo's review alone, with the reason in the PR.

A lens is **dead** when the window ended, the subagent failed, or the permission layer cut it off
before its report arrived. Resume it once with `SendMessage`, asking for the inventory and no
further command, and read the findings file named in its brief. What either returns is the lens
report, partial, graded like a whole one. Only when both come back empty has the lens not run:
hand off the slice, the base and the angle in the PR body, or to the user, and the next session
fires it whole.
