```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. I looked for everything the diff's changes force outside the lines it touches.

**Affected-set list**

| Change | Set found | Covered? |
|---|---|---|
| New `ctx`/`network` parameters: `NewDeps`, `PusherSync`, `SetStatusPushed`, `writePushed`, `PushRescue`, `RefreshOwners`, `BoardDoneWrite`, `parentSeams`, `runReconciler`, `coalesceFlagged`, `acquirePushLock`, `acquireHookedLock`, `acquirePushAndWriteLocks`, `lockForRun` | Production callers in `loomcli`, `beamcli`, `runpusher`, `pairteardown`, `boardengine`, `fabricengine`. Edited tests are in the diff stat. | Production callers covered by search. I compiled nothing: my vet command was refused. |
| A context's end now kills a running remote git and ends the lock waits, for every `gitrepo.NewContext` or `SyncOptions.Context` user | Hosted pushers | Code covered. Docs not fully: findings 1 and 4. |
| Same change | In-process batten passes, through `battencli/inprocess.go` `networkContext` | Not covered: finding 2. |
| A takeover inside the host cancels the hosted holder | `runpusher/doc.go`, the docs in `holder.go` and `inprocess.go`, `PATTERN-pair-remote.md`, `Run`, `Start`, `reasonHolderInProcess` | Covered. The reason text stays true, since it is written only when the lock was not freed. |
| Hosted stacks go to `<target>.stalled.stderr` | `holder.go` constants, `runpusher/doc.go`, the pattern, `lymdirs.PusherDirName` | All but `lymdirs`: finding 3. |
| `lock.AcquireWriteLockContext`, `oslock.AcquireWriteContext` | Their docs and the lock test; `gitrepo/doc.go`; `PATTERN-gitrepo-client-boundary.md`; `PATTERN-daemon-wakeups.md` (its rule covers polling loops) | Covered. |
| Push-round cancel | `gitrepo/doc.go`, `pushround.go` docs, integration row | Covered. |
| A cancelled push is of the transport class and writes no record | `SyncOptions.Context`, `pushClassified`, `record`, `recordOwedRecordsPushOnBranch`, `ErrRescueDeferred` docs | Covered. |
| Commit trailers and declared PATTERN changes | No PATTERN change was declared. The two `pattern/` edits describe the changed behaviour, and neither `Rule:` line is edited. | Covered. |

I found no stencil that names this behaviour in the directories I searched.

**Findings**

1. **MEDIUM, design. `pattern/PATTERN-pair-remote.md:32` and `internal/runpusher/doc.go` ("The cancel ends the holder's waits, its remote git calls and its unbounded lock waits").** Both rule texts claim more than the code does.
   - **Unbounded lock waits remain.** Every pusher pass writes the ledger through `pushledger.Update`, which calls the context-free `lock.AcquireWriteLock` (`internal/pushledger/ledger.go:147`; `MarkMilestone` does so at `:229`). It is reached from `markOwed` and `awaitDue` in `internal/runpusher/run.go`. The `state` JSON writes under it also lock without a context.
   - **Some waits are not ended.**
     - The machine host wait sleeps with `time.Sleep`, up to `ProbeInterval` (one minute), and checks `Cancelled` only before a sleep (`internal/hostwait/hostwait.go`, `Machine` and `Wait`).
     - The plain push retry sleeps with `time.Sleep` (`internal/gitrepo/pushretry.go:141`).
     - The teardown-lock poll does too (`internal/fabricengine/teardownlock.go:83`).
   - **Same gap in a comment.** `internal/runpusher/inprocess.go:19-21` names a half-minute lock wait and the killed git's pipes as the longest steps a cancel does not end. It leaves out the one-minute host-wait sleep, which equals the whole release wait.
   - **Fix:** thread the context through these waits, or have both texts and the comment name the exceptions.

2. **MEDIUM, design. `internal/battencli/inprocess.go`, doc of `RunPassInProcess`, and `_lym/landing/summary.md`.** The change also alters in-process batten passes, and neither place says so.
   - `networkContext` returns the pass's cancellable context. `stopOnCancel` ends that context when a cancel of the run begins, and so does a panic.
   - Before the diff, that end stopped only waits at the gate. Now it also kills a running fetch or push and ends unbounded lock waits.
   - The pass's doc still says only "A wait there ends when the pass's context ends."
   - The summary describes the cancel for pushers only.
   - **Fix:** state the new effect in that doc and in the summary.

3. **LOW, consistency. `internal/lymdirs/dirs.go`, doc of `PusherDirName`.** It describes the kept file as "the copy of it a takeover keeps from a stalled holder", where "it" is the pushers' standard-error file. For a hosted holder the file now holds the host's goroutine stacks and is no copy (`internal/runpusher/inprocess.go`, `keepProcessStacks`; `internal/runpusher/holder.go:32`). **Fix:** name both contents.

4. **LOW, consistency. Context docs the diff left describing the gate only.** The end of the context now also ends running remote calls, but these docs name at most a gate wait it ends:
   - `internal/pairteardown/handover.go:50-51` (`RunPush.Context`, the field the pusher itself passes) and `:336`
   - `internal/fabricengine/handover.go:44-45` and `:387`
   - `internal/fabricengine/bolt.go:176-177` (`Bolt.Sync`, whose unbounded lock wait now ends too)
   - `internal/boardengine/ownerset.go:56-57` (`PullBolt`) and `:124-125`
   - `internal/boardengine/registrysetter.go:26-28` and `:169`

   The sibling docs were updated, such as `SyncOptions.Context`, `ReconcileOptions` and `RefreshOwners`. **Fix:** add the same clause, starting with `RunPush.Context`, `HandOverRequest.Context`, `Bolt.Sync` and `PullBolt`.

**Tool calls**
1. Searched for docs on carried gates and `Context` fields, plus the diff stat. My context lacked the full set of context-taking docs.
2. Searched for texts on takeover, hosted holders and stalled stderr. My context lacked the readers outside `runpusher`.
3. Read the diff's comment and doc lines. They show which docs the diff updated, and my summary lacked their wording.
4. Read `battencli/inprocess.go` and `catchup.go`, plus doc spans in `boardengine`, `lymdirs`, `gitexec`, `gitrepo` and `loomcli`. These are one hop beyond the manifest; the output was cut to a preview.
5. Ran `go vet` on the affected packages with a search. The guard refused the whole command, so nothing ran.
6. Read the saved output of call 4 and searched for uses of `context.Canceled` and `callEnded`. The preview had cut off the needed parts.

I created no throwaway repository and changed no file.
