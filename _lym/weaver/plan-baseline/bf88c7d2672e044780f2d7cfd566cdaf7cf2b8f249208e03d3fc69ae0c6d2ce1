# Card 27 — beam-dobby-rules

**Create:**
- `internal/beamcli/dobbyrules.go`
- `internal/beamcli/dobbyrules_test.go`
- `plan:internal/beamcli#noteFacts` -> `type noteFacts struct`
- `plan:internal/beamcli#noteTriaged` -> `func noteTriaged(f noteFacts) bool`
- `plan:internal/beamcli#filingRunFacts` -> `type filingRunFacts struct`
- `plan:internal/beamcli#filingRunInFlight` -> `func filingRunInFlight(f filingRunFacts) bool`
- `plan:internal/beamcli#ownerArchiveFacts` -> `type ownerArchiveFacts struct`
- `plan:internal/beamcli#ownerArchiveSlug` -> `func ownerArchiveSlug(f ownerArchiveFacts) string`
- `plan:internal/beamcli#landedPairFacts` -> `type landedPairFacts struct`
- `plan:internal/beamcli#landedPairReason` -> `func landedPairReason(f landedPairFacts) string`
- `plan:internal/beamcli#leftoverFacts` -> `type leftoverFacts struct`
- `plan:internal/beamcli#leftoverRequest` -> `func leftoverRequest(f leftoverFacts) pairteardown.Request`
- `plan:internal/beamcli#taskPairFacts` -> `type taskPairFacts struct`
- `plan:internal/beamcli#isTaskPair` -> `func isTaskPair(f taskPairFacts) bool`
- `plan:internal/beamcli#statusFacts` -> `type statusFacts struct`
- `plan:internal/beamcli#statusWorktrees` -> `func statusWorktrees(f statusFacts) []string`
- `plan:internal/beamcli#TestDobbyRules` -> `func TestDobbyRules(t *testing.T)`

**Edit:**
- `internal/beamcli#triageNotes`
- `internal/beamcli#filingRunsInFlight`
- `internal/beamcli#ownerArchiveBeforeRefusal`
- `internal/beamcli#landedPairStays`
- `internal/beamcli#tearDownLeftover`
- `internal/beamcli#hubStopWorktrees`
- `internal/beamcli#dobbyStatus`
- `cmd/lym#fileLengthRatchet`

**Uses:**
- `internal/beamcli/doc.go`
- `internal/beamcli#leftoverPairStays`
- `internal/beamcli#haltedReviewPairStays`
- `internal/beamcli#hubDobbyDepsStarting`

**After:**
- `26-beam-rig`

**Intent:**
Move the dobby's rules that `internal/beamcli`'s tests reach only through a real hub (D2) into pure functions in the new production file `internal/beamcli/dobbyrules.go`.

- Intake triage coverage: `noteFacts` holds a task's kind, status and recurrence; `noteTriaged` reports an open, non-recurring note, the filter `triageNotes` applies.
- Filed-by-run-in-flight: `filingRunFacts` holds whether the filer's board status is a run status and the `runfsm` state its records judge to; `filingRunInFlight` reports false for a non-run status and for a landed, cancelled, halted or paused run, true otherwise.
  `filingRunsInFlight` keeps its reads, their episode logs and its once-per-filer memo, reading a filer's run only for a run status as today.
- Owner-archive skip: `ownerArchiveFacts` holds the worktree's and the prime's names; `ownerArchiveSlug` gives `""` for the prime and the worktree's name otherwise, the subject `ownerArchiveBeforeRefusal` asks `orchcli.UnderOwnHold` about before it archives.
- Leftover pair class: `landedPairFacts` holds whether what the pair reviews stands, whether its tips were read and are on origin, and whether a landing it carries is owed; `landedPairReason` returns the reason it stays, in today's order, or `""`.
  `landedPairStays` reads in today's order and calls it after each read with the facts read so far, returning as soon as it gives a reason, so it reads nothing it did not read before; its git-off and gone-worktree skips stay at its site.
  `leftoverFacts` holds the leftover's kind and slug; `leftoverRequest` returns the teardown request `tearDownLeftover` builds for a landed, cancelled or halted review pair: remote, force for a cancelled one, landed for a landed or halted review, the ended verdict, and for a halted review no verdict, refuse-when-busy and the run record dropped.
  `tearDownLeftover` keeps its handed-over and orphan removals, its teardown run and its warning.
- Hub stop's split: `taskPairFacts` holds whether the pair's `_lym` junction is wired, whether its origin record was found and whether it carries the beam mark; `isTaskPair` reports a task pair: no junction, no record, or no mark.
  `hubStopWorktrees` keeps its skips, reads the origin only for a wired pair as today, and keeps its unreadable-pair errors.
- Dobby status rows: `statusFacts` holds the prime's name and each local beam's slug and root-driven flag; `statusWorktrees` returns the prime and every beam that is not root-driven, the worktrees `dobbyStatus` reads a view of.
- The root-hold reading of a beam with no owner moves no function: `hubDobbyDepsStarting`'s `Owner` seam passes the beam to `boardengine`'s `Effective` and `OwnedElsewhere`, a lower package's answer (D5), so only its test folds.
- `tearDownLeftover` lives in `internal/beamcli/dobbydeps.go`, ratchet-listed at its current length: the request it builds moves out, so the file shrinks, and its entry in `cmd/lym#fileLengthRatchet` is lowered to the length this card leaves (D8).
  The move assigns no deps field of `hubDobbyDepsStarting`, so the seam `test-cut-dobby-batten` relies on stays unset.

`TestDobbyRules` is in the new `tier0` file `internal/beamcli/dobbyrules_test.go`.
It is one table per function with literal expectations, holding the cases the `tier1` tests reach today: each note kind and status; each run status and state; the prime and a beam; each landed-pair reason and none; each leftover kind's request; each junction, record and mark; root-driven and self-driven beams.
These rules' tests are all `tier1` over real hubs (`TestHubIntakeDeps_ReadsTheBoard`, `TestTearDownLeftovers_…`, `TestOwnerArchiveBeforeRefusal_SkipsWhileAnAdoptCoversTheWorktree`, `TestHubStopWorktrees_SplitsBeamsFromTaskPairs`, `TestDobbyStatus_ShowsTheIdentityRefusal`), so the table is new (the overview's reading of D2); each keeps one wiring row in card 32 or 34.
The table adds under 0.1 seconds to one `tier0` run.

Bound: no moved function waits, sleeps, locks, spawns or assigns a deps field.

**ImpactSummary:** Seven production functions of `internal/beamcli` call new pure functions, signatures and outcomes unchanged; one ratchet entry in `cmd/lym` is lowered, no other package changes.
