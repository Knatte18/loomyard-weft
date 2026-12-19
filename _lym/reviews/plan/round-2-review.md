---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
---

No new BLOCKING finding on a changed hunk, and every prior finding is resolved.

## Focus questions

The directive numbers the cards as they stood before the producer-flows card was removed.
The numbers below are the current ones.

- **farmserve helpers (cards 7, 12, 13).**
  After card 7 the serve, connection and update helpers sit in `rig_test.go`,
  and the run helpers, `outcomeOf` and `sessionDeadline` among them, in `rig_linux_test.go`, both package `farmserve`.
  A grep of the `farmserve_test` files finds no other user of a moved name, and no kit under `lymnet/testkit` imports `farmserve`.
  Card 13 moves `waitState` into package `farmserve` and switches its one external user to `farmkit.WaitState`.
  The one current caller of `outcomeOf`, `runsession_integration_linux_test.go:666`, infers the type argument.
  The targets of cards 7 and 13 cover the files they change.
- **`TestSocketWithAFarm` (card 13).**
  Each subtest has a row and each helper a destination.
  The old and new waits are all one minute.
- **`weigh` (card 10).**
  The consumed report matches where `scheduler.go` clears `s.trimmed`, the due report matches where it reads `freeMB`,
  and the `weighFacts` rows cover each outcome.
- **`nextFreeBackup` (card 3).**
  It keeps the per-candidate `os.Lstat` probes, and the numbering rule lives in `backupNumber`, which `TestStepRules` reaches.
- **Flow cards (18, 19, 23, 24).**
  Cards 18, 19 and 23 delete nothing.
  The files card 24 deletes hold only the tests and helpers that cards 21 and 24 name, apart from the steps listed under Rejected.
- **Cut cards (1, 6, 15, 20, 25, 33).**
  Each carries a line budget, stated as an estimate.
  Cards 15 and 33 target the external tests they change, and cards 6, 20 and 25 state that they cut none.
- **Redundancy command and the shell guard.**
  Admitted.
  The raw-go row matches `go test`, `go build` and `go vet` only (`internal/shellguard/rows.go:555-560`),
  the hub's `refuse_raw` lists `go test` alone, `-out` is a flag and no redirect,
  and the read-only rows apply to read-only sessions alone.
  `pattern/PATTERN-test-speed.md` permits `cmd/testtiming` runs outside the gate.

## Rejected

Not raised, since each is below the BLOCKING bar of an incremental round:

- `27-beam-dobby-rules.md:61` says "card 32 or 34", and the plan has no card 34 after the renumbering.
- Card 24's `**Intent:**` names no destination for two checks of `TestOrchIntegration_Refusals`:
  the `watch` row of the permission-mode step, and the step "no verb reconciles the hub config"
  (`internal/orchcli/refusal_integration_test.go:71` and `:90`).
  It also names only `BeamUp` for the prime-or-beam refusal, though the card's `**Uses:**` of `refusalCase` suggests the verb rows stay.
  The round-1 fix did not cause this, since the earlier member deletion removed the same test.
- Card 23 says its flow holds the cases of `TestStart_Refusals`, but its one refusal row is the foreign-owner beam.
  Card 25's rule that an uncovered case becomes a row of the kept test is the backstop.
