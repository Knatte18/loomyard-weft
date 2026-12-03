---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    location: internal/shedarbiter/doc.go:22
    summary: The package doc says every marker write and removal is logged with its attempt, strand and deadline, but removeMarker logs only the run and why.
    fix: "In internal/shedarbiter/doc.go:22, replace the sentence with: \"Every write of the marker is logged with its attempt, strand and deadline, and every write and removal with why it was made.\" Leave removeMarker in internal/shedarbiter/call.go unchanged."
    origin: handler
  - id: F2
    severity: LOW
    class: consistency
    location: internal/battencli/cli.go:173
    summary: The package doc says the notice hold reads the arbiter marker against the pair's reed directory, but a marker with no strand now holds until its deadline without reading the directory.
    fix: "In internal/battencli/cli.go:173-174, keep lines 173 and 174, and insert after line 174 the comment line \"// A marker that names no strand yet, because its agent is still starting, holds until its deadline without that read.\""
    origin: lens:code-affected-set
---

The diff makes the change the board entry asks for.
`arbiterInFlightFrom` now reads a marker with no strand as alive.
It returns the marker's deadline and does not read the reed directory.
`arbiterHolds` (`internal/battenshed/notice.go:387`) still requires `now.Before(Deadline + noticeReportWait)`, so the deadline is enforced and not only reported.
A strandless marker left behind by a crashed start stops holding the notice once that bound passes.
A resumed `settleExisting` also concludes the attempt and removes the marker.

The tackler hold shares the reader, and its behaviour does not change.
Every tackler marker write carries a strand guid: `recordStartedTackler` writes `run.StrandGUID()`, and `extendDeadline` writes an owned marker's guid (`internal/sheddriver/tackler.go:170,298,375`).

Every arbiter marker write and removal in `internal/shedarbiter` now goes through `writeMarker` or `removeMarker`.
Each helper logs only after the operation succeeds, and the error paths and returned values are unchanged.
`RunnerShuttle.Start` calls `run.StrandGUID()` only after a nil error, and `StartGated` then always returns a non-nil `*Run`.

The `wire.go` ratchet entry is 1790, which matches the file.
The `Root-Cause:` trailer on `7f82aff36` names the matching rule the diff removes.
The new row in `TestArbiterInFlightFrom` fails on the parent: its `noDirectory` stub errors when it is read, and the parent read the directory.
The logs are for operators only, so the lack of a test pinning them is no finding.
The change description's claims match the diff.
A `two-way` door fits, since the diff changes no record format, config meaning or outward push.

### [LOW] shedarbiter package doc overstates what a marker removal logs

**Location:** `internal/shedarbiter/doc.go:22`
**Issue:** The added sentence says every write and removal is logged "with its attempt, strand and deadline, and why it was made".
`removeMarker` (`internal/shedarbiter/call.go:263`) logs only `run` and `why`.
The handler and the code-affected-set lens both found this.

### [LOW] battencli package doc describes the notice hold as a directory match only

**Location:** `internal/battencli/cli.go:173`
**Issue:** The package doc says the hold applies while the child's arbiter is live and that the row reads the marker against the reed directory.
After the diff, a marker with no strand holds until its deadline without that read (`internal/battencli/inflight.go:28-30`), so the summary leaves out the case this task adds.

## Rejected

- The strandless rule is shared with the tackler reader, so it might change tackler behaviour the entry does not license. Rejected: every tackler marker writer sets a strand guid, so tackler markers read as before.
- The start-return log covers every shed-driven role, not only the arbiter, and might be out of scope. Rejected: issue #377 asks for "a line when a shuttle start returns", which is not limited to the arbiter.
- A stale strandless marker might hold the notice without bound. Rejected: `arbiterHolds` bounds it by the deadline plus `noticeReportWait`.
