```yaml
lens: bound-breaker
outcome: reported
```

I reviewed the record's claims and bounds as the bound-breaker lens.

**Claims attacked**
- D10: a `fabric-merge` conclusion takes its second parent from the record the host wrote, and the run moves only the own branch. **Broken**: the tent can write that record.
- D10: `merge --abort` holds D7's rules. **Broken**: its reset target comes from a record the tent can write.
- D10: the `webster-reset` target comes from lym's own records and never from the caller. **Broken.**
- D10: two in-tent flows write the code store today. **Broken.**
- D10: no bound says who may ask for `fabric-merge`. **Broken.**
- D7: the floor is re-read under the remote-refs lock, and "the lock orders the two". **Broken.**
- D7: every host git child that touches the worktree runs under a tenter confinement. **Broken**: tenter needs an approved policy, and the record names none.
- D6 rationale and D7 bound on a nested repository's filter during a host add: no observed result or pin. **Broken.**
- D4: each hook gets the environment git gives it. **Partly broken.**
- D1 bound: calling git by full path or clearing PATH leaves D8 to refuse the write. **Held.**
- D2: the resolver skips every directory under the shim root. **Held.**
- D3: routing by the real path of `LYM_CODE_STORE`. **Held**: a session that unsets it falls back to D8.
- D5: the request carries no file name or directory. **Held.**
- D6: own branch read from local branch names; none found or more than one refuses. **Held** as far as read.
- D6: the trusted reflog holds only marked entries written once D8 is in force. **Held** within its stated landing-window residual.

**Findings**

1. **BLOCKING, design**, `_lym/discussion/decision-record.md:260-262` (D10).
   - Summary: `fabric-merge`'s abort and conclude trust a merge record the tent can write, so a tented session can get the host to move its own branch to any commit, past D6's floor.
   - Evidence:
     - The record is `fabric-merge.json` in the weft worktree's gitdir (`internal/fabricengine/mergestate.go:18`, `internal/fabricengine/index.go:32`).
     - That gitdir is `records_git_dir`, granted `[read, write]` (`internal/tenting/agentpolicy/grants.yaml`, `records-git-dir`), and D8 leaves that grant in place.
     - Abort resets to `record.WarpStart` with no further check (`internal/fabriccore/mergeflow.go:445`, then `destroy.go:2943`).
     - Conclude reads `WarpSource` from the same record (`mergeflow.go:547`).
   - Counterexample: the session writes `warp_start` as an old commit, then asks for `merge --abort`. The host's forced reset rewinds the own branch below its pushed tip.

2. **BLOCKING, design**, `_lym/discussion/decision-record.md:247-248` (D10's list of in-tent flows).
   - Summary: two other in-tent flows write the code store and would fail midway after D8.
   - Evidence, first flow: the role guard admits a darn writer's bench-pair `lym fabric add`, `remove` and detached push (`internal/fabriccli/roleguard.go:343-345, 373`). D10 refuses all of them at the tent mark and names no route.
   - Evidence, second flow: Master's `lym webster record-batch`, `recover-batch` and accept-audit reach `reconcileHead` → `mergeRejection` → `git merge-tree --write-tree`.
     - Call sites: `internal/websterengine/recordbatch.go:563`, `recoverbatch.go:1019`, `auditledger.go:207`, `gitwrap.go:202`, `internal/gitrepo/merge.go:346`.
     - On git 2.53.0 that command wrote an object: `count-objects` went from 8 to 9 in a throwaway repo.
   - Underlying cause: the package-import search doesn't back the list, and the support log (Turn 4) leaves the audit to the plan.

3. **MEDIUM, design**, `_lym/discussion/decision-record.md:263-265` (D10, `webster-reset`).
   - Summary: the claim that the target comes "from lym's own records and never from the caller" is false.
   - Evidence: `reportHeadSHA` reads the `head_sha` of the batch report on disk, which a tented fork wrote. Its only check is that the commit descends from the batch start recorded in `state.json` (`internal/websterengine/reset.go:374-376`). Both files sit in the records worktree, granted `[read, write]`.
   - Consequence: a tented session picks the commit that `ResetPairCode` moves the origin task branch to (`destroy.go:2852`). The record states no bound for this.

4. **MEDIUM, design**, `_lym/discussion/decision-record.md:200-202, 215` (D7).
   - Summary: the remote-refs lock does not order the background pusher's push against the reset's swap.
   - Evidence: "Push methods transfer outside the lock and take it only to write the tracking ref or upstream afterwards" (`internal/gitrepo/doc.go:69`; `remoterefslock.go:40-47`).
   - Counterexample:
     1. The pusher sends commit C to origin, outside the lock.
     2. The host takes the free lock.
     3. The host re-reads the old tracking ref and swaps to a target below C.
     4. Only then does the pusher write the tracking ref.
   - The criterion's interleaving at line 319 tests a different window. This is prior F8, still open.

5. **MEDIUM, design**, `_lym/discussion/decision-record.md:249-252` (D10, `fabric-merge`).
   - Summary: no bound says who may request a `fabric-merge`.
   - Evidence: the existing limit to a merge task's writer is `darnengine.IsMergeTaskWriter`, checked in-process from the strand name (`internal/fabriccli/roleguard.go:373`). A host-run gated kind doesn't pass through that check, and D10 adds no replacement.
   - Consequence: any tented task session can merge its beam's parent branch into its own branch.

6. **MEDIUM, design**, `_lym/discussion/decision-record.md:206-208` (D7 confinement).
   - Summary: the record doesn't say which tenter policy confines the host git children, or who approves it.
   - Evidence: a confinement runs from a policy config dir that tenter refuses unless approved (`internal/tenting/tenting.go:255-258`, `ErrRefused`, `ApproveLine` at 810). D7's per-operation grant sets (objects `[read, write]` for a stage, `[read]` for a reset, a private index copy) match no shipped policy. D8, D9 and Open risks name none.
   - Consequence: every brokered operation would be refused, or the plan has to invent a policy and an approval step.

7. **MEDIUM, design**, `_lym/discussion/decision-record.md:177, 218-220` (D6 rationale, D7 bound).
   - Summary: the claim that a host `git add` runs an embedded repository's own filter has no observed result or pin.
   - Evidence: on git 2.53.0, a clean filter defined in an embedded repo's config did not run under `add -A`, `add -- nest` or `add -u` over the tracked gitlink. Prior F4 cites a lens that saw it run on `add -u`, so the observations conflict.
   - Bound gap: the stage confinement grants `objects` `[read, write]`, so a filter that does run there can delete the object store. D7's bound lists `objects` among the writable paths but says nothing about a program the add runs there.

8. **LOW, consistency**, `_lym/discussion/decision-record.md:105` (D4).
   - Summary: the hook environment is stated as git's, but for `commit -a` git gives `GIT_INDEX_FILE=&lt;admin&gt;/index.lock`. Git also sets `GIT_PREFIX` and `GIT_EDITOR=:` for every hook. Observed on git 2.53.0 in a linked worktree.

**Tool calls**
- grep of `internal/fabriccore/merge*.go` and `fabricengine` for the merge record's SHA fields and the abort path: the manifest lacked which record field the abort resets to.
- grep of `fabriccore` for `WarpStart` and `WarpSource`: to confirm the abort target and the conclude source are read straight from the record.

I created no throwaway repository.
