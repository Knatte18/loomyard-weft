```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each changed function and branch with concrete inputs, including empty, sentinel and failure values. No defect rises above LOW.

**List: each function or branch, the case run, and the result**

- **`readsOwnFiles` (`internal/dobbyengine/tasksetting.go:339`)**
  - A beam or the prime (`Entry=false`) with `window_placement` gives true, so its own files are read. Correct.
  - An entry (`Entry=true`) with `window_placement` gives false, so its files are skipped. Correct.
  - An entry with `autonomy` gives true, so its files are read as before. Correct.
- **`lookupWithPlace`, file branch (`tasksetting.go:312`)**
  - An entry head whose worktree file says `off`, with no `run_settings`, beam `""` and prime `next`: the files are skipped, `entryTaskSetting` finds nothing, the prime's file gives `next`, and the source is the prime's index. Correct.
  - The same head with `run_settings` `beam.window_placement: same` gives `same` and source 0. Correct.
  - An entry whose own file holds an invalid `sideways`: that is no longer read or refused. This is intended, since the value no longer counts.
  - The account keys still return early through `lookupAccountWithPlace`. Unchanged.
- **`lookupWithPlace` on a `parentOfChain` head (`internal/hubgeom/tasksetting.go:100`)**
  - A worktree the board lacks has a head with `Entry: true` and no `RunSettings`. Its own `beam.yaml` `window_placement` is now skipped too, and nothing at the head can set the mode. The decision covers task, note and project entries, and this head is not a board entry. Finding F3.
- **`windowPlacementMode` (`internal/reedcli/placewindowchild.go:196`)**
  - If `TaskSettingChain` fails, the error is returned with an empty `modeFrom`. Correct.
  - If `LookupWithSource` refuses a value, the function returns early, so a source index of 0 is never used. Correct.
  - Prime file sets `""` explicitly: `perTask==""`, so the attribution is `desktop.window_placement of the machine`, and the mode is the machine's. That is accurate in effect.
  - Nothing is set anywhere: the template gives `""`, the inherit case comes first, and the attribution names the machine. The machine-mode attribution is imprecise when no machine layer sets the value. Finding F1.
  - The template case (`source == TemplateSource` with a value other than `""`) cannot be reached while the template is `""`. Finding F4.
  - Prime file sets `same`: the source is the last index, `Name == ""`, and the attribution is "of the prime". Correct.
  - A `parentOfChain` prime under its own name never reaches this, because the slug is `""` and the chain is prime-only. Correct.
  - A task's `run_settings` set `next`: the attribution is `beam.window_placement of task`. Correct.
  - A `TemplateSource` of -1 is never used as an index, because the template case runs before the `Places[source]` cases. Correct.
- **Way-forward text in `windowPlacementMode` (`placewindowchild.go:204`)**
  - A bad value in an entry's `run_settings`: the text names `run_settings`. Following it repairs the value.
  - A bad value in a beam's or the prime's local file: the outer text names `lym config beam --set` without `--layer local`. That writes the worktree file, which the local file still overrides. The wrapped inner error names the right command through `beamSetCommand(local)`. Finding F2.
  - A bad value in the machine's `desktop.window_placement`: `desktophook.LoadConfig` refuses it first, with its own way forward. Not reached.
- **`ArmDesktop`, off branch (`internal/kwinplace/arm.go:28`)**
  - Mode `off` logs one line and returns `""` with no error, before any tiling read. Correct.
- **`placeLocked`, off branch (`internal/kwinplace/flow.go:332`)**
  - Window seen on desktop B2: `seenOn` is B2, the log target is B2's label, and the record call is unchanged. Correct.
  - Window not in the snapshot: `seenOn` is `""` and the target is logged as `""`. This is harmless and the record is unchanged.
- **`retileWindowMode` (`internal/reedcli/retile.go:34`)**
  - It drops `modeFrom` and passes the mode and error through. Correct.
- **Changed tests**
  - `TestPlacementRequest`: `task`'s `run_settings` `next` gives mode `next`, and `ModeOf(task)` gives `next`. The expectations hold under the new rule.
  - `TestPlaceWindowChild`: `refused`'s `run_settings` `sideways` is refused through the entry branch. Correct.

**Findings**

- **F1.** LOW, design.
  - Location: `internal/reedcli/placewindowchild.go:210`.
  - Summary: whenever the per-task value is `""`, `modeFrom` reads `desktop.window_placement of the machine`. The value `desktophook.LoadConfig` gives can come from the desktop template (`"off"`) or the hub's `desktop.yaml`, not only the machine layer.
  - Effect: an off mode coming from the desktop template default is logged as the machine's setting. That is the case of a window left where it opened that the log is meant to explain.
  - Evidence: `internal/desktophook/template.yaml:3` (default `"off"`); `placewindowchild.go:167,210`.
- **F2.** LOW, design.
  - Location: `internal/reedcli/placewindowchild.go:204-206`.
  - Summary: for a refused value set in a beam's or the prime's local file, the outer way forward names `lym config beam --set &lt;key&gt;=&lt;value&gt;` without `--layer local`. Following it writes the worktree file, which the local file overrides, so the refusal stays. Only the wrapped inner error names the right command.
  - Evidence: `internal/dobbyengine/config.go` (`checkTaskSetting`, which uses `beamSetCommand(local)`); `tasksetting.go:357`.
- **F3.** LOW, design.
  - Location: `internal/dobbyengine/tasksetting.go:339-341`, reached through `internal/hubgeom/tasksetting.go:100`.
  - Summary: a worktree the board lacks is walked by `parentOfChain` with `Entry: true` on its head. `readsOwnFiles` therefore skips that worktree's own `beam.yaml` for `window_placement`, and the head has no `run_settings`, so nothing at the worktree itself can set its mode.
  - Why it matters: the decision covers task, note and project entries. This head is no board entry, and neither the code nor its doc comment says the rule applies to it.
  - Evidence: `hubgeom/tasksetting.go:99-100`; `tasksetting.go:43` ("Entry marks the place of a task, note or plain project").
- **F4.** NIT, design.
  - Location: `internal/reedcli/placewindowchild.go:211-212`.
  - Summary: the `source == dobbyengine.TemplateSource` case is unreachable. The template's `window_placement` is `""`, which the inherit case catches first.
  - Evidence: `internal/dobbyengine/template.yaml:11`; `placewindowchild.go:209`.

**Tool calls**

1. Grepped `desktopLabel` and `kwinplace.Mode` in `internal/kwinplace`. My context lacked both: I needed `desktopLabel` to see what the off-branch log does with an empty `seenOn`, and `Mode` to see how an empty per-task value is resolved.

I created no throwaway repositories.
