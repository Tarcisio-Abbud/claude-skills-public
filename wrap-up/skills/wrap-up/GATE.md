# The versioning gate: the digest and the five verdicts

Read from `SKILL.md` step 5 whenever the inventory holds a pending version-control action.
**The digest is what the user reads instead of the diff**: it says WHAT is being merged and
whether it MAY be merged.

## The five verdicts of safe-to-merge

| # | Verdict | Green when |
|---|---|---|
| 1 | **Tests** | the repo's full suite passed on this PR's head merged over the current default tip, and `git rev-parse HEAD` equals `git rev-parse @{u}`: what merges is what the remote holds |
| 2 | **Review** | the review the repo owes left its record (a review comment, the reviewer's report), and every finding is fixed; a lens inventory alone is not that review |
| 3 | **Criterion** | the condition that defines "done" for this change ran green on the PR's head; a criterion that is the user's verdict is always amber |
| 4 | **Reversal** | the way back is named in one line (revert the merge commit, turn off a flag, restore a backup) |
| 5 | **Closure** | the PR targets the default branch. If the change answers an issue, the PR body carries ONE closing line the forge honours (`Fixes`, `Closes` or `Resolves`, in English, with `owner/repo#n` when the issue lives in another repo), naming that issue and no other. With no issue, the word is `ok: no issue` and a line after the verdicts quotes the request that ordered the change |

Each verdict reads `ok`, `amber: <reason>` or `red: <reason>`. The fixed ambers:

| Verdict | Amber when |
|---|---|
| Tests | `amber: no suite` (the repo has none); `amber: suite not run` until the batch suite runs. Red: a failing test; `red: not pushed` when the branch has no upstream or HEAD differs from it (the push is itself a menu action) |
| Review | `amber: <N> declined` (findings declined with a reason, none open); `amber: no review record` only when the repo's rules name no review. Red while a finding is open, and `red: review owed, not run` when the repo's rules name a review and none ran |
| Criterion | `amber: no criterion stated` (none written before the gate); `amber: your verdict` (the criterion is the user's judgement) |

Five `ok` → merge is the recommended action. Any red → the digest says which, and merge is not
offered. **Amber is the user's to settle**: the menu offers the merge worded to say what picking it accepts ("the 2
declined findings stay declined; merge"), never as the recommended option.

## The batch suite

Run the whole suite once per repository, before the menu: merge every PR of that repo with no
red verdict, in merge order (stack bases first), onto the default tip, in a scratch worktree
nothing pushes. That one run writes every PR's Tests word. A red run names its first failing
test on each PR of the batch.

## The block

One per PR, printed before the menu and placed at the top of the PR body:

```
<may merge | may not: <reason>> — <full PR URL>
Why it exists: <the problem this change fixes, in one clause>
<the change's "What changed" entry from REPORT.md: the item line and its three lines>
Tests <word> · Review <word> · Criterion <word> · Reversal <word> · Closure <word>
Declined (<N>): <finding> — <reason>
After merge: <any step the merge leaves owed, or omit the line>
```

- **Line 1** is the verdict, then the full URL, never a bare `#n`. A change with no PR yet
  carries its branch's URL and the words `no PR`.
- **Line 2** states the problem, never the change, for a reader with none of the session's
  context.
- **Lines 2 to 6 carry no closing keyword**: the forge honours EVERY one it finds, so a second
  closing line closes a second issue on merge, silently.
- Seven lines at most, plus one per declined finding, plus `After merge` when owed.

## The menu

**Review fixes rewrite the PR body** in the same breath as the fix commit: a body still
describing the version before the fixes misleads the reviewer.

The question opens with what merges, one clause per PR. Then ONE batched question with the
actions as options the user may pick several of, recommended first, and end the turn: the reply
IS the authorization. Execute what was picked, following the project's conventions (commit
trailers; on the default branch, branch first). After a picked push, re-read Tests and run the
batch suite before offering the merge in the same gate. Every action left unpicked becomes a pending
item with survival gate "decision", carrying its PR link or its branch; it rides the last commit
the menu authorized, and with none authorized the report's Blockers line names the file as
uncommitted.

**Done when:** every action was executed or recorded as a pending decision, none merely
implied.
