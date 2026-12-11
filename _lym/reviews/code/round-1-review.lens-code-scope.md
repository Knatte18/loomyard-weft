```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced the diff's changes to the Goal points of the decision record.

**Decisions.** The record holds only its `## Goal` and has no `Added after Discussion` entries.
- **G1:** a hub that writes its config for the first time records every reinterpretation as applied. The case the Goal reports is `lym fabric clone` of two repositories with no lym state.
- **G2:** such a hub says nothing. No reinterpretation flag is logged or mailed, and no "no notifier is installed" warning appears.

**Changes, each traced to a decision:**
- **C1:** `holdsNoModuleConfig` (`internal/hubreconcile/reinterpret.go:96-105`), the `firstWrite` flag in `reconcileHubWide` (`walk.go:287,304`), and the `case firstWrite:` branch in `applyReinterpretations` (`reinterpret.go:53-54,56,68`). Traces to G1 and G2.
- **C2:** `TestEnsure_FirstConfigWriteMarksEveryReinterpretationAndMailsNothing` and its file-header line (`ensure_integration_test.go`). Forced by C1, as its test.
- **C3:** the `applyReinterpretations(..., false)` call update (`reinterpret_test.go:84`). Forced by C1's signature change.
- **C4:** the first-write sentences in `doc.go:82-83`, the `reconcileHubWide` doc (`walk.go:240-241`) and `pattern/PATTERN-config-layers.md:210-211`. Forced by C1, since these docs describe the reinterpretation walk.
- No change traces to nothing. No `Pattern-Departure:` trailer is involved.

**Decisions, each with what builds it:**
- **G1:** C1 builds it only for a board that holds no module config file when the walk runs. It does not build it for the case the Goal reports, `lym fabric clone`; see F1.
- **G2:** the same as G1. In the clone case nothing builds it.

**Findings**

1. **F1 — BLOCKING, class `scope`.**
   - **Location:** `internal/hubreconcile/walk.go:287` (`firstWrite := holdsNoModuleConfig(boardDir)`) against `internal/fabriccli/clone.go:73-86,155`.
   - **Summary:** the diff does not build the Goal's reported case. On a real `lym fabric clone`, the board already holds every hub-wide module's config file when the walk runs. So `holdsNoModuleConfig` returns false, `firstWrite` stays false, and loom and orch are flagged and mailed exactly as before.
   - **Evidence, in order:**
     - `CloneAndWire` calls `configsync.ReconcileHubWideAt(res.BoardDir, res.WeftBase, configsync.HubWideOptions{Apply: true})` and commits the board ("fabric clone: record repo-wide config") before it calls `hubreconcile.Ensure` (`clone.go:73,86,155`).
     - In `decideHubBaseFile`, an absent hub-wide file is not skipped. The `!m.HubWide && !in.present && !seedDefaults` early return applies only to per-worktree modules. The rest of the function sets `changed := !in.present`, and the `case !in.present:` branch sets `mergedBytes = []byte(configengine.SparseBaseHeader)` (`internal/configsync/hubbase.go`, `decideHubBaseFile`).
     - `ReconcileHubWideAt` then writes that file under `opts.Apply` (`configsync.go:530-538`). The hub-wide modules include agent, fabric and gate, and the seed-only run profile gets its template (`configreg.go:157,169,170,183`).
     - `holdsNoModuleConfig` returns false as soon as any registered module's file exists (`reinterpret.go:98-105`).
     - Inside the walk, loom and orch are seeded under `SeedDefaults: true` (`walk.go:288`). They are then judged by `FlagCodeAutoAccept` and `FlagRemoteControlDefault`, which flag a file that sets neither key (`loomengine/reinterpret.go:31-46`, `orchengine/reinterpret.go:30-37`). That is the pair of warnings the Goal reports.
   - **Fix:** make the first-write signal reach the real clone path. For example, decide it from what the hub held before lym first wrote it, rather than from the board after `CloneAndWire` has already materialised the hub-wide files. Then cover it with a test that drives `CloneAndWire` itself, not a board whose config directory was removed by hand.

2. **F2 — MEDIUM, class `scope`.**
   - **Location:** `_lym/landing/summary.md`, Change section, the bullet that opens "A hub that has been reconciled before always holds hub-wide module files on its board", and its Tests section.
   - **Summary:** the change description claims the change covers the reported clone case. It also claims that removing the board's whole config directory "leaves the state a new clone's board is in". Per F1, a new clone's board holds the hub-wide files `clone.go:73` wrote, so the claimed trace from the change to the Goal does not hold.
   - **Evidence:** `summary.md`, Tests section; `clone.go:73-91`; `hubbase.go` `decideHubBaseFile`, the `case !in.present:` branch.

I made no tool calls. Everything above came from my inherited context, and I created no throwaway repositories.
