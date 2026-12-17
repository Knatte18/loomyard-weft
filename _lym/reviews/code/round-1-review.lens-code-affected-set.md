```yaml
lens: code-affected-set
outcome: reported
```

Task: lens `code-affected-set`, on what the diff's changes force outside the lines they touch.

## Affected set per change

1. **Tented clean merge-in dropped** (`internal/creelcli/smoke_broker_hostruns_test.go`)
   - Host verb: covered by `ACleanMergeConcludesInTheSameRun` (`internal/fabricengine/broadhostmerge_linux_test.go:195`).
   - Envelope writer: covered by the `committed: true` row in `internal/fabriccli/verbdecisions_test.go`.
   - Relay through `runBrokeredFabricMerge` (`internal/loomcli/brokerrun.go:195-199`) into `hostMergeAnswer` (`internal/fabriccli/tented.go:62-70`): the kept subtest runs the success path, but nothing asserts `committed` any more. **Not covered (finding 1).**
   - Function doc, "one call per step" and the order of the subtests: still fit. `requireMergeCommit` is still used.
2. **Tented refused continue over an unresolved conflict dropped** (same file)
   - Core refusal: covered by `internal/fabriccore/mergeflow_test.go:140`.
   - In-process verb: covered by `requireContinueRefused` (`internal/fabriccli/mergescenario_integration_test.go:112`).
   - Envelope: covered by `internal/fabriccli/verbdecisions_test.go:172`.
   - Relay of the refused run's answer (`internal/loomcli/brokerrun.go:188-190`, `internal/fabriccli/tented.go:97-98`): **not covered (finding 1).**
3. **Host merge subtests folded and renamed** (`broadhostmerge_linux_test.go`)
   - No document, test or fixture outside the file names an old subtest.
   - `pattern/PATTERN-tent-git-writes.md:165` names the top-level test, which keeps its name. Covered.
   - Every helper is still used.
4. **Stage-facts forms merged** (`broadhostgitrequest_linux_test.go`)
   - The `PATTERN-tent-git-writes` "Held by" lines name the top-level test, and the rules they back are still held. Covered.
   - `TestDecide` takes `Embedded` as input and is untouched.
5. **Documents describing the flow**
   - `pattern/PATTERN-tent-git-writes.md:234-237`, `pattern/PATTERN-strand-broker.md:141` and the doc of `TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker`: still true.
   - `docs/research/finalize-webster-gate-time.md:117-118` quotes 56 s and 31 s for the changed tests. It is a dated measurement report that says it is not kept current, and it recommends placement and a split call, not pruning. The diff does not act on it, so its `open` status and index entry stay right.
6. **Stencils, declared PATTERN changes, departure trailers**: none in the range, and none needed.
7. **Commit messages and change description**: checked against the set above. Findings 1 and 2.

## Findings

**1. MEDIUM, design: `internal/creelcli/smoke_broker_hostruns_test.go`, subtest `AConflictIsStagedAndContinued` (line 264)**
- Summary: the dropped refused continue was the only test of the `unresolved` list crossing the broker, and the dropped clean merge the only one asserting `committed` across it.
- Evidence:
  - `internal/loomcli/brokerrun.go:188-190` is a branch of its own. It attaches `{"unresolved": …}` to a failed run.
  - `internal/fabriccli/tented.go:97-98` is the only reader. It decodes that answer and passes it to `writeMergeEnvelope`.
  - My search of the tests in `internal/fabriccli`, `internal/creelcli`, `internal/loomcli`, `internal/strandbroker` and `cmd/lym` found no other test of `runMergeStepTented`, `hostMergeAnswer` or that branch. The only `KindFabricMerge` row in `internal/loomcli/brokerrun_integration_test.go:77-80` is the missing-policy refusal.
  - The tests commit `2a09544f1` relies on ("pinned by the host merge test and the merge core's tests") stop below the broker. `TestHostMerge_StepsActOnTheOwnBranchOnly` has no continue over an unresolved conflict at all.
  - No commit carries a `Loosened-Check:` trailer, and no other test holds the removed assertion.
- Effect: if either side of the relay broke, a tented writer would get a refusal without the paths to resolve, and no test would fail.
- Fix: put the refused tented continue back before `resolveAndContinue`, which costs one brokered run. Assert `"committed":true` on the output of the kept `requireStep(t, continueMerge)`, which costs no run.

**2. LOW, consistency: `_lym/landing/summary.md`, opening paragraph and the `internal/creelcli` bullet**
- Summary: the description says the change "keeps every assertion", which the diff does not bear out.
- Evidence: the `internal/creelcli` diff removes the `"committed":true` and `"unresolved":[…]` assertions on the tented calls. The same description's third bullet says those calls are dropped. The tests it names as pinning them do not cross the broker (finding 1).
- Fix: once finding 1 is fixed, correct the bullet to what is still dropped. Otherwise replace "keeps every assertion" with the assertions dropped and what still holds them.

## Tool calls

1. Searched the tree for the old and new subtest names and the test file names. My context's search had covered only some names and directories.
2. Searched `brokerrun.go` and the tests of the relaying packages for the `unresolved` answer. My context held only the head of `brokerrun.go`.
3. Searched the benchmark documents and the stand-in inventory for the changed tests; no hits. Neither was in context.
4. Read `runBrokeredFabricMerge`, the end-to-end section of `PATTERN-strand-broker`, the smoke test's doc comment and the rest of the broker-run table. None was in context.
5. Read the history of the `unresolved` relay and its assertion, to see whether they landed together; they did, in `8b174ba86`.
6. Read `PATTERN-research-preamble`, the rest of the gate-time study and its index entry, to judge whether the diff acts on the study. Only parts of the study were in context.

I created no throwaway repository.
