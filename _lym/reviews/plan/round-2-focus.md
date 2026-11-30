---
round: 2
focus:
  - "Shape of the moved verbs: does each card that moves a decision to the core (the code-tip settle, the replays, the pull, the Bolt and hub pulls, the fast-forward, the reconcile sweep, the parent relation) match D2, D3, D6 and the acceptance criteria on phase requests, action order and one tier1 seam test per flow shape, or is its departure licensed by an `Added after Discussion` entry in `_lym/discussion/decision-record.md` that the plan overview cites? Check that the overview's shared decisions and every affected card agree."
  - "Test relocations in `internal/fabricengine`: after each card's commit, does the fabricengine test package still compile, with every helper still defined where its callers are (board and status helpers in `replay_integration_test.go`, called also from `pushclasses_integration_test.go` and `boltpullfirst_integration_test.go`; helpers in `onerepository_lifecycle_integration_test.go` and `clone_singlerepo_integration_test.go`), and does each moved test pin the destination module's behaviour as D12 requires?"
  - "Tests that drop `boardkit.InstallReplay`: read each of card 7's pull tests and each of card 8's lock and pause tests in full, with the replay path it reaches, and settle whether the rewritten test still reaches the behaviour it pins."
  - "Cards 9 and 11 against the code: walk each claim line by line against `internal/fabricengine/parenttips.go` and `internal/fabricengine/reconcile.go`, including which input reaches each branch once earlier checks pass."
---

The last two entries cover reading that is still undriven.
