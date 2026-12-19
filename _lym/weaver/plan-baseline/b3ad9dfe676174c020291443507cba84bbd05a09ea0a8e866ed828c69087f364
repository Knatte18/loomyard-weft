# Card 13 — fabriccore-anchor-remove-rules

**Create:**
- `internal/fabriccore/anchorguard.go`
- `internal/fabriccore/anchorguard_test.go`
- `internal/fabriccore/removeverdict.go`
- `internal/fabriccore/removeverdict_test.go`
- `plan:internal/fabriccore#AnchorOwnerFacts` -> `type AnchorOwnerFacts struct`
- `plan:internal/fabriccore#AnchorCheckStep` -> `type AnchorCheckStep int`
- `plan:internal/fabriccore#AnchorOwnerRefusal` -> `func AnchorOwnerRefusal(f AnchorOwnerFacts) (AnchorCheckStep, string)`
- `plan:internal/fabriccore#RemoveRequestFacts` -> `type RemoveRequestFacts struct`
- `plan:internal/fabriccore#RemoveRequestChoice` -> `type RemoveRequestChoice struct`
- `plan:internal/fabriccore#RemoveRequest` -> `func RemoveRequest(f RemoveRequestFacts) RemoveRequestChoice`
- `plan:internal/fabriccore#AnchorFailFacts` -> `type AnchorFailFacts struct`
- `plan:internal/fabriccore#AnchorFailOutcome` -> `type AnchorFailOutcome int`
- `plan:internal/fabriccore#AnchorFailChoice` -> `func AnchorFailChoice(f AnchorFailFacts) AnchorFailOutcome`
- `plan:internal/fabriccore#RemoveVerdictFacts` -> `type RemoveVerdictFacts struct`
- `plan:internal/fabriccore#RemoveVerdict` -> `func RemoveVerdict(f RemoveVerdictFacts) (string, string)`
- `plan:internal/fabriccore#RemoveOriginUnreachable` -> `func RemoveOriginUnreachable(remoteNotConfigured bool) bool`
- `plan:internal/fabriccore_test#TestAnchorOwnerRefusal` -> `func TestAnchorOwnerRefusal(t *testing.T)`
- `plan:internal/fabriccore_test#TestAnchorFailChoice` -> `func TestAnchorFailChoice(t *testing.T)`
- `plan:internal/fabriccore_test#TestRemoveVerdict` -> `func TestRemoveVerdict(t *testing.T)`

**Edit:**
- `internal/fabriccli#refuseAnchorChange`
- `internal/fabriccli#refuseForeignOwner`
- `internal/fabriccli#refuseUnfinishedRun`
- `internal/fabriccli#moveAnchor`
- `internal/fabriccli#removeVerdict`
- `internal/fabriccli#stoppedRemoveRefusal`
- `internal/fabriccli#stopsRemoval`
- `internal/fabriccli#reconcileForRemove`
- `internal/fabriccli#remover.run`
- `internal/fabriccli#remover.settleGonePair`
- `internal/fabriccore/doc.go`

**Delete:**
- `internal/fabriccli#TestRemoveVerdict`

**Uses:**
- `internal/fabriccli/doc.go`

**Extends:**
- `docs/benchmarks/test-cut-landing-fabric.md`

**After:**
- `10-fabriccore-destroy-ownership`
- `11-fabriccore-host-git-rules`
- `12-fabriccore-engine-misc-rules`

**Intent:**
Move the fabric-verb rules `internal/fabriccli` decides over what it read into `internal/fabriccore` (D3): the anchor change choices `TestChangeAnchor` proves through `anchorFake`'s fabric, board and lock seams,
and remove's and reconcile-for-remove's choices.
The CLI's own choices stay pure functions in `fabriccli` with their tables: the role guard, the envelope, the merged-PR and open-PR-head reads, `refuseLiveDobbies`, `dobbyWorktrees` and the relay and dobby-start mapping, whose facts come from reed, dobbies, hibernation, relay and gates.

- `AnchorOwnerRefusal` holds `refuseAnchorChange`'s, `refuseForeignOwner`'s and `refuseUnfinishedRun`'s rules over the move record, the foreign owner, the driver lock,
  the upstream anchor (a move to it goes through; otherwise the refusal, the prime's adopt wording and the upstream-marker way forward) and the unfinished runs, each refusal in its words.
  It is staged, as the overview's staged-facts decision sets: its facts carry each answer read so far, and it answers either a refusal or the `AnchorCheckStep` due next,
  in today's order of `refuseAnchorChange` (anchor.go:212-251): move record and foreign owner, then the reed check, then the driver lock, then the batten check, then the unfinished runs.
  The CLI keeps the reed and batten reads and checks of `refuseAnchorChange` and makes them when the core names their step, so a worktree that trips two checks still gets the refusal it gets today.
- `AnchorFailChoice` holds `moveAnchor`'s `fail` choice (the move record stands: no dobby start; a read error; else restart the ended dobbies) and the `Finish` error's mapping to the push error when no record is left.
- `RemoveVerdict` holds `removeVerdict`, `stoppedRemoveRefusal` and `stopsRemoval`: unreachable, owned elsewhere or done, the entry's state, and the stopped refusal that skips busy records and shared branches and the slug's own gone branches.
  It returns the verdict and the refusal text in its words.
- `RemoveRequest` holds `remover.run`'s and `remover.settleGonePair`'s choices over what they read:
  a verdict of ended or owned elsewhere asks a local removal and drops `--remote` with its notice; any other asks the ordinary request with `QuietWait`, `RefuseWhenBusy` and `QuietAtQuestion`;
  and a pair not found with `--remote` goes to the gone pair's settle, whose failure keeps its rerun words.
  It is staged over `remover.run`'s reads (remove.go:63-94): a gone task worktree asks no reconcile and reads as unreachable;
  an unreachable report asks the local reading;
  a reconcile or local-reading error is refused, in its words, with its `lym fabric remove <slug>` rerun, the facts carrying the read's error so the refusal still wraps it.
  `TestRemoveVerdict`'s table holds a row for each of these three choices.
- `RemoveOriginUnreachable` holds `reconcileForRemove`'s rule that a remote not configured reads as unreachable; any other error is still refused by the CLI,
  which `TestReconcileForRemove_FailsWhenTheRecordsRepositoryIsMissing` keeps testing.
- `fabriccore#RefuseRemoval`, `Removal` and `ClassifyEntry` already hold the neighbouring rules and stay.

Tests, tier0 in package `fabriccore_test`, literal expected values:
`internal/fabriccore/anchorguard_test.go` is tier0.
`internal/fabriccore/removeverdict_test.go` is tier0.
`TestAnchorOwnerRefusal` and `TestAnchorFailChoice` in `anchorguard_test.go`, and `TestRemoveVerdict` in `removeverdict_test.go`, one table each;
`TestRemoveVerdict`'s table also holds `RemoveRequest`'s and `RemoveOriginUnreachable`'s rows, with a field naming the function a row asks.
A row asserts the verdict, the next step, the request's fields or the refused fact, and the verb its way forward names.
These rows hold the rules of `TestChangeAnchor`'s rows over the fabric, board and lock seams and of `TestRemover`, which card 22 deletes once card 14's flows run them through real state.
`fabriccli`'s own `TestRemoveVerdict` (`remove_test.go`) is deleted on this card: its rule is now `fabriccore`'s `TestRemoveVerdict` rows, and the CLI's `removeVerdict` only hands the facts in.
Raise `internal/fabriccore`'s count with `lym gate baseline raise github.com/Knatte18/loomyard/internal/fabriccore --reason <why>` when these tests take it past its merge-base count, and add the line to the figures file (D8).
`internal/fabriccore/doc.go` gains the families cards 10 to 13 move: the destroy gate's ownership checks, the host git and routing rules, rescue, config changes, leftovers, archive tags, pair completeness, anchor change ownership and remove's verdict.
The three tables add under 0.1 seconds to one tier0 run.

**ImpactSummary:** Eight fabriccli functions take their choice from fabriccore with unchanged signatures and words; the CLI's reed, dobby and relay checks and every verb's output stay as they are.

**Commit:** 13: Move the anchor change and remove rules of fabriccli into fabriccore
