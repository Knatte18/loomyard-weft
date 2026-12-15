```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the functions, branches and error paths the diff adds or changes.

**Cases run**

| Function or branch | Case | Result |
|---|---|---|
| `rowSettings`, module/key guard | `("batten","seed_ide")` and `("batten","close_window")` | Skips the board and reads the layers as before. Correct. |
| `rowSettings`, root-driven | Open beam project with `root_driven: true`, layers hold `open_window: true` | Returns `false, nil` before `locateTask`. Correct. |
| `rowSettings`, not root-driven | Self-driven beam, or a plain task under a root-driven beam | The lookup is by exact slug, so the answer is false and the layers are read. Correct. |
| `rowSettings`, board file absent or slug not on the board | `ReadTasks` gives an empty list | `RootDrivenBeams(...)[slug]` is false and the layers are read. Correct. |
| `rowSettings`, board read fails | Undecodable `board.json` | The error names the board and the slug. The gate and `battenSwitch` both wrap it with the key, and no window opens. Correct. |
| `rowSettings`, `locateTask` fails | Absent worktree, not root-driven | Returns `nil, err` as before. Correct. |
| `rowSettings`, entry marked done | Root-driven beam landed, batten not finished | `RootDriven` answers false, so the layers are read. See F1. |
| Entry gate through `env.Setting` | Lookup returns `false` | The bool check passes, so the gate does not hold and gives no error. Correct. |
| `reopenWindow` with `openWindowKey` | Root-driven, at Run-Shed, no client attached | `battenSwitch` gives `false, nil`, so it returns nil and runs no command. Correct. |
| `reopenWindow`, teardown with the worktree gone | `clientAttached` errors | Returns nil before any setting or board read. Unchanged and correct. |
| `wire` assignment | `location` is the prime and `slug` the run's slug | Same locator as before, and the board resolves from `HubPath`. Correct. |
| Beam adopted to self-driven mid-run | Mark cleared on the board | The next lookup reads the layers, as the comment says. Correct. |

**Findings**

**F1: LOW, `design`, `internal/battencli/window.go:37`**
- **Summary:** the skip ends once the beam's board entry is done, so a resume after the landing can still open a window for a root-driven beam.
- **Cause:** `hubgeom.RootDriven` answers only for a beam that is "open and not landed" (`internal/hubgeom/parentof.go:60`; `RootDrivenBeams` filters on `!isDone`, `internal/boardengine/parentbeam.go:58`). The child run's landing marks the entry done (`internal/loomcli/landingdeps.go:274-281`) while batten can still stand at Run-Shed.
- **Failing case:** the status is at Run-Shed, no client is attached, and the local board shows the entry done. The lookup then reads the default `open_window: true`, and the command runs.
- **Reach:** narrow.
  - With origin reachable, the resume is refused first as ended (`internal/battencli/resumereconcile.go:85`).
  - It gets through when origin is unreachable, which only warns and goes on to the local owner check (`resumereconcile.go:59-61`).
- **Contradicts:** `docs/overview.md:2211`, "opens none, at the row or at a resume, whatever `batten.open_window` holds".
- **Fix:** judge the mark for this switch without the done filter. I traced this by reading and did not run it.

**Tool calls (6)**
1. `internal/boardengine/beamend.go` and the done-status users: when the root-driven mark is dropped was not in context.
2. The `--no-reopen` and forced-window flags, `isDone` and `Store.Load`: the board load's failure modes were not in context.
3. A first search for the writer of the done status: it did not find the writer.
4. A narrower search for the same writer: it found `MarkTaskDone` in `internal/loomcli/landingdeps.go`.
5. `resumereconcile.go`, `MarkTaskDone` and `passArgs`: whether a landed beam's resume reaches `reopenWindow` was not in context.
6. `reconcileResume`, `preflightRunOwner` and `ClassifyEntry`: the ended verdict and the unreachable-origin path were not in context.

I created no throwaway repository.
