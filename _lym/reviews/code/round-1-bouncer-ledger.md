---
round: 1
ledger:
    - key: run-go-file-length-ratchet-not-lowered
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: bug-hunt-study-outcome-not-updated
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: reprompt-relaunch-writes-strand-into-stopped-record
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
---
Round 1 opened three keys.

- `run-go-file-length-ratchet-not-lowered` (F1): `internal/shuttleengine/run.go` shrank and its entry in `cmd/lym/filelength_test.go` was not lowered.
- `bug-hunt-study-outcome-not-updated` (F2): the preamble of `docs/research/bug-hunt-sessions.md` and its entry in `docs/research/README.md` do not count the fault this change fixes.
- `reprompt-relaunch-writes-strand-into-stopped-record` (F3): `relaunchForReprompt` skips the terminal-record check the other relaunch writes make, leaving a live strand under a stopped record.
  The finding asks for the existing `updateRelaunchRecord` path plus removal of the new strand, so it is marked mechanical.
