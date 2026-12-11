# The closing template

**Write the report for a cold reader**: someone who was not in this session. What they lack is
context, not vocabulary: resolve every identifier on first mention (an issue number arrives with
what it is, never bare), name every artefact by what it does before what it is called, and let
every reference resolve from the report alone. Write it in the user's language.

The report follows this structure, and the structure wins over any response-style preference:

```
**Window:** since <the session's start, or the last wrap-up in it>

**What changed**
- <delivery> — <what it is, in a few words>
  - was: <what the rule or the code did>
  - now: <what it does now>
  - gain: <the concrete gain it bought>  ·  risk: <what could still bite, in one clause>

**<N> closed · <M> carried · <J> new · <K> blocked · <D> discarded**

**Closed** — everything finished or dropped this session
- <item> — done
- <item> — dropped, <why>

**Carried** — open before this session began
- <item> — <the survival gate that keeps it open>

**New** — opened this session, still open
- <item> — <the survival gate that keeps it open>

**Blocked** — when another party holds it
- <item> — what is missing, and from whom

**Discarded** — session findings dropped in step 1
- <finding> — why

**Blockers and notes for the next session:** <text — or "none", spelled out>

**Suggestions:** <what you would do next, if anything — last, never mixed in above>
```

**What changed** has one entry per delivery (each PR merged, each item closed), three lines under
it. The gain is concrete: "the import can no longer double-count a payment" beats "improved the
import". A window that delivered nothing writes the header with "nothing delivered" under it: an
absent block reads as a block nobody wrote.

**The counts line** is the balance of open work. **Blocked** outranks carried and new: an item
another party holds is blocked whatever its age. **Discarded** counts a different object (session
findings that never became items), so it is never summed with the others. A group of three or
more items becomes a table with the same columns.

**The blockers line is never skipped.** "None" written out is an answer; an absent line is a
rediscovery the next session pays for.

## The opening sentences

When step 6 recommends `/clear`, the report ends with 1–3 ready sentences to open the next
conversation:

- **Invoking a slash command**: the command leads the sentence alone, and the user is told
  where to open the session ("open the session in the project's folder and type `/…` as the
  first line").
- **Describing a task**: name the project by path or name in the prose ("in `invoices/`, finish
  the bank-fee reconciliation"), never a bare "finish it".

## The compact pair

When step 6 recommends `/compact`, the report ends with `/compact <what to preserve>`, then the
next command. Name in full every fact the next command needs (decisions with numbers, dates,
exceptions, IDs, the next step) and the reasoning no file holds: what was rejected, and why.
