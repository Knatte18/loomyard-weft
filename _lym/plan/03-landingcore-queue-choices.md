# Card 3 — landingcore-queue-choices

**Create:**
- `internal/landingcore/queue.go`
- `internal/landingcore/queue_test.go`
- `plan:internal/landingcore#JoinFacts` -> `type JoinFacts struct`
- `plan:internal/landingcore#JoinAnswer` -> `type JoinAnswer struct`
- `plan:internal/landingcore#JoinChoice` -> `func JoinChoice(f JoinFacts) JoinAnswer`
- `plan:internal/landingcore#HeldLandingFacts` -> `type HeldLandingFacts struct`
- `plan:internal/landingcore#HeldLandingCommit` -> `func HeldLandingCommit(f HeldLandingFacts) (string, bool)`
- `plan:internal/landingcore#LeadFacts` -> `type LeadFacts struct`
- `plan:internal/landingcore#LeadStep` -> `type LeadStep int`
- `plan:internal/landingcore#NextLeadStep` -> `func NextLeadStep(f LeadFacts) LeadStep`
- `plan:internal/landingcore#GateWatchFacts` -> `type GateWatchFacts struct`
- `plan:internal/landingcore#GateWatchAnswer` -> `type GateWatchAnswer struct`
- `plan:internal/landingcore#GateWatch` -> `func GateWatch(f GateWatchFacts) GateWatchAnswer`
- `plan:internal/landingcore#BisectionFacts` -> `type BisectionFacts struct`
- `plan:internal/landingcore#BisectionAnswer` -> `type BisectionAnswer struct`
- `plan:internal/landingcore#BisectionStep` -> `func BisectionStep(f BisectionFacts) BisectionAnswer`
- `plan:internal/landingcore#PrefixFacts` -> `type PrefixFacts struct`
- `plan:internal/landingcore#PrefixAnswer` -> `type PrefixAnswer struct`
- `plan:internal/landingcore#PrefixLanding` -> `func PrefixLanding(f PrefixFacts) PrefixAnswer`
- `plan:internal/landingcore#GatherFacts` -> `type GatherFacts struct`
- `plan:internal/landingcore#GatherAnswer` -> `type GatherAnswer struct`
- `plan:internal/landingcore#GatherStep` -> `func GatherStep(f GatherFacts) GatherAnswer`
- `plan:internal/landingcore_test#TestJoinChoice` -> `func TestJoinChoice(t *testing.T)`
- `plan:internal/landingcore_test#TestHeldLandingCommit` -> `func TestHeldLandingCommit(t *testing.T)`
- `plan:internal/landingcore_test#TestNextLeadStep` -> `func TestNextLeadStep(t *testing.T)`
- `plan:internal/landingcore_test#TestGateWatch` -> `func TestGateWatch(t *testing.T)`
- `plan:internal/landingcore_test#TestBisectionStep` -> `func TestBisectionStep(t *testing.T)`
- `plan:internal/landingcore_test#TestPrefixLanding` -> `func TestPrefixLanding(t *testing.T)`
- `plan:internal/landingcore_test#TestGatherStep` -> `func TestGatherStep(t *testing.T)`

**Edit:**
- `internal/landingshed#Finalize.joinQueue`
- `internal/landingshed#Finalize.landHeld`
- `internal/landingshed#Finalize.ownLandingCommit`
- `internal/landingshed#Finalize.holdsFixerChange`
- `internal/landingshed#Finalize.keepOutOfBatches`
- `internal/landingshed#Finalize.mergeNeedsSession`
- `internal/landingshed#Finalize.leadQueued`
- `internal/landingshed#Finalize.gateWatched`
- `internal/landingshed#Finalize.followTaskHead`
- `internal/landingshed#Finalize.bisectBatch`
- `internal/landingshed#Finalize.failAsCulprit`
- `internal/landingshed#Finalize.landPrefix`
- `internal/landingshed#Finalize.gatherBatch`
- `internal/landingshed#Finalize.queueHoldsFullBatch`
- `internal/landingshed#Finalize.runsDue`

**Extends:**
- `internal/landingcore/doc.go`

**Uses:**
- `internal/landingshed#takeBatchEntries`
- `internal/landingshed#memberStands`
- `internal/landingshed#judgeBatchGate`
- `internal/landingshed#joiningRun`
- `internal/landingshed#leaderTakesRun`

**After:**
- `2-landingcore-finalize-steps`

**Intent:**
Move the landing queue's choices that Finalize still decides inline over reads into `internal/landingcore` (D2's second bullet), as `PATTERN-landing`'s queue section states them.
The pure functions with tier0 rows already in `landingshed` stay where they are and the core takes their answers as facts:
`takeBatchEntries`, `memberStands`, `judgeBatchGate`, `decideQueueAction`, `joiningRun`, `leaderTakesRun`, `decideLead`, `chainBisection`, `stepAfterBisection`, `mayBuildChain`, `markRecords`, `memberMayLand`, `timeToFinalize` and `rowMedians`.

- `JoinChoice` holds `joinQueue`'s choice: no entry with no queue, when the landing needs GitHub or when that read failed; `trueMerge = !Squash || mode == merge-in`.
- `HeldLandingCommit` holds `ownLandingCommit`'s preference (the entry's landed commit while it is on the parent, then the newest landing, then the parent head, not own) and `landHeld`'s base (`commit^1` only when own).
- `NextLeadStep` holds the leader's order in `leadQueued`: held lands held, a merge that needs a session frees the lock, take the batch, lead only with two or more members, repeat when a run joined;
  with `holdsFixerChange`'s rule (an undecodable attempt record counts as holding a change), `keepOutOfBatches`'s condition (found with no outcome) and `mergeNeedsSession`'s (not clean, false with no seam).
- `GateWatch` holds late arrival in `gateWatched` and `followTaskHead`: the gate is watched only with a restart window, a sleeper and a batch below its size; a lone leader follows its task head;
  a stop counts only for a joiner while the gate failed and the context lives.
- `BisectionStep` holds `bisectBatch`'s and `failAsCulprit`'s choices: the leader holding a fixer change is the first suspect gated alone,
  a prefix verdict from `judgeBatchGate`, `passing == 0` fails the leader as culprit, otherwise the passing prefix lands and the rest is left out;
  a culprit whose spent attempts reach `FinalizeFixAttempts` ends spent, else its fixer runs.
- `PrefixLanding` holds `landPrefix`'s choices: left out unless every member stands (the leader by head only), rebuild when the parent head moved off the base or the move did not happen,
  a merge guard's dirty worktree stuck with the dirty-parent reason, and the ledger written only when `decideHandOff` says so.
- `GatherStep` holds `gatherBatch`'s wait: skip with no window, runs, queue, member seams or a batch size below two;
  end at the deadline, when its own entry is gone or has an outcome, the queue holds a full batch, no run is due or a pause covers it;
  the poll interval doubles to the 30-second ceiling while the due set is unchanged; and `runsDue`'s filter (same parent, running, past the last review row, no entry, arriving by the deadline).

Each function has one tier0 table in `internal/landingcore/queue_test.go` (tier0, package `landingcore_test`), with literal expected values; a row asserts the step or answer, never whole text.
`landingshed` keeps every read and seam call in its order and acts on the answer; no `Deps` field changes.
The batch take, the narrowed gate, a failing member, bisection and the culprit get no flow (D6): these rows and the kept pure functions' rows hold them,
and the existing wiring tests in `finalize_gather_test.go`, `finalize_gate_test.go` and `verifygate_integration_test.go` stay (D4).
A new paragraph in `internal/landingcore/doc.go` names the family.
`internal/landingshed/finalize.go` is not touched, so its ratchet entry stays.
The seven new tier0 tests add under 0.3 seconds to one tier0 run; card 2's raise covers the package's new tests.

**ImpactSummary:** Queue functions inside landingshed call the core with unchanged signatures; no caller outside landingshed and no Deps field changes.

**Commit:** 3: Move the landing queue's inline choices into internal/landingcore
