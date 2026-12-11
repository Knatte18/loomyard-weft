# Fill tenter's placeholders and TMPDIR; refuse a tent writing lym state

A tenter start of an agent, or of code lym runs for one, now fills every placeholder tenter's `lym-agent` policy declares that lym holds a value for.
Before, lym filled only `worktree`, `bolt`, `git_common_dir` and `bolt_git_common_dir`.
tenter refuses a start with a declared placeholder that has no value, so that policy could not start a session at all.
A session launch is also refused now when its tent can write lym's per-user state directory, which holds lym's git hooks.

## What changes

- `tenting.ForAgent` takes the records worktree beside the agent's worktree and fills, when declared:
  - `git_dir` and `records_git_dir`: the git directory of the worktree and of the records worktree;
  - `records`: the records worktree, whose root holds the worktree's anchor;
  - `lym_bin_dir` and `tenter_bin_dir`: the directory of the lym binary, which runs tenter as `lym tenter`;
  - `lym_temp`: lym's per-user temp root;
  - `creel_dir`: creel's socket root under it, created 0700 when absent;
  - `tmpdir`: a session directory under the temp root, created 0700, which the program inside the confinement takes as `TMPDIR`.
- `Confinement.TempDir` carries that directory.
  `Line` and `Argv` set `TMPDIR` to it inside the confinement through `env`, beside `LYM_TENTED`.
- `lymtemp.SessionDir` makes the session directory, named `s` plus four bytes of the SHA-256 of a key.
  The sweep never takes it, since no live process holds its lock.
  A process whose temp directory is a session directory takes the root above it as its own, as for a run directory.
  Without that, a lym verb inside the session would open a nested temp root and miss creel's sockets.
- `shuttleengine.AgentConfinement` wraps `ForAgent` for every start: session launches, revivals, code runs and `lym claude run`.
  In a hub it first creates Bolt's `.lym/config`, the gate's prebuilt store and the farm listener's directory.
  The policy names those read-only, and tenter refuses a start whose read-only path is missing.
- The launch probe guards lym's whole per-user state directory instead of its launch-script directory alone.
  `internal/gitexec` puts lym's git hooks directory there, and lym's unconfined programs run those hooks.
- `tenting.Unwrap` reads past the quoted variables a line sets inside the confinement.
  A session line has carried `'env' 'LYM_TENTED=1'` since sessions were marked, and Unwrap did not read it.
  A revival then wrapped the stored line a second time instead of replacing its wrap.

## Design decisions

- `account_dir` is not filled here.
  A separate change fills it at every start, revivals and code runs included, where lym must look up which account a run used.
- Where the policy's comments and the request's wording differ, the values follow the policy, since tenter consumes them.
  - `records` is the records worktree, the anchor's checkout, not Bolt.
  - `records_git_dir` is that worktree's git directory, not Bolt's common directory.
    The policy requires `${records_git_dir}/commondir`, and a write grant on Bolt's common directory would cover its hooks.
  - `lym_temp` is the temp root, not one process's run directory, which ends with the process that made it.
  - `creel_dir` is creel's socket root, not its flag directory: the policy grants `connect` on it.
- The session directory is keyed by the worktree root, so every start from one worktree shares one `TMPDIR`.
  A revival rebuilds its line from an untrusted stored line and knows no session identity it could key on.
  A fresh directory per start would leave one behind at each start.
  The sessions of one worktree already share every grant, so sharing `TMPDIR` widens nothing.
  The directory stays until the temp root is cleared.
- `lym_bin_dir` and `tenter_bin_dir` both take the directory of the binary that runs tenter, since tenter is a verb of the lym binary.
- A revived line is still not marked as a session; only its wrap now carries `TMPDIR` when the policy declares `tmpdir`.

## Tests

- `TestForAgent` gains rows for the git directories and records worktree, the binary directory, and the temp-root directories.
  The temp-root row checks that `creel_dir` and `tmpdir` exist after the call.
- `TestConfinement_Line`, `TestConfinement_Argv` and `TestUnwrap` gain rows for `TMPDIR` inside the confinement.
- `TestRunner_StartsSessionsInTenter` pins the `records` value a hub runner passes, its anchor.
  It also pins the state directory among the probed paths and the Bolt directories a start creates.
- `TestSessionDir` pins the name, mode and reuse of a session directory, and that the sweep skips it.
  `TestResolveRootPath` gains a row for a session directory.

## Merge danger

**Door:** two-way
**Blast radius:** tenting
