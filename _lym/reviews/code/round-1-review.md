---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    location: internal/configcli/configcli_integration_test.go:836
    summary: The re-render step's comment says the step leaves only the rendered board files untracked, but under FABRIC_SKIP_GIT=1 its hub-wide default-layer writes (profiles, board) also stay uncommitted in the Bolt checkout.
    fix: "Reword the comment above the step at configcli_integration_test.go:836-837 so it names both leftovers, for example: `// The step leaves the rendered board files untracked and, with FABRIC_SKIP_GIT set, its default-layer writes uncommitted in the Bolt checkout,` / `// so it runs after every step that wants that checkout clean.` This rests on newHubCommit (hubwide.go:257-264) passing fabricengine.EnvSyncOptions(), which reads FABRIC_SKIP_GIT (fabric.go:119-123); that SkipGit skips the commit itself was not read in the sync code and is unverified."
    origin: handler
---

The diff folds `TestConfigWriteRerendersTheBoard` into `TestConfigOverRealHub` as one step, and the step keeps all ten rows of the deleted test.
Every row keeps its arguments, `wantRender` and `wantPage`.
The README and autonomy page paths are unchanged: `boardDir` (line 68) is `fabriclayout.BoardDir(h.Location.HubPath)`, and `cfg` is still loaded from `fabriclayout.BoltDir`.
Whether the board re-renders is decided by key name in `touchesBoardSetting`, so the layer values earlier steps leave behind cannot blur a row.
Each row removes both files before its write, and no earlier step puts a `queue-move@halts` override on the root, so the page row can only pass through its own write.
The `profiles.yaml` restore runs after that step's checks, and the reconcile commit never carries the file, so the step's checks stay as strong as before and the later `profiles` write loads.
The change description's figures (202→201 processes and git calls, 16→15 top-level tests) match the tier2 baseline and the latest row in `lym gate report` package_costs.
It also says that the fold sheds little, which the record allows.
The one remaining extra fixture, `TestConfigReconcileInGitRepo`, already builds its repository once.

### [LOW] Step comment names only part of the state it leaves behind

**Location:** `internal/configcli/configcli_integration_test.go:836`
**Issue:** The comment explains the step's place in the flow by the untracked rendered board files alone.
The step also sets `FABRIC_SKIP_GIT=1`, and the hub commit takes its options from `fabricengine.EnvSyncOptions()`.
So the step's `profiles --layer default` and `board --layer default` writes most likely stay uncommitted changes to tracked files.
The focus asks whether the step's comments describe what it leaves truly; the reason for the ordering still holds, but the description is incomplete.

## Rejected

- lens:code-scope F1, unchecked `t.Run` for the new step: the flow's existing steps after the first run the same way, and the only later step, Seed-Child, relies on no outcome of the re-render step. Inside the step, a failed row now ends the step through `Fatalf`, so the fold does not loosen the rule.
