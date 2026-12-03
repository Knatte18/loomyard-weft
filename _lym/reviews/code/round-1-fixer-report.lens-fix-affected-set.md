```yaml
lens: fix-affected-set
outcome: reported
```

Task: check, through the fix-affected-set lens, that the F1, F2, F4 and F6 fixes cover every member of their sets.

**Findings**

1. **LOW**: `internal/gatecli/report.go:83-92`, `runReportVerb`. The F4 fix covers only `frontDecision`.
   - It still takes the plain-worktree fallback, `resolveHub` then `lymcwd.ResolveWorktree`, and reads `runLogDirOf(location, inHub)`. `loadGate` and now `frontDecision` map the same plain worktree to the hub, and a plain-worktree `gate test` run writes its records to the hub's run-log dir.
   - So `lym gate report` run from a plain worktree reads the plain worktree's own run-log dir and misses those runs.
   - Unverified: I did not read where `runTest` writes records for `plainRoot != ""`. The review's F4 text says the hub's run-log dir.
   - The finding's own search, "who resolves a plain worktree as outside every hub", also lists `farm.go:92`, `status.go:54`, `pair.go:154`, `farmssh.go:354`, `redfirst.go:149` and `cardfixer.go:161,260`. I did not read these, so I can't say which of them care.
   - `cardverify.go:84-89` reads the plan dir, not gate run records, so it is not in the set.

2. **LOW**: `internal/battencli/run_test.go:139`. The F1 seam stub still names its parameter `keep`. It compiles, but it is stale against the new `modules` semantics. The other implementers (`shedrecipe/entries_batten_test.go:32`, `envkit.go:796`, `wire.go:1555`) take an unnamed or updated parameter, and `loomcli/wiring_seams_test.go:113` names only the seam.

**Checked, no gap**

- **F1:** every `RemoveLocalOverrides` site is accounted for. The seam's one real implementer, `wire.go`, is updated, and the rest are no-op stubs.
- **F6:** no other doc or comment says the kept ask copies "mirror" the live record. The only `only mirror` hit is unrelated (`reedengine/spawn.go:102`).
- **F2:** in `walk.go`, every `failRestoringConfig(prior, …)` or `restoreConfig(…)` call after `ReconcileAll` returns uses `ownWrites`. The remaining whole-`prior` calls are:
  - the `ReconcileAll` error path, as intended;
  - the three snapshot-read failures (lines 437 and 466 are the two I read);
  - the board path (`walk.go:322`);
  - `beamdefaults.go:86`, which restores the single prime file it snapshotted.
  
  `events.go:83` only snapshots for change events.

**Left unchecked:** F3 and F7, since neither premise is a set.

No throwaway repositories created.

Tool calls:
1. Grep batch over `RemoveLocalOverrides`, `call.location`, `resolveHub` and `ResolveWorktree`, the "mirror" wording, and the `failRestoringConfig`, `restoreConfig` and `snapshotConfig` callers. My context had only the edited sites, not the whole sets.
2. Read `report.go:75-100`, `cardverify.go:78-100` and `beamdefaults.go:70-95`, to check whether the sibling `resolveHub` fallbacks and the other restore caller belong to the set.
