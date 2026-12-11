```yaml
lens: affected-set
outcome: reported
```

Lens: affected-set. For each card's change, I list everything that reads or asserts it and which cards cover it.

**Per change: what reads it, and which cards cover it**
- **Card 1, `ChainCommit` gains `CommitterName` and `CommitterEmail` in both packages, and `chainFieldCount` becomes 9.**
  - Readers: the conversion in `fabricengine/boltrealign.go:62`, the `want` literal and `!=` compare in `gitrepo/firstparentreads_integration_test.go:109-118`, the named literals in `fabriccore/boltrealign_test.go:34` and `fabriccore/boltsquashday_test.go:21`.
  - Covered: card 1 edits `TestFirstParentReads`. The named literals need no edit.
- **Card 3, new `ImportChain` and `ExpireUnreachableReflog` methods that call git.**
  - Readers: `cmd/lym/gitrepoboundary_test.go#gitrepoPinnedRunBoundMethods` and `gitrepo/doc.go`.
  - Covered by card 3.
- **Card 4, the reflog expiry after a realign.**
  - Readers: the `housekeeping.go` header, the `fabricengine/doc.go` lines 26-27, `pattern/PATTERN-fabric-boundary.md` `### Store housekeeping`, and the reconcile subtest.
  - Covered by cards 4 and 9, but card 9 covers only part of the Store housekeeping section (finding 3).
- **Card 5, new mutating verb `Bolt.Squash` and new result type `BoltSquashResult`.**
  - Readers: the `fabricengine/doc.go` mutation-record section (lines 75-84) and `cmd/lym/destructiveguard_test.go#destructiveGuardMutatingResultTypes` (157-177).
  - Not covered (finding 2).
- **Card 5, the banned token `.UpdateRemoteBranchLeased(` in a new file.**
  - Readers: `destructiveGuardAllowlist`, `fabricengine/doc.go:42`, and `PATTERN-fabric-boundary.md:98` (Destruction chokepoint).
  - Covered by cards 5 and 9.
- **Card 5, the new `Bolt` field `squash`.**
  - Readers: the `export_test.go` header. There are no `Bolt{...}` literals outside `NewBolt`.
  - Covered by card 5.
- **Cards 5 and 8, new fixture builder calls in fabricengine tests.**
  - Card 5 adds `hubforge.NewOneRepoHub` and `hubforge.CloneSecond`; card 8 adds `hubforge.SeedFabricConfig`.
  - Reader: `fabricengine/builderbudget_test.go#TestEngineTests_StayWithinTheBuilderCallCap`, cap 64.
  - Not covered (finding 1).
- **Card 6, the new kind `KindBoltSquash`.**
  - Readers: the `importance.go` lists, which the kind is deliberately kept out of, and the dobby doc's hub events list.
  - No test lists every kind, and no doc in `docs/` or `contracts/` lists kinds.
  - Covered by cards 6 and 7.
- **Card 7, new `Deps.BoltSquash`, `State.bolt_squash`, the daemon fields, the tick step and the loop's binary check.**
  - Readers: `loop.go` (`Deps`, `daemon`, the `loop` condition at :824, `tick`), the dobby doc (tenter policy line 649, the hub events section), and the `docs/overview.md` dobbyengine row (307) and daily-work paragraph (1022).
  - No reflective test covers `Deps`, and `State` is a tolerant record.
  - Covered by card 7.
- **Card 8, the new key `fabric.bolt_squash`.**
  - Readers: `template.yaml`, `ConfigSpec`, and `configreg_test.go:310`, which lists machine keys only, so a cross-pair key does not affect it.
  - No doc lists fabric's keys; the other files that name fabric keys are `pattern/PATTERN-fabric-boundary.md`, `pattern/PATTERN-pair-remote.md` and a research note, none of them a key list.
  - Covered by card 8.
- **Card 9, the new PATTERN entry and the changed fabric-boundary line.**
  - Readers: `PATTERN.md` and the background files.
  - Covered by card 9.

**Findings**

1. **BLOCKING, design.** Cards 5 and 8 push the engine tests past the fixture builder cap, and no card raises it.
   - Location: `internal/fabricengine/builderbudget_test.go:16` (`builderCallCap = 64`); the cards are 05-bolt-squash-verb and 08-squash-switch-wiring.
   - The package's test files already make exactly 64 builder calls today: `gitkit.RevParse` ×17, `gitkit.Git` ×15, `gitkit.CommitOnBare` ×10, `hubforge.OpenFabric` ×5, `gitkit.CommitFile` ×5, `gitkit.MustRun` ×4, `hubforge.CopyHub` ×2, `gitkit.CurrentBranch` ×2, `hubforge.AddPair`, `hubforge.AddPairWith`, `gitkit.IsAncestor` and `gitkit.BranchExists` ×1 each. `HermeticGitEnv` is exempt and `FixtureGitEnv` is a constant, not a call. None of the counted calls sits in a comment.
   - Card 5 adds `hubforge.NewOneRepoHub` and at least one `hubforge.CloneSecond`; card 8 adds `hubforge.SeedFabricConfig`. The tier0 cap test then fails at card 5's own card gate.
   - Fix: card 5 raises `internal/fabricengine_test#builderCallCap` by the calls its two-layout flow test adds, since the decision record requires that flow test. Card 8 checks the switch without a new builder call, or reuses a hub an existing test already builds.
   - Evidence: `builderbudget_test.go:13-22`, `scankit/buildercalls.go:18-25,71-100`, and the grep of fabricengine `*_test.go` builder calls.

2. **MEDIUM, consistency.** The squash verb's new result type is missing from the mutating-result table and the mutation-record contract.
   - Location: `cmd/lym/destructiveguard_test.go:157-177`; the card is 05-bolt-squash-verb.
   - `fabricengine/doc.go:75-84` says every mutating verb copies its recorder's snapshot into its result, and that its result type embeds `MutationRecord`, guarded by `TestMutationRecord_FabricengineProductionSource`.
   - `BoltSquashResult` does neither, and card 5 adds no row to `destructiveGuardMutatingResultTypes`. Its leased push is also not recorded, though `fabriclayout.KindRemoteBranchUpdated` exists at `mutation.go:36`.
   - Fix: `BoltSquashResult` embeds `MutationRecord` as its first field, the verb records `KindRemoteBranchUpdated` for the push, and card 5 adds the row `{"BoltSquashResult", "internal/fabricengine/boltsquash.go"}`.
   - Evidence: `doc.go:75-84`, `destructiveguard_test.go:157-177,275-296`, `mutation.go:36,147`.

3. **LOW, consistency.** Card 9 adds the new reflog expiry to the Store housekeeping section but leaves two lines in that section false.
   - Location: `pattern/PATTERN-fabric-boundary.md`, `### Store housekeeping`; the card is 09-pattern-docs-note.
   - The section opens with "Only `internal/fabricengine/housekeeping.go` runs `gc` or `repack` on them, deletes their local archive tags, or writes their `gc.*` and `maintenance.*` keys", which does not mention the expiry.
   - The bullet "Housekeeping is no destructive primitive …: it deletes reflog entries only past git's own default expiry" becomes false once card 4 expires unreachable entries at once.
   - Fix: card 9 rewrites both lines as well.
   - Evidence: the `### Store housekeeping` section of `PATTERN-fabric-boundary.md` as read in context; card 4's Intent.

Tool calls:
1. Grep for the fabric config keys in `.md` and `.yaml` files, for reflective `Deps` tests, for tests that list every hubevents kind, and for `State` shape tests. The manifest held no search for other readers of these.
2. Read the head of `dobbyengine/reflect_test.go`, the fabric, gitrepo and hubevents rows of `docs/overview.md`, the gitrepo boundary background, and other "only destructive file" claims. These are possible readers of the changed behaviour that the manifest did not cover.
3. Read lines 8-28 of `pattern/PATTERN-gitrepo-client-boundary.md`, to see whether it lists the CLI-bound gitrepo methods card 3 adds to.

I created no throwaway repositories.
