# Agents file no notes asking to record a case later

Agents kept filing notes that ask to replace a rebuilt or hand-made stand-in with a real recording the next time a live session shows the case.
Such a note waits on chance, and the recording it asks for goes stale with the next version of the outside thing.
This change states the opposite rule where agents read it:
a stand-in rebuilt because no real recording was at hand stays as it is, marked as rebuilt with its source,
and the contract test of its kind, which can record it again from a live session, is what replaces it.

## What changes

- `PATTERN-test-stand-ins` and its `PATTERN.md` index line carry the rule.
  The background doc adds a bullet to the recording discipline, and the index line gets a clause.
- A new fragment, `contracts/stencils/loom/loom-fragment-no-record-later.md`, states the rule for agents:
  never file a note or an issue whose work is to record a case from a live session or to replace a rebuilt stand-in with a recording.
  It is embedded as `LoomFragmentNoRecordLater` and registered in `stencils.go`, with a row in `markers_test.go`.
- The brief templates that tell an agent to file notes include the fragment:
  the darn writer, the plan, the discussion chair, the sampler agent, the Friction-Reflect agent and the board-tidy agent.
  The fixer and implementer friction directives (`friction-directive-review-fix.md`, `friction-directive-implementer.md`) are unchanged:
  they ask for a friction note only when something went wrong, which is not follow-up work, so the rule has no case there.
  Reviewers should confirm that reading.
- `internal/heddleengine/board-policy.md` carries the same rule as a bullet in its note policy, in its own words, since that text is not a stencil.

## Design decisions

- The rule is written once, in the fragment, and each brief includes it by name rather than restating it.
  The pattern doc and the note policy state it separately because neither goes through the stencil store.
- The board-tidy and Friction-Reflect prompts are now read through `stencilstore.ReadForEngine` instead of `stencilstore.Read`
  (`internal/dobbyengine/tidy.go`, `internal/frictionengine/spec.go`).
  `ReadForEngine` writes a stencil's included fragment in place, which these two templates now need.
  The header comments of both templates and the doc comment in `spec.go` name the reader the code uses.
- The discussion chair template includes the fragment at its top level, not inside the block it renders,
  because a block's own plain includes are not read; its header comment says so.

## To check by hand

- Render the Friction-Reflect and board-tidy prompts for each engine and confirm the fragment text appears once in each.
- Confirm the discussion chair prompt shows the fragment once, after the interview prompt and seat directive.

## Merge danger

**Door:** two-way
**Blast radius:** prompts
