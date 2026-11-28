# Card 7 — finalize-queue-entry

**Create:**
- `plan:internal/landingshed#Finalize.joinQueue` -> `func (fz *Finalize) joinQueue(ctx context.Context, summary summaryparser.Summary, credit string) *ending`
- `plan:internal/landingshed#Finalize.actOnOutcome` -> `func (fz *Finalize) actOnOutcome(ctx context.Context) (queueAction, *ending)`
- `plan:internal/landingshed#queueAction` -> `type queueAction int`
- `plan:internal/landingshed#Finalize.landHeld` -> `func (fz *Finalize) landHeld(ctx context.Context, notice string) *ending`
- `plan:internal/landingshed#Finalize.ownLandingCommit` -> `func (fz *Finalize) ownLandingCommit() (string, bool, error)`
- `plan:internal/landingshed#Finalize.mergeNeedsSession` -> `func (fz *Finalize) mergeNeedsSession() (bool, error)`
- `internal/loomcli/finalize_queue_integration_test.go`
- `plan:internal/loomcli#queueHub` -> `type queueHub struct`
- `plan:internal/loomcli#newQueueHub` -> `func newQueueHub(t *testing.T, slugs ...string) *queueHub`
- `plan:internal/loomcli#TestFinalizeQueue_EntryAndOutcome` -> `func TestFinalizeQueue_EntryAndOutcome(t *testing.T)`
- `plan:internal/loomcli#spentFixerSeats` -> `type spentFixerSeats struct`

**Edit:**
- `internal/landingshed#Deps`
- `internal/landingshed#Finalize.Call`
- `internal/landingshed#Finalize.landUnderLock`
- `internal/landingshed#parentMergeTip`
- `internal/landingshed#Finalize.pushParent`
- `internal/landingshed#Finalize.recordLanding` -> `func (fz *Finalize) recordLanding(commit, base string, headErr error)`
- `internal/landingshed#Finalize.mergeUnlocked`
- `internal/landingshed#Finalize.landedDiffEmpty` -> `func (fz *Finalize) landedDiffEmpty(base, landing string) bool`
- `internal/landingshed#Finalize.recordLandedSize` -> `func (fz *Finalize) recordLandedSize(base, landing string)`
- `internal/loomcli#landingDeps`
- `internal/loomcli#TestLandingDeps_EveryFieldPopulated`
- `internal/loomcli#TestWire_EverySeamFilled`
- `internal/loomcli#TestWire_BeamRecipe`
- `internal/loomcli#TestWire_DarnRecipe`
- `internal/loomcli#TestWire_SamplerRecipe`
- `internal/battencli#TestWire_EverySeamFilled`
- `internal/battencli#intentionallyNil`
- `internal/testkit/envkit#LandingDeps`
- `internal/testkit/envkit#TestFullEnv_FillsEverySeam`
- `internal/testkit/envkit#TestNilSeams_ReportsExactPaths`
- `internal/testkit/envkit#TestNilSeams_SkipsNilLegalPaths`

**Uses:**
- `internal/landingqueue#Store`
- `internal/landingqueue#BackstopSeams`
- `internal/fabricengine#NewestLandingOf`
- `internal/fabricengine#Fabric.MergesClean`
- `internal/landingshed#Finalize.needsGitHubOnDisk`
- `internal/landingshed#Finalize.ownerChecks`
- `internal/landingshed#Finalize.handedOverStop`
- `internal/landingshed#Finalize.landingTexts`
- `internal/landingshed#Finalize.mergeAndGate`
- `internal/pushledger#Read`
- `internal/configengine#Set`
- `internal/testkit/permkit#Chmod`
- `internal/testkit/shedfake#MergeShuttle`
- `internal/testkit/prkit#`
- `internal/loomcli#parentFixture`
- `internal/loomcli#newParentFixture`
- `internal/loomcli/doc.go`
- `internal/loomcli#landingParentTarget`
- `internal/loomcli#writeLedgerLanding`

**Intent:** Finalize joins the landing queue, and under the parent lock it runs the backstop and acts on its entry's outcome (D1, D2, D8, D10's first half).
Every run still lands alone here; card 9 adds the batch a run with no outcome leads.

New `Deps` fields, each nil or empty in a struct-literal test, which then joins no queue and lands as today:
- `Queue *landingqueue.Store`, the parent branch's queue.
- `RecordsHead func() (string, error)`, the head of the run's records branch.
- `NewestLanding func() (string, bool, error)`, the newest commit on the local parent branch's first-parent history whose trailer names the run, through `fabricengine.NewestLandingOf`.
- `MergesClean func(ref string) (bool, error)`, whether merging ref into the task branch needs no conflict session, through `Fabric.MergesClean(TaskBranch, ref)`, which resolves both names.
- `Backstop landingqueue.BackstopSeams`, the seams of D6's backstop over the parent.
`internal/loomcli`'s `landingDeps` fills all of them for the run at `l`: the store as `landingqueue.Store{Dir: landingqueue.Dir(fabriclayout.BoltDir(l.HubPath)), Branch: parentBranch}`; `ParentHolds` as `IsAncestor(commit, "refs/heads/"+parentBranch)` and `UpstreamLacks` as its negation against `refs/remotes/origin/`+parentBranch, both over the task pair;
`UpstreamLacks` reads the parent's upstream state as `localBranch.lacks` does: a parent with no upstream configured lacks every commit, one whose tracking ref a fetch pruned lacks none, and neither returns the ref read's error;
`WriteLanding` as `writeLedgerLanding` over `landingParentTarget(l)` and the parent branch, and as a no-op under `pushSkipped`, since a hub with pushes skipped records no landing.
The env seam tables learn each field: `envkit.LandingDeps` fills every new func field and the `Backstop` struct's funcs; `battencli`'s `intentionallyNil` gains `Landing.Queue`, `Landing.RecordsHead`, `Landing.NewestLanding`, `Landing.MergesClean` and the three `Landing.Backstop.*` paths as "loom-only seam, batten lands no branch"; every reflective seam test that marks `internal/landingshed#Deps` (`TestLandingDeps_EveryFieldPopulated`, loomcli's and battencli's `TestWire_EverySeamFilled`, `TestWire_BeamRecipe`, `TestWire_DarnRecipe`, `TestWire_SamplerRecipe`, envkit's `TestFullEnv_FillsEverySeam`, `TestNilSeams_ReportsExactPaths` and `TestNilSeams_SkipsNilLegalPaths`) gains the marker `//lym:seam internal/landingqueue#BackstopSeams`.
The search that found them is `grep -rn "lym:seam internal/landingshed#Deps" internal cmd`, which prints one line per marked test, so a file holding several marked tests shows each.

Join (D1, D2).
`Call` runs `mergeUnlocked`, then `joinQueue`, then `landUnderLock`.
`mergeUnlocked` returns nil with no owner check and no merge when the run's queue entry is `landed`, its commit is an ancestor of `refs/heads/<parent>` and its `TaskHead` equals the task head;
it makes that read at its start and again after `parentMergeTip` returns, since the backstop there can set the outcome.
`joinQueue` then keeps `landed`, and `actOnOutcome` takes the held path (D8), so while its task head is unchanged a landed run's work is never merged into the task branch again.
`joinQueue` returns at once with no `Queue`, and for a run `needsGitHubOnDisk` reads as needing GitHub (D10: that run writes no entry and lands alone through today's path) or fails to read, which writes no entry, and the decision under the lock then halts on the same failed read.
Otherwise it commits the status file through `CommitStatus` and writes the entry through `Queue.Join`: slug, `WorktreeRoot` as the pair path, the lock owner's run id, pid and start time from `Lock.Owner`, `TaskHead`, `RecordsHead`, the message `landingTexts` composes, the time now, and `TrueMerge` set to the shape the run's own parent-side merge takes, `!Config.Squash` or a `PullRequest.Mode` of `merge-in`, so the entry's landing commit has the parents today's `MergeOptions.Squash` at `finalize.go:564` gives it (an at-once landing goes through GitHub and never joins a batch).
A failed write is an error from `Call`, so the driver re-steps the landing.

Under the lock, right after `guard.ensure` and before the pull-request decision, `landUnderLock` runs `Queue.Backstop(deps.Backstop)` and then `Queue.Prune`, in that order (D2, D6).
A backstop error is an error from `Call`, so the driver re-steps it under the next lock hold.
`parentMergeTip`, which takes the parent lock to read the parent's tip for Parent-Align and for the lock-free merge, runs `deps.Queue.Backstop(deps.Backstop)` right after its `guard.ensure` when `deps.Queue` is set, on the paths where that read takes the lock (no upstream, an owed-ahead parent), prunes nothing and returns a backstop error as its error.
`actOnOutcome` then reads `parentHoldsWork` and the run's entry, and picks one of:
- held: the parent holds the task's work, whatever the entry says (D8).
- `landed` with its commit on the parent's head (`IsAncestor(commit, "refs/heads/"+ParentBranch)`): held.
  This is reached while `parentHoldsWork` reads false, as after a later parent commit that changed a file the landing changed, so the merge-tree of the parent and the task head is no longer the parent's tree.
  A task branch tip past the entry's task head never reaches here, since `Join` cleared that `landed` outcome (card 1).
- `landed` with a commit the parent's head no longer holds, as after an operator's reset of the parent: the outcome is cleared through `SetOutcome(slug, "", "")` and the run acts as with none.
- `failed`: kept; the run merges and gates alone under the lock, fixer included, and lands alone.
- `conflict`: kept; the run frees the lock, runs `mergeUnlocked` with no lock held, takes the lock again at the front and then merges and gates alone, as `lockFreed` does today.
- none: the run leads; in this card it lands alone through today's merge and gate.
Before any merge-in under the lock in queue mode, `mergeNeedsSession` asks `MergesClean(ParentBranch)`; a merge that would need a conflict session frees the lock and runs `mergeUnlocked` first, then takes the lock at the front (D8's last bullet), so a conflict session never runs under the lock.
Bound: the precheck reads the local parent branch; a parent moved between the precheck and the merge still merges through the resolver as today.

`landHeld` is the held path and never merges into the task worktree, runs no gate and writes no landing commit:
owner checks with held set (the reconcile's ended and stopped verdicts), `handedOverStop`, then the run's remaining landing records with its own landing commit, then the entry's removal and Done.
`ownLandingCommit` picks that commit: the entry's `landed` commit while the parent's head holds it; else `NewestLanding`; with neither, the parent's head with no landed size and the landing read as not empty, as a held run with no merged parent head records it today.
`recordLanding` is re-signed to take `base`, the landed diff's base, and hands it to `landedDiffEmpty` and `recordLandedSize`, re-signed the same way; its one caller in `landUnderLock` passes `parentHeadMerged` for a run that merged in this process, and `landHeld` passes the landing commit's first parent for a held run, or "" for the parent-head fallback, which records no landed size and reads the landing as not empty, as an empty `parentHeadMerged` does today.
`pushParent` hands the same commit to `LandLocally`, which writes the ledger landing when none stands and keeps one that does (D6).
`pushParent`'s Done path removes the run's entry through `Queue.Remove`, so a run that ends Finalize at Done leaves none (D2); a halt or Stuck keeps it; a failed removal is logged at Warn and keeps Done.

Tests.
`finalize_queue_integration_test.go` is tier1, in `package loomcli`, over `parentFixture`'s `hubforge` hub, with `queueHub` holding the fixture, one task pair per slug, the parent's real queue store with a nil `Alive`, so `parentlock.ProcessAlive` judges each owner, and the real parent lock store.
The queue tests sit in `internal/loomcli`, not `internal/landingshed`, because every seam a queued Finalize reads is filled there by unexported code, and a test in `landingshed` would have to copy those fills by hand.
`queueHub` builds each run's `Finalize` over `landingDeps` for the run's own location, as `parentFixture.finalize` does, so every read and write another module answers in production is the production fill:
the parent tips, holds-work, task-head and ancestry reads, `MergesClean`, the `Backstop` seams, `LandLocally`, `RecordLanding`, `PullRequest.Mode` and, from card 9, `MemberDeps`, `WriteLedgerLanding` and `RecordsToHold`.
`queueHub` replaces only the gate command, with a row's own, and the two session seams below.
A row that asserts the commit a seam took wraps that seam's production fill in a closure that records each call and passes it on.
A row reads ledger landings back with `pushledger.Read`, sets `beam.pull_request` in the task worktree through `configengine.Set`, and drives a pull-request landing's GitHub calls through `prkit`'s fake.
Every failure is provoked through the state the production fill reads, with no injected error: an unwritable ledger or queue entry through `permkit.Chmod`, an unreadable task setting file through `permkit.Chmod`, and a queue directory that is a file.
A row that needs an agent session turn uses the standing session fakes as a stated exception to `PATTERN-test-stand-ins`, since no recorded LLM-session stand-in exists yet:
the conflict session runs on a `shedfake.MergeShuttle` in `Deps.Shuttle`, whose `RunFn` writes and commits a resolution and whose `DuringRun` reads the parent lock store's record and keeps whether it named the run;
the fixer runs on `spentFixerSeats` in `Deps.FixerSeats`, a `FixerSeats` fake that answers each turn as spent.
Each such test's description names the exception.
`TestFinalizeQueue_EntryAndOutcome` rows:
- a run whose `beam.pull_request` reads `trail`, with no pull-request record, writes no entry and lands through its pull request;
- a run whose `beam.pull_request` read fails, its task setting file made unreadable, writes no entry and halts under the lock with `LandingStopPrefix`;
- a run with no pull request need writes an entry carrying its slug, task head, records head, message and join time, and `TrueMerge` false under `Config.Squash` true and true under `Config.Squash` false;
- a `Queue` whose directory is a file fails `Call` with an error naming the queue and merges nothing into the parent;
- a run whose entry is `failed` merges and gates under the lock alone, runs its fixer on `spentFixerSeats` on a failing gate and keeps the outcome while the fixer runs;
- a run whose entry is `conflict` runs its conflict session with no lock held (the shuttle's `DuringRun` saw no record naming the run) and then lands alone;
- a run whose merge-in under the lock would need a session, its task branch conflicting with the parent, frees the lock before the shuttle runs;
- a backstop `WriteLanding` that fails on a ledger made unwritable ends `Call` with that error, runs no merge under the lock and makes no parent-side merge;
- a lock-free merge whose tip read takes the parent lock while a move mark written through `Store.WriteMark` stands writes a ledger landing for each of the mark's held commits before it reads the tip;
- a standing mark whose backstop sets this run `landed` during the lock-free tip read is followed by no merge;
- a `Queue.Remove` failure after the landing, with the entry file made unremovable through `permkit.Chmod`, keeps Done.
`TestFinalizeQueue_LandsOneRunAlone` rows: a single run with no other entry merges the parent with no lock, gates once with the lock held (the gate command records the parent lock record's holder), lands as today and leaves no entry.
`TestFinalizeQueue_ActsOnItsOutcome` rows:
- a run woken with `landed` and its commit on the parent runs no merge and no gate, keeps the parent's head and ends Done with its `RecordLanding` and `LandLocally` commit equal to its landing commit;
- a run whose `landed` commit is on the parent, after a later parent commit rewrote a file the run changed, starts a fresh `Call`, takes the same held path, keeps its task head unchanged and runs no resolver;
- a run whose work the parent holds while its entry has no outcome does the same;
- a run whose work the parent holds by tree, from a squash on the parent with no trailer naming it, records the parent's head with no landed size and the landing read as not empty;
- a run whose `landed` commit the parent no longer holds, after the test resets the parent, merges, gates and lands;
- a run whose task branch gained a commit after it was marked `landed` lands that commit;
- a run that takes the lock after a leader died between the move and the ledger write, with a mark standing and two dead entries, writes one ledger landing per moved commit with that member's records commit before the dead entries are pruned.

**ImpactSummary:** Adds five Deps seams filled by loomcli's one builder and registered in the env seam tables; three recordLanding helpers re-signed with their one caller each; `parentMergeTip`'s locked tip read, shared with Parent-Align, gains the backstop; card 5's `mergeUnlocked` skips its merge for a run already `landed` on the parent; a struct-literal Finalize without a queue behaves as before.
