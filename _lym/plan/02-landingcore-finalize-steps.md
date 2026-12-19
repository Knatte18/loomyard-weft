# Card 2 — landingcore-finalize-steps

**Create:**
- `internal/landingcore/doc.go`
- `internal/landingcore/stop.go`
- `internal/landingcore/finalizesteps.go`
- `internal/landingcore/finalizesteps_test.go`
- `internal/landingcore/leaf_enforcement_test.go`
- `internal/landingcore/testmain_test.go`
- `plan:internal/landingcore#StopKind` -> `type StopKind int`
- `plan:internal/landingcore#Stop` -> `type Stop struct`
- `plan:internal/landingcore#PassFacts` -> `type PassFacts struct`
- `plan:internal/landingcore#PassStep` -> `type PassStep int`
- `plan:internal/landingcore#NextPassStep` -> `func NextPassStep(f PassFacts) PassStep`
- `plan:internal/landingcore#ParentSyncFacts` -> `type ParentSyncFacts struct`
- `plan:internal/landingcore#ParentSync` -> `func ParentSync(f ParentSyncFacts) Stop`
- `plan:internal/landingcore#DirtyParentFacts` -> `type DirtyParentFacts struct`
- `plan:internal/landingcore#DirtyParentReason` -> `func DirtyParentReason(f DirtyParentFacts) string`
- `plan:internal/landingcore#OriginEntry` -> `type OriginEntry struct`
- `plan:internal/landingcore#ReconcileFacts` -> `type ReconcileFacts struct`
- `plan:internal/landingcore#ReconcileStop` -> `func ReconcileStop(f ReconcileFacts) Stop`
- `plan:internal/landingcore#ConfigNoticeFacts` -> `type ConfigNoticeFacts struct`
- `plan:internal/landingcore#ConfigChangeNotice` -> `func ConfigChangeNotice(f ConfigNoticeFacts) string`
- `plan:internal/landingcore#LandFacts` -> `type LandFacts struct`
- `plan:internal/landingcore#LandHalt` -> `func LandHalt(f LandFacts) Stop`
- `plan:internal/landingcore#ParentMergeFacts` -> `type ParentMergeFacts struct`
- `plan:internal/landingcore#ParentMergeChoice` -> `type ParentMergeChoice struct`
- `plan:internal/landingcore#ParentMergeOutcome` -> `func ParentMergeOutcome(f ParentMergeFacts) ParentMergeChoice`
- `plan:internal/landingcore_test#TestNextPassStep` -> `func TestNextPassStep(t *testing.T)`
- `plan:internal/landingcore_test#TestParentSync` -> `func TestParentSync(t *testing.T)`
- `plan:internal/landingcore_test#TestDirtyParentReason` -> `func TestDirtyParentReason(t *testing.T)`
- `plan:internal/landingcore_test#TestReconcileStop` -> `func TestReconcileStop(t *testing.T)`
- `plan:internal/landingcore_test#TestConfigChangeNotice` -> `func TestConfigChangeNotice(t *testing.T)`
- `plan:internal/landingcore_test#TestLandHalt` -> `func TestLandHalt(t *testing.T)`
- `plan:internal/landingcore_test#TestParentMergeOutcome` -> `func TestParentMergeOutcome(t *testing.T)`
- `plan:internal/landingcore#TestLeafInvariant_StandardLibraryOnly` -> `func TestLeafInvariant_StandardLibraryOnly(t *testing.T)`
- `plan:internal/landingshed#stopEnding` -> `func stopEnding(ctx context.Context, producer string, s landingcore.Stop) *ending`

**Edit:**
- `internal/landingshed#Finalize.Call`
- `internal/landingshed#Finalize.detachedStop`
- `internal/landingshed#Finalize.mergeUnlocked`
- `internal/landingshed#Finalize.landUnderLock`
- `internal/landingshed#Finalize.syncParent`
- `internal/landingshed#Finalize.dirtyParentReason`
- `internal/landingshed#DirtyParentRefusal`
- `internal/landingshed#reconcileVerdict`
- `internal/landingshed#reportVerdict`
- `internal/landingshed#endedReason`
- `internal/landingshed#stoppedReason`
- `internal/landingshed#reentryAfter`
- `internal/landingshed#Finalize.configChangeNotice`
- `internal/landingshed#Finalize.landCheck`
- `internal/landingshed#landHaltReason`
- `internal/landingshed#Finalize.mergeParent`
- `internal/landingshed#Finalize.judgeParentMerge`
- `internal/landingshed#Finalize.rebaseAfterParentMerge`
- `internal/landingshed#Finalize.landedDiffEmpty`
- `internal/landingshed#landingshedAllowedImports`
- `internal/landingshed/doc.go`
- `cmd/lym#fileLengthRatchet`
- `docs/overview.md`

**Extends:**
- `pattern/PATTERN-leaf-packages.md`
- `docs/benchmarks/test-cut-landing-fabric.md`

**Uses:**
- `internal/fabriccore/leaf_enforcement_test.go`
- `internal/loomcore/testmain_test.go`
- `internal/testkit/scankit#AssertImportAllowlistNoStale`
- `internal/testkit/scankit#AssertNoImports`
- `internal/landingshed#decideQueueAction`
- `internal/landingshed#decideHandOff`

**Intent:**
Create the leaf package `internal/landingcore` (D2, D10) and move Finalize's step choices into it, the first family of D2.
The overview's staged-facts decision sets the method every rule card of the core follows.

Package and its guards:

- `internal/landingcore/doc.go` opens the package doc: the core holds the rules `internal/landingshed` decides over what Finalize, PR review, the fixer and ahead-align read,
  as functions from plain facts in the core's own types, never a type of a package that reads the hub;
  its outputs are a choice, a refusal with its way forward, or a step the caller acts on;
  where a choice turns on reads made one after another, the facts say which read is due next.
  It imports only the standard library, runs no git, starts no process, touches no filesystem and takes no lock.
  Each later core card adds one paragraph naming its family.
- `Stop` and `StopKind` (in `stop.go`) are the ending every core rule returns where Finalize ends a call: none, halt, stuck, transient or fail, with the reason text and the halt kind's name as a string.
  `landingshed.HaltKind` is a string type, so a `Stop`'s halt kind name converts to it as `HaltKind(name)` with no table,
  and the caller hands each name in as a fact, `string(HaltX)`, so the core declares none.
- `stopEnding`, new in `landingshed`'s `stuck.go`, maps a `Stop` onto `halt`, `stuck`, `fail` or `landingHalt` by its kind and adds no wording; a none `Stop` gives nil.
  A fail or transient `Stop` ends in `fail` with `errors.New` of the reason, the transient one first marked `shedengine.TransientGitTransport`;
  where the moved code wraps an error it read, the caller keeps building that error, so its chain stays.
  Each moved choice's caller hands `stopEnding` the core's `Stop`,
  except where the moved code logs a field with its warning, such as `"error", err`: that caller keeps calling `stuck` with the core's reason and the field.
  The helpers `halt`, `stuck`, `fail`, `landingHalt`, `lockEnding` and `gateEnding`, and every caller of them outside the moved functions, stay as they are.
- `internal/landingshed/doc.go` gains one line: `internal/landingcore` decides the rules this package reads the facts for, and this package reads the hub and acts on the answer.
- `internal/landingcore/leaf_enforcement_test.go` is tier0, package `landingcore`, modelled on `internal/fabriccore/leaf_enforcement_test.go`:
  `TestLeafInvariant_StandardLibraryOnly` calls `scankit.AssertImportAllowlistNoStale` over `internal/landingcore` with no module import allowed,
  then `scankit.AssertNoImports` refusing `os`, `os/...`, `io/ioutil`, `io/fs`, `syscall`, `net` and `net/...`,
  and carries `//lym:guard` and `//lym:watch internal/landingcore/*.go internal/testkit/scankit/*.go`.
- `internal/landingcore/finalizesteps_test.go` is tier0.
- `internal/landingcore/testmain_test.go` is an untagged support file of package `landingcore_test` running the package under `testmain.Main`, as `internal/loomcore/testmain_test.go` does.
- `internal/landingshed#landingshedAllowedImports` in `seam_enforcement_test.go` gains `github.com/Knatte18/loomyard/internal/landingcore`, which this card's production code imports, so the no-stale allowlist holds.
- `pattern/PATTERN-leaf-packages.md` gains a `## \`internal/landingcore\`` section after `## \`internal/loomcore\``:
  imports only the standard library and does no I/O; it holds Finalize's, PR review's, the fixer's and ahead-align's decisions as functions from plain facts,
  and `internal/landingshed` reads the hub, hands the facts in and acts on the result.
  No PATTERN entry is added or changed (D10).
- `docs/overview.md`'s module tree gains an `internal/landingcore/` row beside `internal/landingshed/`, worded as the `internal/loomcore/` row is,
  and the `internal/landingshed/` row says that the core decides and landingshed reads and acts.

The family (D2's first bullet), each a pure function with one tier0 table whose expected values are literals:

- `NextPassStep` answers the next step of `Finalize.Call` and `landUnderLock` from the facts read so far:
  the pass order (merge with no lock, change stop, join, pre-verify and its `again` loop, gather only off the front with no pre-verified head, then land under the lock);
  `mergeUnlocked`'s skips (entry landed at the task head and an ancestor of the parent, parent holds the work, the owed-local take, a transport error marked transient, the fixer baseline rebase after the merge);
  `detachedStop`'s three answers (dirty, no marker, marker);
  lock-first (wait for the parent's push before the lock when the landing needs GitHub, the tented halt, the queue action, owner checks and land check under the lock);
  and the order commit-parent-records, recheck, merge on GitHub (only for a GitHub landing on its first try), parent-side merge.
  `rebaseAfterParentMerge`'s condition, `landedDiffEmpty`'s rule and `judgeParentMerge`'s overlap skip are rows of the same table, as fact flags `NextPassStep` reads.
- `ParentSync` holds `syncParent`'s stuck reasons and the fast-forward: held skips, mid-merge, dirty paths, push skipped,
  the tips relation (no upstream or equal goes on, ahead only when owed, diverged stuck, behind fast-forwards) and each `FastForwardPair` refusal.
- `DirtyParentReason` holds `dirtyParentReason`'s four forms and `DirtyParentRefusal`'s text; `DirtyParentRefusal` keeps its exported signature and returns the core's text.
- `ReconcileStop` holds the reconcile choice: nil seam goes on, unreachable warns and goes on, the first ended entry halts, the first stopped entry is stuck with its branch's way forward,
  and the re-entry text names the follow-up when the way forward holds `lym fabric remove` (`reconcileVerdict`, `reportVerdict`, `endedReason`, `stoppedReason`, `reentryAfter`).
- `ConfigChangeNotice` holds the notice's key filter and text: the unnamed beam keys, the beam landing's account keys, the autonomy cells prefix, the absent-on-both-sides beam case and the could-not-be-read text.
  `Finalize.configChangeNotice` reads `Deps.ConfigChanges` and `configengine.ChangedKeys` and hands the names in.
- `LandHalt` holds `landCheck`'s skip and halt and `landHaltReason`'s way forward per blocker kind.
- `ParentMergeOutcome` holds the parent-side merge's choices: squash (`(cfg.Squash || atOnce) && !trueMerge`), one retry on a merge-in-required answer,
  a merge guard's dirty worktree to the dirty-parent reason, any other failure stuck, and `mergeParent`'s stuck outcome and record write after a non-up-to-date merge.

Every refusal and way forward keeps its words: the core returns the text the moved code built, character for character, and the review reads the diff (D2).
`landingshed` keeps every read, seam call and write on the branch and in the order it has today; no `Deps` field changes, so `envkit.LandingDeps` keeps building.
`decideQueueAction` and `decideHandOff` stay where they are and `NextPassStep` takes their answers as facts.
Each row asserts the step, the stop kind and the verb its way forward names, not the whole text.

`internal/landingshed/finalize.go` shrinks: lower its entry in `cmd/lym#fileLengthRatchet` to the length the card leaves, or remove the entry once the file is at 1000 lines or fewer.
The package counts 0 tests at the merge base, so run `lym gate baseline raise github.com/Knatte18/loomyard/internal/landingcore --reason <why>` naming this card's tests,
by import path since the verb refuses a directory path, and add the line to `docs/benchmarks/test-cut-landing-fabric.md`'s `## Baseline rises` (D8).
The eight new tier0 tests add under 0.5 seconds to one tier0 run.

**ImpactSummary:** Finalize's step functions in landingshed call the new leaf core with unchanged signatures and words, so no caller outside landingshed changes; the ratchet entry, one allowlist and two docs follow.

**Commit:** 2: Add internal/landingcore and move Finalize's step choices into it
