verdict: rejected

## Findings

- 4acfb3bf6 `internal/tenting/writeprobe.go`, `internal/tenting/tenting.go` (`writableOf`): the identity exclusion fails open for a guarded directory that exists inside the start as a private place's scaffold and holds a host bind beneath it.
  The probe sets `found=$t` both when `opens "$t"` succeeds and when `beneath "$t"` finds a writable entry deeper down, and it prints the identity of `$t` in both cases.
  A scaffold directory that tenter makes in the private home's tmpfs has another identity than the host directory at that path, so `writableOf` drops the path, even when the writable entry beneath it is a bind of a host directory that the start writes on the host.
  When `opens` succeeds on the writable tmpfs scaffold, `beneath` does not run at all.
  This hits a guard lym relies on today: `tentGuards` guards lym's per-user state directory (`~/.local/state/lym`) as a whole, and that directory exists inside the start only as a scaffold, because the policy binds `${git_shim_dir}` beneath it.
  A fitted or edited policy that grants write on a path under it, such as the git hooks or launch scripts that lym's unconfined programs run, now passes the check, where before the fix it counted.
  The same holds for any guarded directory under the private /tmp or home that holds a writable grant beneath it.
  The failing case, a path such as `/tmp/tmux-<uid>` that is missing inside the start and judged at a private ancestor, is right to exclude, since a write there creates a file of the start's own.
  The exclusion has to stay limited to what the start writes at the judged file itself:
  a writable entry found beneath a directory needs to be judged by its own identity, or the directory needs to count, never be dropped for its scaffold's identity.
  `TestAgentPolicy_ATaskSessionReadsTheHubAndWritesNoOtherWorktree` (or the check's own table tests) needs a row that pins this: a guarded directory in the private home with a writable grant beneath it counts as writable.
  The other commit, 316335d6f, is sound and needs no change.
  It fits the test's policy to its hermetic tmux server under lym's temp root, as the test already does for the `lym_temp` write.
  A production hub's tmux socket directory is not bound into the private /tmp.
