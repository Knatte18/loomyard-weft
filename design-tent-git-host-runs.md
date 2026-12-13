# Run tented merge steps and Master's reset on the host on the own branch

`tent-git-host-runs` · Task · feature, fabric, git, creel, loom, webster, shuttle, cwd, pattern, stencil · starting · Worktree-Create

Decision record: [Sketch](decision-tent-git-host-runs.md)

Depends on: [`cross-hub-depends-on`](design-cross-hub-depends-on.md)

Filed from the Sketch `tent-git-writes-via-broker`.

Takes: The record's D7 and D10 whole, and these steps of other decisions that D10 needs to land whole: D6's own-branch read from the slug alone (a `fabricengine` form of `PairTaskBranch` that skips the task worktree's HEAD read, refusing none or several), and D3's `LYM_CODE_STORE` and `LYM_WORKTREE`, set by `internal/shuttleengine/tentaccount.go` at each tented start and revival, which D10's in-tent verbs key on. The host-git policy needs no copy in tenter's test data to land here; whether tenter wants one rides on the tenter request tent-git-grants-drop carries (Open risk on D7's policy).
Delivers: D7: `fabricengine` verbs on a pair's own branch named with its old tip (commit by `write-tree`/`commit-tree` with named parents and `update-ref` compare-and-swap with `--git-dir=<common dir>`, ref move by compare-and-swap, index and worktree resets and merge-state removal in `destroy.go`, the stage against a private index copy under `lym-host` with the gitlink checks), every tent-writable file opened without following a symlink, the host-git policy `internal/tenting/hostgitpolicy/grants.yaml` with its constructor beside `tenting.ForAgent` and its refusal while missing or unapproved, `lymdirs` names `lym-host` and `tenter-git`, and creel's daemon removing leftover stage directories at its start. D10: gated kinds `fabric-merge` and `webster-reset` beside `KindWebster`, admitted by the identity record's `Name`, run by `lym loom broker-run`; plumbing-and-confined forms of `runMergeStart`, `runMergeConclude`, `runMergeReset` and `runStageResolved`, with `fabric-merge.json` checked against host-read facts; the host `webster-reset` with its leased push and own-branch `RemoteOnlyCommits`; the in-tent refusals of `lym fabric` code-store writes keyed on `LYM_CODE_STORE`; `MergeTree` into a private object directory in a tent; no fetch in `ReadParentTips` in a tent; the shed driver guide's escalation line; `PATTERN-tent-exits` and `PATTERN-lym-files`.
Exports: The own-branch `fabricengine` verbs (production callers in this part: the `fabric-merge` steps and the `webster-reset` run; `tent-git-shim-broker` adds the broker's handler as a caller). The slug-only pair branch read (callers: both gated kinds here). `strandbroker.KindFabricMerge` and `KindWebsterReset` (callers: `fabriccli` merge verbs and `webstercli` reset, in this part). The host-git confinement constructor and `lymdirs` `lym-host` and `tenter-git` names (callers: the gated runs and creel's daemon start, in this part). `LYM_CODE_STORE` and `LYM_WORKTREE` (readers: `fabriccli` and `webstercli` in-tent branches, in this part; the shim in `tent-git-shim-broker`).

The part changes these packages:

- internal/fabricengine (about 1500 changed lines)
- internal/fabriccore (about 150 changed lines)
- internal/gitrepo (about 400 changed lines)
- internal/tenting (about 300 changed lines)
- internal/tenting/hostgitpolicy (about 110 changed lines)
- internal/lymdirs (about 25 changed lines)
- internal/strandbroker (about 250 changed lines)
- internal/loomcli (about 180 changed lines)
- internal/fabriccli (about 400 changed lines)
- internal/webstercli (about 70 changed lines)
- internal/websterengine (about 200 changed lines)
- internal/beamcli (about 30 changed lines)
- internal/shuttleengine (about 50 changed lines)
- internal/creelcli (about 40 changed lines)
- pattern (about 40 changed lines)
- contracts/stencils/shed (about 6 changed lines)
