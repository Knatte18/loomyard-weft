---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "A prime file that does not parse is held by the fold as proposed, but the walk then fails at the prime's own worktree step, whose configsync.ReconcileAll parses the same file. The proposed row assertion of no error cannot hold, so the row asserts the walk's error ends with the prime way forward F7 adds, 'fix <file> or delete it, then re-run this command', beside the unchanged file, board, commit and stamp checks."
  - id: F4
    disposition: fixed-differently
    reason: "renamePrimeBeamValues also puts a held file back to its bytes from before the rename. Otherwise the partial rename (default to auto) stays uncommitted, and every later walk holds the file as an operator's uncommitted change. The fold lands on the third walk, not the second, because the fold runs inside the board write before addRenamedAccountLetters adds the letter. The test asserts the three walks."
  - id: F5
    disposition: fixed-differently
    reason: "hubreconcile may not import dotgit or lymcwd (hubreconcileAllowedImports in seam_enforcement_test.go), so the caller tells the prime's anchor. Geometry gains PrimeAnchor, which hubgeom.ReconcileGeometry fills through PrimeWithoutGit, and configAwaitsWalk stats each per-worktree module's file there. An empty PrimeAnchor skips the check: clone.go's fresh hub has no stamp, so its walk runs anyway."
  - id: F6
    disposition: fixed-differently
    reason: "The loomcli smoke fixtures (smoke_helpers_test.go providerlessPairsRegistration and verbsStubProviderRegistration) stay on SeedConfig. They seed before hubforge.AddPair, so the pairs fork holding the seed as their own layer, and their tests read only in the pairs. orchcli's refusal_integration_test.go, which wrote orch.yaml into the prime's anchor and failed on the branch, moves to SeedBoltConfig too."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: disputed
    ground: premise false
    rebuttal: "Every Dirs the finding names loads a hub-wide module. The heddle derived layer loads agentconfig (HubWide true), and WiredNames loads fabric (HubWide true). configengine.LayerFile never gives a worktree file for a hub-wide module when Board is set, whatever Prime holds. So no prime worktree file reaches these loads, and Prime would change nothing. A subagent made the proposed change, and it was reverted."
    evidence:
      - internal/configengine/layers.go:196
      - internal/configreg/configreg.go:157
      - internal/configreg/configreg.go:169
      - internal/heddleengine/agentdefaults.go:29
      - internal/fabricengine/junctionnames.go:102
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed-differently
    reason: "The proposed sentence repeats its own bold lead-in ('Every module, not `beam` alone.'), so the bullet now reads 'The prime's whole weft config moves into the Bolt checkout.' lym loom validate-description passes."
---

# Round 1 fixer-report

## Changes

- **F1** (`86a10b479`): `commitSandboxConfig` (internal/hardencli/cli.go) now writes `friction.model` into the Bolt checkout's `loom.yaml` at the default layer.
  It commits it there through `fabricengine.NewBolt(boardDir).PullThenCommitWritten`, and a skipped pull is returned as an error.
  hardencli already imports fabricengine, so the Bolt write path needed no new import.
  The verb's help text, the package doc and `hardenshed.SandboxDeps.CommitOverride`'s doc now name the Bolt checkout.
  The review said no test drives this path, but `TestSandboxVerbs` (cli_integration_test.go) does, and it failed on the branch.
  It now reads the Bolt checkout's `loom.yaml` and checks that it is committed.
  Red-checked: with `commitSandboxConfig` returning early, the test failed on the missing override.
- **F2** (`508199bfd`, `9d56042fa`): `LoadConfig` checks per-task values from every layer, the Bolt `beam.yaml` included.
  A refusal of a value that comes from the Bolt file wraps the error with that file and `lym config beam --layer default --set <key>=<value>` from the hub's prime worktree.
  Without that, a pair's way forward would only cover the value in its own file.
  This last part came from the self-check.
  - `TestDispatchLayers` gains the proposed row: `autonomy=maybe` from the prime with no layer is refused, and the board file keeps its seed.
  - The `TestLoadConfig` row that pinned the old skip ("a per-task value the default layer alone holds loads unchecked") now expects the refusal and the hub file's command.
  - Red-checked: with the skip put back, both rows failed. With the wrap disabled, the `TestLoadConfig` row failed on the missing `--layer default` command.
- **F9** (`968ab9bd2`): the `ReinterpretPullRequestMergeIn` doc now says the beam load's per-task check, which covers the hub file, refuses a merge-in there.
- **F3, F4, F5, F7, F10** (`17f342b51`, docs in `356790fa3`):
  - F3: `foldPrimeConfig` holds a prime file that does not parse (`yamlengine.LeafPaths`), leaves it in place, sets `deferred` and warns with the way forward "fix or delete <file>".
    `foldPrimeFile` returns a `*configsync.FileError` for a board file that does not parse, so `boardErrorFor` names the file and the default-layer command.
    `TestEnsure_LeavesAPrimeBeamFileItMustNotCommitInto` gains an `UnparseableFile` row; see the F3 disposition.
    Red-checked: with the parse hold removed, the row failed on the fold's plain error.
  - F4: `renamePrimeBeamValues` returns `held` and, when held, puts the file back.
    `foldPrimeConfig` then skips the fold and sets `deferred`.
    `TestEnsure_RenamesLegacyAccountValuesToListedLetters` gives the prime `account: 3` again and asserts three walks: held, then renamed in the prime, then folded with `account: C`.
    Red-checked: with the held branch disabled, the test failed on six assertions.
  - F5: `Geometry.PrimeAnchor` and `configAwaitsWalk` (walk.go) replace `repoDefaultAbsent`.
    `hubgeom.ReconcileGeometry` fills the anchor through `PrimeWithoutGit`, and a failure is logged and leaves it empty.
    `TestEnsure_FoldsThePrimesConfigIntoTheBoard` gains a walk under a current stamp after an older build's commit restores the prime's `beam.yaml`.
    The walk must fold that file.
    Red-checked: with the prime check disabled, the assertions failed.
  - F7: `WorktreeError.Prime` is set in `walkHub` on the prime's `reconcileWorktree` failure.
    `Error()` then names only "fix <file> or delete it, then re-run this command".
    `TestWorktreeError_NamesTheFileAndTheWayForward` gains a prime row.
    Red-checked: with the case disabled, the row and the `UnparseableFile` row failed.
  - F10: `commitPrimeFold` logs a landed commit whose step returned an error, and returns nil.
  - Docs: `primeFold.deferred`, `foldPrimeConfig`, `walkHub`, `reconcileHubWide`, `Ensure`, the package doc (doc.go) and `walkOutcome.foldDeferred` name every reason a file is held and the prime file's mark on the stamp.
    The package doc and `walkOutcome` updates came from the self-check.
- **F6** (`f91408086`, `210c08a88`): `hubforge.SeedBoltConfig` writes and commits each module's file in the Bolt checkout.
  It replaces webstercli's `seedBoltConfig` and reedcli's `seedBoltReedConfig`.
  The orchcli smoke tests (smoke_cycle_test.go, smoke_live_test.go) and loomcli's integration_parkedresume_test.go move to it, and so does orchcli's refusal_integration_test.go.
  `SeedConfig`'s doc says the prime loads its file only once a walk folds it.
  `PrimeRecords`' doc points at `SeedBoltConfig` (self-check).
  The moved fixtures were not red-checked one by one.
  orchcli's refusal test failed with the prime-anchor seed and passes with the Bolt seed.
  The orchcli smoke tests and the loomcli smoke and parked-resume tests that run above tier1 were not run in this round.
- **F11**: `_lym/landing/summary.md` design bullet; see the disposition. This file is under `_lym` and is not committed by this round.

Verify-gate repair: the F5 assertion set `PrimeAnchor` from `h.WeftBase`, a bare fabric-vocabulary token that `TestEnforcement_FabricVocabulary` refuses in hubreconcile's tests.
It now uses the prime's records checkout, which is the prime's anchor in that anchor-"." hub.

Gate: `lym gate test --upto 1` passed over configcli, dobbyengine, hardencli, hardenshed, hubgeom, hubreconcile, hubforge, webstercli, reedcli, orchcli and loomcli.
Tiers above tier1 were not run.
`lym loom lint-comments` and `lym loom validate-description` pass.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, hubreconcile doc.go:12 stamp staleness omits the prime file: fixed.
- fix-code-consistency, LOW, doc.go:41, doc.go:105-107 and decide.go:21 name only uncommitted changes as a hold reason: fixed.
- fix-code-consistency, LOW, hubforge hub.go `PrimeRecords` doc points at SeedConfig for every seed: fixed.
- fix-proposal, MEDIUM, F2's refusal of a Bolt-file value gives a way forward that only covers one worktree: fixed (the hub file's command is appended).
- fix-proposal, LOW, F11's proposed sentence repeats its heading: fixed (F11 fixed-differently).

## Disputed

- F8, premise false: see the frontmatter's rebuttal and evidence.

## Deferred

None.

## Rulings

None.
