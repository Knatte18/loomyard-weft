---
round: 1
focus:
  - "internal/gatecli/farmattempt.go and farmresults.go (copyBackWritten): walk every way a farm run can end after its commands started (finished, timed out, cancelled, killed, no result, refusal, output error, a retried or repeated attempt) and settle, against the Goal's Scope, whether each write is either copied back or named as dropped in the result."
  - "internal/gaterun/attempt.go and strayfiles.go: which writes does the written listing see (ignored paths, deletions and renames, files in the tree the caller did not send, symlinks, a git listing that fails before or after the commands, same size and mtime), and for each one missed, does the result say anything?"
  - "internal/gatecli/farmresults.go copyBack: what happens to a worktree file that differs from what was sent to the farm (edited while the run was queued or running), to an existing file's mode, to a partly written file, and to paths such as .git that os.Root still admits?"
  - "internal/gatecli: how a dropped-files line in farm.causes affects the tier's outcome and exit code on a passing run, and whether the printed way forward (--host local) is accurate for every reason a file is dropped."
  - "internal/gatecli/tierrun.go runTierChecked and farmattempt.go: with stray files now copied back, check the line == result.strayLine comparison and the resulting pass or fail against a local run of the same tier, including when the two listings differ."
  - "lymnet farmserve, farmlisten and farmwire: the shared chunk buffer bound against the worst case of results plus written files (encoding overhead, many small or empty files, long paths), the run directory's lifetime relative to sending, and the protocol bump to 18 with a peer of an older version."
  - "Tests: whether the new caller-side, farm-side and relay paths (copy-back drops, the 32 MiB and 200-name bounds, farmWrittenFiles chunk errors, the end-to-end chunk transfer) are checked by a test that would fail without them, and whether the changed integration tests still assert what their names and comments say."
  - "Documentation and records: package docs, pattern/PATTERN-gate-farm.md, comments and the two commit messages against what the code does, including any other doc that still states that nothing a farm run writes returns to the caller."
---

Seed for round 1. The decision record holds only the Goal, so its Scope paragraph is the answer key:
any farm run whose tests write files in the tree, copied back as the fix, no fallback to this machine,
and a dropped write named in the result until it is copied back.
