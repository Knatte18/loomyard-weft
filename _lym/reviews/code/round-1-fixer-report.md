---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: The proposed sentence runs past the 120-character line limit, so the same claims are written as two sentences.
  - id: F2
    disposition: fixed-differently
    reason: "The proposed wording says a strandless marker holds until its deadline, but arbiterHolds (internal/battenshed/notice.go:387) holds until the deadline plus noticeReportWait."
---

## Changes

- **F1** (`3f667cf2a`), `internal/shedarbiter/doc.go`: the package doc now says that every marker write is logged with its attempt, strand and deadline,
  and that every write and removal is logged with why it was made.
  `removeMarker` is unchanged.
  The proposed single sentence was not used because of its line length.
- **F2** (`7a3098725`), `internal/battencli/cli.go`: the package doc now says that a marker naming no strand yet reads as live without the directory read,
  and that its deadline still bounds the hold.
  The proposed "holds until its deadline without that read" was not used, since the hold outlasts the deadline by `noticeReportWait`.
  "Its strand revive" became "The row's strand revive", so the inserted sentence does not capture the pronoun, and that over-long line is broken at its clause.
- **F2, from the self-check** (`e76ba6264`), `internal/battencli/wire.go`: the `ArbiterInFlight` wiring comment now says the marker is read against the reed directory once it names a strand.
  The line count is unchanged.

The changes are comments only, so no test was added or changed and nothing needed a red check.
`lym gate test ./internal/shedarbiter ./internal/battencli` passed before the F1 and F2 commits,
and `lym gate test ./internal/battencli` passed before the `wire.go` commit.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW, the `ArbiterInFlight` wiring comment in `internal/battencli/wire.go` still described a directory read for every marker: fixed as proposed.
- fix-proposal: no findings.
- fix-affected-set: no findings. It read the same `wire.go` comment and did not count it as stale.

## Disputed

None.

## Deferred

None.

## Rulings

None.
