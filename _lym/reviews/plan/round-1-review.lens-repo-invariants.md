```yaml
lens: repo-invariants
outcome: reported
```

Task: repo-invariants lens. For each card I checked the seams, test tiers, doc text and card order it affects.

**Per card, each invariant checked**

- **Card 1**
  - Held: the struct conversion in `fabricengine#firstParentChain` (both structs keep the same fields in the same order); `TestFirstParentReads` stays tier1; `gitrepo/doc.go` is listed under Extends.
  - Held: no reflective seam test covers `ChainCommit`.
- **Card 2**
  - Held: its tests go in the existing tier0 file `fabriccore/boltsquashday_test.go`; `fabriccore/doc.go` is listed; it imports only `time`, so the leaf import set holds.
  - Note: its error "names the way forward card 5 words", but card 5 renders the key, so the wording comes from a later card. The handler owns that.
- **Card 3**
  - Held: `gitrepoPinnedRunBoundMethods` is listed; the new file is one tier (tier1); `gitrepo/doc.go` is listed; no new raw `r.run` site.
- **Card 4**
  - Held: the `housekeeping.go` header and `fabricengine/doc.go` line 27 are listed; the edited broad test stays tier1.
- **Card 5**
  - Held: `destructiveGuardAllowlist` is listed; `export_test.go` header is listed; `doc.go` line 42 is listed; the new file is one tier (tier1).
  - Broken: the builder-call cap (finding 1).
  - Broken: the mutation-record invariant and its result-type table (finding 2).
  - Broken: the `PATTERN-fabric-core` background text (finding 3).
- **Card 6**
  - Broken: the importance doc comment (finding 4).
  - Held: no test lists every hub event kind (only per-kind uses).
- **Card 7**
  - Held: no reflective test over `dobbyengine.Deps` or `State`; the new test file is tier0; `loop.go` is at 986 lines and the card adds about 9, so it stays under 1000; `dobbyengine/doc.go` (tenter policy line, hub events section) and `docs/overview.md` are listed.
- **Card 8**
  - Held: `dobbydeps.go` ratchet (the assignment joins an existing line); `configreg_test` lists only machine keys, so a cross-pair key leaves it untouched.
  - Broken: the builder-call cap, jointly with card 5 (finding 1).
  - At risk: the tier1 test names no file (finding 5).
- **Card 9**
  - Held: the `PATTERN.md` overview lines and the fabric-boundary background are listed.
  - Broken: `pattern/PATTERN-fabric-core.md` is not listed (finding 3).

**Findings**

1. **BLOCKING, design, cards 5 and 8:** `internal/fabricengine/builderbudget_test.go` — `TestEngineTests_StayWithinTheBuilderCallCap` fails once card 5 lands, so card 5 cannot pass its own tier0 card gate.
   - The fabricengine test files hold exactly 64 fixture builder calls today (17 `gitkit.RevParse`, 15 `gitkit.Git`, 10 `gitkit.CommitOnBare`, 5 `hubforge.OpenFabric`, 5 `gitkit.CommitFile`, 4 `gitkit.MustRun`, 2 `hubforge.CopyHub`, 2 `gitkit.CurrentBranch`, and one each of `AddPairWith`, `AddPair`, `IsAncestor`, `BranchExists`; `HermeticGitEnv` is exempt). The cap is 64.
   - Card 5's flow test adds `hubforge.NewOneRepoHub` and at least one `hubforge.CloneSecond`. Card 8's test adds `hubforge.SeedFabricConfig`.
   - No card lists `builderCallCap`.
   - Evidence: `builderbudget_test.go:16` (`const builderCallCap = 64`); `scankit/buildercalls.go:79-91`.

2. **BLOCKING, consistency, card 5:** `BoltSquashResult` breaks fabric's mutation-record invariant.
   - The squash verb force-pushes and realigns, so it is a mutating verb. `fabricengine/doc.go:75-84` says every mutating verb copies its recorder's snapshot into its result and its result type embeds `MutationRecord`.
   - `BoltSquashResult` carries only `Losses`. It does not embed `MutationRecord`, the leased push is not recorded (`fabriclayout.KindRemoteBranchUpdated` exists at `mutation.go:36`), and no row is added to `destructiveGuardMutatingResultTypes`.
   - The guard is table-driven, so it stays silent and the doc and `PATTERN-fabric-core` ("The executor records in `fabricengine.Mutations` what each effect did") are falsified.
   - Evidence: `cmd/lym/destructiveguard_test.go:157-177`; `fabricengine/doc.go:83`.

3. **MEDIUM, consistency, cards 5 and 9:** `pattern/PATTERN-fabric-core.md`, section "Execution stays in the engine" — it says "A destructive action runs only through `internal/fabricengine/destroy.go`".
   - Card 5 puts a leased force-push of origin's board ref in `boltsquash.go`, which the record's declared `PATTERN-fabric-boundary` text allows.
   - Card 9 updates only the fabric-boundary overview line and background, so the fabric-core background now contradicts the code. No card lists the file.

4. **LOW, consistency, card 6:** `internal/hubevents/importance.go`, the `Important` doc comment — it lists the kinds outside both importance lists: "a settled stop, a triage, a board write, an intake import or close, and a refused replay".
   - `KindBoltSquash` joins that set by design, but card 6 lists only `hubevents/doc.go` under Uses, so the comment goes stale.

5. **LOW, consistency, card 8:** `TestLoadConfig_ReadsTheBoltSquashSwitch` is tier1, but the card names no file for it.
   - `cmd/lym/tiertags_test.go:1-3` requires the test functions of one file to name one tier. Placing the test in an existing tier0 fabricengine test file would break `TestTierTags_OneTierPerTestFile`.

I created no throwaway repositories.

**Tool calls**

1. A grep across dobbyengine, beamcli and cmd/lym tests for reflective tests over `Deps`/`State`, the tiertags rule, every use of a hub event kind, and docs or backgrounds naming `destroy.go` or reflog expiry. My context had none of these.
2. A grep of what the reflective tests reflect on, the `PATTERN-hub-events` background and the importance text in `hubevents/doc.go`, to rule out a seam test and find kind lists. These were not read before.
3. The `docs/overview.md` package rows, `hubevents/doc.go` lines 18-30 and a grep of the `PATTERN-gitrepo-client-boundary` background, to check for doc text cards 3, 5 and 6 falsify. These were not read before.
