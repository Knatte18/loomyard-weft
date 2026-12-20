```yaml
lens: fix-code-correctness
outcome: reported
```

Checked the fixer's changed code for correctness, path by path with concrete inputs, including call failures, callers and the new tests.

One finding:

- **LOW**: `writtenFiles` in `internal/gaterun/strayfiles.go`, with the `WrittenUncarried` doc comments in `attempt.go` and `runmessages.go`. It counts a "deletion" when a `stamps` path is missing from the `after` git listing, not when the file is gone from disk. A file that still exists but left the listing, for example because a command added an ignore pattern for it, is counted as deleted and reported as dropped. The comments say "the files the commands deleted". An `os.Lstat` returning not-exist would match them. This is an edge case.

Held under tracing:

- **Named-files bound:** `countNamedWritten` holds at 0 names, at 200, past the byte bound and when the first name alone is too long.
- **Copy-back:** `.git` paths, a regular file as a parent, escaping paths, unreadable files and mode-only changes all end as dropped or copied, as documented.
- **Stray-line early return:** the only setters of `strayLine` also fail the result. `runSkippedHere` applies to passing farm attempts only, so a stray-line result never reaches it.
- **Red checks:** the new behaviours broken on purpose failed their tests. The symlink row for `writtenFileChunks` was not broken, and its refusal is in code the fix did not change.

Outside my lens: the gate run ran the changed packages' own tests at tier0 only, plus the guards. Apart from `TestRunAttempt`, run in the red check against broken code, the tier1 tests of `gatecli` and `cmd/lym` were not run. `TestRunAttempt` has not been shown passing on the restored code.

Tool calls:
1. grep for `strayLine`, `copyBackWritten` and `runTierChecked` sites: my context lacked the full list of setters and callers.
2. grep for exit-code and outcome assignments, plus `farmattempt.go` around the `copyBackWritten` call: that call site was not in context.
3. read the `runSkippedHere` part of `farmroute.go`: the merge after a farm pass was not in context.

No throwaway repository created.
