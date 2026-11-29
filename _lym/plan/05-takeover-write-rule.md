# Card 5 — takeover-write-rule

**Create:**
- `plan:internal/fabriccore#FieldTakeoverFetch` -> `const FieldTakeoverFetch Field = "takeover_fetch"`
- `plan:internal/fabriccore#FieldTakeoverBranch` -> `const FieldTakeoverBranch Field = "takeover_branch"`
- `plan:internal/fabriccore#FieldTakeoverPush` -> `const FieldTakeoverPush Field = "takeover_push"`
- `plan:internal/fabriccore#FieldTakeoverRetry` -> `const FieldTakeoverRetry Field = "takeover_retry"`
- `plan:internal/fabriccore#ActionOwnerArchive` -> `const ActionOwnerArchive ActionKind = "owner_archive"`
- `plan:internal/fabriccore#ActionDropLocal` -> `const ActionDropLocal ActionKind = "drop_local"`
- `plan:internal/fabriccore#ActionTakeoverLand` -> `const ActionTakeoverLand ActionKind = "takeover_land"`
- `plan:internal/fabriccore#ActionTakeoverEntryCommit` -> `const ActionTakeoverEntryCommit ActionKind = "takeover_entry_commit"`
- `plan:internal/fabriccore#ActionTakeoverPush` -> `const ActionTakeoverPush ActionKind = "takeover_push"`
- `plan:internal/fabriccore#ActionTakeoverReplay` -> `const ActionTakeoverReplay ActionKind = "takeover_replay"`
- `plan:internal/fabriccore#ActionTakeoverEntryDrop` -> `const ActionTakeoverEntryDrop ActionKind = "takeover_entry_drop"`
- `plan:internal/fabriccore#ActionUpstreamFastForward` -> `const ActionUpstreamFastForward ActionKind = "upstream_fast_forward"`
- `plan:internal/fabriccore#ActionHandOverMarkDrop` -> `const ActionHandOverMarkDrop ActionKind = "hand_over_mark_drop"`
- `plan:internal/fabriccore#TakeOverRunFacts` -> `type TakeOverRunFacts struct`
- `plan:internal/fabriccore#TakeoverLandFacts` -> `type TakeoverLandFacts struct`
- `plan:internal/fabriccore#TakeOverRule` -> `func TakeOverRule(snapshot Snapshot) Answer`
- `plan:internal/fabriccore#TakeoverLandRule` -> `func TakeoverLandRule(snapshot Snapshot) Answer`
- `plan:internal/fabriccore#TakeoverLandStop` -> `type TakeoverLandStop string`
- `plan:internal/fabriccore#TakeoverLandVerdict` -> `func TakeoverLandVerdict(snapshot Snapshot) TakeoverLandStop`
- `plan:internal/fabriccore#TakeoverLockRefusal` -> `func TakeoverLockRefusal(pair, run string) string`
- `plan:internal/fabriccore_test#TestTakeOverFlows` -> `func TestTakeOverFlows(t *testing.T)`
- `plan:internal/fabriccore_test#TestTakeoverLockRefusal` -> `func TestTakeoverLockRefusal(t *testing.T)`
- `plan:internal/fabricengine#TakeOverSnapshotForTest` -> `func TakeOverSnapshotForTest(prime *lymcwd.Location, req TakeOverRequest) (fabriccore.Snapshot, []fabriccore.Snapshot, fabriclayout.TakeOverResult, error)`

**Edit:**
- `internal/fabriccore#Snapshot`
- `internal/fabricengine#TakeOverRun`
- `internal/fabricengine_test#TestTakeOverRun`

**Delete:**
- `internal/fabricengine#takeoverBranch`
- `internal/fabricengine#takeoverBranch.land`
- `internal/fabricengine#takeoverBranch.commitEntry`
- `internal/fabricengine#takeoverBranch.statusFile`
- `internal/fabricengine#takeoverBranch.rewriteOverOrigin`
- `internal/fabricengine#takeoverBranch.dropEntry`
- `internal/fabricengine#fastForwardToUpstream`

**Extends:**
- `internal/fabriccore/doc.go`

**Uses:**
- `internal/fabricengine#runRule`
- `internal/fabricengine#archiveOwnerTip`
- `internal/fabricengine#DropLocal`
- `internal/fabricengine#DropHandOverMark`
- `internal/fabricengine#dropTakeoverEntryAndReplayOnto`
- `internal/fabricengine#takeoverStatusPatch`
- `internal/fabricengine#SetTakeoverBeforePushHookForTest`
- `internal/fabriccore#OwnerTipToArchive`
- `internal/fabriccore#RequiredSeam`

**Intent:** Run `TakeOverRun` as core rules through `runRule`, as card 10 does for the merge verbs, under the parent's added entry "TakeOverRun, HandOverTips and DiscardTaskBranch carry D3 as core rules".
`internal/fabriccore`'s `takeover.go` gains `TakeOverRule`, the verb's flow, and `TakeoverLandRule`, the entry's landing on one records branch.
The engine keeps the pause gate, every lock, every read, the error types and texts, and the runners (D2, D3, D4, D5).

**The verb's flow.** `Snapshot` gains `TakeOver TakeOverRunFacts`, named apart from card 3's `TakeoverFacts` of a push's takeover stop.
`TakeOverRunFacts` holds the request's slug, parent slug (`root` for the prime), machine, subject and time, the four directories in today's fetch order, whether the fetch was read, and each owner-archive side in today's order: the pair's code and records, then the parent's.
`TakeOverRule` answers in today's order:
- `PhasePreLock` reads `FieldSeams`; a missing run-records paths or run-locks seam refuses before any lock, the refusal card 4 adds in the engine moving into this phase.
- `PhaseUnderLock` takes both teardown locks, the moved slug's then the parent's.
  The engine passes the pause gate before `runRule`, and its lock function words a held lock with `TakeoverLockRefusal`, wrapping `ErrPairPushRunning`, before anything is fetched.
  The phase reads `FieldTakeoverFetch`, which fetches the four directories in order and returns today's wrapped fetch error, ending the rule.
- One `ActionOwnerArchive` per side, each list ending at its archive, so a failed archive stops before the next side is touched, as `archiveOwnerSides` does today.
  `ActionOwnerArchive` reads `Path`, `Ref` (the slug) and `Message` (the side); its runner runs `archiveOwnerTip`, which already asks `fabriccore.OwnerTipToArchive`.
  `archiveOwnerTip` stays one action, since `ArchiveOwnerTips`, a verb outside this part, shares it (D9).
  The engine wraps a failed archive from the list's last outcome as today: `ErrArchiveFailed`, the pair's slug, then the runner's error.
  Every other failed action of the flow returns its runner's own error, as part 3 does.
- `ActionDropLocal` of the slug, reading `Ref`, whose runner runs `DropLocal` through `destroy.go`; an anchor change refuses unwrapped, as today.
- `ActionTakeoverLand` of the pair's records worktree, then of the parent's, reading `Path`.
  Its runner runs `TakeoverLandRule` through its own `runRule` and returns that run's error; the first failed land ends the list, so the parent's entry is never pushed after a failed pair push.
- Three `ActionUpstreamFastForward`s, the pair's code, the pair's records, then the parent's records, reading `Path`.
  Each runner moves the checkout to its upstream when it has one and records no entry, as `fastForwardToUpstream` does today.
  A failed one ends the list with its error as it is.
- `ActionHandOverMarkDrop` of the slug, reading `Ref`, last; its runner runs `DropHandOverMark`.

**One branch's landing.** `Snapshot` also gains `Land TakeoverLandFacts`, which `TakeoverLandRule` reads: the branch's records worktree, its origin namespace, the base tip, the status file's path, relative path and lock, the push attempts so far, the last push's facts and the retry's reads.
- `PhaseUnderLock` takes the branch's push lock with today's wait and refusal, wrapping `ErrPushLockBusy`, and holds it until the land's `runRule` returns, as `land` holds it today.
  It reads `FieldTakeoverBranch`: the namespace, the base tip, and the status file, found through the wired names, the tree anchor and the installed run-records paths and run locks.
  The namespace is read on the land's first read alone; a later read of the field keeps it.
  A branch holding no status record of the run stops with today's text.
- An `ActionTakeoverEntryCommit` writes the entry through `state.WriteJSON` with `takeoverStatusPatch` under the status lock, and commits the one path, recording `KindCommitCreated` when it committed, as `commitEntry` does.
  It reads `Path`, `Paths` and `Message`, the commit subject.
- An `ActionTakeoverPush`, reading `Path`, ends the list.
  Its runner calls `takeoverBeforePushHook` with the attempt's number, counted from one, and keeps the push error in process.
  The reread `FieldTakeoverPush` reads whether the error wraps `gitrepo.ErrPushRejected`, as `land` tests it today.
  So the rule decides on that fact and not on `outcomeClassOf`'s ranked class, which puts a protected-branch, takeover, anchor or auth class ahead of a rejection the error also wraps; such a rejection is retried today, and stays retried.
- A done push ends the land.
  A failure that is no rejection lists an `ActionTakeoverEntryDrop`, and the verdict gives up with "push the takeover entry of run %q from %s".
  A rejection past the last delay lists the drop, and the verdict gives up with the "origin kept moving through %d attempts" text.
  The delays come from `Snapshot.Backoff`, the request's or `gitrepo.PushBackoffDelays()`.
  The engine joins the give-up error, which wraps the push error, with the drop's own error, so `errors.Is` of `gitrepo.ErrPushRejected` still holds.
- Any other rejection lists an `ActionWait` of the attempt's delay, and then reads `FieldTakeoverRetry` in `PhaseOrigin`: the fetch, the upstream, the commits ahead of the base and the touched paths, in today's order.
  The reader keeps a failed read, or a missing upstream, as a fact with today's text rather than an error, so the rule lists the entry drop before the verdict returns it joined with the drop's error, as `rewriteOverOrigin` does.
- Otherwise an `ActionTakeoverReplay`, reading `Path`, `SHA` (the base) and `Ref` (origin's tip), drops the entry commit and replays this machine's other commits onto origin's tip through `dropTakeoverEntryAndReplayOnto`.
  A replay that conflicts is undone there and ends the land with today's wrap naming the run.
  After the replay the rule reads `FieldTakeoverBranch` again in `PhaseOrigin`, rereading the base and the status file as `commitEntry` does today: the wired names, the tree anchor at the new HEAD and the record's presence.
  The reread replaces the base and the status file's path, relative path and lock in `TakeoverLandFacts`, and the namespace stays as first read.
  A replayed tip holding no record of the run stops with today's `holds no status record` text and lists no entry drop, since `rewriteOverOrigin` returns `commitEntry`'s error alone.
  Otherwise the rule lists the entry commit again and pushes.
- `ActionTakeoverEntryDrop`, reading `Path` and `SHA`, moves the branch back to the base, as `dropEntry` does.
- The result's `Retries` counts the waits the land snapshots ran.
No land runs more rounds than today, and no path starts more git processes than today's code.

Every runner records exactly today's `Mutations` entries (D4); `TakeOverResult` carries no mutation record, so the verb prints none.

Tests:
- `TestTakeOverFlows`, `internal/fabriccore`'s `takeover_test.go`, tier0, about 0.1 seconds added to one tier0 run, walks both rules over made-up snapshots. Its rows pin:
  - the seam refusal before any lock;
  - the fetch phase under the lock;
  - the archives in side order, the pair's code and records before the parent's, and a failed archive ending the flow before the next side, before the drop and before any land;
  - the drop before the lands, and the pair's land before the parent's;
  - a failed land ending the flow before the fast-forwards and the mark drop;
  - the fast-forwards in order and the mark drop last;
  - for the land: a missing status record's stop, the commit before the push, a done push, a failure that is no rejection giving up with the drop, a rejection retried with its wait and the retry's reads, a rejection past the last delay giving up with the drop, a rejection with empty delays, a failed retry read and a missing upstream each listing the drop, the reread base and status file before the second commit, and a replayed tip holding no record of the run stopping with no entry drop.
- `TestTakeoverLockRefusal` pins the held-lock refusal's text for a pair and for the prime's `root`.
- `TestTakeOverRun`, tier1, is the takeover flow's seam test (D6).
  Its first row runs through `TakeOverSnapshotForTest`, which returns the verb's snapshot and each land's snapshot.
  It asserts the phases read and their facts, the four fetched directories, each side's archive facts, each branch's status file and base, and the end state.
  The rows for the retry, the exhausted retry and the held lock stay as the git effects of each answer: the replay, the dropped entry and the untouched tips.
  Its exhausted-retry row's origin rejects as a plain non-fast-forward, since the rejection fact is the one `land` reads today, so no row is added for a protected-branch text.
  The other rows stay as card 4 leaves them, each the one git test of its runner.

`internal/fabriccore/doc.go` gains the takeover flow's paragraph.

**ImpactSummary:** `TakeOverRun`'s signature, errors, texts and result stay, so its one caller in `adoptcli` is unaffected. `takeoverwrite.go` loses its branch type to the core's two rules and the engine's runners.
