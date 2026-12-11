# Fill more tenter policy placeholders and guard lym's state directory

The `lym-agent` tenter policy names more placeholders than lym filled, and its grants need directories that may not exist yet.
lym also set no `TMPDIR` for a tented session.
Separately, the launch probe guarded only the launch-script directory of lym's per-user state directory,
though lym's own git hooks live there too.

## What changes

lym now fills these placeholders, in addition to `worktree`, `bolt`, `git_common_dir` and `bolt_git_common_dir`.
Each is passed only when the hub's `_tenter/grants.yaml` declares it.

| Placeholder | Value |
|---|---|
| `git_dir` | the worktree's git directory |
| `records` | the records worktree paired with the code worktree (`<task>-weft`) |
| `records_git_dir` | the records worktree's git directory |
| `lym_bin_dir`, `tenter_bin_dir` | the directory of the lym binary, which runs tenter |
| `lym_temp` | lym's per-user temp root |
| `creel_dir` | creel's socket root under the temp root |
| `tmpdir` | a session directory under the temp root, also set as `TMPDIR` inside the tent |

- Session launches, revivals, operator launches and lym's own runs of worktree code all resolve their confinement through
  `shuttleengine.AgentConfinement`.
- In a hub, `AgentConfinement` first creates Bolt's `.lym/config/`, the gate's prebuilt-binary directory and `.lym/farm`.
  A declared `creel_dir` or `tmpdir` is created too.
- A launch is refused when the tent can write anywhere under lym's per-user state directory.
- A policy that declares `records` or `records_git_dir` refuses a start from a checkout with no records worktree.

`account_dir`, which the `lym-agent` policy also names, is not filled by this change.
tenter refuses a declared placeholder with no value,
so a policy that declares `account_dir` still refuses to start until something fills it.

## Design decisions

- The records placeholders mean what the `lym-agent` policy means by them:
  the records worktree and its own git directory, not the Bolt checkout and its git common directory.
  The path reaches the start through the new `shuttleengine.Config.RecordsDir`.
- `lymtemp.SessionDir` adds a second kind of directory under the temp root: `s` plus a hash of a key, mode 0700.
  A run directory does not fit, since its lock belongs to the starting process and a sweep would take it from under a live session.
  `Root.Sweep` never removes a session directory, so it stays until the root is cleared.
- The session directory is keyed on the worktree root, so every start from one worktree shares one `TMPDIR`.
  A revival rebuilds its line from a stored line and has no session identity to key on.
- `tenting.Unwrap` now reads past the `env` words between `--` and `sh -c`, so a revival can rewrap such a stored line.

## To check by hand

- `internal/tenting/tenting.go` (`forAgent`) hands a confined child a `TMPDIR` that is not a run directory.
  `pattern/PATTERN-lym-files.md` § Temp root is amended here to allow a session directory for a process that outlives its starter.
  lym's own runs of worktree code take it as `TMPDIR` too, though lym waits on them, so they fall outside that condition.
  Confirm whether the rule or the code should change.
- `forAgent` makes the `tmpdir` directory per worktree, not per session.
  Concurrent sessions of one worktree, and lym's runs of its code, share it and nothing cleans it up between them.
- The tests stand in for tenter.
  Check a real launch and a revival on Linux under the `lym-agent` policy with `account_dir` left out,
  including that the wider state-directory guard does not refuse a launch the policy should allow.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
