```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens, running each changed function and branch of the diff with concrete cases.

I found no correctness findings in the production code. I did not step through the changed test code, apart from the non-Linux pty stubs noted last.

**Cases run:**

| Function or branch | Case | Result |
|---|---|---|
| `recordedSessionToProbe` | name `""`; name equal to the engine's session; `"svc"` | false / false / true, same as the old guard |
| `recordedSessionListedOn` | listing error with `"svc\n"` as output; `"svc-2\n"`; empty listing | all false; no prefix match |
| `classifyProbedSession` | probe error; other incarnation; same incarnation | unidentifiable / absent / live |
| `classifyRecordedSessionLocked` | unlisted session; listed with failed probe; listed and matching | absent with nil error; unidentifiable with the probe error; live with nil. The new `return ..., probeErr` is nil on both success paths |
| `planShellEpisode` | every combination of failed, episode open and Windows | same outcomes as the old switch, including the no-op |
| `ensureShellWindowLocked` | rename fails, no episode, Linux; success with episode open | warns and records the failure; logs recovery and clears it; a failed `set-option` is still logged at Debug |
| `TmuxCmd.shellWindow` | `st` nil; empty `SelvagePaneID`; pane unlisted; `list-panes` error | same as the old loop over `recordedPaneIDs`, which holds at most the Selvage pane |
| `windowPlacementMode` | source is `TemplateSource` (-1); source is the prime (name `""`); named place; `LookupWithSource` error | no index on -1; the error returns before the index |
| `placementModeFrom` | inherit with empty place name; `"next"` with `""`; `"next"` with `"beam b"` | desktop key / prime / named place, same order as before |
| `retileSlug` | the prime's name; a task's name | `""` / the name |
| `windowHubOf` and `windowWorktree` | resolve error; resolved with empty board; hub worktree; `IsPrimeWorktree` error | `nil,false,nil`; `errNoHub`; the location; wrapped error, all as before |
| `windowTitleFallback` and `terminalWindowTitle` | resolve error; nil error | base name, and the cause is still logged; falls through to `PrimeName` |
| `tentedRemoveRefusal` and `tentedRemoveFlagRefusal` | untented; tented with no flag, recursive, detach, both | nil; nil, recursive refusal, detach refusal, recursive refusal first |
| non-Linux pty stubs | `startInPTY`, `waitForClientAttached`, `attachOneClientPerSession` | each calls `t.Skip` before returning a zero value |

**Tool calls:**
1. Read `shellWindow`, `shellWindowOf`, `recordedPaneIDs` and `ensureShellWindowLocked` (`windowtarget.go`, `selvagepane.go`, `windoworder.go`): the diff hunks did not show the whole bodies or callees.
2. Read `windowPlacementMode`, `TemplateSource`, `realtmux_pty_other_test.go` and the helper names in both rigs: the sentinel's value and the pty stubs were not in the manifest.
