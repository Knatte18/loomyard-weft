# Route review escalations to the right decider; report failed arbiters

## What changes

**Closed scope still takes the two bug entries.**
After a task's scope closes, `lym loom decision add` still accepts a `bug` entry's `No test seam` or `No bug fixed` entry,
but the Bouncer's escalation texts said the verb refuses every entry.
The brief, parent notice, halt reason, orch role text and recipe `scope_closed` comments now name the exception.
Every other call still goes to a board note.
The code-review rubric and darn write stencil now say the record takes no new correction, rather than no new entry.

**A hard-cap round that no verb can settle goes to the operator.**
Under `beam.autonomy: full`, a round at or past the perch's hard cap with an open BLOCKING finding was routed to the orch,
which was told to run an accept that full autonomy refuses, while `continue` is refused past the cap.
Such a round now:

- is recorded with `awaits_operator` in its escalation frontmatter;
- is relayed by the driver with no arbiter, classed `operator-step` with `settle: operator`;
- names the operator's two ways forward in its brief, notice and halt reason:
  lower `beam.autonomy` for the task and accept, or raise the binding cap and continue.

A red live gate, an unreadable ledger or another unread input of the round marks it the same way as an open BLOCKING finding.
In an amendment, the cap named for raising is `loom.review.amend_max_bounces` when that allowance binds,
or both caps when they are equal.
The brief uses a new stencil, `bouncer-fragment-decide-operator`.

**A failed arbiter call is reported at once.**
When the arbiter call returns an error, such as a failed spawn, the driver already handed back,
but the parent was not told that the arbiter had not judged the stop.
The hand-back now sends a question naming why, beside any relayed escalation notice.
The driver is shared, so a batten run's parent gets it too.

Closes #319

## Design decisions

- **A refused `--in-scope` gets no code change.**
  It already writes no circling decision; the refusal rows of `TestRecordInScopeContinue` pin that.
  An arbiter racing the orch to record a decision on the same escalation is not addressed.
- **The operator-only mark is set when the escalation is first recorded** and read back on a re-call.
  The new stencil and the decision detail therefore condition "no verb" on the autonomy level still being `full` or unreadable,
  and name `accept` for once it reads lower.
- **The driver acts on the mark only when it reads the level as `full`.**
  The Bouncer also marks a round whose level cannot be read;
  the driver reads that level as off, so such a stop takes the ordinary route.
- **The driver classes this stop `operator-step` itself**, a class the orch otherwise assigns,
  and a restarted driver keeps a recorded one.
- **The arbiter question drops only the error's clause that sends its reader to the parent**, since the parent is the reader.
- Of issue #319, only the report to the parent of a failed arbiter call is covered.
  Chasing an arbiter left without a driver is not part of this change, and the original spawn failure was not traced.

## To check by hand

- `internal/shedadapters/bouncer.go`, `operatorSettles` and `bindingCapName`:
  check that the way forward of raising the amendment allowance does not loop on a re-escalation.
  The suspected case is an amendment whose allowance holds the cap, where raising the perch's hard cap alone changes nothing.
  The texts now name the allowance there, but no test raises it and runs `continue`.
- `internal/shedadapters/bouncer.go`, `awaitsOperator`:
  check that the unread-input, red-live-gate and unreadable-ledger branches are each pinned by a test.
  `TestBouncer_HardCapAwaitsOperator` has rows for them.

## Merge danger

**Door:** two-way
**Blast radius:** shed
