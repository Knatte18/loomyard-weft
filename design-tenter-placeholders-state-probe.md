# Fill every tenter placeholder, give each session its TMPDIR, and refuse a tent that can write lym's per-user state

`tenter-placeholders-state-probe` · Task · enhancement, shuttle

Depends on: [`tenter-config-di-followup-606710`](design-tenter-config-di-followup-606710.md), [`reed-replay-rewr-followup-f23a98`](design-reed-replay-rewr-followup-f23a98.md), [`tent-policy-prob-followup-5959d9`](design-tent-policy-prob-followup-5959d9.md), [`tenter-in-lym-binary`](design-tenter-in-lym-binary.md)

The tenter hub's `lym-agent` test policy names placeholders beyond the four lym fills today.
lym passes only `worktree`, `bolt`, `git_common_dir` and `bolt_git_common_dir`, each as `tenter run --set name=value`,
and only when `_tenter/grants.yaml` declares it (`internal/tenting/tenting.go`).
It sets no `TMPDIR` for a tented session, and creates no directory a policy names before a session starts.

## Fill every placeholder tenter's policy uses

Fill these too, each from a value lym already holds:

- `git_dir`: the worktree's git directory (`dotgit.Geometry.GitDir`).
- `records` and `records_git_dir`: the records store, which is Bolt's checkout and its git common directory.
- `account_dir`: the session's Claude account config directory.
- `lym_bin_dir`: the directory of the lym binary the session runs.
- `tenter_bin_dir`: the directory of the tenter binary.
- `lym_temp`: `lymtemp.Dir()`.
- `creel_dir`: creel's flag directory.
- `tmpdir`: a per-session temporary directory under `lym_temp`, which lym creates and sets as the session's `TMPDIR`.

Create each directory a declared placeholder names before the session starts, such as `.lym/gate/prebuilt` and `.lym/farm`,
so a policy grant never points at a missing path.

## Probe lym's per-user state directory

lym's own git hooks directory (`internal/gitexec/confine.go`) and reed's launch scripts live under the per-user lym state directory,
and lym's unconfined programs run them.
The launch probe (`internal/shuttleengine/tenter.go`) does not check the git hooks directory.
Refuse a session launch whose tent can write lym's per-user state directory, as for the other guarded directories.
