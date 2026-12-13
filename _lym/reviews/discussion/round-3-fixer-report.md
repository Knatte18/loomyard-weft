---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
---

# Round 3 fixer report — discussion

## Changes

- F1, decision record D10.
  Both gated kinds now act on the own branch D6 reads from the slug and never take a branch from HEAD, `CurrentBranch` or `MERGE_HEAD`.
  D10 names the HEAD-following code they reach today (`resolvePairWarpCheckout` and `updateRemoteBranch` in `destroy.go`, plus `gitrepo/merge.go` and `fabriccore/mergeflow.go`).
  It states each step's plumbing route.
  - The conflicted merge is settled: `merge-tree --write-tree`, then a mode-0 removal and the stages through `update-index --index-info`, then `MERGE_HEAD`, `MERGE_MSG` and `MERGE_MODE` written by the host.
    The fix-claims fork checked this on git 2.53.0.
  - `webster-reset` admits only the worktree's Master strand, `<shortname>:<slug>:webster` (`websterengine.MerriamStrandRole`).
  - The bound now reads "any ancestor of its own branch's tip … no gated run moves another branch". The parent-branch claim is gone.
  - The "Unverified" report-head sentence is replaced with `PlanReset`'s ancestor-of-HEAD answer.
  - The merge criterion gains the HEAD-redirect row and the non-Master refusal row.
- F2, decision record D10 and support log Turn 4.
  - The merge verbs ask the broker only when the common dir is `LYM_CODE_STORE`, and run in-process elsewhere.
  - The `lym fabric commit` acceptance bullet is replaced with `lym fabric remove`, and `lym fabric commit` is dropped from Turn 4's writers, with the `ScopedPathspec` reason.
  - `StageResolved` and `StageTrackedChanges` are added to Turn 4's entry points.
  - The `gitexec`-outside-`gitrepo` unverified item is replaced with its result.
  - D10's bound names the shed driver's repair verbs.
- F3, decision record D7.
  - The host-git policy's `env` section keeps `PATH`, `HOME`, `USER`, `LOGNAME`, `LANG`, `LC_*`, `TZ`, `XDG_CONFIG_HOME`, `GIT_INDEX_FILE` and `GIT_OPTIONAL_LOCKS`, and sets none.
  - Its `network` section is `access: none` with `local_tcp: deny`.
  - D7's bound states the network limit: none under `namespaces`; without that layer no TCP, and UDP open.
- F4, decision record D7 and D10, plus a Q21 ledger entry.
  Of the two choices, the fix moves every ref and makes every commit by plumbing outside the confinement (`commit-tree`, and `update-ref` with the old value).
  The confinement covers only index and worktree writes, and the policy states it grants no `refs` or `logs` write.
  The merge criterion requires that a fast-forward `merge-in`, a conclude, an abort and a `webster-reset` each succeed under the policy.
- F5, decision record D7.
  - The stage creates `index.lock` exclusively, opens `index` without following a symlink, refuses anything but a regular file, and writes through its own descriptor.
  - The stage directory moves to `lym-host`, a new `lymdirs` name beside lym's state directory, which no agent grant reads.
  - A general no-follow rule covers every tent-writable path the host touches unconfined.
  - The host-execution criterion gains the symlink-`index` row.
- F6, decision record D7 and D9.
  - The host-git config directory moves out of Bolt into a per-hub directory under `tenter-git` in lym's per-user state directory, and is approved under `TENTER_CONFIG_DIR`.
  - D9 probes it, and its criterion includes it.
- F7, decision record D6 and D7.
  - A `--mixed` or `--hard` reset removes the merge state git's reset removes.
  - D6 refuses `--soft` during a merge or with an unmerged index.
  - The host-execution criterion gains the reset-then-continue row.
- F8, decision record D10.
  The "Unverified" sentence is replaced with the `runCheckedEnv` → `RunWithEnv` answer, and a new acceptance bullet requires that a tented `MergeTree` leaves the store's objects unchanged.
- F9, decision record D7, Scope and Constraints.
  The host operations are general `fabricengine` verbs on a pair's own branch, with the destructive primitives in `destroy.go`.
  The `PATTERN-fabric-boundary` Constraints bullet now states that rule.
- F10, decision record `## PATTERN changes` and Constraints.
  - A `PATTERN-gitrepo-client-boundary — changes:` bullet with the shim's exception, at 279 characters against the 280 cap.
  - The review bullet on the background file covers the exception.
- `lym loom validate-discussion` answers ok after the last edit.

No test was added or changed, since the target is a decision record, so no red-check applies.

## Self-check

- fix-consistency, MEDIUM, support log "reached only from the `lym fabric` verbs" is false: fixed. The bullet now names `lym webster reset`, the teardown runner and the prime's dobby (merged with the fix-claims duplicate).
- fix-consistency, LOW, the `--soft` refusal has no `Decide` criterion row: fixed. A row was added.
- fix-consistency, LOW, D9's way forward does not say which policy: fixed. D9 names the agent policy and why.
- fix-claims, MEDIUM, `--index-info` leaves the stage-0 entry: fixed. D10 removes the entry with a mode-0 line before adding the stages, and cites the 2.53.0 behaviour.
- fix-claims, MEDIUM, support log "only" claim: fixed (duplicate of the fix-consistency finding).
- fix-proposal, BLOCKING, `PlanReset` re-reads a HEAD the tent can flip: fixed. The host also refuses a target that is not an ancestor of the own tip, read by ref name.
- fix-proposal, MEDIUM, fast-forward moves the ref before the worktree: fixed. The index and worktree move first, refusing over uncommitted changes, then the swap; a failed swap moves them back.
- fix-proposal, LOW, PATTERN text drops "`gitrepo`/`dotgit` do" and changes the freeze's meaning: fixed. Both are restored within 279 characters.
- fix-way-forward, MEDIUM, the `--soft` refusal names no way forward: fixed. It names merge `--continue`/`--abort` or a `--mixed`/`--hard` reset.
- fix-way-forward, LOW, the webster-reset admission and HEAD refusal name no way forward: fixed. They now name Master or the host shell, and `git switch`.
- fix-way-forward, LOW, the driver guide is not updated: fixed. Scope, D10's bound and a review criterion add the guide's escalation line.

## Disputed

None.

## Deferred

None.

## Rulings

None.
