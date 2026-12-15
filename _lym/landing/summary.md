# Ship rules: research runs visibly; every-hub rules go in shipped text

Two operator rules now hold for every hub, so they go into the instruction text lym ships, not into one hub's own heddle entry.

## Changes

- `internal/heddleengine/board-policy.md`, Tasks section:
  the bullet on a `research` note used to say only "promote it to a darn task with profile `research` and release it".
  It now says that a research note's work, a trial included, runs only where the board shows it running,
  and that no session works it by hand while the note stands waiting.
  The note becomes a task whose run does the work:
  profile `research` for a study, bench, spike or measurement,
  and profile `driver` for a trial, walk or test drive against a real hub.
  When a dedicated agent does the work instead, the session first sets the note's status to `running under <agent name>`
  with `lym board set-status`, and clears it with a null status once the work ends.
- `internal/heddleengine/shipped.json`, the `lym-orch-rules` entry:
  the line "Never run a trial or a Python program yourself" now also forbids working a `research` note by hand,
  and points at the board policy's Tasks rule.
  A new line says that a rule the operator gives for every hub goes into lym's shipped instruction text through a task,
  and that only a rule for one hub goes into that hub's own heddle entry.

## Design decisions

- Rule 1 is the operator's amended form: what counts is that the work shows as running on the board.
  A dedicated agent may still do the work, so the rule allows it, provided the note is marked first.
- The mark is a plain status word, `running under <agent name>`, not the `<state> · <producer>` form.
  A status in that form counts as a run status, which locks the entry's scope as if a recipe run held it.
  A plain word renders on the entry's metadata line, and nothing reads it as a run.
- No test pins either text: the heddle store test checks only the orch-rules entry's heading, and that heading is unchanged.

## Merge danger

**Door:** two-way
**Blast radius:** heddle
