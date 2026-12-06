```yaml
lens: fix-affected-set
outcome: reported
```

Task: for F1 and F2, rerun each finding's set search and check the fix covers every member. No findings.

**F2 (serial-phase template claim).**
- No other comment in `internal/battencli` or in `summary.md` still carries the old "closed `.` shape / adds none beyond" wording.
- The serial tests I could enumerate (every test with `t.Setenv` or `t.Chdir`) use only these hub sources:
  - the closed `.` shape (`copyHub` with `Anchor: "."`),
  - `alphaBetaHub` (`TestHubCatchUp`),
  - `beamTemplate` (through `noticeHub`, `TestNotifyRunParent_CarriesTheRunsAutonomy`),
  - `hubforge.NewOneRepoHub` (`TestHubCatchUp`, a non-template hub, so not a template build),
  - `boardkit.HubWithBoardConfig` (`TestWire_CreateWorktreeClaimsTheBoardEntry`, not a hubforge template).
- That matches the summary's "three templates" claim: the `.` shape, `alphaBetaHub` and `beamTemplate`.
- Not checked: the serial tests that don't use `t.Setenv` or `t.Chdir`, such as top-level tests that simply omit `t.Parallel`. A `grep` for `t.Setenv` cannot list those, so the three-template count is unverified for them.
- `lock_test.go`'s `TestLockVerbs` and `commitstatus_test.go`'s serial tests showed no template copies in my grep.

**F1 (`HubSlots` leave-out rules).**
- The precheck covers every pre-read rule: entry ended, `runTakesNoSlot`, cancelled, and done needing its driver lock.
- Outside `dobbyreads.go`'s `HubSlots` loop and the new function, `entryEnded` and `runTakesNoSlot` are used only at `dobbyreads.go:394`, in `dobbyRunViews`, which is a separate decision. No other `HubSlots` site needed the change.

**Tool calls**
1. A grep for stale serial-phase and template-count wording across `internal/battencli` and `summary.md`, because my context lacked the other sites.
2. A grep for the callers of `entryEnded`, `runTakesNoSlot` and `StateCancelled`, to confirm no second leave-out site, plus a count of `t.Setenv` sites.
3. An awk and grep pass over every file with `t.Setenv` or `t.Chdir`, to list the serial tests and the template copies in the package.
4. A per-file grep of the serial test files for their hub sources.
5. A grep for `seededHub` and a read of `wire_seams_test.go:841-860`, to check the serial `TestWire_CreateWorktreeClaimsTheBoardEntry` hub source.

I created no throwaway repositories.
