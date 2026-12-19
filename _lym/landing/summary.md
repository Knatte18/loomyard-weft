# Tent every language under one policy with a per-hub agent cache

Tented sessions and code runs now start under one policy whatever the hub's language.
They write the worktree, lym's own grants, the private `/tmp` and home, and one agent cache per hub.
Of the host's package caches they read Go's download cache and NuGet's package folder, and they run the toolchains installed in the home.
tenter moves from v0.13.1 to v0.16.0, and the shipped agent policy takes that release's lym-agent fixture whole.

## What changes

- Each hub gets its own cache directory under `~/.cache/lym-agent/`, filled into the new `${agent_cache}` placeholder.
  It replaces the machine-wide Go build and module caches.
- A language row in `languages.yaml` has a new `tent` group that points Go, NuGet, uv, npm and Cargo caches into that directory.
  A tent setting wins over a session setting of the same name, and untented processes are unaffected.
  Go also sets `GOTOOLCHAIN=local`, and NuGet reads the host's `~/.nuget/packages` as a fallback folder.
- The policy grants `exec` on the uv Python, fnm Node, rustup and `~/.cargo/bin` directories.
  A launch or code run gets lym's `PATH` with links resolved and missing entries dropped.
  A revival keeps the pane shell's `PATH`.
- A start is refused while a fnm Node install holds a readable `etc/npmrc` or npm builtin `npmrc`, which can carry a registry token.
- The policy sets `required: true`, sizes the private `/tmp` at 8 GiB and the home at 1 GiB, leaves listed entries of `/etc` out of its read, and drops both git config grants.
- `session_bytes` rises from 16384 to 1048576, so a start can send up to 1048576 bytes to untrusted hosts on the allowed ports.
- A Codex session inside a tent can write its hub's cache.
  The old Go cache entries leave `codex.writable_roots`.

## Design decisions

- Code run from inside a tent writes its temporary files beneath the `TMPDIR` tenter names and its caches beneath the hub's agent cache.
  A tool's write in the home that no tent setting redirects fails there; the fix is to add the tool's variable to its language's `tent` group.
- An approved policy without `agent_cache`, a link or non-directory where a cache directory belongs, a missing layer and a readable npm config all halt the run for the operator.
- A session can plant build-cache entries, packages or tool config files in its hub's cache, and later tented starts of that hub follow them.
  This includes a Go test result that a later cached test run reports as a pass.
  The per-hub split keeps this from reaching other hubs.
- lym asks no tool where its cache or toolchain is.
  A cache or toolchain moved from its default path is not reached.

## To do after deploy

Tented starts of a hub are refused until its approved policy is replaced.
Once every machine that runs the hub has the deploy, copy the shipped policy into the hub's `_tenter/`, then run `lym tenter approve` from a host shell on each of those machines.

The old `~/.cache/lym-agent/go-build` and `go-mod` directories are no longer used and are not removed.

## To check

- The Rust cache and toolchain paths follow rustup's defaults and have not been tried with a Rust start.
- The hub policy tests and the broker smoke test now skip on a machine lacking any tenter layer.
  Check that they ran, not skipped, where you rely on them.
- The integration suite's verify step failed once and passed on rerun.
  These tests in `internal/hubreconcile`, which this change does not touch, are flaky:
  - `TestEnsure_AFailedBoardWriteIsRestoredAndCommittedLater`
  - `TestEnsure_CommitsAPrimeFoldOnTheNextWalkWhenItsCommitIsRejected`
  - `TestEnsure_FirstConfigWriteMarksEveryReinterpretationAndMailsNothing`
  - `TestEnsure_UnpushedHubWideCommit/ReplayedOverAnUpstreamMovedOnOtherPaths`
  - `TestEnsure_UnpushedHubWideCommit/LeftUnstampedOverAnUpstreamThatChangedTheSameFile`
  - `TestEnsure_FoldsThePrimesConfigIntoTheBoard`
  - `TestEnsure_LeavesAPrimeBeamFileItMustNotCommitInto/MidMerge`
  - `TestEnsure_LeavesAPrimeBeamFileItMustNotCommitInto/UntrackedFile`
  - `TestEnsure_LeavesAPrimeBeamFileItMustNotCommitInto/UnparseableFile`
  - `TestEnsure_LeavesAPrimeBeamFileItMustNotCommitInto/UncommittedEdit`

## Merge danger

**Door:** two-way
**Blast radius:** tenting

A revert does not restore a hub's `_tenter/` copy that was replaced after deploy; that copy has to be put back and approved by hand.
