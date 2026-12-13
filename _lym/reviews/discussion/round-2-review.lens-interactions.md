```yaml
lens: interactions
outcome: reported
```

Task: the interactions lens. I checked each pair of decisions in the record that act on the same state, and checked the criteria against the decisions they touch.

**Pairs checked**
- D6 floor and trusted reflog × D10 `fabric-merge` abort: broken. The abort target comes from a record the tent can write.
- D6 "own records, never the caller" × D10 `webster-reset` target, with D8 and D11 leaving the records store writable: broken.
- D10 "second parent from the parent tip `merge-in` recorded" × D8/D11, where the record sits in the writable records admin dir: broken (low impact).
- D7 floor re-read under the remote-refs lock × the background pusher: broken.
- D8 dropped `objects` grant × D10's in-tent flow list (Master's `record-batch`, `recover-batch` and `accept-audit`): broken.
- D10 "every other `lym fabric` verb that writes the code store refuses" × the sandboxed-role guard's bench-pair admission (`add`/`remove`/push): broken. The flow is lost silently.
- D10 `fabric-merge` placement "as D6 places a caller" × the existing merge-task-writer restriction: broken. No role bound is stated.
- D7 host confinement × D9 start check and D8 policy approval: broken. The confinement's policy, approval and check are not decided.
- D6 "a no-ref reset updates only index and worktree whatever HEAD names" × D4 forwarding `reset --hard &lt;commit&gt;` on a detached HEAD: broken (minor).
- D4 hook environment × D4's location-variable exception for a hook's `git add`: held.
- D4 hooks × D7 private index copy (the hook's add takes `index.lock` on the host): held.
- D4 `commit -a` as stage, hooks, commit × D6/D7 gitlink refusals: held. D7's bound states the submodule refusal.
- D1 shim on PATH × D2 resolver skipping the shim root: held.
- D3 `LYM_CODE_STORE` × D1 confinement environment: held.
- D8 grants × D9 start probe (objects, refs, logs and the shim dir): held.
- D6 prime refusal × D10 placement: held.
- D5 caller text × the declared `PATTERN-strand-broker` change: held.
- Host-execution criterion × D7 lock: broken. It tests the tracking-ref window, not the push-transfer window.
- Tier-2 merge criterion × D10 abort and forged records: gap. No row covers either.

**Findings**

1. **BLOCKING, design.** `_lym/discussion/decision-record.md:260-262` (D10) against D6:167-168 and D8:226-227.
   - Summary: `merge --abort` in a `fabric-merge` run resets the own branch to the pre-merge SHA in `fabric-merge.json`. That file lives in the weft admin dir (`records_git_dir`), which D8 and D11 keep `[read, write]`. So the tent can name any commit and the host moves the own branch there, bypassing D6's floor and ancestry rules. D10 binds `fabric-merge` only to compare-and-swap, never to the floor.
   - Evidence: `internal/fabricengine/mergestate.go:17-19,36-42`; `internal/fabricengine/index.go:32-37`; `internal/fabricengine/destroy.go` `resetMergeSides` (forced `resetHardTo`); `internal/tenting/agentpolicy/grants.yaml` `records-git-dir` `[read, write]`.
   - Fix: D10 applies D6's floor and ancestry rule to the abort target. Alternatively, the host records the pre-merge SHA where the tent cannot write, and D10's bound names that place.

2. **BLOCKING, design.** `_lym/discussion/decision-record.md:263-265` (D10).
   - Summary: `webster-reset` takes its target "from lym's own records and never from the caller". But `state.json` and the batch report whose `head_sha` it reads are written in the tent-writable records worktree, and a tented fork writes the report itself. The one host run allowed below the pushed tip, which also moves the origin branch, therefore takes a target the tent chooses. The only check is "descends from the batch start", and the batch start comes from the same writable state.
   - Evidence: `internal/websterengine/reset.go:374-377` (`reportHeadSHA` reads the report on disk), `reset.go:348-372`; `internal/fabricengine/destroy.go` `ResetPairCode` / `moveRemoteTaskBranch`; `grants.yaml` `records` `[read, write]`.
   - Fix: D10 states the real bound (own branch only, and what limits the target) or checks the target against host-held facts. It drops the "never from the caller" claim.

3. **MEDIUM, design.** `_lym/discussion/decision-record.md:200-202` (D7) and the criterion at line 319.
   - Summary: the remote-refs lock does not order the floor re-read against the pusher. gitrepo's push transfers outside the lock and takes it only to write the tracking ref afterwards. Origin can already hold a new tip while the tracking ref, which is the floor, is old. The reset then rewinds below a pushed commit. The criterion's interleaving (tracking ref advanced, or lock held) never covers that window.
   - Evidence: `internal/gitrepo/doc.go:69-70` ("Push methods transfer outside the lock and take it only to write the tracking ref or upstream afterwards"); `internal/gitrepo/remoterefslock.go:40-47`.
   - Fix: D7 takes a lock the push holds across the transfer (the pusher's own lock or the push-round lock), or reads origin's tip under it. The criterion adds the in-flight push case.

4. **MEDIUM, design.** `_lym/discussion/decision-record.md:247-258,267-271` (D10) against D8:226.
   - Summary: D8 makes `objects` read-only, but Master's in-tent `record-batch`, `recover-batch` and `recheck` paths, plus `accept-audit`, reach `git merge-tree --write-tree` through `reconcileReportHead`/`reconcileHead` → `mergeRejection` → `gitrepo.MergeTree`. That command writes objects. D10 neither routes nor refuses these paths, so they fail on a permission error midway on any batch whose head walks a parent merge. D10's two-flow list and the audit it defers miss them.
   - Evidence: `internal/websterengine/gitwrap.go:200-209`; `internal/gitrepo/merge.go:346`; callers at `recordbatch.go:563`, `recoverbatch.go:1019`, `recheckbatch.go:59`, `auditledger.go:207,219`.
   - Probe: on git 2.53.0, `git merge-tree --write-tree` took `count-objects` from 8 to 9 objects.

5. **MEDIUM, design.** `_lym/discussion/decision-record.md:267` (D10).
   - Summary: "every other `lym fabric` verb that writes the code store refuses inside a tent" collides with the sandboxed-role guard. That guard admits a research or driver run's darn writer to `add`/`remove` its own bench pairs and push them. Under tenting, D10 silently removes that flow, and the support log's Turn 4 lists only two flows.
   - Evidence: `internal/fabriccli/roleguard.go:163-168,250-264,343-344,373`; `internal/fabriccli/doc.go` (bench-pair paragraph).
   - Fix: D10 names the bench-pair flow and either routes it or refuses it with a way forward.

6. **MEDIUM, design.** `_lym/discussion/decision-record.md:249-252` (D10) against D6:149.
   - Summary: D10 places a `fabric-merge` request "as D6 places a caller", which admits any tented session in its own task worktree. The existing rule lets only a merge task's writer (`darnengine.IsMergeTaskWriter`) run `merge-in`, `merge-stage`, `merge --continue` and `merge --abort`. D10 states no such bound for the new routing edge, so any task session can have the host merge its beam's parent branch into its branch.
   - Evidence: `internal/fabriccli/roleguard.go:300-315,373`.
   - Fix: D10 has the broker admit `fabric-merge` only for a merge-task writer named by the identity record, and states that bound.

7. **MEDIUM, design.** `_lym/discussion/decision-record.md:206-208` (D7) against D8:229-231 and D9:237-238.
   - Summary: D7 runs host git under a tenter confinement with its own grant set: `objects` write for a stage, read for a reset, and the private index copy. A tenter start runs only from an approved policy directory. D7 names no policy, placeholders, approval or tenter test-data parity, and D9 checks only the agent policy. A missing or unapproved policy would fail every brokered operation, with no decision covering it.
   - Evidence: `internal/tenting/tenting.go:255-262` (`ErrRefused` on an unapproved config), `tenting.go:266-276,810-815`.
   - Fix: D7 names the policy file, its approval and the start check, and Open risks gains the tenter test-data need.

8. **LOW, design.** `_lym/discussion/decision-record.md:158-160` (D6) against D4:87.
   - Summary: with HEAD detached at Y, `git reset --hard &lt;own tip&gt;` is not ref-moving under D6, so the host rewrites the index and worktree to the tip's tree and leaves HEAD at Y. Git would move the detached HEAD to the tip. The worktree then shows every Y→tip difference as an uncommitted change, against D4's "works as today".
   - Fix: the host also writes a detached HEAD to the target in a no-ref reset, or D6 states the divergence as a bound.

Throwaway repositories created: none.

Tool calls: none. Every finding comes from the inherited context.
