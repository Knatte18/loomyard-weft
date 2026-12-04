```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F2, F3, F4 and F7 change set.

**LOW**: `internal/farmserve/doc.go`, the added sentence "It removes GOTMPDIR too, so a sent one cannot point a run's temp files outside the run."
"It" has no clear antecedent. The sentence follows "A command that sees one starts in a scope of that bus, which the farm has none of.", so "It" reads as that command or the farm. The intended subject is the override set, named two sentences earlier in "The override set removes the session bus variables, which a sent entry could still carry." Naming "The override set" in the new sentence fixes it.

No other disagreement found:
- The `GOTMPDIR` statements in `doc.go`, `golang.go`, `language_test.go` and `runner_integration_linux_test.go` agree with the new `Unset` entry. The hits under `docs/research` are dated reports, and `tools/machinecost/newbinary.go` sets `GOTMPDIR` for its own local build.
- The 160 MB / 16-CPU figure is gone from both cap comments, and the search found no other copy in the tracked files.
- The new warning in `child.go` agrees with the surrounding cancel comment, including the Windows case where the child alone is killed.
- The summary's added `GOTMPDIR` sentence and the `gate` blast radius agree with the code changes.

Tool calls:
1. `git grep` for `GOTMPDIR`, `160 MB`, `16-CPU`, `sessionBusEnv` and "session bus variables" across tracked files: my context held only a search of `internal/farmserve` and `internal/gaterun`.

No throwaway repository created.
