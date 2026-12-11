```yaml
lens: fix-claims
outcome: reported
```

Task: check the fix's factual claims against the code at HEAD (lens fix-claims).

Findings:

1. **LOW** — Card 5, step 6: "`outcomeClassOf` reads `gitrepo.ErrLeaseRejected` as `OutcomeRejected` (a case this card adds where the error does not already reach it)".
   - The claim holds as hedged. `ErrLeaseRejected` is a bare sentinel, `errors.New(...)` at `internal/gitrepo/push.go:30`. It does not wrap `ErrPushRejected`.
   - `outcomeClassOf` (`internal/fabricengine/executor.go:180-208`) has no case for it, so the card must add one. The card says so and lists `outcomeClassOf` under Edit.
   - Nothing is wrong. The "where the error does not already reach it" hedge is dead wording, because the case is always needed. You could drop the hedge.

2. **No finding** — Card 4, new sentence "the checkout is never detached there: `realignBolt` runs only with a base from `judgeBoltRealign`, which reads nothing on a detached HEAD".
   - It holds. All three `realignBolt` call sites sit behind a non-empty base check:
     - `runners.go:444`, `if action.Base != ""`;
     - `boltrealign.go:100-105`, `if base == ""` replays instead;
     - `boltrealign.go:126-136`, the same.
   - `judgeBoltRealign` returns empty `RealignFacts` on a detached HEAD (`boltrealign.go:69-80`, seen in context). An empty `RealignFacts` gives an empty base, so the replay path runs instead.

3. **No finding** — Card 2: "`fabriccore` is a leaf and renders no config key".
   - No file under `internal/fabriccore` imports `configengine`.

4. **No finding** — Card 9 test names.
   - `TestFabricProduction_ImportsNothingAboveFabric` (`imports_enforcement_test.go:186`) and `TestFabricTests_ImportNothingAboveFabric` (`:170`) exist in `internal/fabriccore`.
   - The `TestEnforcement_FabricVocabulary` reference was dropped from card 9's text, but the test still exists in `internal/lymcwd`. That is harmless.

5. **No finding** — Symbols named in card 5.
   - `Repo.CurrentSHA` (`gitrepo.go:146`), `Repo.UpstreamSHA` (`blobread.go:458`) and `Repo.UpdateRemoteBranchLeased(remote, branch, sha, expectSHA, ns)` (`push.go:418`) exist, and the call shape matches.
   - `Mutations.TakeReplayLosses` and `Mutations.AppendRef(kind, ref, detail)` exist. `fabriclayout.KindRemoteBranchUpdated` exists.
   - `CloneResult` embeds `fabriclayout.MutationRecord` (`clone.go:207-208`).
   - `runRule` takes a nil lock, per its doc comment in context.

6. **LOW** — Card 5 run paragraph: "`SyncOptions`, `now` and the rendered switch key go into the snapshot's facts before the rule's first answer".
   - `runRule` builds its own `Snapshot` and takes a start answer from `BoltSquashRule(Snapshot{})`. The Bolt pull reaches its facts through `boltPullRead` registered on the reader, and `runPull` seeds only `Path`.
   - Seeding facts into the snapshot before the first answer is not shown to be possible in `runRule` as it stands. The claim is unverified. The reader's `publishing` hook may carry it. A neutral wording would say the reader publishes them as the first field read. The card needs this to be true for the skip-switch row, because the rule's first answer must already see the switches.

Throwaway repositories created: none.

Tool calls made (2 of 6):
- One `grep`/`sed` batch. It looked for the test names, the `ErrLeaseRejected` definition, `configengine` imports in `fabriccore`, the `realignBolt` call sites, and the `gitrepo` and `Mutations` method signatures. My context did not hold those files.
- One `sed` batch. It read `runners.go:432-448` and `boltrealign.go:95-137` to confirm the base guard at each `realignBolt` call site. My context did not show those bodies.
