---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed guard in writeLine alone lets append or RollDay open a newer day file after a failed cut, which leaves the torn line mid-journal and stops the load. rotate carries the same guard. The refusal names ending the daemon process by pid, since no restart verb exists."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "A re-post under a new sending id can clash again when the sender's ids restarted, so the way forward names the highest sending id this hub holds from that sender."
---

## Changes

- F1: `docs/research/bug-hunt-sessions.md` preamble and its entry in `docs/research/README.md` name the three fixed faults and stay `open`.
- F3: `internal/creelengine/journal.go` holds a `failed` error once a cut fails, and `writeLine` and `rotate` return it.
  `doc.go` states the refusal.
  The refusal names the daemon's pid and says the next creel verb starts a daemon that cuts the torn line.
  The torn-line comments and warnings in `journal.go` and `fold.go` no longer attribute the line to a crash.
- F4: `rotate` clears `w.day` and closes the file when the high-water write fails, so the next roll writes the record.
- F5: `internal/creelengine/machineinbound.go` renders the retention from `MachineInboundRetention`
  and names the sending id a re-post must pass.

No test was added or changed, so none was red-checked.
No test drives a failing cut: the write fault seam cannot make `Truncate` fail.
`lym gate test ./internal/creelengine ./cmd/lym` passed before the first commits,
and `lym gate test ./internal/creelengine` passed after the self-check changes.

## Self-check

- fix-code-consistency, LOW, torn-line texts name a crash alone: fixed.
- fix-code-correctness, LOW, the restart step names no means: fixed.
- fix-code-correctness, LOW, a re-post can clash again: fixed.
- fix-proposal, MEDIUM, a re-post can clash again: fixed, merged with the line above.
- fix-proposal, MEDIUM, machine mail arriving after a failed cut is skipped by the relay: deferred.
- fix-proposal, LOW, the restart step names no means: fixed, merged with the line above.

## Disputed

## Deferred

- Self-check, fix-proposal MEDIUM.
  After a cut fails, the daemon answers every later machine delivery as a refusal until it is ended.
  The Slack relay moves past a refused message (`internal/slackengine/bridgein.go:358-361`), so that mail is never redelivered.
  This needs a write and the following truncate to both fail.
  Closing it takes a decision by the run's parent, then work outside this round's files:
  either the daemon ends itself on a failed cut, or the relay holds its cursor on a journal failure.

## Rulings
