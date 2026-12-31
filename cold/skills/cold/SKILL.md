---
name: cold
description: "Briefing for a user returning cold to a long session: what was done, what moved since, where it stopped, and each decision waiting on them, with a recommendation."
disable-model-invocation: true
argument-hint: "[message]"
---

The user is returning **cold**: hours or days away, with nothing of this session in their head.
The conversation above is a wall they will skip. Write the **briefing** a colleague gives
at a handover, in the language the user writes in. Its structure outranks a response-style
preference.

**Argument:** the user's message. The briefing leads, cut to what the message asks; the
message is answered in its own section, just before the decisions.

## 1. Re-measure

The conversation records what was true when it was written; teammates, CI and other sessions
move things meanwhile. In each repo the session touched, start from `git fetch`, `git status`
and the open PRs (`gh pr list`, when `gh` is available), then add what the conversation left
**open**:

- an unmerged PR (`gh pr view`: state, checks, reviews), an unclosed issue or `NEXT.md` entry,
  an unpushed or unmerged branch;
- a running or stopped job: a background task, a CI run, a subagent;
- whatever a pending decision rests on.

Run the fetches first, then the rest as ONE parallel batch. It only reads: `git fetch` is its
one write, and a clone found behind is reported, not pulled. The transcript is
`~/.claude/projects/*/$CLAUDE_CODE_SESSION_ID.jsonl`. Its user's last typed message before this
command (text content, not a tool result) gives the `timestamp` for step 2, converted to local
time. Without it, write "since we last spoke".

**Done when:** every open object has a state read this turn, or is named as unreadable with the
reason. Each one that moved without this session says so, naming who only where a record does.

## 2. Write the briefing

Open with the **bottom line**: one or two sentences on where things stand, and whether
anything waits on the user. Then these sections, in order:

1. **What happened**: the session's goal in the user's words, the decisions they took, and each
   delivery. An artifact (code, a PR, a fix) gets its result in one line. An **answer** (what
   research, an analysis or a comparison delivers) gets its **conclusion** and its **why**: the
   rule, mechanism or figures that make it hold, and what could still overturn it, enough for
   the user to explain it to a third party without opening the document.
2. **What moved since <day hh:mm>**: the moves step 1 found. A move that changed an answer
   (a correction, a second opinion) is folded into that answer in section 1, which states it as
   it stands now; here it gets one line.
3. **Where it stopped**: what runs, what stopped and why, what blocks.
   Then the reply to the user's message, when one came.
4. **What waits on you**: every decision as a question block (below), numbered, the one that
   blocks most first.

- Sections 1 to 3 fit one screen together, an answer's why apart: it takes the room it needs,
  and the decisions take the rest.
- A section with nothing to say is dropped.
- Name each thing by what it is, its ID in parentheses: "the login timeout fix (#33)".
- A decision states its figures. A session nickname gets a short gloss on first use.
- Items that only need a yes become one decision whose options combine them.
- Every question still open from earlier is asked again here, whole. An earlier suggestion
  line no longer stands.

**The question block.** Each decision stands alone, in plain words:

1. **What it is**: the choice in one sentence.
2. **Context**: why it is asked now and what waits on the answer. A question that rests on
   another restates that answer here, in place of "see above" or "as discussed".
3. **Options**: lettered, recommended first, each with what it changes for the user.
4. **Recommendation**: the option and why, in one line.

**Done when:** a reader who saw none of this session could answer every decision from the
briefing alone, and restate each answer's conclusion and why.

## 3. Stop

End the turn on one line holding the recommended reply to all the decisions, ready to send
back ("1a, 2b"). With nothing to decide, end on one line naming what you do next on a yes.
Nothing listed as waiting runs before the reply, and the reply authorizes only what it names:
a decision it skips keeps waiting.
