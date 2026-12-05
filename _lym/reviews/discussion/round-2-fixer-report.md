---
dispositions:
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
---

# Round 2 fixer-report — discussion

F12 is a `decision`-class finding held by the parent and is left out here.

## Changes

All changes are in `_lym/discussion/decision-record.md`.

- **F10** (fixed as proposed).
  The fix rested on one unverified fact, which I read in the code: `ApplyPatch` (`internal/boardengine/task.go:576`) JSON-encodes a `""` status into a non-nil `*string`.
  `normalizeTask` leaves the status alone, and `omitempty` drops only a nil pointer.
  D4's create write now names the task's status, null to release and `""` to leave the task draft.
  A write that names no status reads as a release, which the board refuses in a live project.
  A task that a merge moves into a live project through a removed note's project stays draft.
  D5 says the board passes the slug as released only when the status after the write is nil, and that `""` or `draft` keeps the task draft.
  The boardengine acceptance pass row now reads "status `""` passes and reads draft".
  The refused list gains a live-project create write that names no status.
- **F11** (fixed as proposed).
  The record now follows the arbiter's entry:
  - The Goal, the D3 `triage-agent-darn` row and the D8 glossary line say the agent releases each task that waits on nothing.
  - D4 drops `depends_on` from the upsert and states the release test, read from `lym board list`. Its release bullet names that test.
  - D5 removes `depends_on` from the fields that may change and adds a `depends_on` set to the refused list. Its release clause and its Bound name the test as a prompt rule the orch overrides through the digest.
  - The Auto-mode bullet on `depends_on` is removed, and so is the Open risks bullet. The Open risks section stays, since the record requires it, and now reads "None.".
  - The boardengine refused list gains a create write that sets `depends_on`.
  - The stencil review criterion names the status every create write names and the release test.
- **F13** (fixed as proposed).
  D6 takes the settle's level from the level `postTriage`'s per-level loop holds for the line, which D1 makes `full`, kept in the in-flight state.
  It also says why `Triage.Level` is not that level.
- **F14** (fixed as proposed).
  In D1 and D6's escalate bullet, the line's new notes leave the held set when they enter the seen set.
  D6 now says a skip cleared while the agent is in flight finds the note seen and not held.
  The dobbyengine acceptance criterion gains the in-flight-clear row.

No test was added or changed, since the target is a decision record, so no red-check applies.

## Self-check

- fix-consistency, LOW: D1's Bound still described the agent's drafts as live-project tasks only. Fixed: the orch's sweep now sets `depends_on` on any draft task the agent left and releases it, a live-project task through its project.
- fix-consistency, LOW: D4's escalation case "beyond `depends_on`" named a call the agent no longer makes. Fixed: it now reads "beyond the release test".
- fix-claims: no findings.
- fix-proposal: no findings.
- fix-way-forward, LOW: the live-project release refusal had no way forward of its own. Fixed: D5 now gives it the way forward to name status `""` and leave the task draft. D4 lists it among the refusals the agent settles itself by writing again with status `""`.

## Disputed

None.

## Deferred

None.

## Rulings

None reached this round.
The F10 and F11 fixes follow the arbiter's entry. If the parent rules F12 for path (c), the release text these fixes wrote is what that ruling removes.
