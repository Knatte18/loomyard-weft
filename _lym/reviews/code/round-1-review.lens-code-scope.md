```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the decision that asks for it, and checked whether each decision is built.

**Changes → decision**
- **C1, the dobbyengine lookup** (`readsOwnFiles` and its use in `lookupWithPlace`). Traces to the Added after Discussion entry, Option A: an entry reads `beam.window_placement` from its run_settings and the places above it. It also builds Goal "find why no arm and no move", since it removes the cause the Root-Cause trailer names.
- **C2, comments in `tasksetting.go`, `doc.go` and `template.yaml`.** Forced by C1.
- **C3, the two new rows in `TestLookupTaskSettings`.** Forced by C1.
- **C4, logging in kwinplace and reedcli.** Traces to Goal "log the plan with its anchor and reason where the operator can read it". This covers the off-mode plan lines in `arm.go:29-30` and `flow.go:333-335`, `mode_from` on every plan line, `Request.ModeFrom`, the `windowPlacementMode` attribution switch, the `retile.go` caller change and the kwinplace `doc.go` text. `mode_from` goes past "anchor and reason", but it serves the same ask: telling the operator why a window stayed where it opened.
- **C5, the way-forward text in `windowPlacementMode`** (`placewindowchild.go:204-206`). Traces to Option A's "its way-forward text names run_settings".
- **C6, reedcli integration tests** (`upsertBoardEntry` and `upsertTaskWithWindowPlacement` replace `configengine.Set`, plus the added `boardkit.InstallReplay` calls). Forced by C1.

**Decision → changes**
- **Goal, cause of no arm and no move:** C1. The Root-Cause trailer is on a8ce3c091.
- **Goal, log the plan with its anchor and reason:** C4.
- **Goal, a second window goes to its home desktop:** no change in the diff. The change description says the existing planner already does this once the mode resolves (`planner.go:168` and `186-190`: the window starts at its home while that desktop exists). That is consistent with C1 being the whole fix, so I raise no scope finding.
- **Option A, entries read from run_settings and above, never their own beam.yaml:** C1, C2 and C3.
- **Option A, existing worktrees are repaired too:** C1. It is a read-time rule, so existing worktrees follow it with no file rewrite.
- **Option A, `lym config beam --set window_placement` in a task worktree stops counting:** C1 makes the value stop counting, but nothing changes at the set verb.
- **Option A, "its way-forward text names run_settings":** C5 does this, but only in the lookup's refusal, not on the set path.

**Findings**

1. MEDIUM, scope.
   - **Location:** `internal/configcli`, the `lym config beam --set` path; the diff does not touch it.
   - **Summary:** Option A says the set verb in a task worktree "stops counting, and its way-forward text names run_settings". The diff leaves the verb as it was: it still writes `window_placement` to a task worktree's `beam.yaml` and reports success.
   - **Why it matters:** nothing tells the user the write has no effect, and no text on that path names run_settings. The only run_settings text the diff adds is in the lookup's refusal of a bad value (`internal/reedcli/placewindowchild.go:204-206`), which a valid but ignored write never reaches.
   - **Evidence:** a grep of `internal/configcli/*.go` and `internal/configreg/*.go` for `run_settings`, `TaskKeys` and `DefaultDenied` (handler's manifest) finds per-task-key handling only for the default layer (`hubwide.go:346-372`, `configreg.go:159`). Nothing covers a task worktree's worktree or local layer.
   - **Fix:** make `lym config beam --set window_placement=…` (and `--layer local`) in a task, note or plain-project worktree refuse, or at least warn. The text should say the value does not count and name the entry's `run_settings` through `lym board upsert` as the way forward.

Outside my lens, noted only: the rule in `pattern/PATTERN-config-layers.md:135`, that a task reads its worktree's own files "for every key but the two account keys", is now stale and the diff does not update it. That belongs to the affected-set lens.

Tool calls: none. I created no throwaway repositories.
