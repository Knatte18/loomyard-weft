```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the review's proposals that the fixer carried out as written.

Findings:

1. **LOW**: `internal/beamcli/autonomytoggle.go#stepAutonomy`, the re-read after the write and its "unset the local override" error (F8). The proposal treats every mismatch as a local override, but a failed level read also mismatches.
   - `hubgeom.Autonomy` answers off on any failed read: a `PrimeWithoutGit`, chain-from-board or `LookupAutonomy` error (`internal/hubgeom/autonomy.go`, `autonomyWithRefusal`).
   - Concrete case: for a beam, the chain cannot be read, for example because of an unreadable board. The pre-read gives off, so `next` is on and the child writes it to the worktree file. The re-read gives off again.
   - The click then says "the orch still reads false; way forward: unset the local override with `lym config beam --layer local --unset autonomy`". There may be no local override, so that step changes nothing, and the real cause goes unnamed on the bar.
   - The command itself is valid: `dispatch` in `internal/configcli/configcli.go` accepts `--layer local` with `--unset`.
   - The lookup order otherwise supports the premise. `fileTaskSetting` reads only the worktree's own worktree and local files, so a successful read can mismatch only through the local file.
   - A change that would close it is to take the re-read through `hubgeom.AutonomyWithRefusal`, or `AutonomyQuietly`, and word a failed read separately. That the pre-read writes "on" after a failed read is older than this round and is not part of this finding.

I built no breaking case for the other findings carried out as proposed (F1, F2, F3, F4, F6, F9, F11, F12, F13, F14, F15, F16). On F13, the raw `window_name` readings flip between `tmux` and `bash` across files in `fbdffc4c7`. The old recordings were mixed the same way, and the real-tmux compare diffs only `Readings`, so I do not count it.

Throwaway repositories created: none.

Tool calls (all read-only):
- `sed`/`grep` on `internal/configcli/configcli.go`: how `--layer` combines with `--unset`; the context never showed that code.
- `grep` on `internal/dobbyengine/tasksetting.go` and `internal/hubgeom`: located the lookup functions; the context lacked the layer order.
- `git show fbdffc4c7` and `grep` on `internal/testkit/tmuxrec`: the window-name readings in the re-recorded files; the context showed only part of one file's diff.
- `sed` on `internal/dobbyengine/tasksetting.go`: `LookupWithSource` and `fileTaskSetting`; the context lacked their bodies.
