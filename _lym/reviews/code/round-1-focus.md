---
round: 1
focus:
  - "Resume pass end to end: trace `lym batten run --resume-parked` through batten's pre-run, catch-up, Run-Shed, the inner `lym loom start` and the driver it spawns. Does every act or state check on that path see the park set aside where it must, and does the flag set aside `Parked` alone, including together with `--continue-pass`, `--no-reopen` or a batten run already paused or halted?"
  - "Flag admission: do both verbs refuse an undriven run before any write, fetch or spawn that the refusal should precede? Does loomcli's import of battencli for the dobby-state read fit the repository's module and layering constraints?"
  - "Run-Shed respawn reset (`internal/battenshed/innerrun.go`): with the count and `parkResumeSpent` held where they are, does a resume pass spawn the child once past `respawnCap` across memory load and save, ticks, and a process that parks again?"
  - "Goto of a parked run: is the `AdmitRunning` decision safe against a driver or batten pass starting between the lock probes and the written move? What does each refusal (driver lock held, batten lock held, unreadable mark, goto guard) name as its way forward, and can that way forward be followed from a parked run?"
  - "Park-mark clear (`pairteardown.ClearParkMark`): walk a failed write, a failed commit and a crash between them, with and without the Plan-Write settle. Does the same goto repair each state, and does the settle condition match D6 when retried or when the mark is already absent?"
  - "Cancel and discard: does every path that D6 says clears the mark and sets `Park` aside do so, including discard, a pair on another machine, a cancel with removal, and the push of the cleared record? Does the warn-only failure agree with the answer key?"
  - "Park-mark reads (`internal/pairteardown/runread.go`, `internal/fabricengine/originreads.go`): which readers of `ReadRun` now fail or change verdict on an absent records checkout, a missing or undecodable record, a branch-name candidate or anchor mismatch, or a stale mark beside a child that is running again?"
  - "Parked in `runfsm` consumers: does any view, board text or verb that switches over the states or reasons handle `Parked` and `parked` wrongly or not at all? Does the refusal's way forward match D6 for both `lym batten run` and `lym loom resume`?"
  - "Tests and docs: does each new refusal and goto named in the Goal have a test that reaches it, and do changed existing tests keep their checks? Do the docs and specs the repository ties to a new run state, flag or goto admission land in this diff, and do the change description's claims hold against the code?"
---

Scope is the `## Goal` list of the parts of D6 this task builds, not D6 whole.
D6's dobby behaviour beyond what the Goal names belongs elsewhere.
